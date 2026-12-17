# RISC-V Workshop – Architecture, Programming and Processor Simulation

A documentation of my learning journey and hands-on experience during the RISC-V Workshop, covering processor architecture, instruction set fundamentals, C programming, assembly language, Application Binary Interface (ABI), memory organisation, and processor simulation.

This repository contains day-wise documentation of the theoretical concepts, practical experiments, observations, and outputs explored during the workshop.

## About the Workshop

The workshop focuses on understanding the RISC-V open instruction set architecture and exploring how software programs interact with processor hardware.

The learning process progresses from understanding basic RISC-V instructions and data representation to exploring register conventions, assembly programming, and processor-level execution.

The practical exercises demonstrate how C programs can be compiled into RISC-V machine instructions, simulated using Spike, and executed on a Verilog-based RISC-V processor using PicoRV32.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| RISC-V ISA | Open instruction set architecture |
| RV64I | 64-bit base integer instruction set |
| C Programming | High-level program development |
| RISC-V Assembly | Low-level instruction implementation |
| RISC-V GNU Toolchain | Compilation, assembling and linking |
| Spike | RISC-V instruction set simulator |
| Proxy Kernel (PK) | Supporting environment for Spike execution |
| GNU Objdump | Machine-code disassembly |
| PicoRV32 | Verilog-based RISC-V processor |
| Icarus Verilog | Hardware simulation |
| Git & GitHub | Version control and documentation |
| Linux | Development and execution environment |

## Workshop Progress

| Day | Topics Covered |
|---|---|
| [Day 1](Day-01/) | RISC-V fundamentals, RV64I, integer representation, C programming, ISA-to-RTL concepts and Spike simulation |
| [Day 2](Day-02/) | ABI, memory organisation, endianness, register conventions, C and assembly integration, Spike, Objdump and PicoRV32 simulation |

## Day-wise Documentation

### Day 1 – Introduction to RISC-V Architecture and Fundamentals

Focused on understanding the fundamentals of RISC-V architecture, RV64I, integer representation, and the relationship between software instructions and hardware.

**Topics covered:**
- Introduction to RISC-V architecture and RV64I.
- 64-bit signed and unsigned integer representation.
- Basic C programming and arithmetic operations.
- RISC-V LUI instruction.
- ISA-to-RTL relationship.
- Software-to-hardware execution flow.
- Introduction to Spike simulation.

**[Explore Day 1 →](Day-01/)**

### Day 2 – Application Binary Interface (ABI) and Basic Verification Flow

Focused on understanding how software communicates with processor hardware through registers, memory, and standard calling conventions.

**Topics covered:**
- Interfaces and Application Binary Interface (ABI).
- API, ABI, ISA and RTL.
- Little-endian and big-endian memory representation.
- Doubleword addressing and memory operations.
- LD, ADD and SD instructions.
- RISC-V register names and calling conventions.
- Caller-saved and callee-saved registers.
- C and assembly language integration.
- RISC-V GNU compilation and Spike execution.
- Machine-code examination using Objdump.
- PicoRV32 processor simulation using Icarus Verilog.
- Firmware generation and execution.

**[Explore Day 2 →](Day-02/)**

## Key Learning Outcomes

- Developed an understanding of RISC-V architecture and its instruction set.
- Explored 64-bit integer representation and register operations.
- Understood the relationship between software, ISA and hardware.
- Gained practical experience in C programming and RISC-V assembly.
- Learned ABI conventions, function calls and register management.
- Explored memory addressing and data transfer operations.
- Used the RISC-V GNU toolchain for compilation and disassembly.
- Executed programs using the Spike simulator.
- Gained exposure to Verilog-based processor simulation using PicoRV32 and Icarus Verilog.

## Repository Structure

```text
RISC-V-Workshop/
│
├── README.md
│
├── Day-01/
│   ├── README.md
│   └── images/
│
└── Day-02/
    ├── README.md
    └── images/
```

Each day contains its own README with detailed theoretical explanations, practical implementations, observations and relevant screenshots organised in the corresponding images folder.

## Acknowledgement

I would like to thank **VLSI System Design (VSD)** and the workshop instructors for providing the opportunity to explore RISC-V architecture through theoretical learning and hands-on experimentation.

The workshop has provided valuable exposure to processor architecture, C programming, assembly language, instruction simulation, and Verilog-based processor execution.

## Author

**S. N. Sriteja**

RISC-V Workshop
