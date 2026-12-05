# COMP 310 final - crib sheet (my gaps only)

The long version is concept_recap_sheet.md. This sheet only keeps what I got wrong or missed.

---

## Exam habits (easy marks I lost)

- Before moving on, re-read the question and tick off every "what / how many / why".
  I missed: the fault counts, in / full / empty, and the idle "-" slots.
- When the question gives choices, use its exact words
  (next instruction / same instruction / nowhere).
- Write one line of WHY with every answer. A bare answer gets at most half marks.
- For traces, write the table plus one short line per change. Don't write long explanations.

---

## Traps (Q1)

- The process asks the kernel for something -> system call.
- A device (timer, disk, network) -> interrupt.
- The process's own instruction goes wrong -> fault, even a write to a read-only page.
- Page on disk -> fault, then the SAME instruction runs again.
- Divide by 0, or a write to a read-only page -> fault, then the process is killed (nowhere).

---

## Zombie and orphan (Q2)

- A child that exited still EXISTS. It is a zombie until the parent calls wait().
- At 2 sec: the parent is asleep and the 3 children are zombies, so 4 processes.
- If the parent exits first, the children become orphans RIGHT THEN, and init adopts them.
  When a child exits later, init reaps it at once, so it never stays a zombie.

---

## MLFQ timing (Q3)

- Slot n runs from time n to time n + 1.
- A job whose last slot is 10 finishes at time 11. If the last slot is 17, it finishes at 18.
- A boost "at 12" happens at the start of slot 12. Slot 11 still uses the old queues.

---

## RMS (Q4)

- The shortest PERIOD has the highest priority. Not the shortest burst.

---

## Clock (Q5)

There is no queue. Only the hand position matters. Keep a "hand" column on paper.

- The hand starts at F1 only for the very first fault.
- After that, each fault starts where the last fault left the hand.
- A hit sets the page's bit to 1. The hand does NOT move.
- Filling an empty frame: the hand does NOT move.
- On a fault, look at the frame under the hand:
  - bit 1: clear it to 0 and move to the next frame.
  - bit 0: evict that page, put the new page there with bit 1,
    and move to the next frame (after F3 comes F1).
- If all bits are 1, the hand clears them all and evicts where it started.
- Before calling a fault, check whether the page is already in a frame.

---

## CAS (Q6)

```
int add(int *balance, int amount) {
    int old = *balance;
    while (compare_and_swap(balance, old, old + amount) != old) {
        old = *balance;
    }
    return old + amount;
}
```
- `balance` is the pointer and `*balance` is the number.
- Return the NEW balance, which is old + amount.

---

## Spin lock and preemption (Q7)

- A preempted lock holder is NOT a deadlock. It will run again.
  The problem is waste: the others spin on their CPUs the whole time.
- The kernel disables preemption while it holds a spin lock,
  so the holder keeps running and releases the lock fast.

---

## Semaphores (Q8)

- A woken thread runs to the end of its code within the same event.
- If it signals on the way, that wakes the next thread too.
  Follow the chain until nobody new wakes up.
- Q8: A's signal(s) wakes B. B runs b1, then signal(t) wakes C, and C runs c1.
  Result: s = 0, t = 0, nobody blocked, done = a1, b1, c1.
- Always state the starting value of a semaphore (for example, s = 0).

---

## Bounded buffer (Q9)

- The semaphores (full, empty) are always safe: each operation is atomic.
- The mutex only protects the ordinary variables: the buffer slot and in / out.
- With no mutex and 2 producers: both write slot 0, so x is lost.
  Then in = 2 and full = 2. The consumer gets y, then garbage from slot 1. It does not block.
- Counting: track empty AND full after every step.
  A wait that takes a count from 0 to -1 means that thread is blocked.

---

## Still to add (after redoing parts B and C)

- Q10 - Q12 file-system formulas
- Q13 - Q18
