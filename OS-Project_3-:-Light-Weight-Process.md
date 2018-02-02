# Project_3 : Light Weight Process
This mark down is for design new thread that called LWP

## Prerequisite
--------------------------------------
### LWP

*  LWP is a process that shares resources such as address space with other LWPs, and allows multitasking to be done at the user level.

*  The purpose of this project is to improve the multitasking capabilities of xv6 by implementing an abstraction of LWP.

*  Each LWP shares its address space, but it must have a separate stack for independent execution. 

*  Three systemcall should be designed in proc.c - thread_create(), thread_exit(), thread_join().

* We need 3 array in proc.h-struct proc (int tspace[64], void* t_val[64], uint tstackaddr[64]). 
-Because process maximum number in ptable is 64, so just set size as 64.     
    1. *tspace[] saves status for check where is empty space(0 is empty, 1 is full).*
    2. *t_val[] saves return value for toss in join_thread().*
    3. *tstackaddr[] saves bound address for thread stack.*

* We need 5 variable in proc.h-stutct proc (int tid, int TFlag, uint tstack, int Orphan, int CFlag). 
    1. *tid for save thread ID.*
    2. *TFlag for thread status (0 is process 1 is LWP).*
    3. *tstack for thread stack base address.*
    4. *Orphan for checking if thread is orphan (0 is default 1 is orphan).*
    5. *CFlag is trigger for checking if master thread calls thread create first time ( 0 is first time, 1 is more than 2 time).*

*  I will call LWP as thread and process who calls thread_create() as master thread.


## Scheme
---------------------------------------

### First step - thread_create()

1. If thread_create() is called, thread_create() will allocate new process by allocproc().

2. After allocate new process then set it's pid same as master thread pid.

3. Check TFlag then set thread parent for master thread. If thread calls thread_create then make parent as master thread.

4. If master thread calls thread_create() first time(CFlag =0) then save all thread stack bound address in tstack array. Also set cpu when master thread already called set_cpu_share().
~~~
      if(proc->CFlag == 0){
         for(i =0; i < 64; i++)
             proc->tstackaddr[i] = proc->sz + (i+1)*2*PGSIZE;
         if(proc->Flag == 1){
             proc->CPU = proc->Origin_cpu;
             cpu = proc->Origin_cpu;
         }
      }
~~~
5. Then check if there is a empty space for save thread stack. It can be checked by scan master thread tspace[] array(p->parent->tspace[i]). If find one then i will be tid(p->tid = i). Also set tspace state as used(1).
 ~~~
    for(i = 0; i < 64; i++){
         if(p->parent->tspace[i] == 0)
         {
             p->tid = i;
             p->parent->tspace[i] = 1;
             break;
         }
     }
~~~
7. Set thread pgdir as same as master thread pgdir.

8. Set thread eip as start_routine (p(thread)->tf->eip = start_routine).

9. After 7 allocate new UVM (2 page - 1 for guard page) to thread by allocuvm(). And save arg(parameter) and fake return address.
~~~
    *p->tf = *proc->tf;
     p->tf->eax = 0;
     p->pgdir = proc->pgdir;
     p->tf->eip = (uint)start_routine;
     p->sz = allocuvm(p->pgdir, p->tstack, p->tstack + 2*PGSIZE);
     p->tf->esp = p->tstack + 4092;
     *((uint*)(p->tf->esp)) = (uint)arg;
     *((uint*)(p->tf->esp-4)) = 0xFFFFFFFF;
     p->tf->esp -=4;
~~~
10. Set *thread as thread's tid .

11. Master thread size will be determined by last last thread stack address.
~~~
    proc->sz = proc->tstackaddr[p->tid];
~~~

12. For dealing with STRIDE scheduler set cpu.
~~~
     cnt = 0;
     if(proc->Flag == 1){
         for(pp = ptable.proc; pp < &ptable.proc[NPROC]; pp++){
             if(pp->pid == proc->pid){
                 pp->Flag = 1;
                 cnt++;  // count number of threads 
             }
         }
         for(pp = ptable.proc; pp < &ptable.proc[NPROC]; pp++){
             if(pp->pid == proc->pid){
                 pp->Origin_cpu = cpu/cnt;   // distribute cpu
                 pp->Stride = MAX_STRIDE/pp->Origin_cpu; // set stride
             }
         }
     }
~~~
11. Set file descriptor and thread state as RUNNABLE.

12. If success create then return 0.

### Second step - thread_exit()

1. thread_exit() is similar as exit(). After done its task then wake up master thread for thread_join().

2. Save parameter retval in master thread t_val array.

3. For dealing with STRIDE scheduler when thread terminated then give back cpu to master thread.
~~~
    if(proc->Flag == 1){
         proc->parent->Origin_cpu += proc->Origin_cpu;
         proc->Origin_cpu = 0;
     }
~~~

### Third step - thread_join()

1. thread_join() is similar as wait(). Master thread will be sleeping in thread_join() until threads will be done.

2. Scan ptable and find process that is thread(TFlag is 1), state is ZOMBIE and its tid is same as thread (parameter of join_thread()).

3. Find target process then save master thread array value as index tid to *retval. And deallocates UVM (2 page-one for guard page) for thread who done its task.

4. If there aren't any threads then initialize master thread's sz.
~~~
     for(i = 0; i <64; i++)
          if(proc->tspace[i] == 0)
              count++;
     if(count == 64)
          proc->sz = proc->tstackaddr[0]-2*PGSIZE;
~~~

-------------------------------------------------------------------
### Thread with systemcall
 
#### exit()

* Master thread calls exit()

    *  Master thread makes other threads as orphan and change threads' state as ZOMBIE.
    *  Wakeup master thread's parent.
    *  All orphan threads and master thread will be terminated at wait() by master thread's parent.

* Thread calls exit()

    *  Thread who calls exit makes other threads as orphan and change other threads' state as ZOMBIE.
    *  Make itself as orphan and change state as ZOMBIE.
    *  Make master thread as orphan and change master thread state as ZOMBIE.
    *  Wake up master thread's parent.
    *  All orphan threads and master thread will be terminated at wait() by master thread's parent.

*  At last if process is running on STRIDE scheduler decrease total cpu_share and initialze origin_cpu.

#### wait()

* First find all process state is ZOMBIE && Orphan && thread then deallocates resources.

*  Then rest process who isn't thread will be terminated.
~~~
     // Orphan threads go here
     for(p = ptable.proc; p<&ptable.proc[NPROC]; p++){
         if(p->Orphan == 1 && p->TFlag == 1 && p->state == ZOMBIE){
             deallocuvm(p->pgdir, p->tstack +2*PGSIZE, p->tstack);
             .....
         }
      }
     // Scan through table looking for exited children.
     for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
       if(p->parent != proc)
         continue;
       // Only process go here, not for thread 
       if(p->state == ZOMBIE && p->TFlag ==0){
       // Found one.
         pid = p->pid;
         kfree(p->kstack);
         p->kstack = 0;
         freevm(p->pgdir);
         .....
         return pid;
~~~

#### fork()

*  If thread calls fork() make new process who is same as master thread but parent is thread that calls fork()

*  New process calls exit() then only new process will be terminated

*  While copyuvm new process forked by thread will copy thread's pgdir. So make new function copyuvm_thread that process can copy empty page.
~~~
  // Copy process state from p.
   if(proc->TFlag == 0){
       if((np->pgdir = copyuvm(proc->pgdir, proc->sz)) == 0){
             .....
   }
   // If thread calls fork() then copy rest empty space too
   else{
       if((np->pgdir = copyuvm_thread(proc->pgdir, proc->sz)) == 0){
            .....
~~~

*  New function copyuvm_thread() is same as copyuvm except only one part.
~~~
     pde_t*
     copyuvm(pde_t *pgdir, uint sz){
     .....
     if(!(*pte & PTE_P))
       panic("copyuvm: page not present");
     .....
     }
~~~
~~~
 pde_t*
 copyuvm_thread(pde_t *pgdir, uint sz){
 .....
 if(!(*pte & PTE_P))
 continue;
 .....
 }
~~~

#### exec()

*  If thread calls exit() then make other threads as orphan by calling corphan(); so that other thread will do nothing.

*  *corphan()* makes the other thread as orphan by scanning ptable.
  
*  If thread calls exit() then change uvm but shouldn't free old pgdir. Just change pdgir. Because old pgdir will be freed when master thread terminated.

~~~
.....
   if(proc->TFlag == 1)
     corphan();
.....
   if(proc->TFlag == 0)
     freevm(oldpgdir);
.....
~~~

#### sbrk()

*  If thread calls sbrk() then give master thread's sz as return value.
~~~
 int
 sys_sbrk(void)
.....
   if(proc->TFlag ==1)
       proc->sz = proc->parent->sz;
.....
~~~

*  If threads calls sbrk() then reset master thread's sz in grow().
~~~
 int
 growproc(int n)
 {
   .....
   if(proc->TFlag == 1)
       proc->parent->sz = sz;
   else
       proc->sz = sz;
   switchuvm(proc);
   return 0;
 }
~~~

#### kill()

*  master thread and other threads belonged master thread have same pid all together.

#### pipe()

*  All threads pipes will be terminated correctly by exit() and thread_exit().

#### sleep()

*  Thread who calls sleep() only falls asleep.

----------------------------------------------------------------------------------
### Thread with MLFQ & STRIDE scheduler

*  Regardless master thread or thread if set_cpu_share() called then all processes who's pid are same should be distributed cpu.

*  All processes who's pid are same will go STRIDE scheduler. (I write down at thread_create())
