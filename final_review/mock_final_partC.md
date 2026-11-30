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

