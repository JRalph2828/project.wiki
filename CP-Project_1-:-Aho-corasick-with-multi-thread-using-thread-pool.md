# Project_1 : Aho-corasick with multi-thread using thread pool
This mark down is for design Aho-corasick with multi-thread using thread pool on the abstraction level


## Prerequisite
---------------------------
### Why Aho-corasick

* Aho-corasick is algorithm to find multi pattern

* It's O-notation is near by constant time

* This is the best way to find multi pattern I think

### Aho-corasick with Threads
 
*  Find pattern from input SIGNAL

*  Use Trie structure 

*  Use ThreadInfo structure array for log information of each thread

*  Make tree with Trie struct

*  After making tree, set FAIL link by FAIL function

*  Query has three different type - Q (send SIGNAL), A (add pattern), D (delete pattern)

*  Use multi-threading with thread pool

*  The number of threads will be 34 - server has 36 core so two for OS and master thread and remains will be allocated to other threads

*  Threads will share result - set pthread_lock and pthread_unlock

*  Use two threads sets (34 * 2)

*  Threads will have its' own word_list called pattern

## Scheme
---------------------------
### First step - implement multi-thread with thread pool

1. Make two 34 threads sets

2. One set for make tree and another one for find which thread's pattern is deleted

3. Two sets will fall asleep in main() and wait for do task until master thread send signal(p-thread_cond_wait)

4. After 3, receive the initial word list and save as word_list

5. After 4, distribute word_list to each thread and save each thread's pattern

6. After 5, wake up all threads in FIRST thread set and each thread jump to Second step

7. After 6, all threads will wait for next signal (p_thread_cond wait)

8. If there is update by A and D query then update word_list and if Q query coming then do 5~6 again

9. If  there is a thread that pattern size is less than 5, do 5~6 again

10. If D query is coming, wake up all threads in SECOND thread set and each thread will search if there is a same pattern in each thread's pattern. And save which thread's pattern is updated

11. After 10, all threads in SECOND thread set will wait for next signal (p_thread_cond_wait)

12. If A query is coming, add word to target thread's pattern. And set target thread as next thread

### Second step - implement aho-corasick algorithm
1. Check if there is updated (by A or D query), If upadated then go 2. If not go 9

2. Make root node with Trie struct

3. Initialize root->next & root->fail

4. Parsing pattern with each alphabet, and make tree from parsed pattern
(ex : SIGNAL = tree, root->t->r->e->e)

5. Do 4 until there isn't no more input pattern 

6. After 5 then set FAIL link by FAIL function

7. FAIL function will set node to go if there isn't possible next node with input SIGNAL

8. 6 will be done by Queue and BFS search

9. After 7, find patterns that SIGANL has and save result 


