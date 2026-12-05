# Mock final redo - part A (Q1 - Q9)

Time: 2 h 05 min. Exam pace for these questions is about 1 h 15 min.

How to read this file:
- My answer is kept as I wrote it.
- ✓ = correct.
- ~~crossed out~~ = my wrong answer (in code blocks: a `✗` comment or a `check` row).
- ✗ FIX = a mistake, with the right answer and the reason, right under that part.
- The summary of all the issues is at the bottom.

---

## Q1

1. it is a syscall asi it is read call by a process.
2. it is a timer goes off , so it is interrupt.
3. process loads from on of its pages that was evited to disk, it is fault
   ~~continues as the process go~~

4. network packet , interrupt
5. dibides an integer by zero , it is fault which continue by kernel killing it.
6. process stores into its own code page , read only , ~~syscall~~ .

✓ 1, 2, 4, 5

### ✗ FIX 3
"continues as the process go" is not one of the three choices.
The answer is: fault, continues at the **same instruction again**.
The kernel loads the page from disk, then the process retries the load, and this time it works.

### ✗ FIX 6
Not a system call. The process did not ASK the kernel for anything.
Its own instruction went wrong (writing to a read-only page), so it is a **fault**.
There is nothing the kernel can fix, so the process is **killed** (continues nowhere).
Same type as 5.

==================================

## Q2

(a)
as for loop is on the parent process , inside the frok() is inside if brnach
and it goes into if when it is child (fork retrun 0)
thus the parent call the for 3 times in for loop right aways , child sleep each 1 sec in paralle.
parent sleep 10 sec . so child already done sleep exist 0 when quetsion ask for 2 sec .
~~so the only process is 1 the parent .~~

the parent is still sleep .

### ✗ FIX (a)
Your timeline is right: 3 children, they exit at about 1 sec, and the parent sleeps until 10 sec.
The mistake: **a child that has exited does not disappear yet.**
It stays as a **zombie** until its parent calls wait(). The parent only calls wait() after sleep(10).

Answer: **4 processes** still exist at 2 sec.
- The parent is blocked in sleep(10).
- The 3 children are zombies. They exited at about 1 sec, but the parent has not called wait() yet,
  so each one keeps its process-table entry and exit status.

(2)
when parent call exist(0) right after for loop , child still there but the parent is gone.
the children processes becomes orphan . as the init pid 1 still run all the time to claim them
~~they will be adopted by the root process init after tehir 1 sec of sleep and exist ;~~
~~they first becomes zombine after exist , then consider as orphan . the pid then adopt them .~~

### ✗ FIX (b) - the order is backwards
The children become orphans **when the parent exits**, while they are still sleeping.
init adopts them **right then**, not after they exit.
Later, when each child exits, init (which keeps calling wait()) reaps it at once,
so no zombie is left behind.

Order: parent exits → children are orphans → init adopts them → children exit → init reaps them.

===========================================

## Q3

(a)
tracking the JOB A , B , C

my own quick note :
Q0 RR slice 2 unit;
Q1 RR slice 4 unit;
Q2 FCFS;

A first need 7 , B need 9
C comes at 5 need 2

JOB : A A B B A C C A A A A B B B B B B B
;

Queue: Q0 Q0 Q0 Q0 Q1 Q0 Q0 Q1 Q1 Q1 Q1 ~~Q0 Q0 Q1 Q1 Q1 Q1 Q2~~

A drop 5 REMAIN, B drop 7 remain;
inside Q1 A run for 1 unit 4 remain , C comes run 2 unit in Q0 and done;
A in Q1 run 4 done , ~~and we reach 12 ms , boost B to Q0~~
~~B in Q0 run 2 unit 5 remian , drop to Q1 ;~~
~~B in Q1 run 4 unit , 1 remain; B drop to Q2~~
~~B run 1 unit in Q2 done;~~

### ✗ FIX (a) - the JOB row is right, the Queue row is wrong from slot 11
A finishes at the END of slot 10, which is time **11**, not 12.
So slot 11 (time 11 to 12) comes **before** the boost. B runs it from **Q1**.
The boost happens at time 12, the start of slot 12.

```
slot   job   queue   why                                           B remaining
11     B     Q1      before the boost; B was in Q1                  7 - 1 = 6
12     B     Q0      boost at 12: B moves to Q0, fresh slice
13     B     Q0      used the whole 2 ms slice -> drops to Q1      6 - 2 = 4
14     B     Q1
15     B     Q1
16     B     Q1
17     B     Q1      4 ms in Q1, B done at time 18                 4 - 4 = 0
```
Correct Queue row:
Q0 Q0 Q0 Q0 Q1 Q0 Q0 Q1 Q1 Q1 Q1 **Q1 Q0 Q0 Q1 Q1 Q1 Q1**
B never reaches Q2.

---

(b)
find turnaround time of each:
that is
turnaround = finish - arrive;

for A , it finish at 11 , arrive 0 , turnaround = 11;

~~for B , finish at 19 , arirve at 0 , turnaround = 19;~~

for C , finish at 7 , arrive at 5 , turnaorund = 2 ;

✓ A = 11, C = 2

### ✗ FIX (b) - B
B's last slot is 17, so B finishes at time **18**, and the turnaround is 18 - 0 = **18**.
(Even your own row has 18 slots, numbered 0 to 17.)
A slot numbered n ends at time n + 1. That is how you got A = 11 from slot 10.

---

(c)
a job blocks for I/O never moves down.
a long cpu bound job can do short I/O or even fake i/o so its RR time slice reset
hence it always stay in Q0 ,
as long as its i/o to next i/o is shorter than the time slice in Q0 which is 2 unit;

to chaneg the rule to fix this:
introduce allocment , time the total time a job stay inside a level of queue ;
i/o does not reset it when it is still inside that level of queue .
this ensure the repeasted short i/o does not reset the allocment time so the cpu burst sum up and bring
that job to the lower level;

✓ (c). Write the word "allotment" on the exam.

=================================================

## Q4

(a)
the total unitilization is
U = sum_of_t / p for each task

thus:
U = 5/20 + 10 /30 + 10 /60 = 0.75

calculate the RMS U guarantee:
n is 3 as 3 task;

3\*(2^(1/3) -1) = 0.7798

as our U < 0.7798 , does guarantee.

✓ (a)

---

(b)under RMS it consider the ~~shortest burst~~ task as highest priority,
which is T1 ~~as it has 5 ms burst , smallest.~~

for the first 60 ms:
we pick 60 as the LCM(20 , 30 , 60) = 60 ;

Time : 0 5 10 15 20 25 30 35 40 45 50 55
RMS : T1 T2 T2 T3 T1 T3 T2 T2 T1

at start run T1 for 5 , done; in dead line ;
T2 run from 5 to 15 , done ; in dead line ;
T3 run from 15 to 20 , 5 remain ; as at 20 new T1 comes;

T1 run 20 to 25, done , in deadline;
T3 run 25 to 30 , done , in dead line ;

new T2 comes ; only this one task
run T2 30 to 40 , done , in dead line;

new T1 comes , only it ;
run T1 40 to 45 , done ; in deadline;

remain no task , as next new comes for all T1 T2 T3 is at 60.
all idle for remain ;

### ✗ FIX (b) - the reason for the priority is wrong
RMS gives the highest priority to the **shortest PERIOD**, not the shortest burst.
T1 has period 20, the shortest, so T1 is highest. The answer (T1) is right only by luck,
because T1 also has the smallest burst. With a wrong reason you get half marks at most.

Also fill every slot. The table has 12 slots, so write "-" for idle:
```
T1 T2 T2 T3 T1 T3 T2 T2 T1 -  -  -
```
The schedule itself ✓.

---

(c) T3 burst grows to 25 ms .
recalculate the U :

U = 5/20 + 10 /30 + 25/60 = 1

this 1 is larger than RMS garenteed 0.7798
no longer guarantee .

show this for the 60sec:

Time : 0 5 10 15 20 25 30 35 40 45 50 55
RMS : T1 T2 T2 T3 T1 T3 T2 T2 T1 T3 T3 T3

the firts part is same as (b) , when T3 run from 15 to 20
there is 20 remain ;
then new T1 comes ;

same :
T1 T3 T2 T2 T1 , as T1 finish from 20 to 25
T3 run form 25 to 30 , remain 15 ;
at 30 , the new T2 comes , run from 30 to 40 , done;
the T1 come sat 40 , run form 40 to 45 , done;
only remain is T3 ,
it run form ~~45 to 50~~ , which is exactly the remain 15 , finish just in deadline;

no idle

✓ (c): U = 1, no guarantee, schedule right, no deadline missed.
Small slip: T3 runs from 45 to **60** (15 ms), not 45 to 50. Your table row is right.
Add one line: "the test is sufficient, not necessary, so U above the bound does not mean a miss."

---

(d):

if T3 burst is 30ms:
new U = 5/20 + 10 /30 + 30/60 = 1.083
this is larger than 1 , no scheuler can save it .
no it cannot be done in deadline with EDF.
as the total cpu burst is larger then given deadline

✓ (d)

=====================

## Q5

(a)Fill the table for LRU. How many page faults are there?

ref: 5 3 4 5 2 3 1 2 3 4 1 2

use a hand writen queue to track :

misss
[5];

miss
[5 3];

miss
[5 3 4];

hit 5
[3 4 5 ];

2 miss
[ 4 5 2] , evit 3 , which is in f2;

3 miss

[5 2 3 ] , evit 4 , which is in f3;

1 miss

[2 3 1] , evit 5 , wich is in f1;

2 hit
[ 3 1 2]

3 hit

[1 2 3]

4 miss

[2 3 4] , evit 1 , which is in f1;

1 miss
[3 4 1], evict 2 , which is in f2;

2 miss
[4 1 2] , evict 3 , which is in f3;

My table (from the paper):
```
ref     5  3  4  5  2  3  1  2  3  4  1  2
F1      5  5  5  5  5  5  1  1  1  4  4  4
F2      -  3  3  3  2  2  2  2  2  2  1  1
F3      -  -  4  4  4  3  3  3  3  3  3  2
fault   F  F  F  .  F  F  F  .  .  F  F  F
```
✓ (a) The table is right.

### ✗ FIX (a) - you never wrote the number
The question asks "how many page faults?". Write it: **9 faults**.

---

(b) fill clock table
Write each frame as page/bitl; initally 1 , second chance 0 ; then ecit ;
~~when tie must evit use queue order~~

use queue to trace

miss
[5];

miss
[5 3];

miss
[5 3 4];

5 hit

2 miss
tie
[ 3 4 2] , evict 5, which is frame 1;

still all /1 ;

3 hit

1 miss
as tie
[4 2 1] , evict 3 , which is f2;

2 hit

wait this is wrong , at the step of first miss when full , the evit is gone other 2 shoudl be 0;

fix when ref is 2 :

2 miss
evit 5 ,
~~[ 4/0 , 3/0 , 2/0]~~ , wich is f1;

hit 3 , now 3/1
[ 4/0 , 2/0 , 3/1 ];

1 miss , evit 4

[2/0 , 3/0 , 1/1];

2 hit

[ 3/0 , 1/1 , 2/1 ];

3 hit

[ 1/1 , 2/1 , 3/1 ]

4 miss
~~tie, evic 1~~
~~[2/0 , 3/0 ,4/1]~~

~~1 miss , evit 2~~
~~[3/0 , 4/0 , 1/1]~~

~~2 miss , evict 3~~
~~[4/0 , 1/0 , 2/1]~~

My table (from the paper):
```
ref     5    3    4    5    2    3    1    2    3    4    1    2
F1      5/1  5/1  5/1  5/1  2/1  2/1  2/1  2/1  2/1  2/0  1/1  1/0
F2      -    3/1  3/1  3/1  3/0  3/1  3/0  3/0  3/1  3/0  3/0  2/1
F3      -    -    4/1  4/1  4/0  4/0  1/1  1/1  1/1  4/1  4/0  4/0
fault   F    F    F    .    F    .    F    .    .    F    F    F
check   ok   ok   ok   ok   ok   ok   ok   ok   ok   ✗    ✗    ✗
```
✓ The table is right up to ref 3 (the 9th column).

### ✗ FIX (b) - wrong at ref 4, and everything after it
**The cause: clock has NO queue.** "When tie, use queue order" is not a rule of clock.
Clock only uses the **hand**. Track where the hand is after every fault.

Where the hand is: after ref 1 evicted F3, the hand moved on to **F1**.

At ref 4 (fault), the state is 2/1, 3/1, 1/1 and the hand is at F1:
```
hand at F1 : 2/1 -> clear to 2/0 , move to F2
hand at F2 : 3/1 -> clear to 3/0 , move to F3
hand at F3 : 1/1 -> clear to 1/0 , move to F1   (wraps around)
hand at F1 : 2/0 -> EVICT 2 , put 4/1 , move to F2
```
→ **4/1, 3/0, 1/0**. You evicted 1 (F3) instead of 2 (F1).

Ref 1: **1 is still in memory (F3), so it is a HIT**, not a fault. 1/0 becomes 1/1.
→ 4/1, 3/0, 1/1, and the hand stays at F2.

Ref 2 (fault): the hand is at F2, 3/0 → EVICT 3, put 2/1, and the hand moves to F3.
→ 4/1, 2/1, 1/1

Correct last 3 columns:
```
ref     4    1    2
F1      4/1  4/1  4/1
F2      3/0  3/0  2/1
F3      1/0  1/1  1/1
fault   F    .    F
```
Correct count: **7 faults** (5, 3, 4, 2, 1, 4, 2). You had 8, and the number was not written.

Also in your text: a newly loaded page gets bit **1** (you wrote 2/0 at ref 2). The paper table is right.

---

(c) How many page faults would the optimal strategy (OPT) have?

OPT :
ref: 5 3 4 5 2 3 1 2 3 4 1 2

5 miss
[5];

3 miss
[5 3];

4 miss
[5 3 4];

5 hit
[5 3 4];

2 miss, evict 5
[2 3 4];

3 hit

1 miss. evict 4
[2 3 1]

2 hit

3 hit

4 miss , evict 3
[2 1 4];

1 hit
2hit

total miss 6 use OPT;

real OS cannot OPT as it need to know the future;

LRU is hard to implement as each time it keep track of stack need to update cache;
use clock to get the easier and better estimate

✓ (c) 6 faults, and the OPT reason is right.

### Small fix (c) - make the clock reason complete
Say WHEN and WHY: exact LRU must update its list on **every memory reference**, which is too costly.
Clock only uses the **reference bit, which the MMU (hardware) sets for free**, and it approximates LRU.

=============================

## Q6

(a) What are all the possible final values of balance?
the possibel final has 3 ooutcomes:
if no overlap , get 100 + 50 - 30 = 120 ;

if over lap , the later one overwrite;
get 100+50 = 150;

get 100-30 = 70 ; the smallest is 70;

six instruction:
T1 load 100;
T2 load 100;

T1 + 50 get 150;
T2 -30 get 70;

T1 save 150;
T2 save 70;

the later save overwrite so get 70;

✓ (a)

---

(b) Using compare_and_swap, write int add(int \*balance, int amount),

```
int add(* balance , int amount) {      // ✗ needs int *balance

    int old = balance;                  // ✗ needs *balance

    while(compare_and_swap(balance , old , old + amount) != old){
        old = balance;                  // ✗ needs *balance
    }

    return old;                         // ✗ needs old + amount
}
```

✓ The loop idea is right: the read is repeated inside the loop.

### ✗ FIX (b) - 3 code mistakes
1. **Return value.** The question says "returns the new balance". `old` is the value BEFORE adding.
   Return `old + amount`.
2. **The pointer.** `balance` is a pointer. To get the number, write `*balance`
   (both reads: before the loop and inside it).
3. The parameter needs its type: `int *balance`.

```
int add(int *balance, int amount) {
    int old = *balance;
    while (compare_and_swap(balance, old, old + amount) != old) {
        old = *balance;
    }
    return old + amount;
}
```

---

(c) A student reads the balance only once
What happens if another thread changes the balance between the read and the first?

if another thread chang the balance, the comapre_and_swap() not equal to old;
and we do not update the old , so the while loop keep run .
it get stucked ;

✓ (c). Better word: it **spins forever** (every CAS fails, because old is stale).

======================================

## Q7

(a) Fill the table with the value of lock after each step and the processes in the critical
section after the step.

My table (from the paper):
```
step  CPU  line              lock    inside
1     P0   L1 (reads false)  false   nobody
2     P1   L1 (reads false)  false   nobody
3     P0   L2                true    P0
4     P1   L2                true    P0, P1
5     P0   L3                false   P1
6     P2   L1 (reads false)  false   P1
7     P2   L2                true    P1, P2
8     P1   L3                false   P2
```
✓ (a). Note: you checked the solution to understand the "inside" column,
so try a changed version of this question later.

---

(b) Rewrite L1 and L2 using test_and_set(&lock),

```
// L1
while (test_and_lock(&lock)) ;

/* critical section */

// L3
lock = false;

```

this fix the issue as now the load lock and set lock is one atomic step,
unlock it does not matter it is already single step ;

✓ (b) The idea and the reason are right.
Small fix: the function is `test_and_set`, not `test_and_lock`.

---

(c) P0 holds the lock on a 4-CPU machine when the scheduler
preempts it. P1, P2 and P3 reach the lock.
What do they do until P0 runs again?

the other 3 , p1 p2 p3 need to spin wait till p0 unset the lock

✓ first part. Add: they **waste** their 3 CPUs, doing no useful work, maybe for a whole time slice.

Why do kernels disable preemption while they hold a spin lock?

as the spin lock means they are waiting for an holing lock process to finish and rease lock;
if the kernel preempt it it will only make the process holing the lock get blocked;
when a process is blocked while holing the lock the other process waiting for it keep waiting,
~~has a deadlock ;~~

### ✗ FIX (c) - it is not a deadlock
P0 is not stuck forever. It is only preempted, so it WILL run again and release the lock.
The problem is **waste**: the others burn their CPUs spinning the whole time P0 is off the CPU.

Answer: the kernel disables preemption (interrupts off on that CPU) while it holds a spin lock,
**so the holder keeps running and releases the lock quickly**.
Spinning is only cheap when the holder is running and the critical section is short.

============================

## Q8

(a) Fill the table with the counts of s and t;

oder is:
A -> B ->C

My table (from the paper):
```
            start    C: wait(&t)   B: wait(&s)   A: a1()   A: signal(&s)
s           0        0             -1            -1        0
t           0        -1            -1            -1        -1
blocked     nobody   C             C, B          C, B      C
done        -                                    a1        a1, b1
check       ok       ok            ok            ok        ✗ (t, blocked, done)
```
✓ The first 3 events are right.

### ✗ FIX (a) - the last column: B's signal(&t) also wakes C
The question says: "a thread that is woken up **runs until it finishes**".
So inside the event "A: signal(&s)", everything below happens:
```
A signal(&s) : s -1 -> 0  -> wakes B
B runs b1()
B signal(&t) : t -1 -> 0  -> wakes C
C runs c1()
```
Correct last column:
```
s        0
t        0
blocked  nobody
done     a1, b1, c1
```
You stopped after B ran b1() and forgot B's next line, signal(&t).

---

(b)Suppose s is initialized to 1 by mistake;
In which orders can a1(), b1() and c1()
run now?

s start from1 , so B is not block ;
as C still blocked , so B before C ;
A does not abtter now , can be before or after B;

order can be :
A -> B -> C;
B -> A -> C;
B-> C -> A;

✓ (b)

---

(c)
Change the code so that c1() runs only after both a1() and b1() have run:

```
Thread C:
wait (&s);
wait (&s);
c1();

---

Thread A:
a1();
signal(&s);

---

Thread B:
b1();
singal(&s);

```

now c1() must wait for both a1() b1(), and b1() no longer waits for a1();

✓ (c). Also state the start value: **s = 0** (t is no longer needed).
With s = 1, C would pass after only one signal.

======================================

## Q9

as bounded buffer with N = 4

(a) Show an interleaving of their two buffer lines that loses an item.

wihout the wait(&mutex) and signal(&mutex) from the producer;

buffer[in] = item; // both producer write to the same in index;
the later one overwrite the ealier

~~in afterward is the next index of in . of the later producer;~~

~~the full is full +1 ;~~ the ealsier one lost ;

consumer get once , it get the later insterd y ;
~~the conusmer get twice , blocked by empty;~~

✓ The idea is right: both write to the same slot and the later one overwrites the earlier one.

### ✗ FIX (a) - give the steps and the real numbers
The question asks for 3 things: the interleaving, the values of in and full, and what the consumer gets.

The interleaving (the 2 buffer lines of each producer):
```
P1 : buffer[0] = x      (in is 0)
P2 : buffer[0] = y      (in is still 0, so y overwrites x)
P1 : in = 1
P2 : in = 2
```
- **in = 2**: both producers did in + 1.
- **full = 2**: both did signal(&full).
- The consumer removes twice: first it gets **y** (slot 0), then **garbage** from slot 1,
  which was never written. It does **NOT block**: full = 2 says there are 2 items.
- x is lost.

---

(b) With the mutex back in place, a single producer and a single consumer share the
buffer. Would the program still be correct without the mutex? Why?

would be correct , as producer and consumer has differnece vairable of in and out ;
when only one producer and only one consumer , with out mutex still correct ;

✓ (b) Yes, and the in/out reason is right.

### Small fix (b) - add the second half of the reason
**empty and full keep them off the same slot**: the producer never writes a full slot,
and the consumer never reads an empty slot.

---

(c) Starting from an empty buffer (with the mutex), the producer inserts 4 items, the
consumer removes 2, and then the producer tries to insert 3 more. What are empty
and full at the end? Who is blocked?

after remove 2 , there is 2 remain spot;

instrt 3 more but get blocked .

so the producer is blcoked , the FULL is 4 at end ;

✓ full = 4, the producer is blocked.

### ✗ FIX (c) - empty is missing
The question asks for **empty** too. Track both after each step:
```
start               empty 4 , full 0
insert 4            empty 0 , full 4
remove 2            empty 2 , full 2
insert 2            empty 0 , full 4
3rd insert          wait(&empty) : 0 -> -1 -> the producer BLOCKS
end                 empty = -1 , full = 4 , the producer is blocked
```
empty = -1 because of the class rule: counts can go negative, and -1 = one thread waiting.

====================

# Summary: issues to fix

## Concept gaps (the real ones, re-learn these)

1. **Zombie (Q2 a).** An exited child is NOT gone. It stays a zombie until the parent calls wait().
   "Exited" and "still exists" are both true.
2. **Orphan order (Q2 b).** A child becomes an orphan when the PARENT exits, and init adopts it then.
   When the child later exits, init reaps it at once.
3. **Clock has no queue (Q5 b).** Only the hand position matters. Write down where the hand is after
   every fault. When all bits are 1, the hand clears them all and evicts **where it started**.
   Before calling a fault, check whether the page is already in a frame (ref 1 was a hit).
4. **Semaphore wake chain (Q8 a).** A woken thread runs to the END of its code inside the same event.
   If it signals on the way, that wakes the next thread too. Follow the chain until nobody new wakes.
5. **Spin lock + preemption (Q7 c).** A preempted holder is not a deadlock. It is waste.
   Disabling preemption keeps the holder running, so it releases the lock fast.
6. **RMS priority (Q4 b).** Shortest **period** = highest priority. Not the burst.

## Counting / tracing slips

7. **Slot vs time (Q3).** Slot n runs from time n to n + 1.
   - "A finishes in slot 10" means it finishes at time 11.
   - The boost at 12 happens at the start of slot 12, so slot 11 is still before the boost.
   - The last slot is 17, so the finish time is 18.
8. **C pointers (Q6 b).** `balance` is the pointer, `*balance` is the number.
   Return what the question asks for (the new balance = old + amount).

## Exam habits (easy marks lost)

9. **Answer every part of the question.** Missing items:
   - Q5 (a), (b): the number of faults (9 and 7).
   - Q9 (a): in, full, and what the consumer gets.
   - Q9 (c): empty.
   - Q4 (b): the "-" idle slots.
   - Q8 (c): the start value s = 0.
   Before moving on, re-read the question and tick off each "what / how many / why".
10. **Use the exact choices given.** Q1 asks for next / same instruction / nowhere.
    Write one of those words, not your own phrase.
11. **One line of WHY with every answer.** A bare answer gets at most half marks.

## Speed

You took 2 h 05 min. The exam pace for these questions is about 1 h 15 min.
The time went into writing long explanations and re-tracing.
For traces, write only the table plus one short line per change (like the fixes above).

## What to redo (changed versions, cold)

- Q5 (b) clock, with a new reference string
- Q8 (a) semaphore table, with a longer wake chain
- Q2 zombie / orphan, with different sleep times
- Q3 MLFQ, with a different boost time
