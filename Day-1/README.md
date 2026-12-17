# Day 01 – Introduction to RISC-V Architecture and Fundamentals

## Overview

Day 1 of the RISC-V workshop focused on understanding the fundamentals of RISC-V architecture, instruction set architecture (ISA), integer representation, and the relationship between software and hardware.

The sessions introduced the RV64I base integer instruction set, 64-bit data representation, basic C programming, and the execution of RISC-V instructions using the Spike ISA simulator.

The primary objective was to understand how high-level software instructions are translated into machine-level operations and eventually executed by a processor.

---

## 1. Understanding 64-bit Integer Representation

A 64-bit processor can operate on integer data represented using 64 bits. Each bit contributes to the representation of a numerical value.

In RISC-V, the RV64 architecture supports 64-bit integer registers, allowing it to process larger numerical values efficiently.

For signed integers, the most significant bit represents the sign using two's complement representation. Unsigned integers, on the other hand, represent only non-negative values.

A 64-bit signed integer has a range of:

- Minimum: -(2^63)
- Maximum: (2^63 - 1)

This experiment introduced the fundamentals of integer representation and how data is stored and processed in a 64-bit architecture.

![64-bit Integer Representation](./images/64bit_integer.jpg)

---

## 2. C Programming – Sum of Two Numbers

C programming provides a high-level interface for writing instructions that can later be compiled into machine code.

In this experiment, a simple C program was implemented to calculate the sum of two integer values.

The program demonstrates:
- Variable declaration and initialization.
- Integer arithmetic operations.
- Execution of basic C statements.
- Understanding how high-level operations are represented at a lower level.

This serves as a foundation for understanding how C programs are compiled and executed on a RISC-V processor.

![C Sum Program](./images/c_sum.jpg)

---

## 3. Understanding ISA to RTL

The Instruction Set Architecture (ISA) defines the interface between software and processor hardware. It specifies the instructions, registers, data types, and operations supported by a processor.

Register Transfer Level (RTL) describes the movement and processing of data between hardware registers.

The relationship between ISA and RTL can be understood through the following stages:

1. A software program generates instructions.
2. The compiler translates the program into machine instructions.
3. The processor decodes the instructions.
4. The corresponding hardware operations are performed through RTL-described logic.

Understanding this relationship provides insight into how software commands are ultimately implemented using digital hardware.

![ISA to RTL](./images/isa_to_rtl.jpg)

---

## 4. RISC-V LUI Instruction

LUI stands for Load Upper Immediate. It is a U-type instruction in the RISC-V instruction set architecture.

The instruction loads an immediate value into the upper portion of a destination register, with the lower bits filled with zeros.

**Instruction format:**

`lui rd, immediate`

Where:
- `rd` – Destination register.
- `immediate` – Immediate value encoded in the instruction.

LUI is useful for constructing larger constants that cannot be represented directly using a single small immediate value.

In RV64, the immediate is sign-extended to the full 64-bit register width.

This experiment introduced the use of immediate values and the role of LUI in RISC-V instruction execution.

![LUI Instruction](./images/lui.jpg)

---

## 5. RV64I – Base Integer Instruction Set

RV64I is the 64-bit base integer instruction set of the RISC-V architecture.

It defines the fundamental operations required by a general-purpose processor, including arithmetic, logical operations, memory access, and control flow.

Some important instruction categories include:

| Category | Instructions | Purpose |
|---|---|---|
| Arithmetic | ADD, SUB, ADDI | Mathematical operations |
| Logical | AND, OR, XOR | Bitwise operations |
| Data Transfer | LW, LD, SW, SD | Memory access |
| Control Flow | BEQ, BNE, JAL | Branching and jumps |
| Upper Immediate | LUI, AUIPC | Constructing larger values |

RV64I uses 32 general-purpose integer registers, each 64 bits wide. The zero register (x0) always contains zero.

Studying RV64I provides the foundation for understanding how a RISC-V processor executes instructions and handles data.

![RV64I Instruction Set](./images/rv64i.jpg)

---

## 6. Spike – RISC-V ISA Simulator

Spike is an instruction set architecture simulator used to execute and study RISC-V programs.

It provides an environment for testing RISC-V instructions without requiring a physical RISC-V processor.

Using Spike, developers can:
- Execute compiled RISC-V programs.
- Examine instruction-level execution.
- Understand register values and processor state.
- Verify the behaviour of RISC-V instructions.

The simulator is particularly useful for understanding how individual instructions affect processor registers and memory.

This experiment introduced practical instruction-level simulation and helped connect theoretical ISA concepts with actual execution.

![Spike Instruction Simulation](./images/spike_inst.jpg)

---

## 7. Sum of Natural Numbers – 1 to N

This experiment involved implementing a program to calculate the sum of natural numbers from 1 to N.

The mathematical expression is:

**Sum = 1 + 2 + 3 + ... + N**

The program demonstrates the use of:
- Loops and iteration.
- Variables and counters.
- Arithmetic operations.
- Conditional execution and program flow.

It also provides an opportunity to understand how a simple high-level loop can translate into multiple lower-level processor instructions.

This experiment helps establish the connection between basic C programming constructs and their corresponding RISC-V operations.

![Sum of Natural Numbers](./images/sum1ton.jpg)

---

## 8. Software to Hardware – Understanding the Execution Flow

A software program passes through several stages before being executed by processor hardware.

The general software-to-hardware execution flow consists of:

1. **C Source Code:** The programmer writes instructions using a high-level programming language.
2. **Compilation:** The compiler translates the source code into assembly or machine-level instructions.
3. **Assembly:** Assembly instructions are converted into binary machine code.
4. **Instruction Execution:** The processor fetches, decodes, and executes the instructions.
5. **Hardware Implementation:** The processor's internal hardware performs the required operations.

This process demonstrates how software logic is ultimately converted into operations performed by digital hardware.

Understanding this flow is essential for exploring processor architecture, compiler design, and hardware implementation.

![Software to Hardware Flow](./images/sw_to_hw.jpg)

---

## 9. Unsigned 64-bit Integer Representation

Unsigned integers represent non-negative numerical values and do not use a bit to indicate a negative sign.

In a 64-bit unsigned integer, all 64 bits contribute to representing the numerical value.

The range of an unsigned 64-bit integer is:

- Minimum: 0
- Maximum: (2^64 - 1)

Unlike signed integers, unsigned integers can represent a larger positive range using the same number of bits.

Understanding the difference between signed and unsigned representations is important when working with memory, numerical computations, and processor registers.

![Unsigned 64-bit Integer](./images/unsigned_64bit.jpg)

---

## Key Learnings and Outcomes

Through the Day 1 sessions and practical exercises, the following concepts were explored:

- Gained an understanding of RISC-V architecture and its RV64I base instruction set.
- Studied 64-bit signed and unsigned integer representations.
- Explored fundamental RISC-V instructions, including LUI.
- Understood the relationship between Instruction Set Architecture and Register Transfer Level.
- Practised basic C programming and arithmetic operations.
- Gained exposure to the Spike RISC-V ISA simulator.
- Explored the transformation of high-level software into processor-level instructions and hardware operations.

---

## Conclusion

Day 1 established a strong foundation in RISC-V architecture by combining theoretical concepts with practical programming and simulation exercises. Understanding the instruction set, integer representation, and software-to-hardware execution flow provided valuable insight into how modern processors operate.

**This marks the beginning of the journey into RISC-V architecture, processor design, and hardware implementation.**
