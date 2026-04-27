# Cortex-M3 Startup Mental Model


**What happens the moment you power on a Cortex-M3**

The CPU does two hardware-automatic things before executing a single instruction:

```
1. Reads address 0x00000000 → loads it into SP (stack pointer)
2. Reads address 0x00000004 → loads it into PC (program counter)
```

The CPU just reads two addresses and jumps. Everything after that is your code's responsibility.

Those two addresses are the start of your **vector table**.

---

**The vector table**

It's just an array of 32-bit addresses sitting at the very start of flash memory. Each slot corresponds to a specific event — reset, faults, interrupts. When that event fires, the CPU reads the corresponding slot and jumps to that address.

```text
Address 0x00000000 — initial SP value
Address 0x00000004 — Reset_Handler
Address 0x00000008 — NMI_Handler
Address 0x0000000C — HardFault_Handler
Address 0x00000010 — MemManage_Handler
Address 0x00000014 — BusFault_Handler
Address 0x00000018 — UsageFault_Handler
...
Address 0x0000002C — SysTick_Handler
```

The linker script places your vector table at exactly `0x00000000` so the CPU finds it on reset.

---

**Why the stack pointer comes first**

Before your code can call any function, push any variable, or do basically anything useful, it needs a stack. The stack lives in RAM and grows downward. So the initial SP value is the *top* of RAM.

On mps2-an385:
```text
RAM starts at 0x20000000
RAM is 4MB
Top of RAM = 0x20000000 + 0x400000 = 0x20400000
```

So slot 0 of the vector table contains `0x20400000`. CPU loads that into SP on reset. Stack is ready before a single instruction runs.

If this confusing, just think of reading data using pointers. When you read data using pointers, you read the data and then increment the pointer. Since data is pushed on stack, its reverse of reading and hence the adderess will be decremented. This basically meant for stack memory will grow downwards.
---

**What Reset_Handler actually does**

After the CPU jumps to Reset_Handler, your C program isn't ready to run yet. Two things need to happen first.

**Problem 1 — initialised global variables**

In C you can write:
```c
int counter = 10;
```

That `10` has to be stored somewhere permanently. It can't live in flash, and it has to get to RAM. Since RAM loses its contents on power off, the compiler puts the initial value `10` in flash, and puts the variable itself in RAM.

On reset, RAM contains garbage. Your startup code has to copy the initial values from flash into RAM before `main()` runs. That's the `.data` copy.

```text
Flash (permanent):  [... your code ...][10][other initial values]
                                        ↑
                                      _etext (end of code)

RAM (after copy):   [10][other initial values]
                     ↑                        ↑
                   _sdata                   _edata
```

**Problem 2 — zero-initialised globals**

In C:
```c
int flag;           // no initial value — C standard says this must be zero
static int count;   // same
```

These live in the `.bss` section. RAM contains garbage on reset, so startup has to explicitly zero this region.

```text
RAM:   [.data region][.bss region]
                      ↑          ↑
                    _sbss      _ebss
```

After these two operations, RAM looks exactly the way the C standard says it should. Now it's safe to call `main()`.

---

**Where the linker script fits in**

The linker script does two things:

1. Tells the linker where to place each section in memory
2. Defines the symbols (`_etext`, `_sdata`, `_edata`, `_sbss`, `_ebss`) that `startup.s` uses to know where each region starts and ends

Your startup assembly references these symbols by name. The linker resolves them to actual addresses when it builds the final binary. They're the contract between the linker script and the startup code.

---

**The weak handler pattern**

For every interrupt or fault handler you're not implementing yet, you need something in the vector table. The CPU will jump there if that event fires. You don't want it jumping to a garbage address.

The solution is a default handler that just loops forever:

```asm
Default_Handler:
    B .         @ branch to current address — infinite loop
```

Then every unimplemented handler is marked `.weak` and aliased to `Default_Handler`:

```asm
.weak HardFault_Handler
.thumb_set HardFault_Handler, Default_Handler
```

Weak means — use this definition unless someone else defines a stronger one. So when the HardFault snippet defines its own `HardFault_Handler`, the linker automatically uses that instead. `startup.s` never needs to change.

---

**The full picture end to end:**

```text
Power on
   ↓
CPU reads 0x00000000 → SP = top of RAM
CPU reads 0x00000004 → PC = Reset_Handler
   ↓
Reset_Handler runs
   ↓
Copy .data from flash to RAM
Zero .bss in RAM
   ↓
BL main
   ↓
Your C code runs
   ↓
(main should never return — but B . catches it if it does)
```
