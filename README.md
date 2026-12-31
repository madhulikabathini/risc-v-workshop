# RISC-V Workshop

RISC-V Architecture, ABI, Digital Logic with TL-Verilog and RISC-V CPU Core Design – VSD Workshop.

---

## Table of Contents

- [Day 1 - Introduction to RISC-V](#day-1)
- [Day 2 - ABI and Assembly Language Programming](#day-2)
- [Day 3 - Digital Logic with TL-Verilog and Makerchip](#day-3)
- [Day 4 - Basic RISC-V CPU Core](#day-4)
- [Day 5 - Pipelined RISC-V CPU Core](#day-5)
- [Assignment 2](#assignment-2)
- [Tools Used](#tools-used)
- [Repository Structure](#repository-structure)
- [Author](#author)

---

## Day 1

### Introduction to RISC-V

Introduction to the RISC-V ISA, the flow from C program to assembly to machine code, and compiling and simulating programs using the RISC-V GCC toolchain and Spike.

[View Day 1](Day_1_Introduction_to_RISC-V)

---

## Day 2

### ABI and Assembly Language Programming

Understanding the RISC-V Application Binary Interface (ABI), register naming and calling conventions, and writing and running assembly programs.

[View Day 2](Day_2)

---

## Day 3

### Digital Logic with TL-Verilog and Makerchip

Combinational, sequential and pipelined logic, validity and clock gating, and building a calculator step by step in the Makerchip IDE.

[View Day 3](Day_3)

---

## Day 4

### Basic RISC-V CPU Core

Building a single-cycle RV32I core in TL-Verilog: fetch, decode, register file, ALU and branches, tested with a program that sums 1 to 9.

[View Day 4](day_4)

---

## Day 5

### Pipelined RISC-V CPU Core

Pipelining the CPU, handling hazards with register file bypass and instruction squashing, and adding loads, stores, jumps and the remaining instructions.

[View Day 5](day_5)

---

## Assignment 2

[View Assignment 2](assignment2.md)

---

## Tools Used

- RISC-V GNU Toolchain (`riscv64-unknown-elf-gcc`)
- Spike (RISC-V ISA Simulator)
- GCC
- Ubuntu / Linux terminal
- Makerchip IDE
- TL-Verilog and SandPiper
- Git and GitHub

---

## Repository Structure

```
risc-v-workshop/
│
├── Day_1_Introduction_to_RISC-V/
│   └── README.md
│
├── Day_2/
│   └── README.md
│
├── Day_3/
│   └── README.md
│
├── day_4/
│   └── README.md
│
├── day_5/
│   └── README.md
│
├── assignment2.md
└── README.md
```

---

## Author

**Madhulika Bathini**  
B.Tech ECE, Anurag University, Hyderabad  
GitHub: [madhulikabathini](https://github.com/madhulikabathini)
