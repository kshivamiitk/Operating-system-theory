Great. Day 4 is where OS study starts feeling low-level and real.

Till now:

* Day 1: why OS exists
* Day 2: hardware support needed by OS
* Day 3: how machine reaches kernel

Now Day 4 answers:

**how does kernel code actually live in memory and execute at low level?**

This day is about the language boundary of OS:

* C
* assembly
* linker
* memory layout
* stack frames
* calling conventions

If you understand Day 4 well, later topics like context switching, syscalls, and interrupts become much easier.

---

# Day 4 — C, Assembly, Linker, and Memory Layout

## Today’s target

By the end of today, you should deeply understand:

* why OS code uses both C and assembly
* what a function call really means at machine level
* what stack frames are
* what calling conventions are
* what `.text`, `.data`, `.bss`, `.rodata` mean
* what a linker does conceptually
* why a linker script matters in OS
* why exact addresses matter in kernel work

---

# 1. Why OS needs both C and assembly

A beginner often asks:

> If C is powerful, why do we need assembly at all?

Because some things in OS require **direct control over the machine**.

C is excellent for:

* readable kernel logic
* data structures
* process tables
* schedulers
* memory manager logic
* file system logic

But assembly is needed for things like:

* very first boot instructions
* setting stack pointer
* saving/restoring registers in context switches
* trap/interrupt entry stubs
* privileged control-register operations
* switching CPU modes in some settings
* exact hardware-level instructions

So the real rule is:

* use **C for structure**
* use **assembly for precise machine control**

---

# 2. Big mental model

You should think of OS code like this:

## C expresses policy and structure

Example:

* how scheduler picks next process
* how process table is represented
* how memory manager decides allocation

## Assembly expresses mechanism at the CPU boundary

Example:

* how registers are saved
* how interrupt entry occurs
* how stack pointer changes
* how control jumps exactly

This distinction is extremely important.

---

# 3. What a compiled C function really becomes

Suppose you write:

```c id="b5dz4y"
int add(int a, int b) {
    return a + b;
}
```

At high level this looks simple.
But underneath, the machine must decide:

* where arguments live
* where return value goes
* how control enters the function
* how control returns
* which registers must be preserved
* whether stack space is needed

That is why function calls are not magic.
They are disciplined machine-level conventions.

---

# 4. Calling convention — the agreement for function calls

A **calling convention** is a rulebook for function calls.

It defines things like:

* where arguments are passed
* where return value is placed
* which registers caller must save
* which registers callee must save
* how stack is used
* how return happens

Without a calling convention, compiled code pieces would not cooperate correctly.

## Why OS people care

Because:

* kernel code must interact with assembly stubs
* interrupts/traps must preserve state correctly
* context switch code depends on register-saving conventions
* ABI mistakes break everything badly

---

# 5. Solved example 1 — Why calling convention matters

Suppose function `f()` expects argument in one register, but caller puts it somewhere else.

Then `f()` reads garbage.

Suppose caller assumes register `R1` is preserved, but callee overwrites it.

Then caller resumes with corrupted state.

## Insight

Correct execution depends not only on instructions, but on shared low-level agreement.

That agreement is the calling convention / ABI discipline.

---

# 6. Stack frame — what happens during a function call

When a function is called, it may need space for:

* local variables
* saved registers
* old frame/base pointer sometimes
* return address
* temporary values

This per-call region is often called the **stack frame**.

So each active function call usually corresponds to a frame on the stack.

If `main()` calls `f()`, and `f()` calls `g()`, then the stack contains nested call information.

---

# 7. Simple C example for stack intuition

```c id="3t45vj"
#include <stdio.h>

int square(int x) {
    int y = x * x;
    return y;
}

int main() {
    int a = 6;
    int b = square(a);
    printf("%d\n", b);
    return 0;
}
```

## Expected output

```text id="o2n5vg"
36
```

## What happens conceptually

When `main()` calls `square(a)`:

* argument `a` is passed according to calling convention
* control jumps to `square`
* a stack frame for `square` may be created
* local variable `y` lives in register and/or stack location
* return value is placed in designated return location
* control goes back to `main`

## Deep point

A function call is a controlled machine-state transition, not a magical language event.

---

# 8. Program counter and return address in calls

When one function calls another, the machine must remember:

* where to continue after the called function finishes

That continuation information is the **return address**.

So a call usually:

* stores return address somewhere safe
* transfers control to callee

A return instruction then uses that saved information to go back.

This is why stack corruption is so dangerous:
it can destroy control flow itself.

---

# 9. Solved example 2 — Why stack corruption is catastrophic

Suppose a buggy function writes beyond a local buffer and overwrites saved control data on the stack.

Then when the function returns, the CPU may jump to a wrong address.

Possible results:

* crash
* undefined behavior
* security exploit

## Insight

The stack is not just for variables.
It is also deeply tied to control flow integrity.

---

# 10. Assembly is the language of exact machine action

Let us see a tiny conceptual assembly flavor.

Suppose high-level code says:

```c id="jlwmhm"
x = x + 1;
```

At machine level, this may become something like:

```asm id="x60uw7"
load x into register
add 1
store back
```

Actual syntax depends on architecture, but the key point is:

high-level code becomes precise register and memory operations.

In OS work, sometimes you need to write or read this level directly.

---

# 11. Tiny assembly-style example

Conceptual pseudo-assembly:

```asm id="2g9w8z"
MOV R1, 5
MOV R2, 7
ADD R1, R2
```

Meaning:

* put 5 in `R1`
* put 7 in `R2`
* add `R2` into `R1`

Now `R1` conceptually holds `12`.

## Expected result

```text id="2subls"
R1 = 12
```

This is not tied to one exact CPU syntax; it is to build intuition.

---

# 12. Why OS developers read assembly even if they mostly write C

Because when debugging low-level problems, you must understand:

* where stack pointer changed
* what registers got clobbered
* how a function prologue/epilogue behaves
* how trap entry saves state
* what instruction actually faulted
* whether compiler-generated code matches your assumptions

So you may write mostly C, but you cannot do deep OS without assembly literacy.

---

# 13. Function prologue and epilogue intuition

A function often has an entry sequence and exit sequence.

### Prologue may do:

* save old frame pointer
* establish new frame
* reserve stack space
* save needed registers

### Epilogue may do:

* restore saved registers
* release stack space
* restore frame pointer
* return

Not every function does all of this exactly, but conceptually this is the pattern.

---

# 14. Solved example 3 — Why OS interrupt entry resembles forced function entry

An interrupt is not a normal function call, but there is a similarity:

* some state must be saved
* control transfers somewhere else
* later state is restored
* execution resumes

This is why understanding function-call mechanics helps later with:

* interrupt handling
* syscall stubs
* context switches

## Insight

Ordinary call mechanics are like a gentle version of control transfer; interrupts are the more forceful hardware-driven version.

---

# 15. Object files, linker, and executable intuition

When you compile C code, it does not instantly become a final executable in one conceptual step.

Roughly:

1. source files are compiled into object files
2. linker combines object files
3. references between functions/data are resolved
4. final executable/kernel image is produced

So the linker is the stage that combines separately compiled pieces into one coherent memory layout.

---

# 16. What the linker really does conceptually

The linker helps decide:

* where code and data sections go
* how symbol references are resolved
* what the final entry point is
* what addresses different functions/data will have

If one file calls `print()` and another file defines `print()`, the linker helps connect them.

## Why OS people care more than normal programmers

In normal applications, you often do not care exactly where sections are placed.

In OS/kernel work, you often care a lot.

Because:

* bootloader may jump to specific location
* early code expects specific layout
* memory regions must be controlled precisely
* linker script may define kernel memory map structure

---

# 17. Sections — how compiled program content is organized

The important sections you must know:

## `.text`

Executable machine code.

This is the code section.

---

## `.data`

Initialized global/static variables.

Example:

```c id="j3zvxk"
int x = 5;
```

This belongs conceptually in `.data`.

---

## `.bss`

Uninitialized global/static variables.

Example:

```c id="82k0fj"
int count;
```

This is conceptually in `.bss`, and expected to start as zero.

---

## `.rodata`

Read-only data.

Example:

* string literals
* const read-only tables

Example:

```c id="6wuv62"
const char *msg = "Hello";
```

The string literal is usually associated with read-only storage.

---

# 18. Solved example 4 — Classifying variables by section

Consider:

```c id="uixmng"
int globalInit = 10;
int globalUninit;
const char *msg = "OS";
```

### Where do they conceptually go?

* `globalInit` -> `.data`
* `globalUninit` -> `.bss`
* string literal `"OS"` -> `.rodata`

## Insight

Memory layout is not random. Different categories of data live in different sections for good reason.

---

# 19. Code example — globals and locals

```c id="rd2tva"
#include <stdio.h>

int g1 = 7;
int g2;

int main() {
    int local = 3;
    printf("%d %d %d\n", g1, g2, local);
    return 0;
}
```

## Expected output

```text id="g7w1q9"
7 0 3
```

## What this teaches

* `g1` is initialized global -> `.data`
* `g2` is uninitialized global -> `.bss`, starts as 0
* `local` is local variable -> typically stack-based at runtime

This is a very important distinction.

---

# 20. Why `.bss` exists separately

A natural question:

> Why not just store uninitialized globals as explicit zero bytes in the binary?

Because that would waste space.

Instead, the binary can simply record:

* this region should exist
* it should be zero-initialized at runtime/load time

That is more efficient.

This is why `.bss` is conceptually powerful.

---

# 21. Memory layout of a running program

At a high level, a process memory layout often includes ideas like:

* code region
* read-only data
* global/static data
* heap
* stack

For a kernel, there is also careful placement of its own image and kernel memory regions.

A simplified picture:

```text id="7ax91b"
High addresses
-----------------
Stack
-----------------
Heap
-----------------
Data / BSS
-----------------
Read-only data
-----------------
Text (code)
-----------------
Low addresses
```

Exact layout varies by system, but the abstraction matters.

---

# 22. Heap vs stack vs globals

You must keep these clean.

## Stack

Used for function calls, local variables, control-flow support.

## Heap

Used for dynamic allocation.

## Globals/statics

Exist for whole program lifetime, live in data-oriented sections.

### Example

```c id="v5gity"
#include <stdlib.h>

int globalVar = 10;

int main() {
    int localVar = 20;
    int *p = (int *)malloc(sizeof(int));
    *p = 30;
    return 0;
}
```

Conceptually:

* `globalVar` -> `.data`
* `localVar` -> stack
* `*p` allocated object -> heap

---

# 23. Expected behavior of previous code

No printed output unless you add `printf`, but conceptually the three storage classes differ:

```text id="2qeg65"
globalVar -> data section
localVar -> stack
malloc object -> heap
```

This distinction matters enormously in OS and systems programming.

---

# 24. Linker script — why it matters in OS

A **linker script** gives fine-grained instructions about how sections should be placed in memory.

For ordinary app programming, this is often hidden from you.

For OS development, linker scripts matter because you may need to specify:

* kernel load address
* section ordering
* alignment rules
* entry symbol
* memory-region placement

This is crucial because the kernel is not just “some program.”
It is part of the system’s low-level memory architecture.

---

# 25. Solved example 5 — Why wrong placement breaks boot

Suppose your bootloader loads kernel expecting entry code at a certain address, but the linked kernel image places things differently.

Then:

* bootloader jumps wrong
* garbage code executes
* machine hangs or crashes

## Insight

In kernel work, address discipline is correctness, not convenience.

---

# 26. Why exact addresses matter more in OS than normal apps

In normal user-space programs:

* loader
* runtime
* OS abstractions

hide much of the placement pain.

In kernel/boot code:

* you may be the loader
* you may be defining layout yourself
* hardware expects precise state
* certain tables/register values depend on exact addresses

So low-level systems work cares deeply about placement and alignment.

---

# 27. Code example — local variable lifetime intuition

```c id="wrti53"
#include <stdio.h>

int *badPointer() {
    int x = 42;
    return &x;
}

int main() {
    int *p = badPointer();
    printf("%d\n", *p);
    return 0;
}
```

## Expected result

This is **undefined behavior**. You may get:

```text id="utxxfa"
some garbage value
```

or even a crash.

## Why?

Because `x` is a local stack variable.
After `badPointer()` returns, its stack frame is gone.

## OS lesson

Stack memory is tied to call lifetime.
You must respect storage lifetime, especially in low-level code.

---

# 28. Solved example 6 — Why local variables cannot outlive the function

If function-local storage stayed valid forever automatically, stack usage would become impossible to manage efficiently.

Instead, stack frames are temporary.
This is what makes calls fast and structured.

But it also means returning addresses of locals is wrong.

## Insight

Understanding lifetime is part of understanding memory layout.

---

# 29. Code example — string literal and read-only intuition

```c id="0445y1"
#include <stdio.h>

int main() {
    const char *msg = "Kernel";
    printf("%s\n", msg);
    return 0;
}
```

## Expected output

```text id="9frvud"
Kernel
```

## What this teaches

The string literal is usually in read-only storage.
Your pointer points to that stored string data.

This matters because not all memory should be writable.

---

# 30. What “symbol resolution” means

Suppose file A says:

```c id="yzda4q"
extern void print();
```

and file B defines:

```c id="m3mrhf"
void print() {
}
```

The compiler may compile each separately, but later the linker must connect the reference in file A to the definition in file B.

That is symbol resolution.

## Why this matters in kernels

Large kernels are multi-file, modular, architecture-specific.
Without clear symbol resolution and layout, nothing coherent would emerge.

---

# 31. Solved example 7 — Why separate compilation is powerful

If every change required recompiling the entire kernel from scratch conceptually as one giant raw text unit, development would be painful.

Separate compilation allows modularity.
The linker later unifies modules.

## Insight

The linker is what turns modular code into one executable memory reality.

---

# 32. How this connects to later OS topics

Day 4 is not isolated. It directly supports:

## Context switching

You must know registers, stack, and calling discipline.

## Syscalls

You must know C/assembly boundary and entry conventions.

## Interrupts

You must know exact saved state and low-level entry stubs.

## Virtual memory

You must understand sections and memory layout.

## Boot

You must understand entry point and linked placement.

So Day 4 is one of the structural pillars of OS learning.

---

# 33. One important compiler insight

Compilers are powerful, but OS developers must never blindly assume what the compiler did.

Why?

Because at low level, details matter:

* register allocation
* stack layout
* inlining
* reordering
* volatile accesses
* calling behavior

This is why kernel developers are careful with:

* calling conventions
* inline assembly
* `volatile` in device contexts when appropriate
* exact layout assumptions

You do not need all details today, but you must respect the principle:
**low-level code demands precision about what the machine really does.**

---

# 34. Mini worked flow — from C source to running kernel code

Let us connect all of Day 4.

Suppose you write:

```c id="ell6vv"
void kernel_main() {
    while (1) {
    }
}
```

What happens conceptually?

1. compiler turns this into machine code
2. object file is produced
3. linker places code into final kernel image
4. entry/setup code eventually transfers control to it
5. CPU executes instructions at placed addresses
6. stack/calling behavior follows machine conventions

So even one small function lives inside a whole compilation-linking-memory-placement story.

---

# 35. Day 4 compact summary

Today’s deepest message is:

> OS code works because high-level structure written in C is translated into exact machine actions, organized by calling conventions and stack discipline, and then placed into precise memory regions by the linker according to a deliberate layout.

That is the essence of Day 4.

---

# 36. Day 4 mini self-test with answers

## Q1. Why does OS code need assembly?

Because some low-level machine operations such as boot entry, register control, interrupt entry, and context save/restore require exact CPU-level instructions not conveniently expressible in plain C alone.

## Q2. What is a calling convention?

A rulebook describing how function calls pass arguments, return values, and preserve machine state.

## Q3. What is a stack frame?

The per-function-call region of stack state that helps manage locals, saved state, and return control.

## Q4. What is the difference between `.data` and `.bss`?

`.data` holds initialized global/static variables; `.bss` holds uninitialized global/static variables that are expected to start as zero.

## Q5. Why does the linker matter more in OS work?

Because kernel memory layout, entry point, section placement, and exact addresses often matter directly for correctness.

---

# 37. Your Day 4 questions

Answer these and send them later.

## Question 1

Why is C alone not enough for serious OS development?

## Question 2

What exactly is the purpose of a calling convention?

## Question 3

Why are local variables conceptually different from global variables in memory layout?

## Question 4

Why can returning the address of a local variable be dangerous?

## Question 5

Why is the linker especially important in bootable kernel development?

---

# 38. Small written exercise for you

Write in 8–12 lines:

**“How does a C function call become a machine-level event?”**

Use your own words and mention:

* arguments
* control transfer
* stack
* return

---

# 39. Revision checklist for tonight

By the end of Day 4, you should be able to clearly explain:

* why C and assembly are both needed
* what a calling convention is
* what a stack frame is
* what return address means
* what `.text`, `.data`, `.bss`, `.rodata` are
* stack vs heap vs globals
* what linker does
* why linker script matters in OS
* why exact addresses matter in kernel work

---

# 40. Tiny preview of Day 5

Day 5 will be:

**Processes — the central abstraction**

We’ll cover:

* what a process really is
* program vs process
* process state
* PCB
* process lifecycle
* parent-child relation
* why process is one of the greatest abstractions in OS

Again with solved examples, code, outputs, and questions.

Say **“go day 5”** and we continue.
