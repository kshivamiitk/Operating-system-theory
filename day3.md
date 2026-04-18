Excellent. Day 3 is one of the most beautiful parts of OS.

Until now we discussed:

* what an OS is
* what hardware support it needs

Now we answer:

**how does the machine actually start running the OS?**

---

# Day 3 — Boot process and kernel entry

## Today’s target

By the end of today, you should deeply understand:

* what happens when power is turned on
* what firmware does
* what a bootloader does
* how the kernel image gets loaded
* why early boot is special
* when stack/memory setup begins
* how control finally reaches kernel code
* what `kernel_main()` conceptually means

This day is about the transition:

**dead machine -> executing kernel**

---

# 1. Start with the big question

When a computer is powered on, RAM does not magically know your OS.
The CPU does not magically know where Linux or Windows is stored.

So the real question is:

> after power-on, how does the CPU know what instruction to execute first?

This is where boot begins.

---

# 2. The first principle of booting

A CPU always begins from a predefined reset state.

That means hardware designers decide:

* initial register state
* initial mode/state
* a fixed starting address or reset vector

So after reset, the CPU starts executing from a known place.

But that place is not usually your full kernel.
It is usually firmware code.

---

# 3. Firmware — the machine’s first software

Firmware is low-level software stored in non-volatile memory on the machine.

Historically:

* BIOS

Modern systems:

* UEFI

You do not need every historical detail now. What matters is the role.

## Firmware does early machine bring-up

It helps with things like:

* basic hardware initialization
* memory discovery
* device discovery at a basic level
* locating something bootable
* loading or handing control to a bootloader

So firmware is the first software bridge between raw hardware and the OS.

---

# 4. Bootloader — the loader of the real OS

The bootloader is a small program whose job is to load the kernel and hand over control.

Examples in real systems:

* GRUB
* systemd-boot
* Windows boot manager
* simpler custom loaders in hobby OS work

The bootloader is needed because kernels are larger and more complex than what firmware usually wants to load directly in the simplest way.

## Main role of bootloader

A bootloader typically:

* locates the kernel image
* loads it into memory
* may load an initramfs/initrd
* may pass boot parameters
* may switch machine state as needed
* finally jumps to kernel entry point

---

# 5. One simple boot chain

Conceptually, the path is:

1. power on
2. CPU reset state
3. firmware starts
4. firmware finds bootable target
5. bootloader runs
6. bootloader loads kernel into RAM
7. bootloader transfers control to kernel entry
8. kernel performs early initialization
9. kernel reaches main initialization logic

This is the skeleton you must remember.

---

# 6. Why boot is staged

A beginner might ask:

> why not just directly load the full kernel first thing?

Because at power-on, the machine is in a primitive state.

Many things are not fully ready yet:

* memory environment may be limited
* storage access may require setup
* CPU mode may need configuring
* display/output may be minimal
* kernel image may need parsing/loading

So boot is staged because complexity must be introduced gradually.

---

# 7. Solved example 1 — Why firmware alone is not enough

Suppose the OS kernel is stored deep inside a file system on disk.

Can the CPU just directly fetch it immediately after reset?

No.

Why?

Because the machine first needs some code that knows how to:

* talk to the storage device
* find bootable data
* interpret enough structure to locate the kernel
* place it into RAM

That early code is firmware plus bootloader logic.

## Insight

Boot exists because the machine needs a chain of increasingly capable software.

---

# 8. Kernel image — what is being loaded?

The kernel is not just “source code.”
It is a compiled binary image arranged so it can be loaded into memory and executed.

Depending on system and architecture, the kernel image may include:

* executable code
* initialized data
* uninitialized data expectations
* entry point information
* compressed/uncompressed format
* architecture-specific headers

The bootloader must place this image appropriately into memory.

---

# 9. Entry point — where the kernel begins

The kernel image has an entry point: the first instruction address where kernel execution should begin after loading.

This entry point is not usually your nice high-level C function yet.

Often the first kernel code is:

* very low-level
* architecture-specific
* partly in assembly
* responsible for setting up the environment for later C code

This is because C assumes some machine setup already exists, especially stack behavior and environment assumptions.

---

# 10. Why early kernel code often starts in assembly

At the very beginning, the kernel cannot assume much.

Maybe it still needs to set up:

* stack pointer
* segment/state registers depending on architecture
* page tables later
* interrupt tables later
* zeroing certain memory regions
* copying data sections if needed

High-level C code usually needs some runtime assumptions.
So assembly is often used first to create a safe landing zone.

---

# 11. The concept of `kernel_main()`

In teaching OS discussions, people often say:

* boot code runs
* then we reach `kernel_main()`

This is conceptual shorthand.

What it means is:

> after low-level machine setup, control reaches the main kernel initialization routine written in C or another systems language.

So `kernel_main()` is not magic.
It is the moment the kernel says:

“Now enough of the fragile early setup is done. I can begin structured initialization.”

---

# 12. Early boot is a strange world

Normal programs assume a lot:

* stack exists
* memory allocator exists
* standard library exists
* OS services exist

But early kernel boot has almost none of these.

So early boot code often cannot rely on:

* normal dynamic allocation
* full device drivers
* normal file APIs
* full interrupt handling
* user processes
* scheduler

This makes boot code very special and fragile.

---

# 13. Solved example 2 — Why stack setup matters

Suppose bootloader jumps into kernel code, but the stack pointer is not initialized properly.

Then what happens if the kernel tries to:

* call a function
* store local variables
* save return address

That becomes unsafe or impossible.

So one of the earliest requirements is:

**set up a valid stack**

## Insight

You cannot write structured kernel code until the execution environment is minimally sane.

---

# 14. Memory sections and early initialization

Recall from Day 2 and earlier ideas that compiled programs often have sections like:

* `.text` — code
* `.data` — initialized globals/statics
* `.bss` — uninitialized globals/statics
* `.rodata` — read-only data

The kernel image also follows these ideas.

Early boot must ensure the expected memory state is correct.

A classic example is `.bss`.

`.bss` variables are expected to start as zero.

So some early initialization often ensures that memory region is zeroed properly.

---

# 15. Solved example 3 — Why `.bss` matters

Suppose you have:

```c id="8kq9ov"
int bootFlag;
```

Since it is a global uninitialized variable, you expect it to begin as `0`.

If the boot environment does not correctly establish that expectation, kernel logic may behave unpredictably.

## Insight

Even “simple language assumptions” depend on early boot correctness.

---

# 16. The bootloader-kernel contract

The bootloader and kernel must agree on certain things.

Examples:

* where kernel is loaded
* where control is transferred
* what machine mode/state is expected
* what information is passed to kernel
* memory map or boot parameters format

This is a contract.

If the bootloader gives the kernel the wrong environment, the kernel may crash immediately.

---

# 17. What information may be passed to the kernel?

A bootloader may pass boot information such as:

* memory map
* kernel command line arguments
* initrd/initramfs location
* framebuffer/display info
* boot device information
* architecture/platform metadata

Why does the kernel need this?

Because it needs to know the world it is starting in.

Example:

* how much RAM exists?
* which memory is usable?
* where are reserved regions?
* what extra boot modules were loaded?

---

# 18. Solved example 4 — Why memory map matters

Suppose the machine has 8 GB RAM physically, but some regions are reserved for firmware or devices.

If the kernel naively assumes all memory is freely usable, it may overwrite reserved regions and crash the system.

So the kernel needs a usable memory map early.

## Insight

Memory management starts before virtual memory sophistication.
It starts with simply knowing which physical memory is safe.

---

# 19. Early console output — why “print something” is a big milestone

In hobby OS development, one of the earliest exciting milestones is:

**print text from the kernel**

Why is that such a big deal?

Because it proves many things at once:

* control reached your kernel
* code is actually executing
* basic hardware output path works
* debugging is now much easier

A blank screen means you know very little.
A printed message means boot has crossed a real threshold.

---

# 20. Code example 1 — Conceptual early kernel

This is not a full real bootable kernel by itself, but conceptually:

```c id="p9xvwo"
void kernel_main() {
    while (1) {
        // Kernel is alive
    }
}
```

## Expected visible output

No visible output by itself.

## What this teaches

If execution reaches this function and loops forever, the kernel is “running” in a minimal sense.

But because there is no output, you cannot easily confirm that from outside.

That is why printing is so important early.

---

# 21. Code example 2 — Conceptual early output

Again, conceptual:

```c id="hqnqjw"
void print(const char *msg);

void kernel_main() {
    print("Kernel booted successfully\n");
    while (1) {
    }
}
```

## Expected output

```text id="lofj8r"
Kernel booted successfully
```

## What this teaches

This is the classic first victory in OS building:

* boot succeeded
* entry point worked
* enough environment exists to run meaningful code

---

# 22. Code example 3 — Boot info passed to kernel

Conceptually:

```c id="kgg2jk"
typedef struct {
    unsigned long memorySize;
} BootInfo;

void kernel_main(BootInfo *info) {
    // pretend print function exists
    // printMemory(info->memorySize);
    while (1) {
    }
}
```

## Expected behavior

No visible output unless you implement printing, but conceptually the kernel now receives machine information from the boot stage.

## Deep point

Kernel startup is not just “jump and pray.”
It often begins with structured information passed from earlier stages.

---

# 23. Tiny pseudo-code for a bootloader

Conceptually:

```c id="prgwhw"
load_kernel_from_disk_into_memory();
prepare_boot_info();
set_initial_machine_state();
jump_to_kernel_entry();
```

## What this teaches

The bootloader’s essence is simple in concept:

* load
* prepare
* transfer control

The hard part is low-level machine details.

---

# 24. Tiny pseudo-code for early kernel entry

Conceptually:

```c id="xxq9qq"
start:
    setup_stack();
    clear_bss();
    setup_basic_cpu_state();
    call kernel_main();
```

## What this teaches

Before “normal kernel logic,” there is a fragile preparation phase.

---

# 25. A full conceptual boot narrative

Let us now walk the full story slowly.

## Step 1 — Power on

Hardware resets. CPU enters predefined reset state.

## Step 2 — Firmware begins

Firmware code executes from a known location in non-volatile storage.

## Step 3 — Firmware initializes enough hardware

Just enough to inspect boot devices and continue the startup process.

## Step 4 — Firmware selects or loads boot target

It finds a bootable medium or boot manager.

## Step 5 — Bootloader runs

The bootloader is now the active software.

## Step 6 — Bootloader loads kernel image into RAM

Kernel binary is copied/placed into memory.

## Step 7 — Bootloader prepares boot parameters

Memory map, command line, initrd, or other information is prepared.

## Step 8 — Bootloader jumps to kernel entry point

Control leaves the bootloader and enters kernel code.

## Step 9 — Early kernel setup executes

Assembly-level or low-level code sets up stack and essential state.

## Step 10 — Main kernel initialization begins

Now the kernel can initialize subsystems in a more structured way.

This sequence is the backbone of Day 3.

---

# 26. Why booting is fundamentally about trust chains

Boot is also a trust chain.

Each stage depends on the previous one:

* CPU trusts reset vector
* firmware runs first
* firmware chooses bootloader
* bootloader loads kernel
* kernel takes over system

So boot is not just loading.
It is staged authority transfer.

Later, if you study secure boot, this becomes even deeper, but for now the key idea is staged trust and staged capability.

---

# 27. Why the OS cannot “just start” like a normal C program

A normal C program starts because an OS already exists to:

* load it
* create its process
* provide stack
* set arguments
* map memory
* offer syscalls

But the kernel is the OS.

So who performs those services for the kernel?

Answer: the boot chain performs enough of them to get the kernel going.

That is why kernel startup is fundamentally different from ordinary application startup.

---

# 28. Solved example 5 — Why kernel startup is harder than normal program startup

Suppose you write a normal app:

```c id="ay760g"
#include <stdio.h>

int main() {
    printf("Hello\n");
    return 0;
}
```

## Expected output

```text id="4uz6oz"
Hello
```

This works because the OS already exists and supports:

* process creation
* loading
* runtime startup
* I/O services

But the kernel cannot depend on an already-running OS to do those things.

## Insight

The kernel is the thing that later enables such convenience for everyone else.

---

# 29. Linker scripts and boot placement intuition

You do not need full linker-script mastery today, but conceptually:

the kernel must often be laid out carefully in memory.

A linker script helps control:

* where sections go
* what address code expects
* where entry symbol is
* alignment constraints

In OS development, exact placement matters far more than in ordinary application development.

Why?

Because early boot and low-level execution depend on address layout being predictable.

---

# 30. Solved example 6 — Why exact addresses matter

Suppose bootloader jumps to the wrong address.

Then one of these may happen:

* garbage instructions execute
* invalid memory access happens
* machine hangs immediately

So boot is very unforgiving.

In high-level app programming, many address details are abstracted away.
In OS boot, address discipline is essential.

---

# 31. What the kernel usually does after early entry

Once the early environment is stable, the kernel begins larger initialization tasks such as:

* setting up memory management structures
* initializing interrupt handling
* initializing timer support
* setting up device subsystems
* creating first execution contexts
* mounting/initing first filesystem structures
* starting first user-space process eventually

You are not expected to master all of these today.
Today’s focus is only on how the kernel gets the chance to begin.

---

# 32. A good mental split: boot stage vs runtime stage

## Boot stage

Goal: make the machine ready for the kernel.

## Runtime stage

Goal: let the kernel manage the system continuously.

This distinction is important.

Boot is special, one-time, fragile, staged.
Runtime is the ongoing OS life after initialization.

---

# 33. Day 3 compact summary

The key message of today is:

> The kernel does not appear by magic. A staged boot chain moves control from reset hardware to firmware, from firmware to bootloader, and from bootloader to low-level kernel entry, after which the kernel creates its own usable execution environment.

That is a strong Day 3 definition.

---

# 34. Day 3 mini self-test with answers

## Q1. Why does the CPU not directly start by running the full kernel?

Because after reset the machine is in a primitive state, so some earlier software must initialize enough hardware and load the kernel into memory.

## Q2. What is the bootloader’s core job?

To load the kernel image into RAM, prepare required boot information, and transfer control to the kernel entry point.

## Q3. Why is early kernel code often written partly in assembly?

Because the environment is not fully established yet, and low-level machine setup like stack initialization must happen before comfortable high-level code can run.

## Q4. Why is printing early boot text such a major milestone?

Because it proves the kernel has been loaded, control has reached it, and basic execution plus output are working.

## Q5. Why does the kernel need a memory map early?

Because not all physical memory is safely usable; some regions may be reserved or special-purpose.

---

# 35. Your Day 3 questions

Answer these and send them to me later.

## Question 1

Why is booting done in stages instead of directly loading the full kernel immediately?

## Question 2

What is the difference between firmware and bootloader?

## Question 3

Why is `kernel_main()` usually not the very first instruction of the kernel?

## Question 4

Why must stack setup happen extremely early?

## Question 5

Why is a memory map one of the most important pieces of boot information?

---

# 36. Small written exercise for you

Write in 8–12 lines:

**“How does control move from power-on hardware to kernel execution?”**

Do not use textbook wording. Write it as a story.

---

# 37. Revision sheet for tonight

By the end of Day 3, you should be able to explain clearly:

* reset state
* firmware role
* bootloader role
* kernel image loading
* entry point
* early assembly setup
* stack initialization
* `.bss` clearing intuition
* boot info / memory map
* transition to `kernel_main()`

---

# 38. One more conceptual example — full toy flow

Here is the whole idea in tiny simplified pseudo-code:

## Firmware side

```c id="bqp4u0"
find_boot_device();
load_bootloader();
jump_to_bootloader();
```

## Bootloader side

```c id="cf0ei8"
load_kernel();
prepare_boot_info();
jump_to_kernel_entry();
```

## Kernel early entry side

```c id="d7w1bm"
setup_stack();
clear_bss();
kernel_main();
```

## Kernel main side

```c id="m6wmmc"
initialize_memory();
initialize_interrupts();
initialize_scheduler_later();
while (1) {
}
```

This is not production code, but it is an excellent mental model.

---

# 39. Tiny preview of Day 4

Day 4 will be:

**C, assembly, linker, and memory layout for OS people**

We’ll cover:

* why OS needs both C and assembly
* function calls at machine level
* stack frames
* calling conventions
* kernel sections
* linker script intuition
* why addresses and layout matter so much

Again with solved examples, code, expected outputs, and questions.

If you want, we can go straight to **Day 4** now.
