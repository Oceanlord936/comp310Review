# Mock final - part B (Q10 - Q11) - my review notes (hand-typed)

---

## Q10. file systems : directory lookups (L11)

Q10–Q12 share one file system, so the setup comes first. Type it once at the top of part B.

Original question:

Questions 10–12 use the toy UNIX-like file system covered in class.

```
The block size is 1 KB and the disk pointer needs 4 bytes, so an index block holds 256 pointers.

 i-node i is in block 2 + ⌊i/8⌋. 
 
 An i-node has 12 direct pointers (file blocks 0–11), 
 
 a single indirect pointer (blocks 12–267), 
 a double indirect pointer (blocks 268–65,803) and 
 a triple indirect pointer. 
 
 A directory entry is 16 bytes, so a directory block holds 64 entries. 
 
 The root directory is i-node 1. The superblock holds the lists of free blocks and free i-nodes. 
 The lowest free i-node is 52, and new i-nodes are handed out in increasing order. 
 Blocks 60 onward are free, and they are handed out in increasing order for holding user data.

```

Counting rules: 
```
(1) Every block read is one R, and every block written is one W. 

(2) There is no caching between calls. That is, every system call starts cold.

(3) Within one call, the kernel keeps the blocks it has read, 
and writes each changed block back once.

(4) Changing part of an existing block costs R + W. A newly allocated block,
 or one that is overwritten completely, costs W only. 
 
 (5) A call that allocates or frees anything costs R + W of the superblock, once. 
 
 (6) The i-node of an open file is kept in memory. 
 When a call changes it, its i-node block costs R + W. 
 
 (7) Ignore the timestamps and the sizes of directories.
 
 ```
 
 ---
 
 Here's the setup paragraph drawn piece by piece, using this question's numbers.

1. The disk: a row of 1 KB blocks

```
block:  0      1           2 ... 33          34 , 35 , ... 59         60 , 61 , ...
       [boot][superblock][ i-node table  ][ used data blocks      ][ FREE blocks ...  ]
                  |        i-node i is in      dirs , files , links   handed out 60 , 61 , 62 ...
                  |        block 2 + floor(i/8)                      (increasing order)
				  
                  +-- free-block list + free-i-node list (lowest free i-node = 52)
```

2. One block = 1 KB = 1024 bytes. That's the unit of every R and W.

```
[ ........................ 1024 bytes ........................ ]

```

 3. An i-node block: 8 i-nodes of 128 bytes

```
i-node block 4 (= 2 + floor(i/8) for i = 16 ... 23)
[ i16 | i17 | i18 | i19 | i20 | i21 | i22 | i23 ]     each box 128 bytes , 8 x 128 = 1024
                                  ^           ^
                              /home/kim    /home/kim/notes   -> 21 and 23 SHARE block 4
```

4. One i-node: info + 15 pointers

```
i-node 50 (plan.txt)
+---------------------------------------------+
| type file , size 9,600 , link count ...     |
| direct[0]  -> block 38   (file block 0)     |
| direct[1]  -> block 39   (file block 1)     |
|  ...                                        |
| direct[9]  -> block 47   (file block 9)     |
| direct[10] , [11] -> 0   (not used)         |
| single   -> 0  (file blocks 12 - 267)       |
| double   -> 0  (file blocks 268 - 65,803)   |
| triple   -> 0                               |
+---------------------------------------------+
```

5. A disk pointer = 4 bytes, a block number like "38". 
So an index block holds 1024 / 4 = 256 pointers:

```
index block (used by single / double / triple)
[ ptr 0 | ptr 1 | ptr 2 | ... | ptr 255 ]    each 4 bytes -> 256 x 4 = 1024
    |
    v
  a data block (or , for double , another index block)
```

6. How far each pointer reaches (file block = byte / 1024):

```
direct[0..11]   12 blocks              file blocks 0 - 11         0 index blocks on the way
single          1 index -> 256 blocks  file blocks 12 - 267       1 index block
double          256 x 256 blocks       file blocks 268 - 65,803   2 index blocks
triple          256^3 blocks           65,804 +                   3 index blocks

```

7. A directory block: 64 entries of 16 bytes

```
data block 36 (/home/kim)
[ . 21 | .. 9 | notes 23 | lab 45 | cur 30 | empty | ... ]   each entry = name + i-node number
                                                             16 bytes x 64 = 1024
```

8. A symbolic link: its data block holds a path, as text

```
i-node 30 (cur) , type symlink -> data block 49 : [ "notes" ]   (relative -> from /home/kim)

```

---
Yes, it's the same alternation, but two fixes:

1. The walk doesn't start at the superblock. 
The superblock only matters when the call takes or frees something (rows 8–9 in Q10a). 
The walk starts at the root's i-node, which is always i-node 1.

2. The formula gives the i-node BLOCK, from the i-node NUMBER you just read. 

```
step  read            why / what it gives                        next number
1     i-node block 2  root = i-node 1 -> 2 + floor(1/8) = 2      root's data is block 34
2     data 34         root's list : home -> i-node 9             i-node 9
3     i-node block 3  2 + floor(9/8) = 3                         /home's data is block 35
4     data 35         /home's list : kim -> i-node 21            i-node 21
5     i-node block 4  2 + floor(21/8) = 4                        /home/kim's data is block 36
6     data 36         /home/kim's list : notes -> i-node 23      i-node 23
(i-node block 4)      2 + floor(23/8) = 4 -> already read -> free
7     data 37         notes' list : ... look for the name
```

The rhythm:

```
i-node NUMBER --formula--> i-node BLOCK --read--> "data is in block D"
                                                 
												 --read D--> list : next name -> next i-node NUMBER
repeat
```
so the i node BlOCK is what we actully read , which is also the output of thet formula

================================

##Q10. File systems: directory lookups (6 pts)

question: 

Suppose a process calls open("/home/kim/notes/todo.txt", O_WRONLY | O_CREAT). 

The file todo.txt does not exist yet, so the call creates it, with no data.

(a) Show all the blocks read or written by this call, in order, and why ???
the first row is given. Leave the unused rows empty. 

The plan of a create:

```
1. walk to the folder (notes) , the same alternation as always
2. read notes' list -> todo.txt is NOT there
3. take a new i-node (superblock) , write it (i-node block)
4. add "todo.txt -> 52" to notes' list (data block)
no data block is taken : the file is empty
```

that is wht i asked  i see the firts step u made is i node block2 , that is R , fine .
 but wheny i to data 34 you read again ,why>
 the i node block map to data block is not claculated . why that still cout a read???
 
 Because reading the i-node only tells you where the data is, not what's in it. 
 Block 34 is a different disk block that's still on the disk:
 
 ```
 R i-node block 2  -> now in memory : i-node 1 , which says "my data is in block 34"
                     (you know the ADDRESS 34 , free , no calculation needed)
                     but the list ". 1 , .. 1 , home 9" is NOT in memory yet - it lives IN block 34

R data 34         -> now in memory : the list -> you can find "home -> 9"
 ```
 
 so , as the i-node block is also a block , so from the i-nde block to dtaa block depit has pointer still need a read
 
 thus :
 
 ```
block           R/W   why
 
i-node block 2  R     root i-node (1) : where is / 's data ?
data 34         R     / : home -> i-node 9
i-node block 3  R     i-node 9 : where is /home's data ?
data 35         R     /home : kim -> i-node 21
i-node block 4  R     i-node 21 (this block also holds i-node 23)
data 36         R     /home/kim : notes -> i-node 23
data 37         R     notes : no todo.txt yet (i-node 23 is in block 4 , already read)

superblock      R     take the free i-node 52 <- as told that the lowest free i node is 52 

superblock      W     i-node 52 is no longer free

i-node block 8  R     keep the other i-nodes of the block (eg 50)
i-node block 8  W     i-node 52 : a new , empty file


data 37         W     add the entry todo.txt 52 (already read : W only)

total : 9 R + 3 W

 ```
 
 Notcie: 
 
 already read in row 7 -> W only) for the last , so casue we read before , 
 we know the path there is in memory . 
 
 normally when we add a file , we nede to give the parent dir a write to mark its contents ?
 
 ```
 Yes, both points are right:
 
 1. Creating a file always writes the parent directory's data block. 
 The new name has to be added to the parent's list:

eg: 
data 37 (notes' list) before : . 23 , .. 21 , plan.txt 50
data 37 after                : . 23 , .. 21 , plan.txt 50 , todo.txt 52   <- written back : W
 ```
 
 ---
 
 (b)How many disk reads would be needed for open("/home/kim/notes/../lab", O_RDONLY)?
Explain using rule 3. (2 points)

```
Key idea: 

	.. is an ordinary entry in a folder's list (notes' list has .. 21). 
	Following it is just one more lookup. 
	
	Rule 3 says a block already read in this call stays in memory, so going back up to /home/kim costs nothing.
```

Steps 1–6: walk down to /home/kim, the same as before

```
block           R/W   why

i-node block 2  R     root i-node (1) : where is / 's data ?
data 34         R     / : home -> i-node 9
i-node block 3  R     i-node 9 : where is /home's data ?
data 35         R     /home : kim -> i-node 21
i-node block 4  R     i-node 21 (this block also holds i-node 23)
data 36         R     /home/kim : notes -> i-node 23

```
Go into notes

```
i-node block 4  --    i-node 23 : already in memory (rule 3) -> data in 37
data 37         R     notes : .. -> i-node 21
```
Back up to /home/kim with .., which costs nothing


```
i-node block 4  --    i-node 21 : already in memory (rule 3) -> data in 36
data 36         --    /home/kim's list : already in memory (rule 3) : lab -> i-node 45
```

My question: 
ok , so the same thing i sthere till we reach notes/ ? as the preicou quetsion as for notes/todo which need that 37 to be load as well

-> answer: 
Yes. Up to and including data 37, it's exactly the same walk as in (a):

```
2 , 34 , 3 , 35 , 4 , 36 , 37      <- the same 7 R in both questions
```

Both paths need notes' list, so block 37 has to be loaded both times. 
After that, each question looks up a different name in that list:

```
(a)      open("/home/kim/notes/todo.txt")   look for todo.txt in 37 -> not there -> create it
                                            (superblock R+W , i-node block 8 R+W , data 37 W)

this one open("/home/kim/notes/../lab")     look for ..       in 37 -> 21 -> back to /home/kim (free)
                                            -> lab -> 45 -> i-node block 7 R
```

where is the additinal 1 more R ?
```
->that is the /lab under kim 's conetnets see that i-node 45 cost nothing ,
 but loaded the block 7 result of forumla cost 1 R
 
 ```
 
 ---
 
 (c) kim moves the link into lab, as /home/kim/lab/cur, without changing it.
Does open("/home/kim/lab/cur/plan.txt", O_RDONLY) work? Why? 

Key idea: 
a relative link holds only the text "notes". 
That text is looked up from whatever folder the link is in right now. 
Moving the link changes that starting folder, but the text stays the same.

Before the move:

```
/home/kim/cur       holds "notes"  -> look in /home/kim      -> notes 23   found
```


After the move:
```
/home/kim/lab/cur   holds "notes"  -> look in /home/kim/lab  -> list : . 45 , .. 21
                                                                no "notes"  -> FAIL
```


```
Answer: 
No. The link still holds the relative path notes. 
After the move, that path is looked up in /home/kim/lab, and lab's list (. 45 , .. 21) 

has no entry called notes. 

So open fails with "no such file". The notes folder itself hasn't changed.
 ```
 
 NOtice : "Move" means the shell command:
mv /home/kim/cur /home/kim/lab/cur

	```
	before:
	
	data 36 (/home/kim) : . 21 , .. 9 , notes 23 , lab 45 , cur 30
	data 48 (lab)       : . 45 , .. 21

	after:
	
	data 36 (/home/kim) : . 21 , .. 9 , notes 23 , lab 45            <- cur removed
	data 48 (lab)       : . 45 , .. 21 , cur 30                      <- cur added
	```
	
	The link itself isn't touched:

The link is the file called cur. Like every file, it's made of three pieces:

```
name      "cur 30"     an entry in a folder's list  -> data 36 (/home/kim)
i-node    30           in i-node block 5            -> says : type symlink , data in block 49
data      block 49     holds the text "notes"       -> where the link points
```

so , the idea is as that cur itself is a fixed link , 
if you move that when wall throght it no longer works

 Yes, with one detail: the text inside the link is fixed, but where it leads depends on what kind of path it holds.
 
 ```
 relative link  "notes"            looked up from the folder the link sits in
                                  -> move the link -> a different starting folder -> can break

absolute link  "/home/kim/notes"  always looked up from the root /
                                  -> move the link -> it still works
 ```
 So moving a link breaks it only when it holds a relative path. That's the answer to (c).



 ===============================
 
 ##Q11. Holes and sparse files (4 pts)

Original question:


A program creates a new file. 
It writes 100 bytes at offset 5,000, then seeks (lseek)

to offset 600,100 and writes another 100 bytes. It does nothing else to the file.

The parts of the file that were never written are holes: 
a hole has no data block,
its pointer is null, and a read from it returns zeros. A read at or past the end of
the file returns no bytes.

(a) What is the size of the file? How many data blocks and how many index blocks
does it use? Which index blocks are they? (1 point)

---

Key idea:

A data block is created only for a file block that's actually written.
An index block is created only when it's needed to reach a written block.
Everything else is a hole, a null pointer that costs no space.


```
Step 1: which file block each write lands in (file block = offset / 1024, rounded down)


write        bytes            file block    that block covers
1st 100 B    5,000 - 5,099    4             4,096 - 5,119      (5000/1024 = 4.88 -> 4)
2nd 100 B    600,100 - 600,199  586         600,064 - 601,087  (600100/1024 = 586.03 -> 586)
```

---
##How to do "find a byte through the i-node" questions

The question gives you a byte offset in a file and asks three things:
Which file block holds it?
Which pointer leads to that block?
How many disk reads does it take to get there?

Step 1: offset → file block

A file is cut into 1 KB pieces, so:

```
file block = floor(offset / 1024)

offset 5,050    -> 5050 / 1024    = 4.93   -> file block 4
offset 100,000  -> 100000 / 1024  = 97.6   -> file block 97
offset 600,150  -> 600150 / 1024  = 586.08 -> file block 586
```
Step 2: file block → which pointer
Look up the block number in this range table, which is the same one as in the setup:

```
file block       pointer           how to write it
0 - 11           direct            direct[n]
12 - 267         single indirect   single[n - 12]
268 - 65,803     double indirect   double[a][b]  

 a = floor((n - 268) / 256)
 b = (n - 268) mod 256
```

```
block 4    -> 0-11     -> direct[4]

block 97   -> 12-267   -> single[97 - 12] = single[85]

use
	a = floor((n - 268) / 256)
    b = (n - 268) mod 256
block 586  -> 268+     -> 586 - 268 = 318 -> a = 1 , b = 62 -> double[1][62]

```

Step 3: count the reads
The file is open, so the i-node is already in memory, and reading it is free. 
After that, every block on the path costs 1 R:
```
direct    i-node -> DATA                                  1 R
single    i-node -> SINGLE block -> DATA                  2 R
double    i-node -> DOUBLE block -> 2nd-level -> DATA     3 R
```

Step 4: only if the file has holes, stop at the first null
A hole means a pointer is null (0). 
The kernel follows the path and stops as soon as it sees a null. 

You count only the blocks it read before finding the null:

```
null in the i-node itself (direct or single pointer)   -> 0 R   (i-node is in memory)

null inside the DOUBLE block                           -> 1 R   (had to read the DOUBLE block to see it)
```
Past the end of the file: 
	if offset ≥ size, the kernel compares the two numbers, 
	follows no pointers and reads nothing, so it's 0 R.

---

(a) a. What is the size of the file?
```
the last byte written is 600,100 + 99 = 600,199
size = 600,199 + 1 = 600,200 bytes

```

wait , so the first wiret we do not care? i lack teh concept , 
this is in tutorial but i did not go thought it , thet seek to some offset and wriet what is the seek does

======================

1. An open file has a "current position" (the offset)

When you open a file, the kernel keeps one number for you: 
	where the next read or write will happen. For a new file it starts at 0.

```
file :  [0][1][2][3][4] ...  (bytes)
         ^
         offset = 0

```

2. write writes at the offset, then moves the offset forward

```
write(fd, buf, 100)   -> writes bytes  offset ... offset+99
                      -> offset += 100
```

3. lseek only moves the offset. It writes nothing.
It's like moving the cursor in a text editor without typing anything.


```
lseek(fd, 5000, SEEK_SET)   -> offset = 5000      (just "jump the cursor here")
```

4. What Q11's program does, step by step

```
step                       offset after    what's on disk
create the file            0               empty file
lseek to 5,000             5,000           nothing written
write 100 bytes            5,100           bytes 5,000 - 5,099   -> file block 4 gets a data block
lseek to 600,100           600,100         nothing written
write 100 bytes            600,200         bytes 600,100 - 600,199 -> file block 586 gets a data block
```

now back to size
The size is "how far the file reaches", not how many bytes are stored on disk.

The rule:
```
size = the highest byte ever written + 1

(You add 1 because bytes start counting at 0. Bytes 0–9 are 10 bytes.)


```

For Q11:

```
1st write  bytes 5,000 - 5,099
2nd write  bytes 600,100 - 600,199     <- the highest byte written = 600,199

size = 600,199 + 1 = 600,200 bytes
```

The holes are counted in the size:

```
byte : 0 ........ 4,999 | 5,000 - 5,099 | 5,100 ........ 600,099 | 600,100 - 600,199
       hole               DATA            hole                     DATA
       |<------------------------- size = 600,200 ---------------------------->|
```

======================

How many data blocks and how many index blocks does 
it use?

Data blocks: one for each file block that got written
A data block exists only where bytes were written. Find which file block each write landed in:

```
write          bytes                file block (byte / 1024)

1st            5,000 - 5,099        5000 / 1024 = 4.88    -> block # 4   (and 5099 / 1024 = 4.98 -> still 4)

after seek move pointer 

2nd            600,100 - 600,199    600100 / 1024 = 586.03 -> 586 (and 600199 / 1024 = 586.13 -> still 586)
```

Each write fits inside one block, because its first and last byte land in the same block. 
```
That gives 2 data blocks: file block 4 and file block 586.
```

=================
which index block are they

-> You answer "which" by naming each block's role, meaning where it hangs in the tree:

```
i-node
 └─ double pointer -> [ DOUBLE indirect block ]          <- index block 1
                         slot [0] -> null
                         slot [1] -> [ 2nd-level block ]  <- index block 2
                                       slot [62] -> DATA (file block 586)
```

```
so it as for the use of index block . the first wriet is in block 4  direct , no index box . 
the seocnd is the 586 . that is betwene  a double indirect pointer (blocks 268–65,803) so 2 box for that
```

=============================
## Q11 (b)

(b) Suppose the file is open. 

For a 1-byte read at each offset below,
 show the file block,
the pointer that serves it, 
whether the byte is data, in a hole, or past the end of the file,

and the number of disk reads. 

For a hole, count the reads the kernel needs to find out
that it is a hole.

---
Key idea: use the same 4 steps for every row:

```
(1) offset ÷ 1024 gives the file block

(2) the range gives the pointer

(3) follow the pointers, and stop at a null

(4) count the reads (the i-node is in memory, so it's free)
```

Row 1: offset 1,000

```
1000 / 1024 = 0.98 , that is block #0 

0 is in range 0 - 11 , so it is direct[0] block 

direct [0] is null (as only block 4 is written) -> this is a HOLE 

null seen inside the i-node , whcihs is in memeory -> 0 R 

```

Row 2: offset 5,050

```
5050 / 1024 = 4.93    -> file block 4

4 is in 0 - 11        -> still a direct pointer direct[4]  

direct[4] -> a data block  -> DATA

read the data block   -> 1 R

```

For Q11, you work out which pointers exist from what the program wrote. That's the tree you built in (a):

```
written :  file block 4    -> direct[4] exists
           file block 586  -> double exists , double[1] exists , [62] exists
everything else            -> null (hole)
```


Row 3: offset 100,000
```
100000 / 1024 = 97.66 -> file block 97

97 is in 12 - 267     -> that is in raneg of  single[97 - 12] = single[85] as 97 - 12 = 85 

the single pointer in the i-node is null (no single block exists)  -> HOLE
null seen inside the i-node -> 0 R
```

Row 4: offset 300,000

```
300000 / 1024 = 292.97  -> file block 292
292 is in 268 - 65,803  -> double
292 - 268 = 24 -> a = 0 , b = 24  -> double[0][24]

follow the map :
double pointer in i-node -> exists -> read the DOUBLE block      1 R
DOUBLE block slot [0]    -> null                                  -> HOLE , stop

That's 1 R. The kernel has to read the double block to find out that [0] is null.


```

Row 5: offset 600,150
```
600150 / 1024 = 586.08  -> file block 586
586 - 268 = 318 -> a = 1 , b = 62  -> double[1][62]

follow the map :
read the DOUBLE block      -> [1] exists     1 R
read the 2nd-level block   -> [62] exists    1 R
read the DATA block                          1 R

That's DATA, 3 R.


```

Row 6: offset 700,000

```
700,000 >= size 600,200  -> PAST THE END
the kernel compares the offset with the size (in the i-node , in memory) -> stops
```

My quetsion: 
so the end is the size? which is what we said before .the last write  +1 ???

-> Yes. "The end of the file" is the size, and the size is the last byte written + 1:
```
size = 600,199 + 1 = 600,200

offset < 600,200   -> inside the file  -> data or hole
offset >= 600,200  -> past the end     -> read returns nothing , 0 R
```

=================================

## Q11 (question-PDF version)

Original question:

```
11. [4 points] This question uses the i-node of the notes, with 1 KB blocks and 256 pointers
per index block. Ignore the triple indirect pointer.


```
(a) What is the largest file the direct, single indirect and double indirect pointers can
describe together? 


Key idea: 
count how many data blocks each pointer can reach, add them up, then multiply by 1 KB.
as each pointer map to 1 KB size of data block 

```
pointer    data blocks it reaches
direct     12                          (12 pointers in the i-node)
single     256                         (1 index block x 256 pointers)
double     256 x 256 = 65,536          (256 2nd-level blocks x 256 pointers)
           ------
total      12 + 256 + 65,536 = 65,804 blocks
```
so the double is 256 for first [a] matrix , then each map to another [b] 256 matrix


========================

##Q11 (b), question-PDF version

(b) A program writes a 2,000,000-byte file from start to end, with no holes.
How many data blocks and how many index blocks does the file use? 


Key idea: 
with no holes, every file block from 0 up to the last one has a data block. 
So first find the last file block, then count the index blocks needed to reach blocks 0 through that last one.


Step 1: data blocks
```
2,000,000 / 1024 = 1953.125

That means 1,953 full blocks, plus a bit more (0.125 of a block = 128 bytes). 
The extra bit still needs its own block, so you round up:

data blocks = 1,954     (file blocks 0 - 1953)

```

Step 2: walk through the ranges

```
range            file blocks used     index blocks needed
direct  0-11     0 - 11  (12)         0
single  12-267   12 - 267 (256 , all) 1   (the SINGLE block)
double  268+     268 - 1953           ?
```
Step 3: the double part

```
blocks in double range = 1953 - 268 + 1 = 1,686

each 2nd-level block holds 256 -> 1,686 / 256 = 6.59 
-> round up -> 7 second-level blocks

plus the DOUBLE block itself                                      -> 1
double part = 8 index blocks
```

 268 is the first file block of the double range, and it has nothing to do with index boxes:

direct   file blocks 0 - 11      (12 blocks)
single   file blocks 12 - 267    (256 blocks)
double   file blocks 268 - ...   <- 268 = 12 + 256 , the first block after the single range

```
Rule: count = last − first + 1

```

Notice: 
Each level is its own block:

```
DOUBLE block           = 1 block   -> holds all 256 [a] slots
2nd-level blocks       = 1 block for EACH [a] that is used -> holds 256 [b] slots
```

So the count depends on how many different [a] are used:

```
file blocks 268 - 523    -> a = 0 only        -> 1 DOUBLE + 1 2nd-level = 2
file blocks 268 - 1953   -> a = 0 , 1 ... 6   -> 1 DOUBLE + 7 2nd-level = 8
```


Step 4: total

```
single   1
double   1 + 7 = 8
-------------------
index    9
```

=======================

## Q11 (c), question-PDF version


(c) Suppose that file is open. For a 1-byte read at each offset below, show the file block,
the pointer that serves it and the number of disk reads. (2 points)

Offset      File block   Pointer   Reads
8,000
60,000
400,000
1,999,999

---

Key idea: use the same steps as before: 
block, then pointer, then reads. There are no holes this time, 
so every path goes all the way down to a data block. The i-node is in memory, so it's free.

```
direct 1 R   |   single 2 R   |   double 3 R
```

---

Row 1: offset 8,000

```
8000 / 1024 = 7.81  -> file block 7

7 is in 0 - 11      -> direct[7]

read DATA           -> 1 R
```
---

Row 2: offset 60,000

```
  60000 / 1024 = 58.59 , so block 58 
  
  check range , in 12 - 267 , single indirec
  which is          [58 - 12] = single [46]
  
  read SINGLE , read DATA -> 2 R

```

Row 3: offset 400,000
```
400000 / 1024 = 390.63 -> file block 390
390 - 268 = 122  -> a = floor(122 / 256) = 0 , b = 122  -> double[0][122]

read DOUBLE , 2nd-level , DATA -> 3 R
```

Row 4: offset 1,999,999
```
1999999 / 1024 = 1953.1 -> file block 1953

1953 - 268 = 1685 
		-> a = floor(1685 / 256) = 6     (6 x 256 = 1536)
        ->b = 1685 - 1536 = 149          -> double[6][149]
					 
read DOUBLE , 2nd-level , DATA -> 3 R
```