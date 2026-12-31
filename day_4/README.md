# RISC-V MYTH Workshop Day 4: Basic RISC-V CPU Core

## Table of Contents
1. [Objective](#1-objective)
2. [Tools](#2-tools)
3. [Fetch](#3-fetch)
4. [Decode](#4-decode)
5. [Register File](#5-register-file)
6. [ALU](#6-alu)
7. [Branches](#7-branches)
8. [Testbench](#8-testbench)
9. [Code](#9-code)
10. [Results](#10-results)
11. [References](#11-references)

---

## 1. Objective
Build a basic single-cycle RV32I CPU core in TL-Verilog that runs a program summing 1 to 9.

---

## 2. Tools
| Tool | Purpose |
|---|---|
| Makerchip IDE | Write and simulate the CPU |
| TL-Verilog | Hardware description |
| Workshop shell library | Instruction memory and register file macros |

---

## 3. Fetch
The program counter starts at 0 and advances by 4, or jumps to the branch target. It addresses the instruction memory.

---

## 4. Decode
Bits `instr[6:2]` give the type (I, R, S, B, J, U). The immediate is built per type, and `funct7[5]`, `funct3` and `opcode` identify the instruction.

<img width="1152" height="625" alt="Screenshot 2026-12-30 230014" src="https://github.com/user-attachments/assets/31a2091d-092c-49d6-8506-128b096e32b4" />


*Figure 01: Instruction types decode*

<img width="1152" height="605" alt="Screenshot 2026-12-30 230419" src="https://github.com/user-attachments/assets/ca213cee-9433-41a8-8a34-0c022ce7f132" />

*Figure 02: Instruction decode*

<img width="1036" height="571" alt="Screenshot 2026-12-30 230154" src="https://github.com/user-attachments/assets/89027cc8-2632-4410-93b5-74ebb3f2ee2e" />

*Figure 03: Immediate decode*

---

## 5. Register File
Two read ports supply the operands and one write port stores the result. Writes to x0 are ignored.

<img width="1677" height="920" alt="Screenshot 2026-12-30 230713" src="https://github.com/user-attachments/assets/06e83a59-d767-4477-9c95-8719dc27dbe3" />

*Figure 04: Register file read*

<img width="1026" height="605" alt="Screenshot 2026-12-30 230911" src="https://github.com/user-attachments/assets/80abbf45-ca8d-4c0f-979c-d151477cb98e" />

*Figure 05: Register file read, datapath*

<img width="1693" height="996" alt="Screenshot 2026-12-30 231227" src="https://github.com/user-attachments/assets/a92e11f0-891d-47c5-9687-11292f6007d8" />

*Figure 07: Register file write*

<img width="1578" height="950" alt="Screenshot 2026-12-30 231353" src="https://github.com/user-attachments/assets/010a6b5a-0514-4d05-a505-eaa89b67d99e" />

*Figure 08: Arrays inside*

<img width="1001" height="572" alt="Screenshot 2026-12-30 231407" src="https://github.com/user-attachments/assets/4b124453-716f-4778-8ec8-2acb300f4d54" />


*Figure 09: Register file detail*

---

## 6. ALU
Implements `ADD` and `ADDI`.

<img width="1500" height="955" alt="Screenshot 2026-12-30 231046" src="https://github.com/user-attachments/assets/b4079dcc-c158-4d1d-a62f-08d419ab4d00" />

*Figure 06: ALU*

---

## 7. Branches
BEQ, BNE, BLT, BGE, BLTU and BGEU. A taken branch loads `PC + imm`.

<img width="1141" height="658" alt="Screenshot 2026-12-30 231802" src="https://github.com/user-attachments/assets/5dfbde5a-289e-46f5-98b6-87cdcaa96eb2" />

*Figure 10: Branch condition*

<img width="1162" height="632" alt="Screenshot 2026-12-30 231840" src="https://github.com/user-attachments/assets/e278f8fd-01c5-4fc9-990f-0eba5c380d90" />


*Figure 11: Branch target*

---

## 8. Testbench
Simulation passes when register x10 holds 45.

<img width="1155" height="367" alt="Screenshot 2026-12-30 231956" src="https://github.com/user-attachments/assets/220628a6-2763-44ed-a0d8-fd245d262170" />

*Figure 12: Testbench*

<img width="1912" height="926" alt="Screenshot 2026-12-30 223928" src="https://github.com/user-attachments/assets/3e478fb2-6190-41df-a634-888a7f6d3761" />
<img width="1917" height="933" alt="Screenshot 2026-12-30 224423" src="https://github.com/user-attachments/assets/9eaee429-7885-45d7-b7b8-7461ef36c6c1" />


*Figure 13: Makerchip visualization

---

## 9. Code
Full source: [`labs/riscv_cpu.tlv`](labs/riscv_cpu.tlv)
\m4_TLV_version 1d: tl-x.org
\SV
   // This code can be found in: https://github.com/stevehoover/RISC-V_MYTH_Workshop
   
   m4_include_lib(['https://raw.githubusercontent.com/BalaDhinesh/RISC-V_MYTH_Workshop/master/tlv_lib/risc-v_shell_lib.tlv'])

\SV
   m4_makerchip_module   // (Expanded in Nav-TLV pane.)
\TLV

   // /====================\
   // | Sum 1 to 9 Program |
   // \====================/
   //
   // Program for MYTH Workshop to test RV32I
   // Add 1,2,3,...,9 (in that order).
   //
   // Regs:
   //  r10 (a0): In: 0, Out: final sum
   //  r12 (a2): 10
   //  r13 (a3): 1..10
   //  r14 (a4): Sum
   // 
   // External to function:
   m4_asm(ADD, r10, r0, r0)             // Initialize r10 (a0) to 0.
   // Function:
   m4_asm(ADD, r14, r10, r0)            // Initialize sum register a4 with 0x0
   m4_asm(ADDI, r12, r10, 1010)         // Store count of 10 in register a2.
   m4_asm(ADD, r13, r10, r0)            // Initialize intermediate sum register a3 with 0
   // Loop:
   m4_asm(ADD, r14, r13, r14)           // Incremental addition
   m4_asm(ADDI, r13, r13, 1)            // Increment intermediate register by 1
   m4_asm(BLT, r13, r12, 1111111111000) // If a3 is less than a2, branch to label named <loop>
   m4_asm(ADD, r10, r14, r0)            // Store final result to register a0 so that it can be read by main program
   
   // Optional:
   // m4_asm(JAL, r7, 00000000000000000000) // Done. Jump to itself (infinite loop). (Up to 20-bit signed immediate plus implicit 0 bit (unlike JALR) provides byte address; last immediate bit should also be 0)
   m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)

   |cpu
      @0
         $reset = *reset;

         // Program counter
         $pc[31:0] = >>1$reset    ? 32'b0 :
                     >>1$taken_br ? >>1$br_tgt_pc :
                                    >>1$pc + 32'd4;
         $imem_rd_en = !$reset;
         $imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];

      @1
         // Fetch
         $instr[31:0] = $imem_rd_data[31:0];

         // Instruction type decode
         $is_i_instr = $instr[6:2] ==? 5'b0000x || $instr[6:2] ==? 5'b001x0 || $instr[6:2] == 5'b11001;
         $is_r_instr = $instr[6:2] == 5'b01011 || $instr[6:2] ==? 5'b011x0 || $instr[6:2] == 5'b10100;
         $is_s_instr = $instr[6:2] ==? 5'b0100x;
         $is_b_instr = $instr[6:2] == 5'b11000;
         $is_j_instr = $instr[6:2] == 5'b11011;
         $is_u_instr = $instr[6:2] ==? 5'b0x101;

         // Fields
         $opcode[6:0] = $instr[6:0];
         $rd[4:0]     = $instr[11:7];
         $funct3[2:0] = $instr[14:12];
         $rs1[4:0]    = $instr[19:15];
         $rs2[4:0]    = $instr[24:20];
         $funct7[6:0] = $instr[31:25];
         $rs1_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         $rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;
         $rd_valid  = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;

         // Immediate
         $imm[31:0] = $is_i_instr ? { {21{$instr[31]}}, $instr[30:20] } :
                      $is_s_instr ? { {21{$instr[31]}}, $instr[30:25], $instr[11:7] } :
                      $is_b_instr ? { {20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0 } :
                      $is_u_instr ? { $instr[31:12], 12'b0 } :
                      $is_j_instr ? { {12{$instr[31]}}, $instr[19:12], $instr[20], $instr[30:21], 1'b0 } :
                                    32'b0;

         // Instruction decode
         $dec_bits[10:0] = {$funct7[5], $funct3, $opcode};
         $is_beq  = $dec_bits ==? 11'bx_000_1100011;
         $is_bne  = $dec_bits ==? 11'bx_001_1100011;
         $is_blt  = $dec_bits ==? 11'bx_100_1100011;
         $is_bge  = $dec_bits ==? 11'bx_101_1100011;
         $is_bltu = $dec_bits ==? 11'bx_110_1100011;
         $is_bgeu = $dec_bits ==? 11'bx_111_1100011;
         $is_addi = $dec_bits ==? 11'bx_000_0010011;
         $is_add  = $dec_bits ==  11'b0_000_0110011;

         // Register file read
         $rf_rd_en1 = $rs1_valid;
         $rf_rd_index1[4:0] = $rs1;
         $rf_rd_en2 = $rs2_valid;
         $rf_rd_index2[4:0] = $rs2;
         $src1_value[31:0] = $rf_rd_data1;
         $src2_value[31:0] = $rf_rd_data2;

         // ALU
         $result[31:0] = $is_addi ? $src1_value + $imm :
                         $is_add  ? $src1_value + $src2_value :
                                    32'bx;

         // Register file write (x0 stays zero)
         $rf_wr_en = $rd_valid && $rd != 5'b0 && !$reset;
         $rf_wr_index[4:0] = $rd;
         $rf_wr_data[31:0] = $result;

         // Branches
         $taken_br = $is_beq  ? ($src1_value == $src2_value) :
                     $is_bne  ? ($src1_value != $src2_value) :
                     $is_blt  ? (($src1_value <  $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bltu ? ($src1_value <  $src2_value) :
                     $is_bgeu ? ($src1_value >= $src2_value) :
                                1'b0;
         $br_tgt_pc[31:0] = $pc + $imm;

   // Assert these to end simulation (before Makerchip cycle limit).
   *passed = |cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9);
   *failed = 1'b0;
   
   // Macro instantiations for:
   //  o instruction memory
   //  o register file
   //  o data memory
   //  o CPU visualization
   |cpu
      m4+imem(@1)    // Args: (read stage)
      m4+rf(@1, @1)  // Args: (read stage, write stage) - if equal, no register bypass is required
      //m4+dmem(@4)    // Args: (read/write stage)

   //m4+cpu_viz(@4)    // For visualisation, argument should be at least equal to the last stage of CPU logic. @4 would work for all labs.
\SV
   endmodule
---

## 10. Results
<img width="1912" height="911" alt="image" src="https://github.com/user-attachments/assets/b4e0cba3-4ff8-47ab-8eea-831ef1e31d5b" />


| Check | Result |
|---|---|
| Compiles | |
| x10 equals 45 | |
| Passed message in log | |

---


---

## Author
**B.Madhulika**  
B.Tech ECE, Anurag University
