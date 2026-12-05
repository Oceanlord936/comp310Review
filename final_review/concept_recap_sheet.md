# COMP 310 final - concept recap sheet (long version, from mock Q1 - Q18)

Exam: 20 questions, 100 points, 3 hours.
Time budget: about 7 min for a 4-point question, 11 min for 6 points, 14 min for 8 points.
A bare answer gets at most HALF marks. Always add one line saying WHY.

---

## 1. Traps: system call, interrupt or fault (Q1)

First ask: WHO caused it?
```
The process asks for it on purpose (read, fork)        -> system call
A device outside the CPU (timer, disk, network packet) -> interrupt
                                                          (even if it is for another process)
The process's own instruction goes wrong               -> fault
```
For a fault, ask: can the kernel FIX it?
```
Page is on disk (page fault)          -> kernel loads it, then the SAME instruction runs again
Divide by 0, store to read-only page  -> nothing to fix -> process is KILLED (returns nowhere)
```

---

## 2. fork, zombie, orphan (Q2)

Steps:
1. Count the processes: who calls fork? A child that calls exit() inside the if never reaches
   the next loop round, so it makes no more forks.
2. Draw a timeline: who sleeps, who exits when, and when the parent calls wait.

```
zombie : the child has EXITED but the parent has not called wait() yet.
         The child keeps its process-table entry and exit status.
orphan : the PARENT exited first. init (PID 1) adopts the child.
         init waits for it, so it is reaped at once and never stays a zombie.

wait(NULL)               BLOCKS (does not spin) until a child exits.
                         Returns the child's pid (> 0), or -1 when no children are left.
while (wait(NULL) > 0);  reaps the children one by one until none are left.
NULL                     means "don't save the exit code". The child is still reaped.
```

---

## 3. MLFQ trace (Q3)

Fill the timeline in 1 ms slots. In each slot write the job and its queue.
1. Run the FRONT job of the HIGHEST non-empty queue.
2. A job that used its WHOLE time slice drops one level.
   A job that blocked early (for I/O) stays at its level.
3. A new arrival in a HIGHER queue preempts the running job.
   The preempted job goes to the FRONT of its own queue and gets a fresh slice.
4. At boost time, every job moves to Q0 with a fresh slice.
5. Keep a "time remaining" column for each job, so you can find its finish time.

```
turnaround = finish time - arrival time
```
Gaming the scheduler: run just under the slice, then do a tiny or fake I/O, and repeat.
The job never uses a full slice, so it never drops and stays in Q0.

Fix: ALLOTMENT. Count the job's total CPU time at a level, across all its bursts.
I/O does not reset this count. When the allotment is used up, the job moves down,
whether it blocked or not.

---

## 4. Real-time scheduling: RMS and EDF (Q4)

Steps:
1. Utilization U = sum of (t / p), where t is a task's burst and p is its own period.
2. RMS bound = N(2^(1/N) - 1):
   N=1: 1.0,  N=2: 0.828,  N=3: 0.780,  N=4: 0.757,  large N: 0.693
3. If U <= bound, RMS is GUARANTEED to meet all deadlines.
   If U > bound, there is NO guarantee. Draw the schedule; it may still work.
4. Draw up to the lcm of the periods (the hyperperiod). After that the pattern repeats.
5. At every arrival, re-pick the highest-priority task.

```
RMS (static priority)   : the SHORTEST PERIOD has the highest priority, and it never changes.
                          A higher-priority arrival preempts the running task.
EDF (dynamic priority)  : the task with the EARLIEST DEADLINE runs.
                          Schedulable exactly when U <= 1.
U > 1                   : no scheduler on 1 CPU can do it (more work than time).
deadline                = the start of the task's next period
overload                : RMS misses the LOW-priority task; EDF can miss ANY task (domino effect)
```
The RMS bound test is SUFFICIENT but not necessary.
If U is above the bound but the drawing shows no missed deadline, the schedule is fine.

---

## 5. Page replacement: LRU, clock, OPT (Q5)

Frames are fixed slots. A new page goes INTO the victim's frame; the other pages don't move.
```
LRU    Keep a recency list, from least recent (left) to most recent (right).
       Hit:   move the page to the right end.
       Fault: evict the leftmost page; put the new page at the right end.

OPT    Evict the page whose next use is FARTHEST in the future (or never).
       Fewest faults possible, but it needs to know the future.

clock  Write each frame as page/bit. The hand starts at frame 1.
       On a load or a hit, the page's bit becomes 1.
       Filling an EMPTY frame: the hand does NOT move.
       Fault with no empty frame: look at the frame under the hand.
         bit 1 -> set it to 0, move the hand on (second chance)
         bit 0 -> EVICT that page, load the new page with bit 1, move the hand on
       If all bits are 1, the hand goes full circle and evicts where it started (like FIFO).
```
Why not OPT? It needs the future references, which the OS cannot know.

Why clock and not LRU? LRU must update its list on EVERY memory reference, which is too costly.
Clock uses the reference bit that the MMU sets for free, so it approximates LRU cheaply.

---

## 6. Race, lost update, CAS (Q6)

x = x + k is really 3 steps: load, add, store.
If two threads both LOAD the old value before either stores, the LAST STORE WINS
and the other update is lost.
```
Example: balance 100, one thread adds 50, the other subtracts 30.
  no overlap       -> 120
  the -30 is lost  -> 150
  the +50 is lost  -> 70
Smallest result: T1 loads 100, T2 loads 100, T1 stores 150, T2 stores 70.
```
CAS retry loop. The READ must be INSIDE the loop:
```
int add(int *b, int amt) {
    int old;
    do {
        old = *b;
    } while (compare_and_swap(b, old, old + amt) != old);
    return old + amt;            // not *b: another thread may have changed it
}
```
If you read only once, outside the loop, old stays stale.
Every CAS then fails, and the loop spins forever.

---

## 7. Spin lock and test-and-set (Q7)

Broken lock: `while (lock); lock = true;`
The read and the write are 2 separate steps. Between them there is a GAP,
so two threads can both see false and both get inside.

Trace table: go row by row. A thread is "inside" once it has passed L2 and not yet reached L3.
```
Fix:     while (test_and_set(&lock));   reads and sets in ONE atomic step,
                                         so only one thread sees false
Release: lock = false;
```
If the lock holder is preempted, the other threads SPIN on their CPUs doing nothing
until the holder runs again.

So the kernel disables preemption (turns interrupts off on that CPU) while it holds a spin lock.
The holder keeps running and releases the lock fast.
(Faults still trap. It only affects that one CPU. Only the kernel can do it.)

---

## 8. Semaphores (Q8; class convention: the count can go negative)

```
wait   : count - 1. If the count is now < 0, BLOCK (join a FIFO queue).
signal : count + 1. If the count is now <= 0, wake the first waiter.
A count of -n means n threads are waiting.
```
Trace table: one column per event, left to right. Each column starts from the column before it.
A woken thread runs on until it finishes (it may signal and wake another thread).

Ordering tricks:
```
"X runs after Y":
    sem s = 0
    Y: ... ; signal(s)
    X: wait(s) ; ...

"C runs after BOTH A and B":
    sem t = 0
    A: a1 ; signal(t)
    B: b1 ; signal(t)
    C: wait(t) ; wait(t) ; c1

Starting the semaphore at 1 instead of 0: the first wait passes at once,
so that ordering is no longer enforced.
```

---

## 9. Bounded buffer (Q9)

```
mutex = 1   protects the buffer code
empty = N   free slots (the producer waits on it)
full  = 0   items in the buffer (the consumer waits on it)

producer: wait(empty)  wait(mutex)  put   signal(mutex)  signal(full)
consumer: wait(full)   wait(mutex)  take  signal(mutex)  signal(empty)
```
Wait for a slot/item BEFORE taking the mutex. The other order can deadlock.

No mutex with 2 producers: both write buffer[in] before either moves `in` forward.
One item is LOST (same idea as Q6), but the counts still say 2 items,
so a consumer later reads garbage.

1 producer + 1 consumer: the mutex is not needed. `in` and `out` are not shared,
and empty/full keep the two apart.

Tracking the counts: write down empty and full after each step.
A wait that takes a count from 0 to -1 means that thread is BLOCKED.

---

## 10. File system: setup (Q10 - Q12)

```
Blocks are 1 KB. A pointer is 4 B, so an index block holds 256 pointers.
A directory entry is 16 B, so a block holds 64 entries.
i-node i is in i-node BLOCK  2 + floor(i / 8)     (8 i-nodes per block)

range     file blocks     pointer used                               index blocks to read
direct    0 - 11          direct[n]                                  0
single    12 - 267        single[n - 12]                             1
double    268 - 65,803    double[a][b]                               2
                          a = floor((n - 268) / 256)
                          b = (n - 268) mod 256

Largest file = (12 + 256 + 256^2) x 1024 = 65,804 KB = 67,383,296 B
```
Counting rules:
```
1. Every block costs R = 1 to read and W = 1 to write.
2. Each call starts cold (nothing cached). Within ONE call, a block already read is free
   to look at again.
3. Changing PART of an existing block -> R + W.
   A new block, or a block overwritten completely -> W only.
4. Allocating or freeing anything -> superblock R + W, once.
5. An open file's i-node is in memory. If it changes -> its i-node block R + W.
6. Ignore timestamps and directory sizes.
7. Write order: data -> index block -> i-node -> directory entry.
   (Write a thing BEFORE anything that points to it.)
```

---

## 11. Path lookup (Q10)

Start at the ROOT i-node, number 1 (not the superblock), and repeat this rhythm:
```
1. i-node NUMBER  --formula-->  which i-node BLOCK it is in
2. read that i-node block (1 R)  -> it says "my data is in block D"
3. read block D (1 R)            -> the directory list: name -> next i-node NUMBER
4. go back to step 1 with the next number
```
- Knowing the address D is free. READING block D costs 1 R (the list is inside it).
- A block already read in this call is free (e.g. i-nodes 21 and 23 share block 4).
- open() loads the LAST i-node only. It does NOT read the file's data.
- ".." is a normal entry in the list. Going back up to a directory already read is free.

Creating a file (open with O_CREAT), after the walk:
```
superblock     R + W   take a free i-node
i-node block   R + W   write the new i-node (read first, to keep its 7 neighbours)
parent's data  W       add "name -> i-node" (W only: it was already read during the walk)
```
Symlinks: the link's data block holds a PATH, stored as text.
```
1. Reach the link: read its i-node block (R) -> the type says symlink
2. Read its data block (R) -> you get the path
3. Continue the walk using that path
   relative path   -> looked up starting from the directory that HOLDS the link
   absolute (/...) -> looked up from the root
Moving a relative link changes its starting directory, so it can break.
An absolute link still works.
```

---

## 12. Find a byte through the i-node (Q11)

```
1. file block = floor(offset / 1024)
2. Find its range, then its pointer: direct[n], single[n - 12], or double[a][b]
3. Follow the pointers. STOP at a null pointer.
4. Count the reads. The i-node is in memory, so it is free.
     direct: 1 R (data)
     single: 2 R (single block + data)
     double: 3 R (double block + 2nd-level block + data)
```
Holes and reading past the end:
```
offset >= size                      -> PAST THE END, 0 R (size is in the i-node, checked first)
null pointer in the i-node          -> a hole, 0 R
null pointer inside the double block -> a hole, 1 R (you had to read the double block to see it)
```
lseek only moves the offset; it writes nothing.
write writes at the offset, then offset = offset + n.
```
size         = highest byte written + 1   (holes count toward the size)
data blocks  = one per file block that was actually WRITTEN
index blocks = only the ones on the path to a written block (a shared path counts once)
  -> name them by role, e.g. "the double block + the 2nd-level block under entry [1]"
  -> if no block in the single range was written, there is no single block
```
A full file with no holes, N bytes:
```
data blocks       = ceil(N / 1024)
last file block   = data blocks - 1
single block      = 1 (if the single range is used)
double range      : count = last file block - 268 + 1
                    2nd-level blocks = ceil(count / 256), plus 1 double block
```
How to count blocks from first to last: last - first + 1
(e.g. blocks 3 to 5 are 3, 4, 5 -> 5 - 3 + 1 = 3 blocks)

Worked example: a full file of 2,000,000 bytes
```
1. Data blocks:      2,000,000 / 1024 = 1,953.1 -> round UP -> 1,954 data blocks
2. Last file block:  numbered from 0, so the last one is 1,954 - 1 = 1,953
3. Which ranges:     direct 0 - 11, single 12 - 267, double 268 - 1,953
4. Single range:     fully used -> 1 single block
5. Double range:     blocks 268 to 1,953 -> 1,953 - 268 + 1 = 1,686 blocks
                     one 2nd-level block holds 256 pointers
                     1,686 / 256 = 6.6 -> round UP -> 7 2nd-level blocks
                     plus the 1 double block that points to them
6. Index blocks:     1 single + 1 double + 7 2nd-level = 9

Answer: 1,954 data blocks and 9 index blocks
```

---

## 13. Write into an existing file (Q12)

Steps:
```
1. Byte range:   first byte = offset
                 last byte  = offset + count - 1      (bytes are numbered from 0)
2. Data blocks:  floor(byte / 1024) = which block of the file it is (0, 1, 2 ...)
                 the i-node turns that into the data block number on disk
                 do it for the first byte and the last byte -> all data blocks in between
3. For each data block:
     the write covers the WHOLE block -> W only
     the write covers only PART       -> R + W (read first, to keep the other bytes)
   Only the first and last block can be partial; the middle ones are always whole.
4. Check two things:

   a) Does the file get BIGGER?
      Compare the last byte written with the current size.
      last byte < size  -> no, the file keeps its size.
      last byte >= size -> yes, the size stored in the i-node changes,
                           so the i-node block costs R + W.

   b) Does the write need a NEW data block?
      (it writes into a part of the file that has no data block on disk yet)
      no  -> nothing extra.
      yes -> 1. superblock R + W  (take a free block from the free list)
             2. the new block W   (W only: it is new, nothing old to keep)
             3. i-node block R + W (it must store the new block's address)
5. Count only the write call. The file is open, so its i-node is in memory
   and you know every block's address for free.
```
Worked example (mock Q12). plan.txt is 9,600 bytes, stored in data blocks 38 - 47
(the file's block 0 is data 38, block 1 is data 39, ... so data block = 38 + block number).
The program does lseek to 1500, then writes 3000 bytes.
```
1. Byte range:   first = 1,500     last = 1,500 + 3,000 - 1 = 4,499

2. Data blocks:  1,500 / 1024 = 1.46 -> the file's block 1 -> data block 39
                 4,499 / 1024 = 4.39 -> the file's block 4 -> data block 42
                 so data blocks 39, 40, 41, 42

3. Whole or part:
   data block   holds bytes      write covers     result
   39           1,024 - 2,047    1,500 - 2,047    PART  -> R + W
   40           2,048 - 3,071    all of it        WHOLE -> W
   41           3,072 - 4,095    all of it        WHOLE -> W
   42           4,096 - 5,119    4,096 - 4,499    PART  -> R + W

4. Growth:       last byte 4,499 < size 9,600 -> no growth
                 data blocks 39 - 42 already exist -> nothing allocated
                 so no i-node block and no superblock

Answer, in order:
   data 39 R   (keep bytes 1,024 - 1,499)
   data 39 W
   data 40 W
   data 41 W
   data 42 R   (keep bytes 4,500 - 5,119)
   data 42 W
   Total: 2 R + 4 W
```

---

## 14. Amdahl's law (Q13)

```
time on n cores = serial part + parallel part / n
speedup         = old time / new time
max speedup     = 1 / serial fraction   (as the number of cores goes to infinity)
"Get speedup S" -> work backwards: new time = old time / S, then solve for n
Cores k times slower -> multiply the WHOLE time by k (the serial part too)
```
Example: 100 s, 90% parallel.
- 6 cores: 10 + 90/6 = 25 s, a speedup of 4.
- A speedup of 5 needs 9 cores.
- The max speedup is 10.
- 4 full-speed cores take 32.5 s; 16 half-speed cores take 31.25 s.

---

## 15. Threads timing (Q14)

```
many-to-one : ONE kernel thread, so the process uses only 1 core.
              A blocking read blocks the WHOLE process, so nothing overlaps.
              Total = n x (one thread's whole chain).
one-to-one  : the kernel schedules each thread separately.
              Other threads run while one waits for the disk.

Trace columns: time | each core | on disk (back at time ...) | ready queue
A thread coming back from the disk goes to the BACK of the FIFO queue.
If no core is ever idle: finish time = total CPU time / cores. If there are idle gaps, draw it.
Lower bound = one thread's own chain (CPU + disk + CPU). Reaching it needs cores >= threads.
```
Example: 6 threads, each doing 2 CPU + 4 disk + 1 CPU.
- Many-to-one on 2 cores: 42.
- One-to-one on 2 cores: 11.
- One-to-one on 1 core: 18. On 3 cores: 9.
- The minimum possible is 7.

---

## 16. Resource allocation graph and wait-for graph (Q15)

```
Make a table first: process | holds | wants

RAG edges:      P -> R means P requests R;  R -> P means R is allocated to P
Wait-for graph: "P wants R, and Q holds R" gives the edge P -> Q

With one unit of each resource, a cycle means deadlock.
Stuck processes: the ones on the cycle, AND the ones waiting (directly or through others)
for someone on the cycle.

Ordering rule: a process may only request a number higher than any it holds.
The processes that break the rule are the ones that want a number lower than one they hold.
Why the rule prevents cycles: numbers rise along every edge, so you can never get back
to where you started.
```

---

## 17. Banker's algorithm (Q16)

Setup: a process's Need is its Max minus what it holds.
Avail is the total minus everything the processes hold.

The banker's algorithm has two parts. The resource-request algorithm decides whether a request
is allowed and makes a trial allocation. The safety algorithm then checks whether that new state is safe.

Resource-request algorithm, when a process asks for some resources:
1. If it asks for more than its Need, that is an error: it is more than its declared maximum.
2. If it asks for more than is available, it must wait.
3. Otherwise, make a trial allocation: take the request away from Avail,
   add it to the process's Hold, and take it away from its Need.
4. Run the safety algorithm on this new state. If it is safe, the request is granted.
   If it is unsafe, the trial allocation is undone and the process waits.

Safety algorithm:
1. Start with Work equal to Avail.
2. Find any process, the requester included, whose Need fits in Work for every resource type.
3. That process can run to completion and release what it holds, so add its Hold to Work.
4. Repeat. If every process finishes, the state is safe. If no process can proceed, it is unsafe.

Notes:
- Avail is real: what is free now. Work only exists inside the safety algorithm.
- Assume the worst case: every process may still ask for its full Need.
- Unsafe does not mean deadlock. It only means there is no guarantee, so the banker refuses.
- To find the largest k: limit k by the Need and by Avail, try the biggest value, and go down
  until it is safe. Show the safety algorithm for k (safe) and for k + 1 (unsafe).

Example (Q16 c): P1 requests (0, k, 0), meaning k units of B and nothing else.
The question asks for the largest k the banker would grant. Try k = 2: P1 requests (0, 2, 0).
After the trial allocation, Avail is (1,1,2), P1 holds (1,3,2) and P1 needs (2,2,4).
```
Work      process   Need       Hold       Work + Hold
(1,1,2)   P3        (0,1,1)    (1,0,2)    (2,1,4)
(2,1,4)   P4        (0,1,3)    (2,1,0)    (4,2,4)
(4,2,4)   P1        (2,2,4)    (1,3,2)    (5,5,6)
(5,5,6)   P2        (4,5,1)    (1,2,0)    (6,7,6)
```
Every process finishes in the order P3, P4, P1, P2, so the state is safe and the request is granted.
With k = 3, Avail has no B left and no process can proceed, so it is unsafe. The largest k is 2.

---

## 18. Deadlock detection and recovery (Q17)

The same loop as the banker's safety check, but using REQUEST (what the process waits for NOW)
instead of Need:
```
1. Work = Avail
2. Find a process with Request <= Work. (A process requesting nothing always fits.)
3. It finishes: Work = Work + its Hold.
4. Repeat. Whoever is LEFT at the end is DEADLOCKED.
```
- A deadlocked process is one that can't finish (it is left over), even if nobody is waiting
  for its resources.
- "Add one unit of which type?" -> the type that EVERY stuck process requests.
- Killing a victim puts its Hold into Work; then rerun the check. Pick a victim that frees
  what the others are waiting for.
- For the finish order, check who can go first. For example, if P2 needs a B that only P1
  gives back, P1 must finish before P2.

---

## 19. File descriptors, dup2, pipes (Q18)

```
fd table (one per process)
  -> open-file entry (system-wide: offset, mode, COUNT)
  -> console, file, or pipe end

fd 0 = stdin, 1 = stdout, 2 = stderr.
A program just reads fd 0 and writes fd 1, so redirecting = changing what fd 0 / fd 1 point to.

open / pipe   -> use the LOWEST free fd (e.g. fd 3 taken by hist -> the pipe gets 4 and 5)
dup2(old,new) -> closes new, then makes new point to old's entry (count + 1). old must be OPEN.
close(fd)     -> the fd becomes empty, count - 1. When the count reaches 0, it is really closed.
fork          -> the child copies ALL fds, so every count goes up by 1
                 (the table may have no column for fork, but the counts still change)
exec          -> the fds are KEPT
```
Redirect pattern: open on a spare fd -> dup2 it onto 0 or 1 -> close the spare.
(dup2 FIRST, close AFTER.)

Counting: at each column, LIST every process's fds that lead to that entry, then count them.
```
cmd1 2>&1 | cmd2
  2>&1 : send stderr to wherever stdout goes
  |    : cmd1's fd 1 goes into the pipe; the pipe comes out as cmd2's fd 0

Q18b answer:  pipe read-end counts:  1 2 1 2 1
              pipe write-end counts: 1 4 3 3 2
```
Pipe EOF: reading an empty pipe BLOCKS while the write-end count is > 0.
It returns 0 (EOF) only when the write-end count reaches 0.
So every process must close the pipe ends it does not use. If the shell skips the close,
grep never sees EOF and hangs, and the shell waits on it forever.

Closing before dup2: dup2 fails, so fd 0 / fd 1 stay on the console.
But O_TRUNC has already emptied out.txt.

Leaked fd (hist on fd 3): fork copies it and exec keeps it, so the shell and each child
all have fd 3 open.
Fix: close(3) in each child before exec, or open hist with close-on-exec (O_CLOEXEC).
