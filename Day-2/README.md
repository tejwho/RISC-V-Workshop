# Day 02 – Introduction to ABI and Basic Verification Flow

## Overview

Day 2 of the RISC-V workshop focused on understanding the Application Binary Interface (ABI), memory organisation, instruction execution, and the interaction between C programs and assembly language.

Building upon the RISC-V fundamentals explored on Day 1, this session moved towards understanding how software communicates with processor hardware through registers, memory, and standard calling conventions.

The practical sessions involved writing assembly functions and calling them from C programs, compiling and executing the programs using the RISC-V GNU toolchain and Spike simulator, and finally running the same program on a RISC-V processor implemented in Verilog using PicoRV32 and Icarus Verilog.

The major objective was to understand how a program moves from high-level C code to assembly instructions and eventually executes on an actual processor implementation.

---

# Part A – Theory

## 1. Understanding Interfaces

An interface defines how two systems or components communicate with each other. It specifies the functionalities and operations available to a user without exposing the internal implementation details.

For example, a user can operate a computer through its keyboard, mouse, and graphical interface without needing to understand its internal processor architecture.

Similarly, in computer architecture, interfaces allow software applications to interact with underlying hardware through well-defined standards.

Different levels of a computer system use different interfaces, such as:

- API – Application Programming Interface
- ABI – Application Binary Interface
- ISA – Instruction Set Architecture
- RTL – Register Transfer Level

Understanding interfaces is important because they provide abstraction between software and hardware, allowing programs to operate independently of the internal implementation of a processor.

![Understanding Interfaces](./images/abi_interface.jpg)

## 2. ABI Layers and System Call Interface

The Application Binary Interface (ABI) defines the low-level rules that allow compiled applications, libraries, and operating systems to interact with processor hardware.

It specifies conventions for register usage, function arguments, return values, stack management, and system calls.

The different layers connecting software and hardware can be understood as follows:

| Layer | Description |
|---|---|
| Application Program | High-level programs written in C, C++ and other languages |
| API | Defines how applications access library functionality |
| ABI | Defines binary-level conventions and interactions |
| ISA | Defines the instructions supported by the processor |
| RTL | Describes the hardware implementation of processor operations |

An ABI ensures that separately compiled software components can communicate correctly, provided they follow the same conventions.

### System Calls

System calls provide a controlled mechanism through which user applications request services from the operating system, such as file access, memory allocation, and process management.

The ABI specifies the conventions used to make these requests, including how arguments and return values are communicated.

![ABI Layers and System Call](./images/abi_layers_systemcall.jpg)

## 3. Memory Organisation and Doubleword Addressing

In the RV64 architecture, each general-purpose integer register is 64 bits wide. However, main memory is byte-addressable, meaning every individual byte has its own memory address.

A doubleword consists of 64 bits or 8 bytes.

Therefore, storing a 64-bit value in memory requires eight consecutive byte locations.

For example, if a doubleword starts at address 0, its bytes occupy addresses 0 through 7. The next consecutive doubleword starts at address 8.

The starting address of consecutive doublewords can be represented as:

**Address = Base Address + (8 × n)**

Where `n` represents the doubleword position.

This concept is important when accessing larger data values and understanding how processor registers communicate with memory.

![Doubleword Byte Addressing](./images/abi_doubleword_byte_addressing.jpg)

## 4. Little-Endian and Big-Endian Memory Representation

Endianness determines the order in which the bytes of a multi-byte data value are stored in memory.

There are two common types:

### Little-Endian

The least significant byte (LSB) is stored at the lowest memory address, followed by the remaining bytes in increasing order.

RISC-V uses little-endian memory ordering in the configuration studied during this workshop.

### Big-Endian

The most significant byte (MSB) is stored at the lowest memory address, followed by the remaining bytes.

For example, consider the 32-bit hexadecimal value:

`0x12345678`

| Address | Little-Endian | Big-Endian |
|---|---|---|
| Lowest | 78 | 12 |
| Next | 56 | 34 |
| Next | 34 | 56 |
| Highest | 12 | 78 |

Understanding endianness is essential when transferring data between memory, registers, and different computing systems.

## 5. Memory and Register Interaction

A processor has a limited number of general-purpose registers, while main memory provides a much larger storage capacity.

Therefore, data must frequently be transferred between memory and registers before arithmetic or logical operations can be performed.

In RV64I, three important instructions demonstrate this process:

### LD – Load Doubleword

Loads a 64-bit value from memory into a destination register.

`ld x8, 16(x23)`

This loads the doubleword from memory address `x23 + 16` into register `x8`.

### ADD – Addition

Performs an addition operation using two source registers and stores the result in a destination register.

`add x8, x24, x8`

This adds the contents of registers `x24` and `x8` and stores the result in `x8`.

### SD – Store Doubleword

Stores a 64-bit value from a register into memory.

`sd x8, 8(x23)`

This stores the contents of register `x8` into memory address `x23 + 8`.

Together, these instructions demonstrate the fundamental load-process-store sequence used by processors.

![LD ADD SD Instructions](./images/ld_add_sd_instructions.jpg)

## 6. Storing Processed Data Back into Memory

After performing an arithmetic operation, the resulting data may need to be stored back into memory for subsequent operations or future use.

The SD instruction performs this operation by transferring the contents of a source register into a specified memory location.

For example:

`sd x8, 8(x23)`

Here:
- `x8` contains the processed result.
- `x23` provides the base memory address.
- `8` represents the byte offset.

The effective memory address is calculated by adding the base address and the immediate offset.

This experiment reinforces the importance of memory addressing and data movement between registers and memory.

![Store Back to Memory](./images/store_back_memory.jpg)

## 7. The 32 Registers and Their ABI Names

The RISC-V architecture provides 32 general-purpose integer registers, identified as `x0` to `x31`.

Each register also has an ABI name that indicates its conventional purpose during program execution.

The ABI naming convention makes assembly programming easier and establishes standard rules for function calls.

| Register | ABI Name | Purpose | Preservation |
|---|---|---|---|
| x0 | zero | Always contains zero | — |
| x1 | ra | Return address | Caller |
| x2 | sp | Stack pointer | Callee |
| x3 | gp | Global pointer | — |
| x4 | tp | Thread pointer | — |
| x5–x7 | t0–t2 | Temporary registers | Caller |
| x8 | s0/fp | Saved register / Frame pointer | Callee |
| x9 | s1 | Saved register | Callee |
| x10–x11 | a0–a1 | Arguments / Return values | Caller |
| x12–x17 | a2–a7 | Function arguments | Caller |
| x18–x27 | s2–s11 | Saved registers | Callee |
| x28–x31 | t3–t6 | Temporary registers | Caller |

### Caller-Saved and Callee-Saved Registers

- **Caller-saved:** The calling function must preserve any values it needs after a function call if they are stored in caller-saved registers.
- **Callee-saved:** The called function must restore these registers to their original values before returning if it modifies them.

The argument registers `a0–a7` are used to pass function arguments, while `a0–a1` can also carry return values.

The `ra` register stores the return address, and the `sp` register manages the stack.

These conventions are essential for communication between C programs and assembly functions.

![ABI Register Names](./images/abi_reg_names.jpg)

---

# Part B – Hands-on Labs

## Lab 1 – Calling an Assembly Function from a C Program

The first practical exercise demonstrated how a C program can call a separately written assembly function using the RISC-V ABI.

Instead of implementing the complete summation algorithm in C, the main C function calls an assembly function named `load()` to calculate the sum of natural numbers.

The experiment demonstrates the interaction between high-level C programming and low-level RISC-V assembly instructions.

### C Program

The C program declares the external assembly function using:

`extern int load(int x, int y);`

The function is then called from `main()` with the required arguments.

The C program passes its arguments through the ABI-defined argument registers.

![1 to 9 C Program](./images/1_to_9_c.png)

### Assembly Function

The assembly function implements the summation algorithm using RISC-V instructions.

The following registers are used:

| Register | Purpose |
|---|---|
| a0 | Starting value and return value |
| a1 | Upper limit |
| a2 | Loop limit |
| a3 | Loop counter |
| a4 | Running sum |

The assembly function initializes the registers, performs repeated addition inside a loop, and returns the calculated result through register `a0`.

The `.global` directive makes the function visible to the linker, allowing it to be accessed from the C program.

![Assembly Function](./images/load_s_asm_func.png)

## Lab 2 – Compilation and Execution Using Spike

After writing the C program and assembly function, both files are compiled together using the RISC-V GNU compiler.

The following command is used:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.s
```

The important compiler options are:

- `-Ofast` – Enables aggressive compiler optimizations.
- `-mabi=lp64` – Specifies the 64-bit integer and pointer ABI.
- `-march=rv64i` – Targets the RV64I base instruction set.
- `-o` – Specifies the output executable filename.

The generated executable is then executed using Spike:

```bash
spike pk 1to9_custom.o
```

Spike simulates the execution of RISC-V instructions, allowing the program to be tested without requiring physical RISC-V hardware.

### Observed Output

```text
bbl loader
Sum of number from 1 to 9 is 45
```

The result is verified mathematically:

**1 + 2 + 3 + ... + 9 = 45**

This confirms that the C program successfully passed its arguments to the assembly function and received the correct return value.

![Compilation and Spike Execution](./images/compile_spike_sum.png)

## Lab 3 – Examining Machine Instructions Using Objdump

After compilation, the generated executable can be examined using the RISC-V disassembler.

The following command is used:

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o
```

Objdump converts the machine-code instructions into their corresponding assembly representations.

This helps in understanding how the compiler translates C statements and assembly functions into executable instructions.

It also provides visibility into:
- Machine instruction encodings.
- Register usage.
- Function calls and control flow.
- Compiler-generated instructions.
- Runtime and library routines.

The complete disassembly may contain additional instructions from the C runtime and supporting libraries.

![Objdump Disassembly](./images/objdump_disassembly.png)

## Lab 4 – Running the Program on a RISC-V CPU Using PicoRV32

The next experiment extended the previous Spike simulation by executing the program on a RISC-V processor implemented in Verilog.

PicoRV32 is a compact, configurable RISC-V CPU core written in Verilog.

Unlike Spike, which is an instruction set simulator, PicoRV32 represents a hardware processor design that can be simulated using an HDL simulation environment.

The C program and assembly function are compiled into firmware, which is then loaded into the processor's memory through a testbench.

The overall process involves:

1. Writing the C program and assembly function.
2. Compiling the source files using the RISC-V GNU toolchain.
3. Linking the generated object files.
4. Converting the firmware into hexadecimal memory files.
5. Loading the firmware into the PicoRV32 testbench.
6. Simulating the processor using Icarus Verilog.
7. Observing the program output.

![C Program on RISC-V CPU](./images/c_prog_riscv_cpu.jpg)

### C Program for PicoRV32

The C program is modified for the PicoRV32 experiment.

In this particular run, the count is changed to 2, allowing the program to calculate the sum of the first two natural numbers.

The assembly function remains responsible for performing the summation.

![PicoRV32 C Program](./images/picorv32_1to9.png)

### Assembly Function for PicoRV32

The assembly function is written using RISC-V instructions and follows the ABI conventions for argument passing and return values.

The function receives the input values through the argument registers, performs the required operations, and returns the calculated result.

The same basic algorithm is used to demonstrate that the program can execute on a hardware processor model.

## Lab 5 – Cloning and Running the PicoRV32 Simulation

The required workshop collateral repository is downloaded using Git.

```bash
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
```

Navigate to the labs directory:

```bash
cd riscv_workshop_collaterals/labs
```

The simulation script is made executable:

```bash
chmod +x rv32im.sh
```

The simulation is then started using:

```bash
./rv32im.sh
```

The script automates the compilation, linking, firmware generation, and simulation process.

### Observed Output

```text
Sum of number from 1 to 2 is 3
TRAP
```

The calculated result is:

**1 + 2 = 3**

The output confirms that the program successfully executed on the PicoRV32 processor model.

The `TRAP` message indicates the processor's trap condition at the end of the firmware execution in this testbench. In this experiment, it marks program termination rather than indicating an arithmetic failure.

![PicoRV32 Execution](./images/output_files_picorv32.png)

## Lab 6 – Generated Firmware Files

During the PicoRV32 simulation, several intermediate and output files are generated.

These files represent different stages of the software compilation and hardware simulation process.

| File | Purpose |
|---|---|
| `.o` | Object files generated during compilation |
| `firmware.elf` | Linked executable firmware |
| `firmware.hex` | Firmware represented in hexadecimal format |
| `firmware32.hex` | Converted firmware data for the testbench |
| `testbench.vvp` | Compiled Verilog simulation executable |

The general execution flow can be represented as:

```text
C Program + Assembly
        |
        v
RISC-V GNU Compiler
        |
        v
Object Files (.o)
        |
        v
Linker
        |
        v
firmware.elf
        |
        v
Hex File Generation
        |
        v
firmware.hex
        |
        v
firmware32.hex
        |
        v
PicoRV32 + Verilog Testbench
        |
        v
Icarus Verilog Simulation
        |
        v
Program Output
```

This experiment demonstrates how software is converted into firmware that can be loaded and executed by a processor implemented in hardware description language.

![Generated PicoRV32 Files](./images/output_files_picorv32.png)

---

# Spike vs PicoRV32

The workshop demonstrated two different approaches to executing RISC-V programs.

| Feature | Spike | PicoRV32 |
|---|---|---|
| Type | ISA simulator | Verilog-based CPU |
| Execution | Simulates instruction behaviour | Simulates processor hardware |
| Environment | Spike and Proxy Kernel | Icarus Verilog and testbench |
| Architecture used | RV64I | RV32IM |
| Main purpose | Verify instruction-level execution | Observe hardware-level execution |
| Output | Program output from simulator | Program output from processor simulation |

One important observation is that the Spike experiment used RV64I, whereas the PicoRV32 experiment used RV32IM because PicoRV32 is a 32-bit processor supporting the integer multiplication and division extension.

Both experiments demonstrate the same general principle: a program can be compiled and executed using different implementations of the RISC-V architecture.

---

# Key Learnings and Outcomes

Through the Day 2 theoretical sessions and practical experiments, the following concepts were explored:

- Understood the purpose of APIs, ABIs, ISAs, and RTL in computer architecture.
- Learned how the ABI establishes standard conventions for function calls and register usage.
- Studied little-endian memory representation and doubleword addressing.
- Understood how LD, ADD, and SD instructions perform memory and arithmetic operations.
- Explored the 32 general-purpose RISC-V registers and their corresponding ABI names.
- Learned the difference between caller-saved and callee-saved registers.
- Implemented a C program that calls a separately written RISC-V assembly function.
- Compiled and executed a C and assembly program using the RISC-V GNU toolchain and Spike.
- Examined generated machine instructions using Objdump.
- Executed a program on a Verilog-based RISC-V processor using PicoRV32.
- Gained practical exposure to Icarus Verilog, firmware generation, and processor simulation.

---

# Conclusion

Day 2 provided a deeper understanding of how software communicates with processor hardware through the Application Binary Interface. The combination of C programming, assembly language, memory operations, and register conventions demonstrated how individual components work together during program execution.

The practical transition from Spike simulation to executing the same algorithm on a PicoRV32 processor implemented in Verilog was particularly valuable. It helped establish the difference between instruction-level simulation and hardware-level processor simulation.

**Day 2 marked an important step towards understanding processor execution, hardware architecture, and the connection between software development and digital hardware implementation.**
