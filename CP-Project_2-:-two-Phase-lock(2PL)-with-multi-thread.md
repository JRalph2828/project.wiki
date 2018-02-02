# Project_2 : two Phase lock(2PL) with multi-thread
This mark down is for design 2PL

## Prerequisite
--------------------------------------
### 2PL with reader & writer lock

>*  Each record has initial value as 100.
>*  Get number of threads, records, execution as std input.
>*  One thread randomly access different 3 records and do read, write, write.
>~~~
 int *get_rand_num(int n){
     int *randNum = (int*)malloc(n);
>
     // Get first random number
     randNum[0] = rand() % NUM_RECORD;
>
     // Get second random number iteratively until
     // get unique value
     do randNum[1] = rand() % NUM_RECORD;
     while(randNum[1] == randNum[0]);
>
     // Get third random number iteratively until
     // get unique value
     do randNum[2] = rand() % NUM_RECORD;
     while(randNum[2] == randNum[0] || randNum[2] == randNum[1]);
>
     return randNum;
 }
~~~

>*  Use 2Pl - there are 2 phase, growing and shrinking phase.
>*  In growing phase only do reader_lock() or writer_lock().
>*  In shrinking phase only do reader_unlock() or writer_unlock().
>*  Reader_lock is shared lock and writer_lock is mutual exclusive lock.
>*  Before get reader or writer lock, get global mutex and after get reader or writer lock unlock global mutex.
>*  After get reader or writer lock, unlock global mutex and do operation.
>~~~
pthread_mutex_lock(&mutex); 
reader_lock(record[i], tid);
pthread_mutex_unlock(&mutex); 
temp = record[i]->result;
~~~

*
>*  When writer_lock() is executed check if there is Dead Lock.

>~~~
pthread_mutex_lock(&mutex);
isDeadLock = writer_lock(record[k], tid);
pthread_mutex_unlock(&mutex);
>
if(isDeadLock)
    continue;
>
record[k]->result -= temp;
>~~~

>~~~
bool writer_lock(struct rwlock *self, int tid) {
...
     if(self->readers || self->writers || pre_waiter){
         if(dead_lock_check(tid, self->rid)){
             // If Dead Lock exsits, roll back and return
             roll_back(pos, tid);
             return true;
         }
...
}
>~~~

*

>*  In shrinking phase only do reader_unlock() or writer_unlock().
>*  In shrinking phase only do reader_unlock() or writer_unlock().
>*  Before shrinking phase, get global mutex and do unlock().
>*  After unlock, increase global execution count and set commit_id.
>*  If global execution is bigger than execution, undo operation and save result txt file.
>
~~~
pthread_mutex_lock(&mutex);
reader_unlock(record[i], tid);
writer_unlock(record[j], tid);
writer_unlock(record[k], tid);
>
// Increment global execution
GEO++;
commit_id = GEO;
>
// If commit_id is bigger than execution number
// Undo transaction and set isDone FLAG as true
if(commit_id > E){
     Undo(j, k, temp);
     out.close();
     pthread_mutex_unlock(&mutex);
     break;
}
>
// Save result and append commit log
result = to_string(commit_id) + " " + to_string(i) + " " + to_string(j) + " " +
     to_string(k) + " " + to_string(record[i]->result) + " " +
     to_string(record[j]->result) + " " + to_string(record[k]->result) + "\n";
>
out << result;
>
pthread_mutex_unlock(&mutex);
~~~

## Scheme
--------------------------------------

### Record

>*  vector::struct rwlock
>*  Each record has lock information, operate as lock table.

### Waiting list

>*  Head is each record.
>*  Double linked list
>*  struct node

### Node

>*  Each node has below variable.
>*  Node pointer next, prev.
>*  Thread id variable as tid, flag for writer lock or reader lock as isReader.
>*  Pthread_cond.

*
>![스크린샷_2017-10-19_오후_1.19.26](/uploads/c050991baa38565b019d559087868eba/스크린샷_2017-10-19_오후_1.19.26.png)

### reader_lock()

>*  Shared lock.
>*  Only wait for writer lock.
>*  Many reader locks can be lock holder.

*

>1.  When thread calls reader_lock(), insert it self in waiting list.
>~~~
>     insert_node(self, true, tid);
>~~~



>2.  Check number of wait writer in front of me.
>~~~
    int pre_wait_writer = 0;
    node *pos = self->head;
    while(pos->tid != tid){
        if(!pos->isReader)
            pre_wait_writer++;
        pos = pos->next;
    }
>~~~



>3.  Check if there is write lock holder(writer) or pre wait writer.

>4.  If 3 is true, increase record's read_waiters and insert it's tid in record's wait tid list.
>~~~
if(self->writers || pre_wait_writer){
         self->read_waiters++;
         self->wait_list_tid.insert(tid);
...
>~~~



>5.  After 4, in while(1) call pthread_cond_wait() and sleep until get it's cond_signal.

>6.  If thread get cond_signal but writer lock holder exists or pre wait writer exists, pthread_cond_wait again.
>~~~
...
        while(1){
                 pthread_cond_wait(&pos->myCond, &mutex);
                 pre_wait_writer = 0;
                 node *temp = self->head;
                 while(temp != pos){
                    if(!temp->isReader)
                         pre_wait_writer++;
                    temp = temp->next;
                 }
                 if(self->writers == 0 && pre_wait_writer == 0)
                    break;   
        }
...
>~~~



>7.  After 6, decrease record's read_waiters. 
>~~~
...
        self->read_waiters--;
}
~~~



>8.  Delete node from waiting list and from record's wait tid list.

>9.  Insert tid into record's own_tid list.

>10.  Set isReader as true and increase reader lock holder number.
~~~
    delete_node(pos);
    self->wait_list_tid.erase(tid);
    self->own_tid.insert(tid);
    self->isReader = true;
    self->readers++;
~~~



### reader_unlock()

>1.  When thread calls reader_unlock(),  decrease reader lock holder number.
>~~~
self->readers--;
~~~

>2.  Erase current lock holder's tid in record's own_tid.
>~~~
self->own_tid.erase(tid);
~~~

>3.   Check if there is a waiting node and reader lock holder number is 0 and wake up next node.
>~~~
  if(self->head->next != NULL && self->readers == 0)
         pthread_cond_signal(&self->head->next->myCond);
~~~

>![스크린샷_2017-10-19_오후_1.38.00](/uploads/73fa9426a933728b8f2e54e1db53b999/스크린샷_2017-10-19_오후_1.38.00.png)

### writer_lock()

>*  Mutual exclusive lock.
>*  Wait for any kind of lock.
>*  Only one write lock can be a lock holder.

*

>1.  When thread calls writer_lock(), insert itself in waiting list with write flag and tid.
~~~
insert_node(self, false, tid);
~~~

>2.  Check number of wait node in front of me
~~~
     int pre_waiter = 0;
     node *pos = self->head->next;
     while(pos->tid != tid){
         pos = pos->next;
         pre_waiter++;
     }
~~~

>3.  Check if there is ant lock holders or pre waiter.
~~~
if(self->readers || self->writers || pre_waiter){
...
~~~
>4.  If 3 is true, check Dead Lock by dead_lock().
>5.  If Dead Lock exists, do roll back and return.
~~~
...
        if(dead_lock_check(tid, self->rid)){
             roll_back(pos, tid);
             return true;
         }
...
~~~

>6.  If Dead lock doesn't exist, increase record's write_waiters and insert it's tid in record's wait tid list.
~~~
...
        self->write_waiters++;
        self->wait_list_tid.insert(tid);
...
~~~

>7.  After 6, in while(1) call pthread_cond_wait() and sleep until get it's cond_signal.
>8.  If get cold_signal but ant lock holder exists or pre waiter exists, pthread_cond_wait again.
~~~
...
         while(1){
             pthread_cond_wait(&pos->myCond, &mutex);
>
             pre_waiter = 0;
             node *temp = self->head->next;
             while(temp != pos){
                 pre_waiter++;
                 temp = temp->next;
             }
>
             if(self->readers == 0 && self->writers == 0 && pre_waiter == 0)
                 break;
         } 
...
~~~

>9.  After 8, decrease record's write_waiters.
~~~
...
        self->write_waiters--;
}
~~~

>10.  Delete node from waiting list and from record's wait tid list.
>11.  Insert tid into record's own_tid list.
>12.  Set isReader as false and increase writer lock holder number.
~~~
     delete_node(pos);
     self->wait_list_tid.erase(tid);
     self->own_tid.insert(tid);
     self->isReader = false;
     self->writers++;
~~~
 
### writer_unlock()
>1.  When thread calls writer_unlock(), decrease writer lock holder number.
~~~
self->writers--;
~~~

>2.  Erase current lock holder's tid in record's own_tid.
~~~
self->own_tid.erase(tid);
~~~

>3. Check if there is a waiting node and first waiting node is writer.
>4. If 3 is true wake up first node.
~~~
if(self->head->next != NULL && self->head->next->isReader == false)
         pthread_cond_signal(&self->head->next->myCond);
~~~

>5. Else if there is a waiting node (then that nodes should be waiting read node), wake up nodes until meet first waiting write node.
~~~
    else if(self->head->next != NULL){
         node *temp = self->head;
>
         while(1){
             if(temp->next == NULL) break;
>
             temp = temp->next;
>
             if(temp->isReader)
                 pthread_cond_signal(&temp->myCond);
             else
                 break;
         }
     }
~~~

>![스크린샷_2017-10-19_오후_3.15.37](/uploads/7d30a5a71bdf36f120eb1db755f3d152/스크린샷_2017-10-19_오후_3.15.37.png)

### Dead Lock check

>*  Thread is not in wait linked list after reader_lock() or writer_lock() finished cause erased from wait linked list.

>*  So there isn't more than two node that has same tid in wait linked list. (Only unique tid or none)

>*  Because 2PL guarantees lock sequence as R - W - W, we only need to look up lastly added writer lock node's record lock holder's tid (own_tid).

>1. Push own_tid in stack. (If reader lock then push all own_tid)

>2.  Pop top own_tid and search same tid is record's in wait_list_tid.

>3.  If same tid is searched, then look up that record's own_tid.

>*  Do 1~3 recursively until stack will be empty (No Dead Lock) or find same tid in own_tid(Dead Lock)

>~~~
bool dead_lock_check(int tid, int rid){
     // Target tid & rid with initialization
     int target_tid = -1;
     int target_rid = -1;
>
     // Iterator for check tid is exists
     set<int>::iterator it;
>
     // Stack for save target tid
     stack<int> s;
>
     // Initialize stack with added node's record value
     for(auto c : record[rid]->own_tid)
         s.push(c);
>
     // Until stak will be empty
     while(!s.empty()){
         // Save target tid and pop
         target_tid = s.top();
         s.pop();
>
         // Search target tid's rid
         target_rid = search_list(target_tid);
>
         // Only target tid is in linked list go here
         // if fail to find target tid in linked list, just go back loop
         if(target_rid != -1){
             it = record[target_rid]->own_tid.find(tid);
>
             // If there is a lock holder in record same as tid
             // then we find Dead Lock
             if(it != record[target_rid]->own_tid.end())
                 return true;
>
             // Else just push next target tid
             for(auto c : record[target_rid]->own_tid)
                 s.push(c);
         }
     }
>
     return false;
}
~~~

*

>*  If Dead Lock is detected, roll back.

>~~~
bool writer_lock(struct rwlock *self, int tid) {
...
     if(self->readers || self->writers || pre_waiter){
         if(dead_lock_check(tid, self->rid)){
             // If Dead Lock exsits, roll back and return
             roll_back(pos, tid);
             return true;
         }
...
}
~~~

*


>case1 : one lock holder
>![스크린샷_2017-10-19_오후_3.25.01](/uploads/9dfcd6dea898bdeda5665755b964a71a/스크린샷_2017-10-19_오후_3.25.01.png)
>![스크린샷_2017-10-20_오후_3.25.53](/uploads/0765ca28efdef3fc25d9a7a2337e39c9/스크린샷_2017-10-20_오후_3.25.53.png)
>
>case2 : more than two lock holders
>![스크린샷_2017-10-19_오후_3.37.09](/uploads/8e7de4b43ca620ba23c1834142722e92/스크린샷_2017-10-19_오후_3.37.09.png)
>![스크린샷_2017-10-20_오후_3.27.28](/uploads/92ce209e70be7a2cee593ba4e4f70171/스크린샷_2017-10-20_오후_3.27.28.png)

### Roll Back

>*  By 2PL we guaranteed sequence of lock
>*  So if Dead Lock is detected after second writer lock come then roll back result.
>*  If Dead Lock is detected, 

>1.  Delete lastly inserted node.
>2.  Scan the record and unlock the lock holder by type who has same tid
>3.  If second operation is done then roll back the result.
>~~~
void roll_back(node *pos, int tid){
     int target_rid[2] = {-1, -1};
     set<int>::iterator it;
>
     // Delete lastly add node
     delete_node(pos);
>
     // Roll back state
     for(int rid = 0; rid < NUM_RECORD; rid++){
         it = record[rid]->own_tid.find(tid);
>
         // If record has same tid lock holder
         if(it != record[rid]->own_tid.end()){
>
             // Reader lock go here
             if(record[rid]->isReader){
                 // Unlock reader lock and save reader lock rid
                 reader_unlock(record[rid], tid);
                 target_rid[0] = rid;
             }
>
             // Writer lock go here
             else{
                 // Unlock writer lock and save write lock rid
                 writer_unlock(record[rid], tid);
                 target_rid[1] = rid;
             }
         }
     }
>
     // Roll back first write result
     // when Dead Lock caused by second writer lock
     if(target_rid[1] != -1)
         record[target_rid[1]]->result -= record[target_rid[0]]->result+1;
 }
~~~
