# Mock final - part A (Q1 - Q9) - my review notes (hand-typed)

---

## Q1. traps , system calls , faults (L02)

Consider a process running on a machine with virtual memory. 
Some of the process's pages have been evicted to disk to make room for other processes. 
No signal handlers are installed.

For each event below, write whether it is a :

system call, an interrupt or a fault. 

For each fault, also write where the execution of the process continues after the kernel handles it: 
	at the next instruction, at the same instruction again, or nowhere (the process is killed).

(1)The process calls read(0, buf, 10).

(2)The timer goes off while the process runs a loop.

(3)The process loads from one of its pages that was evicted to disk.

(4)A network packet arrives for another process.

(5)The process divides an integer by zero.

(6)The process stores into its own code page, which is read-only.


Key idea: three ways into the kernel.

```
system call  ->  the process ASKS the kernel (on purpose)          read() , fork()

interrupt  ->   a DEVICE outside the process (timer , disk , net)  timer tick , packet

fault      ->   the process's OWN instruction goes wrong           page fault , divide by 0
```

Where a fault continues:

fixable (page swapped out) -> kernel loads it -> same instruction again 

error (divide by 0 , wirte to read only page ) -> process KILLED ("no where")

Answer

```
(1)when process callls read(0 , buf , 10) ->  system call 

(2) the timer goes off while the process runs a loop -> interrupte 

(3) The process loads from one if its pages that was evicted to disk  ->   faut   -> continue at same instudtion again 

(4) a network packet arrives for another process -> interuupt  

(5) divided by zero  -> fault   -> no where to continue (killed)

(6) process store into its own read only code page  , read only  section - >   fault  -> killed 

```

=================================================
##Q2. Process termination and zombies 


Original question:

Consider the following program. Assume that every fork() succeeds.

```

	int main() {
		for (int i = 0; i < 3; i++) {
			if (fork() == 0) {     // child
				sleep(1);
				exit(0);
			}
		}
		sleep(10);                 // parent
		
		while (wait(NULL) > 0)    
			;
		return 0;
	}

```

a. Two seconds after the program starts, how many of its processes still exist? In which state is each one? Why? (1 point)

b. Suppose the parent calls exit(0) right after the loop, while the children are still sleeping. What happens to the children when they exit? Who reaps them? (1 point)

---

Key idea:

```
zombie = a child that EXITED , but its parent hasn't called wait() yet
         -> keeps its process-table entry + exit status until the parent waits
		 
orphan = a child whose PARENT exited first
         -> adopted by init (PID 1) , which keeps calling wait() -> reaped right away
```

Notice:
Only the parent forks. Each child does exit(0) inside the if, so it never goes back into the loop.
 That makes 3 children, not 7.


Answer:

(a) Two seconds after the program starts, how many of its processes still exist? In which 
state is each one? Why? 

```
there are 4 process . the parent is "blocked" in the sleep (10)
the 3 children are "zombie" : that existed at about 1 sec 

but th eparent would not call "wait" till 10sec , so each keeps its process table entry and exit status 
```

(b) Suppose the parent calls exit(0) right after the loop, while the children are still 
sleeping. What happens to the children when they exit? 
Who reaps them? ??

```
The children beome "orphans" and adopted by "init" process , the PID 0 , init keeps claling wait()

so each child is "reaped" as soon as it exist , and no zombie is left behind 

```

```
timeline (part a)
0 s    parent forks C1 , C2 , C3 ; all 3 sleep 1 s
~1 s   C1 , C2 , C3 exit -> zombies (parent not waiting)
2 s    parent : blocked in sleep(10) ; C1 C2 C3 : zombies
10 s   parent wakes , wait() x3 -> zombies reaped

```

---

quetsions . in the given code . the child created by parent 
only slee for 1 sec and that doe snot block for loop as that for look is parent so happen right away . 
parent sleep 10 sec after that . but it use a whie loop spin ? ??
like what is that hwile(wait(NULL) >0) 
from what i remaber , 
the wait(NULL) or wait(0) means when parent collect child
 exist code it does not save that code 0


Answer:

1. The for loop runs right away. Correct. 
sleep(1) is inside the child's branch, so only the child sleeps. 
The parent goes straight around the loop and forks all 3 children almost instantly, 
then reaches sleep(10).

2. while (wait(NULL) > 0) ; 
is NOT a spin. 
wait blocks: the parent sleeps inside it until a child exits. 
It doesn't burn CPU.

```
wait(NULL) returns :
  a child's PID (> 0)  -> it reaped one child (if one is already a zombie , returns at once)
  -1                   -> no children left to wait for
```

So the loop means "reap children one by one until there are none left":

1st wait -> reaps C1 , returns its pid (> 0) -> loop again
2nd wait -> reaps C2 -> loop again
3rd wait -> reaps C3 -> loop again
4th wait -> no children -> returns -1 -> loop stops

The ; is an empty body. All the work is in the condition.

3. wait(NULL) / wait(0). Correct. 

The argument is a pointer where wait would store the child's exit status.
NULL (or 0 in xv6) means "I don't care about the exit code, don't save it." 
The child is still reaped either way.

```
int status;
wait(&status);   // reap + save the exit code into status

wait(NULL);      // reap , throw the exit code away

```

====================================

## Q3. Multilevel feedback queues (6 pts)


Original question:

Consider a Multi-Level Feedback Queue scheduler with three queue levels. 

Q0 uses Round Robin with a time slice of 2 ms, 
Q1 uses Round Robin with a time slice of 4 ms, 
and Q2 uses First-Come-First-Serve. 

The scheduler uses the following rules:

(1)All new jobs enter Q0 (highest level). 
A job that uses its whole time slice moves down one level. 

A job that blocks for I/O before its time slice ends stays at the same level.

(2)The CPU always runs the job at the front of the highest non-empty queue. 

If a job enters a higher queue while a job from a lower queue is running, the running job is preempted. 

The preempted job goes back to the front of its own queue, and its time slice starts over when it runs again.

(3)At time 12 ms, all jobs are moved to Q0 (a priority boost), and their time slices start over.

---

Jobs A and B arrive at time 0, A first. A needs 7 ms of CPU and B needs 9 ms. 
Job C arrives at time 5 and needs 2 ms. No job does I/O.
 Ignore the context switch time.

a. Fill the table with the job that runs in each 1 ms slot and the queue it runs from. 
Leave the slots after the last job finishes empty. (3 points)

b. What is the turnaround time of A, B and C? (1 point)

c. A programmer notices that a job that blocks for I/O before its time slice ends never moves down.
 Explain how a long CPU-bound job could use this rule to stay in Q0. 
 Change the rule so that it cannot. (2 points)

---

Key idea: highest queue first; using a whole slice means moving down; 
a higher arrival preempts; 
the preempted job goes to the front of its queue with a fresh slice.

(a) The trace, with reasons:


```
time    job     queue             why                                                                                    remain 

0-1      A            Q0          A is first , use 2 slices , use all -> drop to Q1                         7 -2 = 5 

2-3      B           Q0           B's slice 2 , uses it all -> drop to Q1                                       9 -2 = 7 

4          A           Q1         as Q0 is empty , and A is front of Q1 , run till C arrive at 5      5 -1 = 4 

5 - 6    C           Q0         C arrive at 5 in Q0  -> Preempts A so C run for full2 slcice        2 -2 = 0 Done 

7 - 10   A           Q1        A again in Q1 , fresh 4ms slice as it was preempted befor      4-4 = 0 Done 

11        B            Q1        B still in Q1 , run 1 slice till time reach 12 ms , all job move up 1 level     7 -1 = 6 

12- 13   B          Q0       as all job move up 1 level , now in Q0  , run for 2 slice in Q0 then drop to Q1     6 -2 = 4 

14 - 17  B         Q1       after drop to Q1 , can run 4 slice                                                        4 -4 = 0 Done 

```
---

(b) Turnaround = finish − arrival:

find that for each 

A FInish at 11 arrive 0  (at the time 10 it still run for 1 slice )
turnaround  :  11 - 0  = 11ms 

B end at 18 
B arrive  at 0 
turnaround : 18 - 0 = 18 

C end at 7 
C arrive at 5 
turnaround : 7 -5 = 2 


---

(c) A programmer notices that a job that blocks for I/O before its time slice ends never 
moves down. Explain how a long CPU-bound job could use this rule to stay in Q0. 
Change the rule so that it cannot. 

the issue:
```
 the job runs just under 2 ms , then does a tiny I/O  (or fake) over and over 
 as each time it call that , its quantum time get refreshed , so itstats in Q0 forever and runs ahead of very 
 other job in Q1 , Q2 level 
 
```

the fix : 

```
Fix: give each level an "allotment" and count the job's total CPU time at that level across all its bursts. 
I/O does not reset it. 
Once the job has used, say, 2 ms in total at Q0, it moves down, whether or not it blocked.

```

===========================================

## Q4. Real-time scheduling (6 pts)

Original question:

We are using a real-time task scheduler that needs to schedule the following three periodic tasks on a single processor. 

Task T1 has a period of 20 ms and a burst of 5 ms. T
ask T2 has a period of 30 ms and a burst of 10 ms. 
Task T3 has a period of 60 ms and a burst of 10 ms. 

All tasks release their first job at time 0, 
and the deadline of each job is the start of the next period of its task. 

Rate Monotonic Scheduling (RMS) is guaranteed to meet all deadlines 
for n tasks if the total CPU utilization is at most n(2^(1/n) − 1).

a. What is the total utilization? Does the test guarantee that RMS meets all deadlines? 

b. Which task has the highest priority under RMS? 
Show the RMS schedule for the first 60 ms, writing T1, T2, T3 or – (idle) in each 5 ms slot. 

c. T3's burst grows to 25 ms. 
What is the utilization now? 
Does the test still guarantee RMS?
 Show the RMS schedule for the first 60 ms. Is any deadline missed? 
 
 d. Could T3's burst grow to 30 ms with Earliest Deadline First (EDF)? 
 With any scheduler? Why? 
 
 ---
 
 calcualtion answer:
 
 (a)
```

U = 5 / 20 + 10 /30 + 10 / 60 = 0.25 + 0.333 + 0.167 = 0.75 

use the formular check guarretend max 

as n here is 3 . 

bound for n = 3 : 

	3 (2^(1/3) - 1) = 0.77976....
	
as U = 0.75 < 0.77976 

-> guaranteed : RMS meets all deadlines

```
quetsion for part a . 
when we calcualet the U . in class and preivous note we saw the sum of burs t/ peripous .
 the sum we are saying is here already given ? like the sum burist / p is a rule for each process task ???
 
 Answer:
 Yes. Each task has its own utilization t/p (its own burst over its own period), 
 and the total U is those fractions added up:

 ```
 per task :  U_i = t_i / p_i        (the fraction of the CPU that ONE task needs)

T1 : t = 5  , p = 20 -> 5/20  = 0.25    (T1 needs 25 % of the CPU)
T2 : t = 10 , p = 30 -> 10/30 = 0.333
T3 : t = 10 , p = 60 -> 10/60 = 0.167

total : U = 0.25 + 0.333 + 0.167 = 0.75   (all three together need 75 %)
 ```
 
 ---
 
 (b)  Which task has the highest priority under RMS? 
 Show the RMS schedule for the first 
60 ms in row (b) of the table, writing T1, T2, T3 or – (idle) in each 5 ms slot. (2 
points) 

```
T1 has the highest priority (shortest period, 20)   as RMS use short burst as hight priority 
The order is T1 > T2 > T3.

calcualte  lcm for all of them so we get meet at same time cases 

arrivals : T1 at 0 , 20 , 40     T2 at 0 , 30     T3 at 0      (lcm = 60)

0-5          T1           all arrive ;   T1   hightest                       T1 done after run 5(before dealine 20 )

5 -15       T2            next highest                                         T2 done after urn 10 (before deadleine 30)

15 - 20    T3           only T3 left   ;   5 of 10 

20 - 25              T1 arrives at 20 -> Preempts T3               T1 done (before its deadline 40)

25 - 30      T3        T3 finished its last 5                              T3 done before its deadline 60 

30 - 40      T2           T2  arrives at 30                                         done (60 )

40 - 45      T1            T1 arrives at 40                                         done (60 )

45 - 60       -               idle 


slot : 0  5  10 15 20 25 30 35 40 45 50 55
       T1 T2 T2 T3 T1 T3 T2 T2 T1 -  -  -
```
for (b) what is the T 1 arrive at 40 but after that line it is just idle ?

 After T1 finishes at 45, every job released so far is done, and the next arrivals are all at 60:

```
T1 copies : 0 , 20 , 40 , next at 60   -> the 40 copy finished at 45
T2 copies : 0 , 30 ,      next at 60   -> the 30 copy finished at 40
T3 copies : 0 ,           next at 60   -> finished at 30
```

 ok , so it is cause we use the LCM so they will all arrive at some time at 60
 
 Yes. 60 = lcm(20, 30, 60), so at 60 all three tasks arrive together again, exactly like at time 0. 
 Everything after 60 repeats 0–60, so drawing just the first 60 ms covers the whole schedule.
 
 The idle gap from 45 to 60 isn't caused by the lcm. 
 
 It's just that every job had finished and nobody's next period had started yet. 
 The lcm only tells you where to stop drawing.
 
 
 ---
 
 (c) T3's burst becomes 25:
 
 first recompute the U , check it if still garenteed to be finished 
```
U = 0.25 + 0.333 + 25/60 (0.417) = 1.0 > 0.780 -> the test guarantees NOTHING (draw it)

same as (b) until 45 , but T3 has more work :

15-20 T3 (5) , 25-30 T3 (10) , 
then 45-60 T3 (15 more = 25) -> done EXACTLY at 60 ✓


```

No deadline is missed, and the CPU is never idle. 
The test is sufficient, not necessary: 

U above the bound doesn't mean a miss.

---

Could T3’s burst grow to 30 ms with Earliest Deadline First (EDF)? With any 
scheduler? Why? (1 point) 

 No, for any scheduler.
 
 ```
 U would be 0.25 + 0.333 + 30/60 = 1.083 > 1
 
 so the tasks need more CPU time than exists. 
 EDF meets all deadlines exactly when U ≤ 1,
 
 so 25 ms is the limit for EDF too, and no scheduler on one CPU can do better.
 ```
 
 ===================================
 
 ## Q5. Virtual memory: page replacement (5 pts)

Original question:

```
Let w = 5, 3, 4, 5, 2, 3, 1, 2, 3, 4, 1, 2 be a page reference string. 
Given a main memory that can hold up to 3 frames and is initially empty, 
show the page held by each frame after every reference. 

The empty frames are filled from the top, 
and a new page goes into the frame of the page it replaces. Mark every page fault with F.

a. Fill the table for LRU. How many page faults are there? (1½ points)

b. Fill the table for the clock (second-chance) algorithm. Write each frame as page/bit, for example 5/1. A referenced page gets its bit set to 1. A page placed in an empty frame gets bit 1, and the hand, which starts at Frame 1, does not move. On a fault with no empty frame, the hand looks at its frame: if the bit is 1, it clears the bit to 0 and moves to the next frame (Frame 3 is followed by Frame 1); if the bit is 0, that page is replaced, the new page gets bit 1, and the hand moves to the next frame. How many page faults are there? (2 points)

c. How many page faults would the optimal strategy (OPT) have? Why can a real OS not use OPT? Why do kernels run the clock and not exact LRU? (1½ points)

```

---

Key idea:

```
LRU   evict the page used LEAST RECENTLY (look BACK)

OPT   evict the page used FARTHEST in the future (look AHEAD) 
- the best possible , needs the future

clock bit = "used recently" ; the hand gives each page with bit 1 a second chance (clear it , move on) ,
      evicts the first page with bit 0
	  
```

---

(a) LRU: 9 faults

```

```
My Question:
so the lru is in the previouse review we see as just a queue [old ... newer ] and where the frame is drawing it vertically ,
 so the new at fram 1 , oldest at fram3 ???

Two different things here: 
the queue decides who to evict, and the frames show where each page sits. 
In this question the frame position is not the age.

The queue (your old method) is a scratch list for deciding the victim:

recency list [oldest ... newest] , update it on EVERY reference (hits too : move to the end)
evict = the FRONT (oldest)

```
The frames are fixed slots. 
The question says "a new page goes into the frame of the page it replaces". 
A page stays in its frame until it's evicted. Pages don't shift down.


ref   recency list (old -> new)   F1  F2  F3   what happens
5     [5]                         5   -   -    fill F1
3     [5 3]                       5   3   -    fill F2
4     [5 3 4]                     5   3   4    fill F3
5     [3 4 5]                     5   3   4    hit : 5 moves to the END of the list , frames unchanged
2     [4 5 2]                     5   2   4    oldest = 3 -> evict 3 ; 2 goes INTO 3's frame (F2)
3     [5 2 3]                     5   2   3    oldest = 4 -> evict 4 ; 3 goes into F3
1     [2 3 1]                     1   2   3    oldest = 5 -> evict 5 ; 1 goes into F1
```

ok , so this is the LRU everiion we taled about , 
when push out , still puch out the left most , leaset recent , when hit , that hut one goes to right mo

```
recency list [ least recent ... most recent ]
fault (memory full) : push out the LEFTMOST (least recent) , new page goes to the RIGHT end
hit                 : move the hit page to the RIGHT end
```

---

(b) Clock: 7 faults

Fill the table for the clock (second-chance) algorithm. 
 Write each frame as page/bit
 
 for the click , second 0 change algorthem table . it ask for wriet each as page/ bit , what is that
 "page/bit" means writing two things in each frame cell: which page is in that frame, and its reference bit:
 
 ```
 5/1  =  page 5 is in this frame , its reference bit is 1 ("used recently")
 
3/0  =  page 3 is in this frame , its bit is 0 ("not used since the hand last cleared it")
 ```
 What the bit is: 
 a 1-bit flag per page, set to 1 by the hardware (MMU) every time the page is used. 
 The clock hand clears it to 0 when it passes over the page.
 
 ```
 bit 1 : used recently -> the hand gives it a SECOND CHANCE (clears to 0 , moves on)
bit 0 : not used since the last pass -> the hand EVICTS it
 ```
 
 When the bit changes:
```
page loaded into a frame       -> bit 1
page referenced again (a hit)  -> bit 1
the hand passes it on a fault  -> 1 becomes 0 (second chance used up)
```
---

draw the whole thing find evit : 

```
ref   recency list (old -> new)   F1  F2  F3   what happens
5     [5]                         5   -   -    fill F1
3     [5 3]                       5   3   -    fill F2
4     [5 3 4]                     5   3   4    fill F3

5     [3 4 5]                     5   3   4    hit : 5 moves to the END of the list , frames unchanged

2     [4 5 2]                     5   2   4    oldest = 3 -> evict 3 ; 2 goes INTO 3's frame (F2)
3     [5 2 3]                     5   2   3    oldest = 4 -> evict 4 ; 3 goes into F3
1     [2 3 1]                     1   2   3    oldest = 5 -> evict 5 ; 1 goes into F1
```

base on your ecict drawing , what does ithappen when reach 2 ? 
the 5 just hit but imemdietaly removed from frame when the new coems ?

The state just before ref 2:

```
F1 5/1 , F2 3/1 , F3 4/1      hand at F1

(the hit on 5 set its bit to 1 - but it was ALREADY 1 from being loaded)
```

Ref 2 is a fault, with no empty frame:

```
hand F1 : 5/1 -> clear to 5/0 , move to F2
hand F2 : 3/1 -> clear to 3/0 , move to F3
hand F3 : 4/1 -> clear to 4/0 , move to F1   (wraps around)
hand F1 : 5/0 -> bit 0 -> EVICT 5 , put 2/1 , move to F2
```

Why it picks 5: 
a bit only records "used or not since the last sweep", not when. 
Here all three pages have bit 1, so the clock can't tell that 5 is the most recent.

 It clears them all, comes back to where it started, 
 and evicts F1, the oldest loaded. 
 
 That's the same choice FIFO would make.
 
 ```
 LRU   (exact order) : evicts 3 (least recently used)
clock (1 bit only)  : all bits 1 -> full circle -> evicts 5 , like FIFO
 ```
 
 The clock only approximates LRU, and it's cheap because the hardware sets the bit for free. 
 When all bits are equal, it falls back to FIFO.
 
 Notice ; Yes, exactly. 5 isn't evicted on the first look:

---

(c) How many page faults would the optimal strategy (OPT) have? Why can a real OS 
not use OPT? Why do kernels run the clock and not exact LRU? 

```
OPT has 6 faults. The evictions: 
at ref 2, 5 is never used again; at ref 1, 4 is used farthest away; at ref 4, 3 is never used again.

A real OS can't use OPT: it needs to know the future references.

Clock, not exact LRU: exact LRU must update a timestamp or stack on every memory reference, 
which is too expensive. 

The clock only needs the reference bit, which the MMU sets for free, and it approximates LRU.
```

```
OTP

#      1  2  3  4  5  6  7  8  9  10 11 12
ref    5  3  4  5  2  3  1  2  3  4  1  2
F1     5  5  5  5  2  2  2  2  2  2  2  2
F2     -  3  3  3  3  3  3  3  3  4  4  4
F3     -  -  4  4  4  4  1  1  1  1  1  1
fault  F  F  F  .  F  .  F  .  .  F  .  .
= 6 faults

```
 
 ```
 A real OS can't use OPT: it needs to know the future references.
 
Clock, not exact LRU: 

exact LRU must update a timestamp or stack on every memory reference, 
which is too expensive. The clock only needs the reference bit, which the MMU sets for free, and it approximates LRU.
 ```
 
 =================================
 ## Q6. Race conditions and atomic instructions (5 pts)

Original question:

```
Consider a shared bank balance that starts at 100.


Thread T1 deposits 50 by running balance = balance + 50, 
and thread T2 withdraws 30 by running balance = balance - 30. 

Each statement compiles to "three instructions" : 

load balance into a register, add (or subtract) in the register, and store the register into balance.
```

(a)  What are all the possible final values of balance? 
Show an interleaving of the six instructions that produces the smallest one. 

-> It's the same as T-Lab 02 Part A (the lost update). The last store wins.

```
when no over lap : 

100 + 50 - 30 = 120  the correct 

where there is overlap , the ealier one get ingored 
100 + 50 = 150 ignore the ealier -30  

100 - 30 = 70 ignor the ealier + 50 

interleaving for 70 ( smallest ) :

T1 : load 100
T2 : load 100          <- both read the OLD value

T1 : add  -> 150 , store 150
T2 : sub  -> 70  , store 70    <- overwrites 150 : T1's deposit is LOST

```

---
compare_and_swap(p, expected, new_value) atomically writes new_value into 
*p only if *p == expected, and always returns the old value of *p. 


(b) Using compare_and_swap, write int add(int *balance, int amount), 
which adds amount to the balance (a deposit if amount is positive, a withdrawal if it 
is negative) so that no update is lost, and returns the new balance. (2 points)


the compare_and_swap() retry loop 

```
     // balance is passed in 
	 int add (int * balance , int amount) {
	 
		int old ;
		do{
			old = blance;  // load the CURRENT value
		} while( comapre_and_swap(balance , old , old + amount )  != old );    // write only if unchanged
		
		return old + amount 
	 }
```

How it works:

```
read old , compute old + amount

CAS : "if balance is still old , set it to old + amount"   (one atomic step)
  returns old  -> nobody changed it in between -> success , done
  returns something else -> someone changed it -> loop : READ AGAIN and retry

```

---

(c) A student reads the balance only once, before the loop: old = *balance; while 
(compare_and_swap(balance, old, old + amount) != old) ;. What 
happens if another thread changes the balance between the read and the first 
compare_and_swap? 

-> 
```
 It spins forever. 
 
 The first CAS fails because the balance changed. 
 But old is never read again, so every later CAS compares against the same stale value and fails too. 
 It can only succeed if the balance happens to come back to exactly old.
```

the fix = what (b) does : put  old = *balance;  INSIDE the loop

---
so do we have to use do while loop??

-> No. Any loop works, as long as the read happens inside it,

```
int add(int *balance, int amount) {

    int old = *balance;
	
    // when old has changed 
    while (compare_and_swap(balance, old, old + amount) != old) {
        old = *balance;        // re-read before trying again
    }
	
	// indede no change , safe : 
    return old + amount;
}
```

=======================================

## Q7. Spin locks and test-and-set (4 pts)

Original question:

Consider three processes P0, P1 and P2 running on three CPUs.
 A student builds a lock without test-and-set, as shown below. Initially, lock is false.
 
 ```
	 while (lock == true)    // L1: read lock; spin while it is true
		;
	lock = true;            // L2
	/* critical section */
	lock = false;           // L3

 ```
 
 The table shows the steps in the order the hardware performs them. 
 A process that reads false at L1 leaves the loop, and its next step is L2.
 
 (a) Fill the table with the value of lock after each step 
 and the processes in the critical section after the step.
 
 
 ->  It's the same as T-Lab 02 Part B (the lock variable). -> so for this , it is the bad attempt
 
-> Yes. Part (a) is the bad attempt, the "lock variable" from class (worked example 9.4) and T-Lab 02 level 2:

```
bad attempt  : while (lock == true) ;  lock = true;     test and set are 2 steps -> a gap -> both inside

the fix (b)  : while (test_and_set(&lock)) ;            test + set in ONE atomic step -> no gap
```

table 
```
step  CPU  line             lock    inside
1     P0   L1 (reads false) false   nobody
2     P1   L1 (reads false) false   nobody      <- both saw false : the GAP
3     P0   L2               true    P0
4     P1   L2               true    P0 P1       <- BOTH inside : mutual exclusion fails
5     P0   L3               false   P1
6     P2   L1 (reads false) false   P1          <- P1 is still inside , but lock says false
7     P2   L2               true    P1 P2       <- both inside AGAIN
8     P1   L3               false   P2

 ```
 Why it fails: 
 the read (L1) and the write (L2) are separate steps, 
 so two processes can both read false before either writes true. 
 
 And when P0 leaves (step 5), it sets lock = false even though P1 is still inside, so P2 gets in too.
 
 ---
 
 
 (b) Rewrite L1 and L2 using test_and_set(&lock), 
 which atomically sets lock to true and returns its old value. 
 
 Why does this fix the problem?
 
 
 ```
 Replace L1 and L2 with one line:

	while (test_and_set(&lock)) ;

 ```
 
 Why it works:
```
 the read and the write of lock are now one atomic step. 
 Only one process can see false and set it to true. 
 
 In the table, P1's step 2 would return true, so P1 keeps spinning.
 ```
 
 the complete code 
 
 ```
 while (test_and_set(&lock))   // L1 + L2 merged : atomically read the old value AND set lock = true
    ;                         // old value was true  -> someone holds it -> keep spinning
                              // old value was false -> it was free , and now it's mine -> go in
/* critical section */
lock = false;                 // L3 : unchanged - release the lock
 ```
 
 ---
 
 
(c) With the fixed lock, P0 holds the lock on a 4-CPU machine when the scheduler preempts it. P1, P2 and P3 reach the lock. What do they do until P0 runs again? 
Why do kernels disable preemption while they hold a spin lock? 

```
What they do: 

P1, P2 and P3 spin on three CPUs, doing no useful work,
 for as long as P0 is off the CPU, maybe a whole time slice.
 
```

Why kernels disable preemption (or interrupts) while holding a spin lock: 
```
->so the holder keeps running and releases the lock quickly. 
Spinning is only cheap when the holder is running and the critical section is short.

```

---

My question:
explain abit about kernal disale preemption . 
from preivouls lecture i rember kerel only disaable interuptoin 
when itself working on switch or something . is this disable preemt not same as that ???

Answer:
It's closely related:
```
Disabling interrupts is the usual way to disable preemption,

kernel does it every time it holds a spin lock, not only during the context switch.

How preemption happens: 
	the timer interrupt fires, the kernel's scheduler runs, 
	and it switches to another process. 
	So if interrupts are off on this CPU, the timer can't fire here, 
	and nothing can preempt the current code.
```
What xv6 does (you saw this in L09, and in the T-Lab 03 slide note):

```
acquire(&lk)  -> push_off()  : interrupts OFF on this CPU , then take the lock
   ... critical section ...    (can't be preempted here)
release(&lk)  -> pop_off()   : give the lock back , interrupts back ON
```

So it's not just "while switching". 
It's for the whole time any spin lock is held. 
The context switch is one case of that, since the scheduler holds a lock while it switches.

question:
wait , if u disale the interrups , if bad thing happen in the cirtcial section how does kenrel take it back

Three facts answer this:
1. Faults still happen with interrupts off. 
"Disable interrupts" only blocks external interrupts from devices (timer, disk, network). 
Faults come from the instruction itself (divide by 0, bad memory access), 
and they can't be switched off: the CPU still traps to the kernel.

2. Only this CPU is affected. Interrupts are disabled per CPU. 
The other CPUs keep running and taking interrupts normally.

3. Only the kernel can do it. Disabling interrupts is a privileged instruction (L02), 
so a user program can't turn off the timer and hog the CPU. 
Only kernel code can, and only for short, trusted critical sections.

If the kernel code loops forever with interrupts off, that CPU really is stuck, 
since nothing can take it back. 
That's exactly why the rule is:
```
spin lock critical sections must be SHORT and must not block / sleep / loop
(xv6 even panics if code tries to sleep while holding a spin lock)
```

so back to (C)

```
What they do:
	P1, P2 and P3 spin on their three CPUs, wasting them and doing no useful work, 
	for as long as P0 is off the CPU, possibly a whole time slice, because only P0 can release the lock.

Why kernels disable preemption: 
	so that the lock holder keeps running and releases the lock quickly. 
	Spinning is only cheap when the holder is running and the critical section is short. 
	
	Disabling interrupts on that CPU while the lock is held does this.
```

====================================

## Q8. Semaphores (4 pts)
Original question:

Three threads run the code below. s and t are semaphores initialized to 0. 
Their counts can go negative, and the blocked threads wait in a FIFO queue. 

a1(), b1() and c1() are statements that do not use the semaphores

```
Thread A:        Thread B:        Thread C:
a1();            wait(&s);        wait(&t);
signal(&s);      b1();            c1();
                 signal(&t);
				 
```
The events below happen in the order shown. A thread that is woken up runs until it finishes 
before the next event starts. 

---

(a) Fill the table with the counts of s and t, the blocked threads and the statements that have run, 
after each event. 
(events: start, C: wait(&t), B: wait(&s), A: a1(), A: signal(&s))

Key idea: this question uses the class convention where the count can go negative.

```
wait   : count - 1 ; if count < 0 -> BLOCK (join the queue)
signal : count + 1 ; if count <= 0 -> wake the first in the queue
-1 = one thread waiting
```

My quetsion : 
am i trying on the (A) , fill the table . but the read A has a1(0 . N jas wait then b1() , c1() is 
in C are those some nornal sattaement i do not ned care ? like here it is not clear in the table which one reach first .
 explain the coloumns ???
 
 -> Yes. a1(), b1(), c1() are just normal statements, like printf. They don't touch the semaphores

The order isn't up to you. The table header gives it. 
In the original exam table, each column is one event, in time order from left to right:

Notice:
```
"start" is the state before anything runs, and it's already filled in for you:

start :  s = 0 , t = 0      (both semaphores were initialized to 0 - from the question)
         blocked = nobody   (no thread has done anything yet)
         done = -           (no statement has run yet)
```

Every column after it is "the state right after this one event happens". 
You go left to right, starting from the column before.

Yes, you look at the code of threads A, B, C. The column header tells you which thread runs which line next. Picture the three threads side by side, each with a pointer ▸ at its next line:

start: nobody has run.

```
Thread A:          Thread B:          Thread C:
▸ a1();            ▸ wait(&s);        ▸ wait(&t);
  signal(&s);        b1();              c1();
                     signal(&t);
s = 0 , t = 0

```

Event "C: wait(&t)": C runs its line. t goes 0 → −1, so C blocks there.

Event "B: wait(&s)": B runs its line. s goes 0 → −1, so B blocks.

Event "A: a1()": A runs a1. Nothing else changes.

Event "A: signal(&s)": s goes −1 → 0 and wakes B. B runs b1(), then signal(&t): t goes −1 → 0 and wakes C. C runs c1().


---

(b) Suppose s is initialized to 1 by mistake. In which orders can a1(), b1() and c1() 
run now? 

-> 

```
 s starts at 1, so B's wait(&s) no longer blocks: 
	b1 doesn't wait for a1 anymore. 
	
	c1 still waits for B's signal(t), so c1 always comes after b1.
	
	
	possible orders : a1 b1 c1 ,  b1 a1 c1 ,  b1 c1 a1

```

---

(c) Change the code so that c1() runs only after both a1() and b1() have run, and 
b1() no longer waits for a1(). 

You may change the initial values and add or remove 
semaphore calls. 

->  C must wait for both A and B, and B waits for nobody:

```
t = 0   (s no longer needed)

Thread A : 
	a1();  signal(&t);
	
Thread B : 
	b1();  signal(&t);
	
Thread C : 
	wait(&t);  wait(&t);  c1();


Why it works: 
C needs two signals to pass its two waits, one from A (after a1) and one from B (after b1). 
The order of a1 and b1 doesn't matter.
```

========================================

## Q9. The bounded buffer (4 pts)

Original question:

```
semaphore mutex = 1;   // protects the buffer itself
semaphore empty = N;   // counts empty slots
semaphore full  = 0;   // counts full slots

/* producer: insert one item */    /* consumer: remove one item */
wait(&empty);                      wait(&full);
wait(&mutex);                      wait(&mutex);
buffer[in] = item;                 item = buffer[out];
in = (in + 1) % N;                 out = (out + 1) % N;
signal(&mutex);                    signal(&mutex);
signal(&full);                     signal(&empty);
```
---

recall :
			
	The three semaphores (from A-Lab 04 and T-Lab 02):

```
	mutex = 1   a lock : one process in the buffer code at a time
	empty = N   counts FREE slots  -> the producer waits on it (no free slot -> block)
	full  = 0   counts ITEMS       -> the consumer waits on it (no item -> block)
	in  = where the next item goes      out = where the next item comes from
```
---

(a). A programmer deletes wait(&mutex) and signal(&mutex) from the producer. 

Two producers P1 and P2 insert items x and y at the same time into an empty buffer. 
Show an interleaving of their two buffer lines that loses an item. 

What are in and full afterwards? 

What does the consumer get when it removes twice? 

```
Two producers with no mutex: they share in.

P1 : buffer[0] = x        (in is 0)
P2 : buffer[0] = y        (in is STILL 0 -> overwrites x)
P1 : in = 1
P2 : in = 2

after : in = 2 , full = 2 (both did signal(&full)) -> the counts say 2 items , but x is LOST
consumer removes twice : gets y (from slot 0) , then buffer[1] = old / garbage

```

It's the same lost-update pattern as Q6: both read in before either moved it.

---
(b) The producer only uses in and the slot at in; the consumer only uses out and the slot at out. Nothing is shared.
empty and full keep them off the same slot: a full slot is never written, and an empty slot is never read.

The mutex is only needed when two producers share in, or two consumers share out

---

(c) Starting from an empty buffer (with the mutex), the producer inserts 4 items, the 
consumer removes 2, and then the producer tries to insert 3 more. What are empty 
and full at the end? Who is blocked? 

Track empty and full step by step:

```
start              					empty 4 , full 0

producer inserts 4			 empty 0 , full 4

consumer removes 2		 empty 2 , full 2

producer inserts 2 			empty 0 , full 4

3rd insert         wait(&empty) : 0 -> -1 -> producer BLOCKED

end : empty = -1 , full = 4 , the producer is blocked

```
Empty is −1 because this question uses the class convention (counts can go negative, −1 means one waiter).

=============
