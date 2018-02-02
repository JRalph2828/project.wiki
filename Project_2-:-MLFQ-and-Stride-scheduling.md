# Project_2 : MLFQ and Stride scheduling
This mark down is for design new scheduler with MLFQ and Stride on the abstraction level


## Prerequisite
---------------------------
### MLFQ

*  Each process has priority 0, 1, 2

*  Priority 0 is the highest priority level

*  Each level of queue adopts Round Robin policy with 5tickets, 10tickets, 20tickets time quantum respectively

*  If priority(process_A) > Priority(process_B), process_A runs (process_B doesn’t)

*  If there are processes in same level than processes will follow Round Robin

*  Priority boost period is 100tickets

*  Minimum CPU time for MLFQ is 20% of total CPU time


### Stride
 
*  A new system call(cpu_share) can request the portion of CPU and guarantee the calling process to be allocated that CPU time

*  Stride = 1000/cpu_share (portion of CPU as much as process requests)

*  Pass += stride

*  If process pass values are same, than execute random one

*  If new process comes, then all processes' pass values will be initialize as 0

*  Maximum CPU time for Stride is 80% of total CPU time

## Scheme
---------------------------

### First step - in MLFQ_scheduler
 
1. Process will go MLFQ and get p->Priority = 0

2. Search ptable and find the process who has highest priority value and it's Flag is 0 (p->Flag =0 means that process will be executed in MLFQ_scheduler)

3. If that process isn't NULL and p->state = RUNNABLE, then execute that process

4. If that process is not done, choose that process again until it spends it's time quantum

5. If process uses it's time quantum then decrease it's priority (p->Priority++) and initialize it's tickets (p->Ticket = 0)

5. If process arrive level2 (p->Priority =2) then execute process as RoundRobin not decrease it's Priority until priority boosting 

6.  Do 1~5 if scheduler call MLFQ_scheduler 

7. If process detected systemcall(set_cpu_share) during executing, than it's state will be changed (p->Flag = 0  ---> p->Flag = 1) by set_cpu_share() and calculate Cpu_Total (Cpu_Total += cpu_share)

### Second step - in STRIDE_scheduler

1. Search ptable and find the process who is RUNNABLE and it's Flag is 1

2. Calculate process stride by it's cpu_share

3. If new process comes, recirculate stride and reset pass as 0

4. Execute the process who has lowest pass

5. If process terminated then decrease Cpu_Total in exit()

6. If new process comes but Cpu_Total > 80 than it will be failed

7. Do 1~6 if scheduler call STRIDE_scheduler

### Third step - in scheduler()

1. In function MLFQ_scheduler and STRIDE_scheduler they will get MLFQ_stride, STRDIE_stride that can be calculated from Cpu_Total

2. From MLFQ_stride and STRIDE_stride they can get MLFQ_pass and STRIDE_pass

3. In scheduler it will call one of them which has low pass value