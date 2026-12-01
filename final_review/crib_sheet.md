# COMP 310 final - crib sheet (from mock Q1 - Q11 , both PDFs)

exam : 20 Q , 100 pts , 3 h -> ~7 min / 4 pts , 11 / 6 pts , 14 / 8 pts
a bare answer = max HALF marks -> always write 1 line of WHY

---

## 1. traps : syscall / interrupt / fault (Q1)

ask : WHO caused it ?
```
process ASKS on purpose (read , fork)         -> system call
a DEVICE outside (timer , disk , net packet)  -> interrupt   (even if it's for another process)
the process's OWN instruction goes wrong      -> fault
```
fault -> can the kernel FIX it ?
```
page on disk (page fault)        -> load it -> SAME instruction again
divide by 0 , store to read-only -> nothing to fix -> KILLED (nowhere)
```

---

## 2. fork / zombie / orphan (Q2)

steps :
1. count processes : who calls fork ? (child that exit()s inside the if never loops -> no extra forks)
2. draw a timeline : who sleeps , who exits when , when does the parent wait ?
```
zombie  = child EXITED , parent hasn't wait()ed yet -> keeps table entry + exit status
orphan  = PARENT exited first -> adopted by init (PID 1) -> init waits -> reaped at once , no zombie
wait(NULL) : BLOCKS (no spin) until a child exits ; returns pid > 0 , or -1 = no children left
while (wait(NULL) > 0) ;   = reap children one by one until none left
NULL = don't save the exit code (child still reaped)
```

---

## 3. MLFQ trace (Q3)

steps (fill 1 ms slots , write job + queue) :
1. run the FRONT job of the HIGHEST non-empty queue
2. used the WHOLE slice -> drop one level ; blocked early (I/O) -> stay
3. new arrival in a HIGHER queue -> preempts ; preempted job -> FRONT of its own queue , FRESH slice
4. boost time -> everyone to Q0 , fresh slices
5. keep a "remaining" column per job -> finish time
```
turnaround = finish - arrival
```
gaming : run just under the slice , then a tiny / fake I/O , repeat -> never drops , stays in Q0
fix    : ALLOTMENT = count total CPU time at a level across all bursts ; I/O doesn't reset it ;
         used it up -> move down , blocked or not

---

## 4. real-time RMS / EDF (Q4)

steps :
1. U = sum of t/p (each task's burst / its own period)
2. RMS bound N(2^(1/N) - 1) : N=1 1.0 , N=2 0.828 , N=3 0.780 , N=4 0.757 , -> 0.693
3. U <= bound -> GUARANTEED ; U > bound -> NOT guaranteed , DRAW it (may still work)
4. draw to lcm of periods (hyperperiod) , then it repeats
5. at every arrival : re-pick the highest priority
```
RMS  static  : SHORTEST PERIOD = highest priority (fixed) ; preempts on arrival
EDF  dynamic : EARLIEST DEADLINE runs ; feasible  <=>  U <= 1 (exact)
U > 1        : NO scheduler on 1 CPU can make it (more work than time)
deadline = start of next period
overload : RMS misses the LOW-priority task ; EDF can miss ANY (domino)
```
test is SUFFICIENT , not necessary : U above bound but drawing shows no miss -> fine

---

## 5. page replacement LRU / clock / OPT (Q5)

frames are fixed slots : the new page goes INTO the victim's frame (pages don't shift)
```
LRU   keep a recency list [least ... most recent]
      hit   -> move page to the RIGHT end
      fault -> evict LEFTMOST , new page to the right end
OPT   evict the page used FARTHEST in the future (or never again) -> fewest faults , needs future
clock page/bit , hand starts at F1
      load or hit -> bit 1 ; filling an EMPTY frame -> hand does NOT move
      fault , no empty frame : look at hand's frame
         bit 1 -> set 0 , move on (second chance)
         bit 0 -> EVICT , new page /1 , hand moves on
      all bits 1 -> full circle -> evicts where it started (= FIFO)
```
why not OPT : needs future refs . why clock not LRU : LRU updates on EVERY memory ref (too costly) ;
clock uses the reference bit the MMU sets for free , approximates LRU

---

## 6. race / lost update / CAS (Q6)

x = x + k is 3 steps : load , add , store -> two threads both LOAD the old value -> LAST STORE WINS
```
balance 100 , +50 , -30 : 120 (no overlap) , 150 (-30 lost) , 70 (+50 lost)
smallest : T1 load 100 , T2 load 100 , T1 store 150 , T2 store 70
```
CAS retry loop - the READ must be INSIDE the loop :
```
int add(int *b, int amt) {
    int old;
    do { old = *b; } while (compare_and_swap(b, old, old + amt) != old);
    return old + amt;            // not *b (may have changed)
}
```
read once outside the loop -> CAS fails forever with a stale old -> spins forever

---

## 7. spin lock / test-and-set (Q7)

bad lock : while(lock) ; lock = true;  -> read and write are 2 steps -> GAP -> two inside
trace table : go row by row ; who's "inside" = passed L2 and not yet L3
```
fix : while (test_and_set(&lock)) ;   read + set in ONE atomic step -> only one sees false
release : lock = false;
```
holder preempted -> others SPIN on their CPUs doing nothing until it runs again
kernel disables preemption (interrupts off on that CPU) while holding a spin lock
-> holder keeps running , releases fast . (faults still trap ; per-CPU ; privileged)

---

## 8. semaphores (Q8 , class convention : count can go negative)

```
wait   : count - 1 ; if < 0  -> BLOCK (FIFO queue)
signal : count + 1 ; if <= 0 -> wake the first waiter
-n = n threads waiting
```
table : one column = one event , left to right , each column starts from the one before
a woken thread runs on until it finishes (may signal and wake another)
ordering tricks :
```
"X after Y"            : sem = 0 ; Y: ...; signal   X: wait; ...
"C after BOTH A and B" : t = 0 ; A: a1; signal(t)  B: b1; signal(t)  C: wait(t); wait(t); c1
init 1 instead of 0    : the first wait passes -> that ordering is gone
```

---

## 9. bounded buffer (Q9)

```
mutex = 1  (buffer code)   empty = N  (free slots , producer waits)   full = 0  (items , consumer waits)
producer : wait(empty) wait(mutex) put signal(mutex) signal(full)
consumer : wait(full)  wait(mutex) take signal(mutex) signal(empty)
wait for a SLOT before the mutex (else deadlock)
```
no mutex + 2 producers -> both write buffer[in] before either moves in -> item LOST (like Q6) ;
counts still say 2 items -> consumer gets garbage
1 producer + 1 consumer -> mutex not needed (in / out not shared ; empty / full keep them apart)
count tracking : write empty , full after each step ; a wait on 0 -> -1 -> BLOCKED

---

## 10. FILE SYSTEM - setup (Q10 - Q12)

```
1 KB blocks ; pointer 4 B -> index block = 256 pointers ; dir entry 16 B -> 64 per block
i-node i is in i-node BLOCK  2 + floor(i / 8)      (8 i-nodes per block)
direct   file blocks 0 - 11          0 index blocks
single   12 - 267      single[n - 12]                           1 index block
double   268 - 65,803  double[a][b]  a = floor((n-268)/256) , b = (n-268) mod 256   2
largest (direct+single+double) = (12 + 256 + 256^2) x 1024 = 65,804 KB = 67,383,296 B
```
rules :
```
every block R = 1 , W = 1 ; cold start each call ; blocks kept within ONE call (look inside = free)
part of an existing block -> R + W ; new or fully overwritten block -> W only
allocate / free anything -> superblock R + W , once
open file's i-node in memory ; changed -> its i-node block R + W
ignore timestamps , dir sizes
write order : data -> index -> i-node -> dir entry (write a thing BEFORE what points to it)
```

---

## 11. path lookup (Q10)

rhythm , start at ROOT i-node 1 (not the superblock) :
```
i-node NUMBER --formula--> i-node BLOCK --R--> "my data is in D" --R D--> list : name -> next NUMBER
repeat
```
- knowing the address D is free ; READING block D costs 1 R (the list lives inside it)
- block already read in this call -> free (i-nodes 21 and 23 share block 4)
- open() loads the LAST i-node , does NOT read the file's data
- ".." is a normal entry in the list -> going back up to an already-read dir = free

create (open O_CREAT) after the walk :
```
superblock R , W     take a free i-node
i-node block R , W   write the new i-node (R to keep its 7 neighbours)
parent dir data W    add "name -> i-node" (W only : already read during the walk)
```
symlink : its data block holds a PATH as text
```
reach link -> R its i-node block (type symlink) -> R its data (the path) -> continue the walk with it
relative path -> looked up from the dir that HOLDS the link
absolute (/...) -> from the root
move a relative link -> new starting dir -> can break ; absolute still works
```

---

## 12. find a byte through the i-node (Q11)

```
(1) offset / 1024 (floor) -> file block
(2) the range -> the pointer (direct[n] , single[n-12] , double[a][b])
(3) follow the pointers , STOP at a null
(4) count reads : i-node in memory = free
    direct 1 R , single 2 R , double 3 R (DOUBLE + 2nd-level + DATA)
```
holes / past the end :
```
offset >= size              -> PAST THE END , 0 R (size is in the i-node , checked first)
null pointer in the i-node  -> hole , 0 R
null inside the DOUBLE block-> hole , 1 R (had to read DOUBLE to see it)
```
lseek = only moves the offset , writes nothing . write = at the offset , then offset += n
```
size = highest byte written + 1   (holes count in the size)
data blocks = one per file block actually WRITTEN
index blocks = only the ones on a path to a written block (shared paths count once)
    -> name them by ROLE : "the double block + the 2nd-level block under entry [1]"
    -> unused single range -> no single block
```
full file , no holes (N bytes) :
```
data blocks = ceil(N / 1024)   last file block = data - 1
single used fully -> 1
double : count = last - 268 + 1 ; 2nd-level blocks = ceil(count / 256) ; + 1 DOUBLE
eg 2,000,000 B : 1,954 data ; 1 + 1 + 7 = 9 index
count of a range = last - first + 1
```

---

## 13. write into an existing file (Q12)

```
(1) range : first = offset , last = offset + count - 1
(2) file blocks : first / 1024 ... last / 1024
(3) each block : WHOLE covered -> W only ; PART -> R + W (keep the other bytes)
    only the 2 END blocks can be partial
(4) grow ? last byte >= size -> grows -> i-node block R + W (size changes)
    new block needed -> superblock R + W , new block W
(5) count only the write call : open file's i-node in memory -> pointers known free
```
eg write 3000 at 1500 in plan.txt (data = 38 + k) : 39 R , 39 W , 40 W , 41 W , 42 R , 42 W = 2 R + 4 W ;
no growth , nothing allocated -> no i-node block , no superblock

---

## 14. Amdahl (Q13)

```
time(n) = serial + parallel / n          speedup = old / new
max speedup = 1 / serial fraction        (cores -> infinity)
"speedup S" -> work backwards : time = old / S , solve for n
slower cores (x k slower) -> multiply the WHOLE time by k (serial too)
```
eg 100 s , 90 % parallel : 6 cores 25 s (x4) ; x5 needs 9 cores ; max x10 ; 4 cores 32.5 vs 16 half-speed 31.25

---

## 15. threads timing (Q14)

```
many-to-one : ONE kernel thread -> 1 core only ; a blocking read blocks the WHOLE process
              -> nothing overlaps -> n x (whole chain)
one-to-one  : each thread scheduled by the kernel ; others run while one waits on the disk
trace : time | each core | on disk (back at) | queue ; returning thread -> BACK of the FIFO
never idle -> finish = total CPU / cores ; idle gaps -> draw it
lower bound = one thread's own chain (CPU + disk + CPU) , needs cores >= threads
```
eg 6 threads 2 + 4 + 1 : M:1 2 cores 42 ; 1:1 2 cores 11 ; 1 core 18 ; 3 cores 9 ; min 7

---

## 16. RAG / wait-for graph (Q15)

```
table first : process | holds | wants
RAG : P -> R request , R -> P allocation
wait-for : "P wants R , R held by Q" -> P -> Q
one unit each : cycle = deadlock
stuck = on the cycle , OR waiting (directly or not) for someone on it
ordering rule : wants must be > holds -> the breakers = wants < holds
why no cycle : numbers rise along every edge -> can't come back to the start
```

---

## 17. banker (Q16)

setup : Need = Max - Hold ; Avail = Total - sum(Hold)

safety check (is a state safe ?) :
```
(1) Work = Avail
(2) find ANY process (requester included) with Need <= Work , ALL components
(3) it finishes -> Work = Work + its HOLD (not Need)
(4) repeat ; everyone done -> SAFE (Work ends = Total) ; nobody fits -> UNSAFE
```
a request from Pi :
```
(1) request <= Need_i ?   no -> ERROR (more than its declared max) , no safety check
(2) request <= Avail ?    no -> Pi WAITS (not free now)
(3) PRETEND grant (paper) : Avail -= req , Hold_i += req , Need_i -= req
(4) safety check on that paper state (use Pi's NEW hold)
(5) safe -> grant ; unsafe -> undo , Pi waits
```
- Avail = real , free NOW ; Work = scratch inside the check (imagined future)
- worst case : everyone may still ask for its full Need
- unsafe != deadlock : just no guarantee -> refuse
- "largest k" : cap k by Need and Avail , try the biggest , go down until safe ;
  show the check for k (safe) and k + 1 (unsafe)
eg Q16 : Avail (1,3,2) ; P1 (0,k,0) -> k = 3 leaves B = 0 , nobody fits -> unsafe ;
k = 2 -> P3 , P4 , P1 , P2 -> safe

---

## 18. deadlock detection + recovery (Q17)

same loop as the banker's safety check , but with REQUEST (what it waits for NOW) , not Need
```
(1) Work = Avail
(2) find a process with Request <= Work (request 0 -> always fits)
(3) it finishes -> Work = Work + its Hold
(4) repeat ; whoever is LEFT = DEADLOCKED
```
- deadlocked = can't finish (left over) , even if nobody waits for its resources
- "add one unit of which type ?" -> the type EVERY stuck process requests
- kill a victim -> its Hold goes into Work -> rerun ; it must free what the others wait for
- the finish order : check who can go first (eg P2 needs a B only P1 gives back -> P1 before P2)

---

## 19. fds , dup2 , pipes (Q18)

```
fd table (per process) -> open-file entry (system-wide : offset , mode , COUNT) -> console / file / pipe end
0 stdin , 1 stdout , 2 stderr ; a program just reads 0 , writes 1 -> redirect = change what's in 0 / 1
open / pipe   -> LOWEST free fd (3 taken by hist -> 4 , 5)
dup2(old,new) -> close new , new points to old's entry (count + 1) ; old must be OPEN
close(fd)     -> fd = — , count - 1 ; count 0 -> really closed
fork          -> child copies ALL fds -> every count + 1 (no column for it , but counts change)
exec          -> fds KEPT
```
redirect pattern : open on a spare fd -> dup2 onto 0 / 1 -> close the spare (dup2 FIRST , close AFTER)
counts : at each column LIST every process's fds that lead to that entry , then count
```
cmd1 2>&1 | cmd2 : 2>&1 = stderr to where stdout goes ; | = cmd1's 1 -> pipe -> cmd2's 0
eg Q18b  R : 1 2 1 2 1   W : 1 4 3 3 2
```
pipe EOF : read on an empty pipe blocks while pipe-W count > 0 ; returns 0 (EOF) only at 0
-> every process must close the pipe ends it doesn't use (shell skips close -> grep hangs , shell waits forever)
close before dup2 -> dup2 fails -> 0 / 1 stay console ; O_TRUNC already emptied out.txt
leaked fd (hist on 3) : fork copies + exec keeps -> shell + each child = 3 ;
fix : close(3) in each child before exec , or open with close-on-exec (O_CLOEXEC)
