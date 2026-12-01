# Mock final - part C (Q12 - Q18) - my review notes (hand-typed)

(Q12 - Q18 are the same in both mock PDFs. Q10 - Q12 share the FS setup typed in part B.)

---

## Q12. file systems : writing to a file (L11)

Original question:

Consider a program that runs
    fd = open("/home/kim/notes/plan.txt", O_WRONLY);
    lseek(fd, 1500, SEEK_SET); // move the pointer 
    write(fd, buf, 3000);
    close(fd);


(a) Which file blocks does the write touch? Which of them does it change completely,
and which only in part? Does the file grow? Does the file system allocate anything? (2 points)


Notice:

from the setup table:
```
/home/kim/notes/plan.txt   i-node 50   i-node block 8   data 38 - 47   9,600 bytes : file blocks 0 - 9
```

Step 1: the byte range 
(lseek puts the offset at 1500, and the write covers 3000 bytes from there)

```
first byte = 1500
last byte  = 1500 + 3000 - 1 = 4499
```

Notice:

wait , unlike size ,which is last + 1 , the last hyte here is 1500 + 3000 -1

Right. These are two different questions, and both come from bytes being numbered from 0.

1. Last byte of a write = start + count − 1
```
write 3 bytes at 1500  -> 1500 , 1501 , 1502  -> last = 1500 + 3 - 1 = 1502
write 3000 at 1500     -> last = 1500 + 3000 - 1 = 4499

```
2. Size = last byte + 1

```
bytes 0 ... 4499  -> 4500 bytes in total   (0 is a byte too)
```

(a) 

Step 2: which file blocks (byte / 1024)

```
1500 / 1024 = 1.46  -> first block 1   which is where first write goes 

4499 / 1024 = 4.39  -> last block 4
-> file blocks 1 , 2 , 3 , 4
```

Step 3: whole or part? Compare each block's range with 1500–4499:

```
file block   covers           write touches     whole / part
1            1,024 - 2,047    1,500 - 2,047     PART  (1,024 - 1,499 must be kept)
2            2,048 - 3,071    all of it         WHOLE
3            3,072 - 4,095    all of it         WHOLE
4            4,096 - 5,119    4,096 - 4,499     PART  (4,500 - 5,119 must be kept)
```
Only the two end blocks can be partial; 
the middle ones are always whole.

---

Step 4: does it grow, and is anything allocated?

```
given size now : size now = 9,600   -> bytes 0 - 9,599 exist

last byte written 4,499  <  size 9,600   -> NO growth

all 4 blocks already exist (file blocks 0 - 9) -> NOTHING allocated

-> the i-node does not change (size and pointers stay the same)
```

======================

(b) Show all the blocks read or written by the write, in order, and why.
Leave the unused rows empty. 

Key idea:
```
only the write call is counted, not open. 
The file is open, so its i-node is in memory (rule 6),
 and you already know where each block is without reading anything. 
 
 Then apply rule 4 to each block
 
```

notice: 

```
a block changed only in part costs R + W
a block overwritten completely costs W only
```

Step 1: file block → data block

From the table, plan.txt's file blocks 0–9 are in data blocks 38–47:

``` given info 
data block = 38 + file block

file block 1 -> data 39
file block 2 -> data 40
file block 3 -> data 41
file block 4 -> data 42
```
Step 2: go through the blocks in order

```
block     R/W   why

(partial , need R + W)
data 39   R     file block 1 changes only in part : keep bytes 1,024 - 1,499 
data 39   W     write bytes 1,500 - 2,047

data 40   W     file block 2 overwritten completely : no read
data 41   W     file block 3 overwritten completely : no read

(partial , need R + W)
data 42   R     file block 4 changes only in part : keep bytes 4,500 - 5,119
data 42   W     write bytes 4,096 - 4,499

total : 2 R + 4 W
```

==================================

## Q13. Compute performance: Amdahl's law 

A data-analysis program runs for 100 sec on one core. 
90% of that time is spent in a parallel portion that divides perfectly across the cores; 
the rest is serial and does not speed up (Amdahl's law).

(a) How long does it run on 6 cores, and what is the speedup? (1 point)
(b) How many cores give a speedup of 5? (1 point)
(c) What is the largest speedup any number of cores could give? (1 point)
(d) Machine X has 4 cores. Machine Y has 16 cores, but each core is half as fast as a
    core of X. Which machine runs the program faster? Show your numbers. (1 point)

---

Key idea: 
```
split the time into two parts. 
Only the parallel part shrinks when you add cores
```

as given 90 percent can be down in parallel , then 10 percent cannot be 

```
serial   = 10% of 100 sec = 10 sec   -> never changes

parallel = 90% of 100 = 90 sec   -> divided by the number of cores n

// new time 
time (n) = 10 + (90 /n)  

//speed up 

speedUp = old time / new time 
             
			   = 100 / time(n)

```
---

(a) 6 cores
 where n = 6 , so the 90sec get divided by 6 .
 ```
time    = 10 + 90 / 6 = 10 + 15 = 25 sec

speedup = 100 / 25 = 4 times , the old / new 
```
Notice:
Even with 6 cores, the speedup is only 4, because the serial 10 sec doesn't shrink.

(b) Speedup of 5

Work backwards: speedup 5 means the time must be 100 / 5 = 20 sec.
```
10 + 90 / n = 20
     90 / n = 10
	 
	    we find : 
          n = 9 cores
```

(c) Largest possible speedup

With infinitely many cores, the parallel part goes to 0, but the serial part stays:

```
time -> 10 + 0 = 10 sec (shortest possible)

max speedup = 100 / 10 = 10  times speed up 
```
Rule: max speedup = 1 / serial fraction = 1 / 0.1 = 10

---

(d) X vs Y

Gievn Machine X has 4 cores. Machine Y has 16 cores, but each core is half as fast as a core 
of X. Which machine runs the program faster? Show your numbers. (1 point)

```
X : 4 normal cores   , so n = 4 
     10 + 90 / 4        = 10 + 22.5  = 32.5 sec
	 
Y : 16 half-speed cores  
so it takes 2 times of the normal calculation time 
which is 

2 x (10 + 90 / 16) = 2 x 15.625 = 31.25 sec

Half-speed cores make everything take twice as long, 
including the serial part. That's why the whole expression is multiplied by 2.
```

================================

## Q14. Multi-threading (4 pts)

Consider a process with six threads T1-T6, all created at time 0. Each thread runs 2 sec
on the CPU, then reads from a disk that takes 4 sec to respond, and then runs 1 sec on
the CPU. The disk serves any number of reads at the same time. The ready threads wait in
a FIFO queue, starting in the order T1, ..., T6; a thread that finishes its read joins
the back of the queue, and a running thread keeps its core until it blocks or finishes.
Ignore the switching costs. When would the last thread finish in each of the following cases?

(a) Many-to-one model on a 2-core machine. (1 point)
(b) One-to-one model on a 2-core machine. (1 point)
(c) One-to-one model on a 1-core machine. (1 point)
(d) One-to-one model on a 3-core machine. What is the shortest time that any number of
    cores could give? Why? (1 point)
	
---

Key idea:

```
each thread :  CPU 2  ->  disk 4  ->  CPU 1        (one chain = 7 sec)

many-to-one : all threads share ONE kernel thread
              -> only 1 core can be used (the 2nd core is useless)
              -> a blocking read blocks the WHOLE process : nothing overlaps
			  
one-to-one  : each thread is its own kernel thread
              -> runs on any free core ; while one waits on the disk , others run
			  
To trace one-to-one, 
write down when each thread starts, when it goes to the disk, 

and when it's back (+4). 

Then run the returning threads in the order they come back.
```

(a) Many-to-one, 2 cores

```
T1 : 
	0-2 CPU ,
	2-6 disk (whole process blocked) , 
	6-7 CPU   -> done 7
	 

T2 : 
	7-14 , 
	
T3 : 14-21 , 

T4 : 21-28 , 

T5 : 28-35 , 

T6 : 35-42
```

Answer: 
```
42 sec = 6 × (2 + 4 + 1). 
There's one kernel thread, so each read blocks the whole process and nothing overlaps.
 The second core doesn't help.
```

My Question:
wait for (a) 
when if we are not doing the disk io , the cpu part is what determin , 
as all 6 thread many to one on the single kernel thread so we cannot give one cpu to many thread , 
only one at time , and as makey to one , this is quivalent of running 6 task on one cpu , 
but when the one blocked by i/o , the other cannot use the cpu ? 

so this is even worst then just handle 6 taske in a queue to  the single cpu

Yes, that's exactly right. You can see it by comparing (a) with (c):

```
(a) many-to-one , 2 cores   : the kernel sees ONE thread
                              -> uses 1 core at a time
                              -> T1 reads from disk -> the kernel blocks that one thread
                                 = the WHOLE process -> CPU idle for 4 sec
                              -> 42 sec

(c) one-to-one , 1 core     : the kernel sees 6 threads
                              -> also 1 core
                              -> T1 on disk -> the kernel runs T2 meanwhile
                              -> 18 sec
```

So many-to-one is worse than one core with real kernel threads:

```
It's stuck on one core, because the kernel can only schedule what it sees, and it sees one thread.
It wastes the disk wait, because the user-level library can't switch threads when the kernel has blocked the whole process.
```

(b)    One-to-one, 2 cores
```
time    core 1   core 2   disk / note
0-2     T1       T2         Cpu only 

when T1 , T2 waiting for disk , run the other 
2-4     T3       T4       T1 T2 on disk (back at 6)
4-6     T5       T6       T3 T4 on disk (back at 8)

after disk , 1 sec of run , for T1 , T2 
6-7     T1       T2       T5 T6 on disk (back at 10)   T1 T2 done at 7

7-8     -        -        idle , everyone on disk waiting 

T3 T4 done waiting : 
8-9     T3       T4       done at 9       run 1 sec remain 

9-10    -        -        idle     as T5 T6 start waiting at 6 , need 4sec , finish at 10 
10-11   T5       T6       done at 11
```

Answer: 
11 sec. The threads run their first bursts in pairs (0–2, 2–4, 4–6). Each pair is back from the disk 4 sec later and runs its last second at 6–7, 8–9 and 10–11.

---

(c) one-to-one, 1 core
There's one core, so one thread runs at a time.
A running thread keeps the core until it blocks (goes to the disk) or finishes.

```
time    runs   what happens                          on disk (back at)       queue after
0-2     T1     first 2 sec , then disk               T1 (6)                  T2 T3 T4 T5 T6
2-4     T2     first 2 sec , then disk               T1 (6) T2 (8)           T3 T4 T5 T6
4-6     T3     first 2 sec , then disk               T2 (8) T3 (10)          T4 T5 T6 T1   <- T1 back at 6
6-8     T4     first 2 sec , then disk               T3 (10) T4 (12)         T5 T6 T1 T2   <- T2 back at 8
8-10    T5     first 2 sec , then disk               T4 (12) T5 (14)         T6 T1 T2 T3   <- T3 back at 10
10-12   T6     first 2 sec , then disk               T5 (14) T6 (16)         T1 T2 T3 T4   <- T4 back at 12
12-13   T1     last 1 sec -> DONE                    T5 (14) T6 (16)         T2 T3 T4
13-14   T2     last 1 sec -> DONE                    T6 (16)                 T3 T4 T5      <- T5 back at 14
14-15   T3     last 1 sec -> DONE                                            T4 T5
15-16   T4     last 1 sec -> DONE                                            T5 T6         <- T6 back at 16
16-17   T5     last 1 sec -> DONE                                            T6
17-18   T6     last 1 sec -> DONE
```

My quetsion:

so for this . the pure cpu busrt time is 2 + 1 for each , 3 * 6 = 18 . 
as for waiting . each is 4 sec waiting . and we knwo the 1 sec after disk need to wait till disk is done . so the way it run is actully just run 2 , wait alreayd , so the disk finish is only 4 sec behind the cpu run . the last disk access still need need 4 sec when teh last 2sec cpu for T6 . but at the time the T1 wait disk already done as that is finished at 6 sec . so we stillhave 6 times 1 sec run . greater than the 4 sec disk wait so it only need to conside the cpu run ?

-> Yes, that's the right reasoning. Here it is a bit more precisely:

```
first bursts : 6 x 2 = 12 sec , back to back , 0 - 12   
(always someone ready : no idle)

T6's read    : starts at 12 , back at 16                 <- the LAST disk wait

during 12-16 : T1 T2 T3 T4 are already back (at 6 , 8 , 10 , 12)
               -> their 4 last bursts (1 sec each) fill exactly 12 - 16
			   
16 - 18      : T5 , T6 last bursts
```

The check is: 
	while the last read is on the disk (4 sec), is there at least 4 sec of ready work? Here there's exactly 4 sec (T1–T4 × 1 sec), so the core never idles, and the answer is just the CPU total, 18.

Compare with (b), 2 cores. There the CPU work finishes too fast:
first bursts done at 6 (2 cores) , but the reads come back only at 6 , 8 , 10
-> 7-8 and 9-10 : nobody ready -> cores IDLE -> 11 , not 18 / 2 = 9

---
(d): one-to-one, 3 cores, and the shortest possible time

Trace with 3 cores:

```
time    core 1   core 2   core 3   on disk (back at)
0-2     T1       T2       T3           CPU only

when T1 T2 T3 Waiting disk , T4 T5 T6 can run tejri 2sec CPU 
2-4     T4       T5       T6       T1 T2 T3 (6)

for T1 T2 T3 , their disk end at 2+ 4 = 6 
for T4 T5 T6 , their disk end at 4 + 4 = 8 
4-6     -        -        -        T1 T2 T3 (6) , T4 T5 T6 (8)   <- idle : all on disk

6-7     T1       T2       T3       T4 T5 T6 (8)                  T1 T2 T3 done at 7

still waiting 
7-8     -        -        -        T4 T5 T6 (8)                  <- idle

8-9     T4       T5       T6                                     done at 9
```

Answer, 3 cores: 9 sec. 
T1–T3 run 0–2 and T4–T6 run 2–4. They're back from the disk at 6 and 8, and finish at 7 and 9.

=============================

Shortest time with any number of cores

Look at one thread alone. Its three steps must happen one after another:

```
CPU 2  ->  disk 4  ->  CPU 1   = 7 sec
```
Extra cores let different threads run at the same time, 
but they can't shorten one thread's own chain.

With 6 cores, every thread starts at 0:
```
0-2   all 6 on CPU
2-6   all 6 on disk (the disk serves any number at once)
6-7   all 6 on CPU -> all done at 7
```

Answer: 7 sec, with 6 or more cores. Each thread's 2 + 4 + 1 sec 
must run one after another, and no number of cores shortens one thread's own chain. 
More than 6 cores doesn't help, because there are only 6 threads.

===================================

Q15. Resource-allocation graphs (5 pts)

Original question:

Consider a system with 5 processes P1-P5 and 4 resources R1-R4, with one unit each.
P1 holds R1 and has requested R2. P2 holds R2 and has requested R3. P3 holds R3 and has
requested R1. P4 holds R4 and has requested R2. P5 holds nothing and has requested R4.

(a) Draw the resource-allocation graph. Request edges go from a process to a resource,
    and allocation edges go from a resource to a process. (1 point)
(b) Draw the wait-for graph, in which an edge Pi -> Pj means that Pi waits for a resource
    that Pj holds. (1 point)
(c) Which processes can never finish? Which of them are on a cycle? (1 point)
(d) Suppose every process must request resources in increasing order of their numbers.
    Which of the current requests break this rule? (1 point)
(e) Explain why this ordering rule makes a cycle of waiting processes impossible. (1 point)

```
Key idea:

request edge     P -> R    "P wants R"
allocation edge  R -> P    "R is held by P"
one unit each  -> a CYCLE means deadlock

```
Start by writing one line per process: 
	what it holds and what it wants.

```
process   holds   wants
P1        R1      R2
P2        R2      R3
P3        R3      R1
P4        R4      R2
P5        -       R4
```

(a) The RAG: list the edges

```
request :
	P1 -> R2  ,   P2 ->  R3  ,  P3 -> R1 ,  P4 -> R2  , P5 -> R4
	
allocation :
	R1 -> P1 , R2 -> P2 , R3 -> P3 , P4 -> R4 

```

Drawn as a picture:


```
P5 --> R4 --> P4 --> R2 --> P2 --> R3 --> P3 --> R1 --> P1
									 ^                                                    |
									 |                                                       |
									 +----------------------------------+
												(P1 wants R2)

P --> R  = request     ("P wants R")
R --> P  = allocation  ("R is held by P")
```

================================

(b) The wait-for graph: skip the resources

key idea:
```
For each request: "P wants R, and R is held by Q", so P waits for Q.
```

```
P1 wants R2 , held by P2  -> P1 -> P2
P2 wants R3 , held by P3  -> P2 -> P3
P3 wants R1 , held by P1  -> P3 -> P1
P4 wants R2 , held by P2  -> P4 -> P2
P5 wants R4 , held by P4  -> P5 -> P4


P5 -> P4 -> P2 -> P3
					^      |
					|        v
					+---- P1
```


====================

(c) Who can never finish?

```
on the cycle  : P1 -> P2 -> P3 -> P1   -> each waits for the next , forever

off the cycle : P4 waits for P2 (stuck) -> stuck too
                P5 waits for P4 (stuck) -> stuck too
```

Answer: 
all five can never finish. P1, P2 and P3 are on the cycle 
P1 → P2 → P3 → P1. 

P4 waits for P2 and P5 waits for P4, 
so they wait forever too, even though they aren't on the cycle.

Trap: being stuck isn't the same as being on the cycle. 
A process that waits for someone on the cycle is stuck as well.

==============

Q15 (d) and (e)

(d) Suppose every process must request resources in increasing order of their numbers.
    Which of the current requests break this rule? (1 point)
	
	
	Key idea: 
	```
	the rule says that while you hold Rk, you may only ask for a higher number. 
	So for each process, compare holds with wants:
	```
	
	```
	process   holds   wants   wants > holds ?
P1        R1      R2      2 > 1  ok
P2        R2      R3      3 > 2  ok

P3        R3      R1      1 < 3  BREAKS the rule
P4        R4      R2      2 < 4  BREAKS the rule

P5        -       R4      holds nothing -> any request is ok
	```
	
---
	
(e) Explain why this ordering rule makes a cycle of waiting processes impossible. (1 point)

Follow a cycle around. Each step goes "holds a resource, then waits for a higher one":

```
P1 holds R1 , waits for R2      1 < 2
P2 holds R2 , waits for R3      2 < 3
P3 holds R3 , waits for R1 ?    3 < 1   <- impossible under the rule
```

Going around a cycle, the numbers would have to keep rising and then come back to where they started. 
You can't keep going up and end where you began. So the last step that closes the cycle is always forbidden.

Answer: along a cycle, each process holds a resource and waits for a higher-numbered one. Going round the cycle, the numbers would rise all the way and come back to where they started, which is impossible.

In this question the cycle is closed by exactly the request that breaks the rule: P3 asking for R1.

=================================

## Q16. Deadlock avoidance: the banker's algorithm 

Original question:

Consider a system with 4 processes: P1, P2, P3, and P4. There are 3 types of resources:
A, B, and C, with 6, 7, and 6 units in total. The system uses the banker's algorithm.
The following table shows the maximum resource requirement and the resources held by
the different processes.

Process   Max A  Max B  Max C   Hold A  Hold B  Hold C
P1        3      5      6       1       1       2
P2        5      7      1       1       2       0
P3        1      1      3       1       0       2
P4        2      2      3       2       1       0

(a) Determine the Need matrix and the Avail vector. (1 point)
(b) Show that the system is safe by giving a safe sequence, with the value of Work after
    each step. (1 point)
(c) P1 requests (0, k, 0). What is the largest k that the banker would grant now?
    Show your check for that k, and for k + 1. (2 points)
(d) Instead, P4 requests (0, 2, 0). What does the banker do? Why? (1 point)

---

Key idea:
```
Need  = Max - Hold          (how much more each process may still ask for)

Avail = Total - sum(Hold)   (what's free right now) -> when is only one kind of resource it is just single number
... in this question we haev A B C three types of resources -> meaning the Avail will track all three type 

safety check : 
  Work = Avail

  find a process with Need <= Work   (it can get everything and finish)
  it finishes and gives back its HOLD -> Work = Work + Hold    (if is can run . add the hold to the Avail )
  repeat ; everyone finishes -> SAFE

```

(a) Need and Avail

Need matrix: 

```
         Max       - Hold      = Need
P1       (3,5,6)   - (1,1,2)   = (2,4,4)
P2       (5,7,1)   - (1,2,0)   = (4,5,1)
P3       (1,1,3)   - (1,0,2)   = (0,1,1)
P4       (2,2,3)   - (2,1,0)   = (0,1,3)
```

 Avail vector: 
 Notice: as Avail is total - Hold for each type of resources 
 
 for A:
 ```
 1 + +1 +1 +2 = 5 
 ```
 for B:
 ```
 1 + 2 + 0 + 1 = 4
 ```
 for C :
 ```
 2 + 0 + 2 + 0 = 4
 ```
 ```
 which is <5 , 4 , 4> for hold sum 
 total is given <6 , 7 , 6 >
 Avail = <6 , 7 , 6> - <5 , 4 , 4> = <1 , 3 , 2>
 
 ```
 ---
 
(b) Show that the system is safe by giving a safe sequence, with the value of Work after 
each step.

so ,we us ethe Avail = <1 , 3 , 2> and the need . 
so we check which one has need <= avail and if that is able to run , 
add hold to avail , which is what we did in tutorial

```
Work = Avail = (1,3,2)
repeat :
  pick a process with Need <= Work   (EVERY component : A , B and C)
  it finishes -> Work = Work + its Hold
until everyone is done (safe) or nobody fits (unsafe)

One detail: "≤" means all three numbers have to fit.

```

first , the only fit is <0 , 1 , 1> which is P3 , run it 
after run give back the Aavail + Hold of P3
```

Avail<1 , 3 , 2> + <1 , 0 , 2> the hold = <2 , 3 , 4>

```
run P4 
```
Avail<2 , 3 , 4> + <2 , 1, 0> the hold = <4 , 4 , 4>
```

run P1 
```
Avail<4 , 4 , 4> + <1, 1 , 2> the hold = <5 , 5 , 6>
```

run P2 
```
Avail <5 , 5 ,6> + <1 ,2 , 0> =< 6 , 7 , 6 > -> check is the total given <6, 7 , 6> correct ! 
```

---

(c) P1 requests (0, k, 0). 
What is the largest k that the banker would grant now? 
Show your check for that k, and for k + 1.

No. The request is granted now, out of what's free now. (4,4,4) only exists in the imagined future.
-> not after P3 P4 run 

```
Avail (1,3,2)    = REAL , free right now

P1 is asking at this moment, so the banker can only hand out what's actually free: 
B = 3 at most (test 2: request ≤ Avail).
```

so we try k = 3 :
##The banker on P1's request (0, 3, 0), step by step

```
Avail (1,3,2)
P1   Hold (1,1,2)   Need (2,4,4)

P2   Hold (1,2,0)   Need (4,5,1)
P3   Hold (1,0,2)   Need (0,1,1)
P4   Hold (2,1,0)   Need (0,1,3)
```

Test 1: request ≤ Need? (Is P1 asking for more than it said it would ever need?)

```
(0,3,0) <= (2,4,4) ?   0<=2 , 3<=4 , 0<=4  -> yes , go on

```

Test 2: request ≤ Avail? (Is there enough free right now?)
```
(0,3,0) <= (1,3,2) ?   0<=1 , 3<=3 , 0<=2  -> yes , go on

```

Test 3: the pretend grant (on paper only)

```
Avail     (1,3,2) - (0,3,0) = (1,0,2) <- work 

P1 Hold   (1,1,2) + (0,3,0) = (1,4,2)

P1 Need   (2,4,4) - (0,3,0) = (2,1,4)
```

Test 3 continued: the safety check on this paper state
Work = (1,0,2). Is there anyone whose Need fits?

```
P1 Need (2,1,4)  vs (1,0,2) :  A 2 > 1                -> no
P2 Need (4,5,1)  vs (1,0,2) :  A 4 > 1                -> no
P3 Need (0,1,1)  vs (1,0,2) :  B 1 > 0                -> no
P4 Need (0,1,3)  vs (1,0,2) :  B 1 > 0 , C 3 > 2      -> no
```

my understanding :
```
ok , so the work is the result of Avail after the "taken" . it is does not care if the P1 run finish give back (which it can) this is consider the worst case when P1 take the other want to ask imeediatly , hence here it no , not possibelf or others but in our previous (b) it is still safe
```

Mostly right. One correction: P1 isn't ignored. The safety check tests everyone, P1 included:

```
Work = Avail after the paper grant = (1,0,2)
P1 too : could P1 finish now ? Need (2,1,4) -> needs 2 A and 1 more B -> no
```

Safety check (is a state safe?)

```
(1) Work = Avail
(2) find ANY process (the requester too) with Need <= Work , ALL components
(3) it finishes -> Work = Work + its HOLD (not Need)
(4) repeat ; everyone done -> SAFE (Work ends = Total) ; nobody fits -> UNSAFE
```

A request from Pi (process number i )
```
(1) request <= Need_i ?   no -> ERROR (more than its declared max) , no safety check
(2) request <= Avail ?    no -> Pi WAITS (not free now)
(3) PRETEND grant (paper) : Avail -= req , Hold_i += req , Need_i -= req
(4) safety check on that paper state (use Pi's NEW hold)
(5) safe -> grant ; unsafe -> undo , Pi waits
```

---
Q16 (d)

(d) Instead, P4 requests (0, 2, 0). What does the banker do? Why? (1 point)

Key idea: run the request procedure from step (1). Here it stops at test 1.

```
(1) request <= Need ?

    P4 Need = (0,1,3)
	
	P4 requests (0, 2, 0)
     B 2 > 1  -> NO    bad already ,block 
```

===============================

## Q17. Deadlock detection and recovery (4 pts)


Consider a system with three resource types: A with 2 units, B with 3 units, and C with
3 units. One unit of C is free, and every other unit is held. The deadlock detector finds
the following state:

Process   Hold A  Hold B  Hold C   Request A  Request B  Request C
P1        1       1       0        1          0          0
P2        0       2       1        1          1          0
P3        1       0       0        1          0          0
P4        0       0       1        0          0          0

(a) Which processes are deadlocked? Show the value of Work at each step. (1 point)
(b) Instead of terminating a process, the administrator can add one unit of one resource
    type. Which type ends the deadlock? Why? (1 point)
(c) Go back to the state in the table. Suppose P4 had requested one unit of B instead of
    nothing. Which processes would be deadlocked then? Why? (1 point)
(d) Go back to the state in the table. The administrator terminates P3. Does that end the
    deadlock? If yes, in which order can the other processes finish? (1 point)

---
Key idea: 
	detection works like the banker's safety check, with Request in place of Need.

```
banker    : uses Need (the max it MIGHT ask)  
				-> "could it go wrong ?"  (before)
				
detection : uses Request (what it IS waiting for now) 
				-> "is it stuck now ?" (after)

(1) Work = Avail
(2) find a process with Request <= Work
(3) it finishes -> Work = Work + its Hold
(4) repeat ; whoever is LEFT at the end is DEADLOCKED

```


---
(a) Which processes are deadlocked? Show the value of Work at each step. 

```
Avail : one C free , everything else held -> Work = (0,0,1)

```
try each process to fit 
```
Work      fits (Request <= Work) ?                              finishes   Work + Hold

(0,0,1)   
P1 (1,0,0) no , 
P2 (1,1,0) no , 
P3 (1,0,0) no ,

P4 (0,0,0) YES       
P4         (0,0,1) + (0,0,1) = (0,0,2) new Work 

(0,0,2)   P1 needs A , P2 needs A , P3 needs A -> no A free      nobody DEADLOCKED !
```

================

(b)Instead of terminating a process, the administrator can add one unit of one resource 
type. Which type ends the deadlock? Why? 

```
Look at what the stuck processes are waiting for. 
-> All three need an A, so only an extra A can help.


Work (0,0,1) + one A = (1,0,1)
P4 -> (1,0,2)

P1 Request (1,0,0) fits -> + Hold (1,1,0) = (2,1,2)
P2 Request (1,1,0) fits -> + Hold (0,2,1) = (2,3,3)
P3 Request (1,0,0) fits -> done
```
==================

(c) Suppose P4 had requested one unit of B instead of 
nothing. Which processes would be deadlocked then? Why?

Change P4's Request to (0,1,0) and run the same check:

```
Work      fits ?

(0,0,1)   

P1 (1,0,0) no (A) , 
P2 (1,1,0) no (A) , 
P3 (1,0,0) no (A) ,
P4 (0,1,0) no (B)      -> nobody all blocked !
```

Nobody can start, so all four are deadlocked.

Why P4 is stuck too: the B's are held by P1 (1) and P2 (2), and they never finish, so P4 waits forever.

Trap: nobody is waiting for P4's C, so P4 isn't "blocking" anyone. I
t's still deadlocked, because it can't finish. 

```
in the detection algorithm, deadlocked means "left over at the end"
-> not "someone waits for me".
```

---

(d) Terminate P3: does that end the deadlock?

Notice: 
```
Killing a process frees its Hold. P3 holds (1,0,0), which is the A everyone needs.

Work = (0,0,1) + P3's Hold (1,0,0) = (1,0,1)

```

```
Work      fits ?                    finishes   Work + Hold
(1,0,1)   P4 (0,0,0) YES            P4         (1,0,1) + (0,0,1) = (1,0,2)
(1,0,2)   P1 (1,0,0) YES            P1         (1,0,2) + (1,1,0) = (2,1,2)
(2,1,2)   P2 (1,1,0) YES            P2         (2,1,2) + (0,2,1) = (2,3,3)
```

Notice:
```
Recovery rule: the victim you kill must free a resource the others are waiting for. 
P3's A works here. 

Killing P4 wouldn't help, because it only frees a C, and nobody needs a C.
```

=============================

##Q18. IPC: redirection and pipes (8 pts)

Consider a simple shell that runs each command in a child process with fork, exec and wait.

It handles cmd < infile > outfile with Fragment A, 
and cmd1 2>&1 | cmd2 (send both theoutput and the error messages of cmd1 into the pipe) 
with Fragment B. 
Error checks and arguments are left out. 

The shell keeps its history file open, so it starts with the
descriptors 0, 1 and 2 open on the console, descriptor 3 open on the file hist, and no
others. 

open and pipe always use the lowest free descriptors. 
dup2(old, new) closes new if it is open and then makes new refer to the same open-file entry as old. 
Assume that each child runs its lines as soon as it is forked, 
before the shell goes on, and that no child exits before the shell reaches its wait calls.

```
/* Fragment A: cmd < infile > outfile */

if (fork() == 0) {
    // child branch 
	
    in  = open(infile, O_RDONLY);                         // A1
	
    out = open(outfile, O_WRONLY | O_CREAT | O_TRUNC);    // A2
	
    dup2(in, 0);                                          // A3
    dup2(out, 1);                                         // A4
	
    close(in); 
	close(out);                                // A5
    exec(cmd);
}

wait(NULL);
```

```
/* Fragment B: cmd1 2>&1 | cmd2 */

pipe(p);                          // B1: p[0] read end, p[1] write end

if (fork() == 0) {                // the writer runs cmd1
    dup2(p[1], 1); dup2(p[1], 2); // B2
    close(p[0]); close(p[1]);     // B3
    exec(cmd1);
}

if (fork() == 0) {                // the reader runs cmd2
    dup2(p[0], 0); close(p[0]); close(p[1]);   // B4
    exec(cmd2);
}

close(p[0]); close(p[1]);         // B5
wait(NULL); wait(NULL);
```

How to fill in the tables: in each cell write what is open at the end of the chain:
console , hist , in.txt , out.txt , pipe-R , pipe-W , or — (closed).
A "count" row gives the count in an open-file entry: how many descriptors, in all
processes, lead to it.

(a) sort < in.txt > out.txt : fill the child's table after the fork and after A1-A5. (2 points)
(b) make 2>&1 | grep error : fill fds 0-5 + pipe counts for: shell after B1 , writer after B2 ,
    writer after B3 , reader after B4 , shell after B5. (3 points)
(c) (i) the shell leaves out B5 : what happens after make finishes? why?
    (ii) in Fragment A , A5 moves up to just after A2 : where does sort read / write ?
    what is in out.txt? (2 points)
(d) while make and grep run , how many descriptors lead to hist's entry? what should each
    child do so the commands don't get it? (1 point)
	
	
======================
Background: the 3 levels (the figure in the question)

```
descriptor table (per process)  ->  open-file entry (system-wide)  ->  what is open

fd 0 , 1 , 2 ...                    offset | mode | COUNT              console , a file , a pipe end
```

The 5 operations and what they do to the table:

open(file)     -> takes the LOWEST free fd , new entry , count 1

pipe(p)        -> takes the 2 lowest free fds : p[0] = read end , p[1] = write end (count 1 each)

dup2(old,new)  -> close new (if open) , then new points to old's entry -> that entry's count + 1

close(fd)      -> fd becomes — , its entry's count - 1

fork()         -> child gets a COPY of the whole fd table -> every entry's count + 1
exec(cmd)      -> fds are KEPT (that's how redirection reaches the new program)

---

The meaning of fds 0, 1 and 2:

```
0 = stdin (where the program READS)   

1 = stdout (WRITES output)   

2 = stderr (error messages)

```

=============
##Q18 (a)

(a) The user types sort < in.txt > out.txt, so the shell runs Fragment A. 
Fill in the
table for the child after the fork and after each of the lines A1-A5. The "after fork"
column is filled in for you. (2 points)

Key idea: 
```
go one line at a time. Each column starts from the column before it, and you change only what that line touches.
```

Start (after fork): the child has a copy of the shell's table.
```
0 console , 1 console , 2 console , 3 hist , 4 — , 5 —

```

A1: in = open("in.txt")
```
as we previoulsy said 0 is stdin  1 is stdout, 2  is stderr
The lowest free fd is 4 (3 is taken by hist), so in = 4.

4 -> in.txt
```

A2: out = open("out.txt", ... O_TRUNC)
The lowest free fd is now 5, so out = 5. O_TRUNC empties the file now.
```
5 -> out.txt

```


A3: dup2(in, 0) = dup2(4, 0)
```
This closes 0 (the console), then makes 0 point to what 4 points to.

0 -> in.txt         (sort will now READ from in.txt)

```

A4: dup2(out, 1) = dup2(5, 1)
This closes 1, then makes 1 point to what 5 points to.

```
1 -> out.txt        (sort will now WRITE to out.txt)

```

A5: close(in); close(out) = close(4), close(5)
4 and 5 aren't needed any more, because 0 and 1 already point to the same entries. The files stay open through 0 and 1.

```
4 -> — , 5 -> —
```

The table:
```
fd   after fork   after A1   after A2   after A3   after A4   after A5
0    console      console    console    in.txt     in.txt     in.txt
1    console      console    console    console    out.txt    out.txt
2    console      console    console    console    console    console
3    hist         hist       hist       hist       hist       hist
4    —            in.txt     in.txt     in.txt     in.txt     —
5    —            —          out.txt    out.txt    out.txt    —
```

My question : why is dup2 in , out on table look same ???

```
-> Because after dup2, two fds point to the same entry. 
The table only shows the end of each chain, so both rows say the same thing.
```
After A3, dup2(4, 0):

```
fd 0 --+
       +--> [ in.txt entry , count 2 ] --> in.txt
fd 4 --+
```

dup2 doesn't open in.txt again. It copies the arrow: 
fd 0 now points to the same entry that fd 4 already pointed to, 
and that entry's count goes from 1 to 2.


After A4, dup2(5, 1): the same thing happens for out.txt.
```
fd 1 --+
       +--> [ out.txt entry , count 2 ] --> out.txt
fd 5 --+
fd 5 --+
```

=====================
still in (a)

First, a quick fix: Fragment A has no pipe. It uses open + dup2. The pipe comes in Fragment B, part (b).

Here are only the rows that change:


```
fd   after fork   A1         A2         A3         A4         A5
0    console      console    console    in.txt     in.txt     in.txt
1    console      console    console    console    out.txt    out.txt
4    —            in.txt     in.txt     in.txt     in.txt     —
5    —            —          out.txt    out.txt    out.txt    —
```

The idea: 0 and 1 are fixed seats.

```
(1)A program always reads from seat 0 (stdin) and writes to seat 1 (stdout).
(2)It never asks what's in the seat. sort just does read(0) and write(1).

(3)So to redirect, the shell swaps what sits in seats 0 and 1 before exec.
```

Step by step:

```
A1  open in.txt    -> it can't go straight into seat 0 (0 is taken by the console)
                      -> lands on the lowest free seat : 4
					  
A2  open out.txt   -> lowest free seat : 5

A3  dup2(4, 0)     -> kick the console out of seat 0 , put in.txt there too
A4  dup2(5, 1)     -> kick the console out of seat 1 , put out.txt there too

A5  close 4 , 5    -> the spare seats are emptied ; in.txt and out.txt stay in seats 0 and 1

exec(sort)         -> sort reads seat 0 = in.txt , writes seat 1 = out.txt
```

=========
Q18 (b)

(b) The user types make 2>&1 | grep error, so the shell runs Fragment B. Each column shows
one process right after the line in its heading has run, and the columns are in time order.
For descriptors 0-5, write what each descriptor leads to. In the last two rows, write the
counts of the pipe's read-end and write-end entries at that moment. (3 points)

columns : Shell after B1 | Writer (make) after B2 | Writer after B3 | Reader (grep) after B4 | Shell after B5

It's a real shell command. Here's what each piece means:

```
make            build (compile) a program ; it prints a lot of lines while it works :
                normal messages -> fd 1 (stdout) , error messages -> fd 2 (stderr)

2>&1            "send fd 2 to the same place as fd 1"
                -> error messages go where normal output goes

|               pipe : make's output (fd 1) becomes grep's input (fd 0)

grep error      read lines from its input , print ONLY the lines that contain the word "error"
```

so 2>&1 is let u see the error . | is piple . form that output which is the make output e+ the eror now , 
the stdout fd 1 , it becomes grep input , which is grep 's fd 0 . 
it take the arg error , so search the keywork error witin those input of grep

Yes, that's it. Here's your sentence as a flow:
```
make --(fd 1 output + fd 2 errors , via 2>&1)--> pipe-W ==pipe==> pipe-R --> fd 0 of grep
                                                                              grep keeps lines with "error"
                                                                              --> fd 1 of grep = console
																			  
One small point: grep's own output (fd 1) still goes to the console. 
That's why in the table, the reader's 1 and 2 stay console. Only its 0 changes, to pipe-R.
```

--- 
deatail number of pipe-R , pipe-W counts

Shell after B1 (only the shell exists so far)
```
pipe-R : shell 4                      = 1
pipe-W : shell 5                      = 1
```

Writer after B2 (fork copied the shell's 4 and 5 into the writer, then B2 put pipe-W on 1 and 2)
```
pipe-R : shell 4 , writer 4                         = 2

pipe-W : shell 5 , writer 5 , writer 1 , writer 2   = 4
```

Writer after B3 (the writer closed its 4 and 5)
```
pipe-R : shell 4                                    = 1
pipe-W : shell 5 , writer 1 , writer 2              = 3
```

Reader after B4 (fork copied the shell's 4 and 5 into the reader, 
then B4 did dup2(4,0) and closed 4 and 5)
```
pipe-R : shell 4 , reader 0                         = 2
pipe-W : shell 5 , writer 1 , writer 2              = 3
```

The reader added and then removed its own 4 and 5. What it kept is its 0.
Shell after B5 (the shell closed its 4 and 5)
```
pipe-R : reader 0                                   = 1
pipe-W : writer 1 , writer 2                        = 2
```

Summary:
```
                shell B1   writer B2   writer B3   reader B4   shell B5
pipe-R count    1          2           1           2           1
pipe-W count    1          4           3           3           2
```
Method: don't track +1 / −1 changes. 
At each column, list every process's fds that lead to that end and count them.
 It's harder to get wrong.

======================

Q18 (c)

(c) Consider the following two changes separately.
(i) The shell leaves out line B5. What happens after make finishes? Why?
(ii) In Fragment A, a student moves line A5 up, to just after A2. Where does sort read its
input and write its output now? What is in out.txt afterwards? (2 points)

---
(i) No B5: the shell keeps 4 and 5 open

Key idea: how a pipe reader learns that the input is finished (EOF).
read() on an EMPTY pipe :
  pipe-W count > 0  -> some writer MIGHT still write -> read BLOCKS (waits)
  
  pipe-W count = 0  -> nobody can ever write again   
  -> read returns 0 = EOF -> grep ends

	Without B5, look at who holds the write end after make exits:
	```
	pipe-W : writer 1 , writer 2 -> gone when make exits
         shell 5             -> STILL OPEN (B5 was skipped)
    count = 1 , never 0
    ```
	
	grep reads the rest , pipe empties -> read blocks (count 1 , not 0) -> grep never ends
	
    shell : wait(NULL) for grep -> waits forever

---
(ii) A5 moved to just after A2

The new order:

```
A1  open in.txt   -> 4
A2  open out.txt  -> 5     (O_TRUNC : out.txt is now EMPTY)
A5  close(4) , close(5)   -> both counts 1 -> 0 -> both files CLOSED

A3  dup2(4, 0)    -> 4 isn't open -> FAILS -> 0 stays console
A4  dup2(5, 1)    -> 5 isn't open -> FAILS -> 1 stays console
exec(sort)

```

dup2(old, new) needs old to be open. 
Here it was closed before being copied, so there's nothing to copy

```
Order rule: dup2 first, close the spare after. Closing first throws the file away.
```

=====================

Q18 (d)

(d) While make and grep run, how many descriptors, in all processes, lead to hist's
open-file entry? Neither make nor grep uses hist. What should each child do so that the
commands do not get it? (1 point)

Key idea: 
fork copies every fd, and exec keeps them. 
So unless someone closes it, an fd the shell has open leaks into every command it runs.

 Look at row 3 of the (b) table: it's hist in every column.
 
 Count who holds hist:
```
shell    fd 3   (the shell keeps its history file open)
make     fd 3   (copied by fork , kept through exec)
grep     fd 3   (copied by fork , kept through exec)
= 3
```

Why that's bad: 
make and grep never use hist, but they could read or write the shell's history file by accident (or on purpose). 
It also keeps the file open longer than needed.

The fix:

```
in each child , before exec :   close(3);

or : the shell opens hist with the close-on-exec flag (O_CLOEXEC)
     -> the kernel closes fd 3 automatically at exec
```

