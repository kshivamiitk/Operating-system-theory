Excellent. Now we do **Day 2** properly.

Yesterday you learned **what** an OS is.
Today you learn the machine on top of which the OS stands.

Without Day 2, OS becomes memorization.
With Day 2, OS starts becoming mechanical and real.

---

# Day 2 — Computer architecture for OS people

## Today’s target

By the end of today, you should deeply understand:

* how a CPU actually runs a program
* what registers are
* what the program counter does
* what the stack does
* what privilege means in hardware
* what interrupts, exceptions, and traps are
* why a timer is essential for an OS
* why the OS needs the MMU
* what page tables and TLB are at a high but correct level
* how devices talk to the CPU

Today is not “full computer architecture.”
Today is only the architecture that an OS must know.

---

# 1. The core execution model of a CPU

At the simplest level, the CPU repeatedly does this:

1. fetch instruction from memory
2. decode it
3. execute it
4. update machine state
5. move to next instruction

That machine state includes:

* registers
* program counter
* stack pointer
* flags/status bits
* mode bit / privilege state

So when you say “a program is running,” what that really means is:

> the CPU’s current machine state corresponds to that program, and instructions belonging to that program are being executed.

This is the first deep idea:

A running program is not magic.
It is a specific evolving machine state.

---

# 2. Registers — the CPU’s immediate working memory

Registers are tiny, very fast storage locations inside the CPU.

Examples of what registers hold:

* current data values
* addresses
* loop counters
* function arguments
* return values
* stack pointer
* next instruction location

You can think of registers as the CPU’s active workspace.

If RAM is like a library, registers are like the few pages open on your desk right now.

## Why OS people care about registers

Because when the OS switches from one process to another, it must save and restore enough machine state, and registers are a major part of that.

If registers are not restored correctly, the resumed process becomes nonsense.

---

# 3. Program Counter — the “where am I?” register

The **program counter** holds the address of the next instruction to execute.

This is critical.

If you pause a running program and later resume it, you must know:

* what values were in registers
* where execution should continue

That “where execution should continue” is the program counter.

## Deep intuition

A process is not only data.
It is also a point in control flow.

So the program counter captures the current place in the instruction stream.

---

# 4. Stack and stack pointer

The stack is a region of memory used for:

* function calls
* return addresses
* local variables
* saved registers
* temporary control information

The **stack pointer** register points to the current top of the stack.

## Why function calls need the stack

Suppose `main()` calls `f()`, and `f()` calls `g()`.

The machine must remember:

* where to return after `g`
* where to return after `f`
* local variables of each call
* possibly saved register values

That is what the stack helps manage.

## Why OS people care

Because:

* each thread needs its own stack
* kernel entry often uses a kernel stack
* interrupts and context switches interact with stack state
* corrupted stack means broken control flow

---

# 5. Tiny solved example — function calls and stack intuition

Consider this C code:

```c
#include <stdio.h>

int square(int x) {
    int y = x * x;
    return y;
}

int main() {
    int a = 5;
    int b = square(a);
    printf("%d\n", b);
    return 0;
}
```

## Expected output

```text
25
```

## What happens conceptually

When `main` calls `square(a)`:

* current execution point in `main` must be remembered
* control jumps to `square`
* `square` gets its own local variable `y`
* when `square` finishes, control returns to the saved place in `main`

The stack helps hold that call history.

## Deep OS insight

A running thread is heavily tied to:

* program counter
* stack pointer
* register contents

That is why context switching must preserve all this correctly.

---

# 6. Privilege levels — hardware-enforced authority

Now we come to one of the most important hardware ideas in OS.

The CPU distinguishes between more privileged and less privileged execution.

For your current level, hold this simple model:

* **user mode** = restricted
* **kernel mode** = privileged

User code cannot freely perform dangerous machine operations.

Examples of privileged actions:

* changing page tables
* disabling interrupts
* configuring hardware controllers
* executing certain control instructions

This is not just an OS rule.
This is enforced by the CPU.

That is a huge point.

## Why this matters

If user programs could do everything, one app could:

* corrupt memory mappings
* block the whole machine
* snoop on other processes
* reprogram devices
* destroy isolation

So the hardware gives the OS a protected domain.

---

# 7. Solved example — why privilege is necessary

Suppose a normal user program could disable interrupts.

Then it could do this:

1. disable interrupts
2. enter infinite loop

Now timer interrupts never arrive.

If timer interrupts never arrive:

* scheduler cannot preempt it
* CPU never gets reclaimed by the OS
* one program effectively captures the machine

So privileged operations must be restricted.

This is why user mode exists.

---

# 8. Interrupts, exceptions, and traps

These three are often confused. We will separate them carefully.

---

## Interrupt

An **interrupt** is usually an asynchronous event coming from outside the current instruction stream.

Examples:

* timer fires
* keyboard input arrives
* disk operation completes
* network card receives packet

Asynchronous means it is not caused by the current instruction in a direct logical sense. It arrives from outside.

---

## Exception

An **exception** is a synchronous event caused by the current instruction.

Examples:

* divide by zero
* invalid memory access
* illegal instruction
* page fault

Synchronous means it happens because of what the CPU is executing right now.

---

## Trap

A **trap** is an intentional exception-like transfer into the kernel, often used for system calls.

That means:

* user program deliberately executes a special instruction
* CPU switches to kernel mode
* control goes to a kernel handler

So a syscall is often implemented using a trap mechanism.

---

# 9. One clean way to remember them

Use this:

* **interrupt** = external event
* **exception** = current instruction caused a fault/event
* **trap** = deliberate controlled transfer to kernel

This distinction matters a lot in OS.

---

# 10. What does the CPU do on an interrupt or exception?

Conceptually, when an interrupt/exception happens, the CPU does something like this:

1. save enough current execution state
2. switch to privileged mode if needed
3. jump to a predefined handler address
4. let the OS handler run
5. later restore state and return

That means control is forcibly redirected into the kernel.

## Deep point

The OS does not constantly poll for everything in the dumbest way.
Hardware can actively notify the CPU through interrupts.

This is what makes modern systems responsive and efficient.

---

# 11. Solved example — timer interrupt

Suppose process P1 is running forever in a loop.

Without timer interrupts, the OS would struggle to stop it unless P1 voluntarily yielded.

With timer interrupts:

* hardware timer fires after a short interval
* CPU jumps to kernel
* kernel sees current process has used its slice
* scheduler may choose another process

So the timer is what lets the OS take CPU control back.

This is one of the deepest mechanisms in all of OS.

---

# 12. Tiny pseudo-code example — interrupt idea

```c
while (1) {
    execute_user_instruction();
    if (interrupt_or_exception_occurs()) {
        save_cpu_state();
        switch_to_kernel_mode();
        run_handler();
        restore_cpu_state();
        return_to_previous_context();
    }
}
```

This is simplified, but mentally useful.

---

# 13. Code example — divide by zero

```c
#include <stdio.h>

int main() {
    int a = 10;
    int b = 0;
    int c = a / b;
    printf("%d\n", c);
    return 0;
}
```

## Expected result

In practice, this does **not** give a meaningful numeric output.
It typically causes a runtime fault, often something like:

```text
Floating point exception
```

or a crash/termination behavior depending on system/compiler/runtime details.

## What this teaches

The current instruction caused an illegal arithmetic condition.

That is synchronous.
So this is exception-type behavior, not an interrupt.

---

# 14. Code example — segmentation fault intuition

```c
#include <stdio.h>

int main() {
    int *p = NULL;
    *p = 42;
    return 0;
}
```

## Expected result

Typically:

```text
Segmentation fault
```

or equivalent process termination.

## What this teaches

The CPU tried to access invalid memory according to the current memory mapping/protection rules.

This is again synchronous with the instruction.
So this is exception-style behavior.

---

# 15. Trap example — system call

```c
#include <unistd.h>

int main() {
    write(1, "OS\n", 3);
    return 0;
}
```

## Expected output

```text
OS
```

## What is really happening

Your program is in user mode.
To perform output, it requests kernel service.

So eventually the machine performs a controlled entry into kernel mode, the kernel validates and handles it, then returns.

That is trap/syscall style behavior.

---

# 16. Why the timer is non-negotiable

A beginner often thinks the scheduler is just “software choosing next process.”

That is incomplete.

The scheduler needs a way to regain control.

If the CPU is currently running user code, how does the kernel get back in?

The timer answers that.

### Without timer interrupts

Preemption is hard or impossible.

### With timer interrupts

The OS can periodically interrupt user execution and decide whether to continue or switch.

So the timer is what makes CPU sharing real.

---

# 17. MMU — Memory Management Unit

Now we reach the second giant hardware pillar after privilege.

The **MMU** is hardware that helps translate memory addresses and enforce protection.

A user program thinks in terms of **virtual addresses**.

But physical memory is the actual RAM hardware.

The MMU helps map:

* virtual address -> physical address

while also enforcing rules such as:

* this page is readable
* this page is writable
* this page is kernel-only
* this address is invalid

## Why the OS needs the MMU

Without it:

* process isolation becomes extremely weak or cumbersome
* virtual memory becomes difficult
* each process cannot have its own clean address space illusion

The MMU is what lets the OS turn memory into a protected, virtualized abstraction.

---

# 18. Page tables — the OS’s mapping data structure

The OS stores memory mapping information in structures called **page tables**.

Very roughly, a page table says:

* virtual page X maps to physical frame Y
* permissions are these
* present/not present bit is this

So when a process accesses memory, the MMU uses the relevant mapping information to find the correct physical location and check legality.

## Deep point

The OS defines the mapping policy.
The MMU enforces it during execution.

That OS-hardware partnership is crucial.

---

# 19. TLB — why translation must be fast

If every memory access required a full slow page-table walk in memory, that would be expensive.

So CPUs keep a small fast cache of recent translations called the **TLB**.

Think of the TLB as:

* recent virtual-to-physical mappings
* cached in fast hardware
* used to avoid repeated translation overhead

## Why OS people care

Because:

* context switches may affect address mappings
* TLB contents matter for performance
* virtual memory is not free; it depends on hardware acceleration

---

# 20. Solved example — virtual memory intuition

Suppose two processes both use virtual address `0x1000`.

Does that mean they access the same RAM location?

No.

Why not?

Because the MMU translates addresses according to the currently active page table.

So:

* process A’s `0x1000` may map to physical frame 9
* process B’s `0x1000` may map to physical frame 27

Same virtual address, different physical reality.

This is one of the most beautiful ideas in OS.

---

# 21. Device controllers and I/O

Hardware devices are not just magical black boxes.

A device usually has a controller/interface through which the CPU or OS communicates.

Examples:

* disk controller
* keyboard controller
* network card controller
* display adapter

The OS typically interacts with devices through drivers.

A driver knows how to speak to that device or device class.

## Why architecture matters here

The CPU needs standardized ways to notice device events and transfer data.

That is where:

* interrupts
* memory-mapped I/O
* DMA

become important.

---

# 22. Memory-mapped I/O intuition

Sometimes device registers are exposed at specific memory addresses.

That means reading/writing certain addresses is actually talking to a device, not ordinary RAM.

This is called **memory-mapped I/O**.

So a write to some address might mean:

* not “store into RAM”
* but “tell device to do something”

That is why low-level systems code must know exactly what an address represents.

---

# 23. DMA — Direct Memory Access

Suppose a disk needs to transfer a large block of data into RAM.

One way is for the CPU to move every byte itself.

That is wasteful.

With **DMA**, the device controller can transfer data directly between device and memory, with less CPU micromanagement.

The CPU may:

1. set up the transfer
2. let the device/DMA engine perform it
3. receive interrupt on completion

## Why this matters

DMA improves efficiency and frees CPU time.

This becomes very important for high-speed I/O.

---

# 24. Solved example — keyboard interrupt

You press a key.

What happens conceptually?

1. keyboard hardware detects event
2. controller signals CPU via interrupt
3. CPU enters kernel handler
4. kernel reads device/controller state
5. OS places character/event into input buffer
6. waiting program later receives input

## Insight

Input is not just “the program somehow gets a character.”

It is hardware -> interrupt -> kernel -> buffer -> program.

---

# 25. Solved example — disk read with interrupt

Program wants to read a file block.

Conceptually:

1. program issues read request
2. kernel tells disk controller what block is needed
3. CPU runs other work instead of waiting stupidly
4. disk completes operation
5. controller raises interrupt
6. kernel handles completion
7. blocked process becomes ready again

This is much better than tight waiting loops.

---

# 26. Code example — stack behavior intuition

```c
#include <stdio.h>

void f(int x) {
    int y = x + 1;
    printf("x = %d, y = %d\n", x, y);
}

int main() {
    f(10);
    return 0;
}
```

## Expected output

```text
x = 10, y = 11
```

## What this teaches

When `f` runs:

* parameter `x`
* local variable `y`
* return information

must all be managed somewhere.

That “somewhere” is strongly tied to the stack.

---

# 27. Code example — infinite loop and need for preemption

```c
#include <stdio.h>

int main() {
    while (1) {
    }
    return 0;
}
```

## Expected visible output

Nothing.

## What this teaches

This program never voluntarily gives up control.

Yet your OS can still remain usable because the hardware timer interrupts it and the kernel regains control.

That is why preemption is a hardware-assisted OS feature, not just a polite agreement.

---

# 28. One full control-flow story

Let me now connect everything into one story.

Suppose a user process is running.

### Step 1

CPU executes user instructions.
Program counter advances. Registers change. Stack changes.

### Step 2

Timer fires.

This is an interrupt.

### Step 3

CPU automatically saves enough current state, switches privilege, and jumps to kernel handler.

### Step 4

Kernel interrupt handler runs.

It may:

* update accounting
* check whether time slice expired
* invoke scheduler

### Step 5

Scheduler may decide to run another process.

Then the OS saves current process state and restores another process’s saved state.

### Step 6

Return-from-interrupt happens.

CPU resumes, perhaps in a different process.

That whole chain is the beating heart of OS execution.

---

# 29. Very important distinctions for today

You must keep these clean in your head.

## A. Register vs memory

Register is tiny, fast CPU-local state.
Memory is larger, slower external storage.

## B. Program counter vs stack pointer

Program counter tells where next instruction is.
Stack pointer tells where current stack top is.

## C. Interrupt vs exception

Interrupt is external/asynchronous.
Exception is caused by current instruction.

## D. Trap vs fault

Trap is intentional controlled entry, often syscall-related.
Fault is something wrong/exception-like during execution.

## E. OS policy vs hardware mechanism

OS decides rules.
Hardware enforces many of them efficiently.

---

# 30. Day 2 compact summary

Today’s deepest message is this:

> An OS is possible only because hardware gives it controlled privilege, interrupt-driven reentry, and memory translation/protection support.

Without:

* privilege modes
* interrupts
* timer
* MMU

modern OS design would collapse or become extremely weak.

---

# 31. Day 2 mini self-test with answers

## Q1. Why are registers important in context switching?

Because the current computation depends on register contents. To pause and resume correctly, the OS must preserve the relevant register state.

## Q2. Why is the program counter essential?

Because it identifies where execution should continue. Without it, resuming a process correctly is impossible.

## Q3. Why is a timer interrupt necessary?

Because it lets the OS regain CPU control even if a process never voluntarily yields.

## Q4. What is the MMU’s core role?

To translate virtual addresses to physical addresses and enforce memory protection.

## Q5. Why is the TLB useful?

Because repeated address translation would be too slow otherwise; the TLB caches recent translations.

---

# 32. Your Day 2 questions

Answer these and send them to me.

## Question 1

Why is user mode alone not enough to build a safe multiprogramming system?

## Question 2

What is the exact difference between program counter and stack pointer?

## Question 3

Why is a timer interrupt central to preemptive scheduling?

## Question 4

How can two processes use the same virtual address but still remain isolated?

## Question 5

Why is a divide-by-zero event classified differently from a keyboard press?

---

# 33. Written exercise for today

Write in your own words:

**“How does hardware help the OS stay in control of the machine?”**

Keep it around 8 to 12 lines.

---

# 34. What you should be able to explain tonight

By the end of Day 2, you should be able to explain clearly:

* CPU execution cycle
* register role
* program counter role
* stack and stack pointer role
* privilege separation
* interrupt vs exception vs trap
* why timer matters
* MMU, page table, TLB basics
* device interrupt flow
* why OS relies on hardware support

---

# 35. Tiny preview of Day 3

Day 3 will be:

**boot process and kernel entry**

We’ll cover:

* what happens from power-on
* firmware
* bootloader
* kernel loading
* early memory setup
* how execution reaches `kernel_main`
* why boot is one of the most magical parts of OS

and again I’ll include solved examples, code, expected outputs, and questions.

Send me your Day 2 answers, or say “go Day 3” and we continue.
