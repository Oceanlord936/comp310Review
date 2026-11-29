# Mock final - part B (Q10 - Q18) - my review notes (hand-typed)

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