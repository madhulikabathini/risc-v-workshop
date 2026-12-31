# RISC-V MYTH Workshop Day 5: Pipelined RISC-V CPU Core

## Table of Contents
1. [Objective](#1-objective)
2. [Tools](#2-tools)
3. [Pipelining](#3-pipelining)
4. [Valid Signal and Waterfall Diagrams](#4-valid-signal-and-waterfall-diagrams)
5. [Hazards](#5-hazards)
6. [Register File Bypass](#6-register-file-bypass)
7. [Branches](#7-branches)
8. [Complete Decode and ALU](#8-complete-decode-and-alu)
9. [Loads and Stores](#9-loads-and-stores)
10. [Jumps](#10-jumps)
11. [Testbench](#11-testbench)
12. [Code](#12-code)
13. [Results](#13-results)
14. [References](#14-references)

---

## 1. Objective
Pipeline the Day 4 single-cycle core and complete it to run RV32I programs with branches, loads, stores and jumps.

---

## 2. Tools
| Tool | Purpose |
|---|---|
| Makerchip IDE | Write and simulate the CPU |
| TL-Verilog | Hardware description with timing abstraction |
| Workshop shell library | Instruction memory, register file, data memory and visualization macros |

---

## 3. Pipelining
The logic is split into stages so each does less work per clock. TL-Verilog stages (`@0`, `@1`, ...) and alignment (`>>n`) express this.

| Stage | Work |
|---|---|
| @0 | PC select |
| @1 | Instruction fetch and decode |
| @2 | Register read, bypass, branch target |
| @3 | ALU, branch decision, register write |
| @4 | Data memory access |
| @5 | Load data |

<img width="991" height="587" alt="Screenshot 2026-12-31 190243" src="https://github.com/user-attachments/assets/66cdd337-7e74-4661-bd8c-2270c4eabc6c" />

*Figure 01: Pipelining the CPU*

<img width="1048" height="636" alt="Screenshot 2026-12-30 232204" src="https://github.com/user-attachments/assets/1ee082c6-eaf3-4964-9c56-702caad84feb" />


*Figure 02: Waterfall logic diagram*

---

## 4. Valid Signal and Waterfall Diagrams
The lab first builds a 3-cycle CPU with one `$valid` instruction every third cycle. The final core fetches every cycle and clears `$valid` only for squashed instructions.

<img width="977" height="687" alt="Screenshot 2026-12-30 232330" src="https://github.com/user-attachments/assets/71635aac-04f7-45f5-bf5f-99c2471f5437" />


*Figure 03: Valid signal*

<img width="1158" height="535" alt="Screenshot 2026-12-30 232244" src="https://github.com/user-attachments/assets/8c58e30a-8d43-4a91-9e6e-26a433c48962" />


*Figure 04: Waterfall diagram*

---

## 5. Hazards
A read-after-write hazard occurs when an instruction needs a result that is not yet in the register file. A control hazard occurs when the next PC is not yet known.

<img width="1141" height="667" alt="Screenshot 2026-12-30 232303" src="https://github.com/user-attachments/assets/186c3c3a-e0fe-4684-a8ed-efbe200ba763" />

*Figure 05: Pipeline hazards*

<img width="1125" height="691" alt="Screenshot 2026-12-30 232439" src="https://github.com/user-attachments/assets/4678d7f8-14ad-4c68-bd7a-51544aa7eac0" />


*Figure 06: 3-cycle RISC-V*

---

## 6. Register File Bypass
If the previous instruction is writing a source register, its write data is forwarded to the ALU operand. Writes to x0 are never forwarded.

<img width="938" height="607" alt="Screenshot 2026-12-30 232910" src="https://github.com/user-attachments/assets/fda84bd1-d4bc-4b4a-a68f-45f6dbc554cb" />


*Figure 07: Register file bypass*

<img width="1157" height="646" alt="Screenshot 2026-12-30 232948" src="https://github.com/user-attachments/assets/a63e19fb-adee-489f-8bb1-b619ffc3a23f" />


*Figure 08: Register file bypass lab*

---

## 7. Branches
A taken branch redirects the PC and invalidates the two instructions behind it.

<img width="1130" height="721" alt="Screenshot 2026-12-30 233118" src="https://github.com/user-attachments/assets/556358b8-65ba-40e9-90e7-f0c7db29956d" />


*Figure 09: Branch shadow*

<img width="1102" height="666" alt="Screenshot 2026-12-30 233152" src="https://github.com/user-attachments/assets/4d5df505-1826-4fc5-8624-3ef53a5a2620" />


*Figure 10: Branches lab*

<img width="1151" height="516" alt="Screenshot 2026-12-30 233130" src="https://github.com/user-attachments/assets/035f5c73-b438-411e-bb3c-ce7e5179e1f2" />


*Figure 11: Branch waterfall*

---

## 8. Complete Decode and ALU
All RV32I instructions except FENCE, ECALL and EBREAK are decoded. All loads and stores are treated as word accesses (LW, SW).

<img width="1215" height="667" alt="Screenshot 2026-12-30 233249" src="https://github.com/user-attachments/assets/061c9251-c16c-46cf-8b7a-c8997915bfe8" />


*Figure 12: Complete instruction decode*

<img width="1177" height="665" alt="Screenshot 2026-12-30 233340" src="https://github.com/user-attachments/assets/151cfc2c-c5e4-412e-bfd0-89d10b495199" />


*Figure 13: Complete ALU*

---

## 9. Loads and Stores
The address is `rs1 + imm`. A load squashes the next two instructions, writes its data two cycles later, then refetches from `PC + 4`.

<img width="1177" height="645" alt="Screenshot 2026-12-30 233433" src="https://github.com/user-attachments/assets/aa1c8853-1ba1-4895-ba3b-c024f8242782" />


*Figure 14: Loads and stores*

<img width="1200" height="570" alt="Screenshot 2026-12-30 233500" src="https://github.com/user-attachments/assets/6285cdb6-09bd-44b5-8be7-57383df4e05a" />

*Figure 15: Load waterfall*

<img width="1072" height="710" alt="Screenshot 2026-12-30 233515" src="https://github.com/user-attachments/assets/05443523-174b-40ef-9b4c-5e48ac6474dc" />


*Figure 16: Load shadow*

<img width="1115" height="611" alt="Screenshot 2026-12-30 233530" src="https://github.com/user-attachments/assets/3139ae55-b9e5-4953-8d0d-183f6a8132f8" />


*Figure 17: Redirect loads*

<img width="1133" height="637" alt="Screenshot 2026-12-30 233624" src="https://github.com/user-attachments/assets/fc0e3f37-3d90-4743-8ef7-ca5651bda5c7" />


*Figure 18: Load data lab*

<img width="1222" height="626" alt="Screenshot 2026-12-30 233720" src="https://github.com/user-attachments/assets/242b2019-8623-4fc3-8021-395bceb1f211" />


*Figure 19: Data memory*

---

## 10. Jumps
`JAL` jumps to `PC + imm`. `JALR` jumps to `rs1 + imm`. Both write `PC + 4` to `rd` and squash two instructions.

<img width="1142" height="607" alt="Screenshot 2026-12-30 233824" src="https://github.com/user-attachments/assets/eef74901-1348-4061-9cf5-c15091a4707d" />

*Figure 21: Jumps*

---

## 11. Testbench
The program sums 1 to 9, stores the result, and loads it into x15. Simulation passes when x15 holds 45.

<img width="1250" height="558" alt="Screenshot 2026-12-30 233747" src="https://github.com/user-attachments/assets/6beada4d-7a38-48e9-8bc4-2cf7dabe157d" />

*Figure 20: Load/store in program*

---

## 12. Code
Full source:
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
   
   m4_asm(SW, r0, r10, 100)             // Store the sum in data memory (byte address 4)
   m4_asm(LW, r15, r0, 100)             // Load it back into x15
   m4_asm(JAL, r7, 00000000000000000000) // Done: jump to itself
   m4_define_hier(['M4_IMEM'], M4_NUM_INSTRS)

   |cpu
      @0
         $reset = *reset;

         // PC: redirects come from the instruction 3 cycles ahead
         $pc[31:0] = >>1$reset          ? 32'b0 :
                     >>3$valid_taken_br ? >>3$br_tgt_pc :
                     >>3$valid_load     ? >>3$inc_pc :
                     >>3$valid_jal      ? >>3$br_tgt_pc :
                     >>3$valid_jalr     ? >>3$jalr_tgt_pc :
                                          >>1$inc_pc;

         $imem_rd_en = !$reset;
         $imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];

      @1
         $inc_pc[31:0] = $pc + 32'd4;
         $instr[31:0]  = $imem_rd_data[31:0];

         // Instruction type
         $is_i_instr = $instr[6:2] ==? 5'b0000x ||
                       $instr[6:2] ==? 5'b001x0 ||
                       $instr[6:2] ==  5'b11001;
         $is_r_instr = $instr[6:2] ==  5'b01011 ||
                       $instr[6:2] ==? 5'b011x0 ||
                       $instr[6:2] ==  5'b10100;
         $is_s_instr = $instr[6:2] ==? 5'b0100x;
         $is_b_instr = $instr[6:2] ==  5'b11000;
         $is_u_instr = $instr[6:2] ==? 5'b0x101;
         $is_j_instr = $instr[6:2] ==  5'b11011;

         // Fields
         $imm[31:0] = $is_i_instr ? {{21{$instr[31]}}, $instr[30:20]} :
                      $is_s_instr ? {{21{$instr[31]}}, $instr[30:25], $instr[11:7]} :
                      $is_b_instr ? {{20{$instr[31]}}, $instr[7], $instr[30:25], $instr[11:8], 1'b0} :
                      $is_u_instr ? {$instr[31:12], 12'b0} :
                      $is_j_instr ? {{12{$instr[31]}}, $instr[19:12], $instr[20], $instr[30:21], 1'b0} :
                                    32'b0;

         $opcode[6:0] = $instr[6:0];
         $funct3[2:0] = $instr[14:12];
         $rd[4:0]     = $instr[11:7];
         $rs1[4:0]    = $instr[19:15];
         $rs2[4:0]    = $instr[24:20];

         $rs1_valid = $is_r_instr || $is_i_instr || $is_s_instr || $is_b_instr;
         $rs2_valid = $is_r_instr || $is_s_instr || $is_b_instr;
         $rd_valid  = $is_r_instr || $is_i_instr || $is_u_instr || $is_j_instr;

         // Instruction decode
         $dec_bits[10:0] = {$instr[30], $funct3, $opcode};

         $is_lui   = $dec_bits ==? 11'bx_xxx_0110111;
         $is_auipc = $dec_bits ==? 11'bx_xxx_0010111;
         $is_jal   = $dec_bits ==? 11'bx_xxx_1101111;
         $is_jalr  = $dec_bits ==? 11'bx_000_1100111;
         $is_load  = $opcode == 7'b0000011;

         $is_beq   = $dec_bits ==? 11'bx_000_1100011;
         $is_bne   = $dec_bits ==? 11'bx_001_1100011;
         $is_blt   = $dec_bits ==? 11'bx_100_1100011;
         $is_bge   = $dec_bits ==? 11'bx_101_1100011;
         $is_bltu  = $dec_bits ==? 11'bx_110_1100011;
         $is_bgeu  = $dec_bits ==? 11'bx_111_1100011;

         $is_addi  = $dec_bits ==? 11'bx_000_0010011;
         $is_slti  = $dec_bits ==? 11'bx_010_0010011;
         $is_sltiu = $dec_bits ==? 11'bx_011_0010011;
         $is_xori  = $dec_bits ==? 11'bx_100_0010011;
         $is_ori   = $dec_bits ==? 11'bx_110_0010011;
         $is_andi  = $dec_bits ==? 11'bx_111_0010011;
         $is_slli  = $dec_bits ==  11'b0_001_0010011;
         $is_srli  = $dec_bits ==  11'b0_101_0010011;
         $is_srai  = $dec_bits ==  11'b1_101_0010011;

         $is_add   = $dec_bits ==  11'b0_000_0110011;
         $is_sub   = $dec_bits ==  11'b1_000_0110011;
         $is_sll   = $dec_bits ==  11'b0_001_0110011;
         $is_slt   = $dec_bits ==  11'b0_010_0110011;
         $is_sltu  = $dec_bits ==  11'b0_011_0110011;
         $is_xor   = $dec_bits ==  11'b0_100_0110011;
         $is_srl   = $dec_bits ==  11'b0_101_0110011;
         $is_sra   = $dec_bits ==  11'b1_101_0110011;
         $is_or    = $dec_bits ==  11'b0_110_0110011;
         $is_and   = $dec_bits ==  11'b0_111_0110011;

      @2
         // Register file read
         $rf_rd_en1 = $rs1_valid;
         $rf_rd_en2 = $rs2_valid;
         $rf_rd_index1[4:0] = $rs1;
         $rf_rd_index2[4:0] = $rs2;

         // Bypass: take the value being written by the previous instruction
         $src1_value[31:0] = >>1$rf_wr_en && (>>1$rf_wr_index == $rs1) ? >>1$rf_wr_data : $rf_rd_data1;
         $src2_value[31:0] = >>1$rf_wr_en && (>>1$rf_wr_index == $rs2) ? >>1$rf_wr_data : $rf_rd_data2;

         $br_tgt_pc[31:0] = $pc + $imm;

      @3
         // Squash the two instructions behind a taken branch, load or jump
         $valid = !$reset &&
                  !(>>1$valid_taken_br || >>2$valid_taken_br ||
                    >>1$valid_load     || >>2$valid_load     ||
                    >>1$valid_jal      || >>2$valid_jal      ||
                    >>1$valid_jalr     || >>2$valid_jalr);

         // ALU
         $sltu_rslt  = $src1_value < $src2_value;
         $sltiu_rslt = $src1_value < $imm;

         $result[31:0] =
              $is_andi  ? $src1_value & $imm :
              $is_ori   ? $src1_value | $imm :
              $is_xori  ? $src1_value ^ $imm :
              ($is_addi || $is_load || $is_s_instr) ? $src1_value + $imm :
              $is_slli  ? $src1_value << $imm[4:0] :
              $is_srli  ? $src1_value >> $imm[4:0] :
              $is_srai  ? {{32{$src1_value[31]}}, $src1_value} >> $imm[4:0] :
              $is_and   ? $src1_value & $src2_value :
              $is_or    ? $src1_value | $src2_value :
              $is_xor   ? $src1_value ^ $src2_value :
              $is_add   ? $src1_value + $src2_value :
              $is_sub   ? $src1_value - $src2_value :
              $is_sll   ? $src1_value << $src2_value[4:0] :
              $is_srl   ? $src1_value >> $src2_value[4:0] :
              $is_sra   ? {{32{$src1_value[31]}}, $src1_value} >> $src2_value[4:0] :
              $is_sltu  ? {31'b0, $sltu_rslt} :
              $is_sltiu ? {31'b0, $sltiu_rslt} :
              $is_slt   ? (($src1_value[31] == $src2_value[31]) ? {31'b0, $sltu_rslt}  : {31'b0, $src1_value[31]}) :
              $is_slti  ? (($src1_value[31] == $imm[31])        ? {31'b0, $sltiu_rslt} : {31'b0, $src1_value[31]}) :
              $is_lui   ? $imm :
              $is_auipc ? $pc + $imm :
              ($is_jal || $is_jalr) ? $pc + 32'd4 :
                          32'b0;

         // Register file write (normal result, or load data 2 cycles later)
         $rf_wr_index[4:0] = >>2$valid_load ? >>2$rd : $rd;
         $rf_wr_en = (($valid && $rd_valid && !$is_load) || >>2$valid_load) && ($rf_wr_index != 5'b0);
         $rf_wr_data[31:0] = >>2$valid_load ? >>2$ld_data : $result;

         // Branches
         $taken_br = $is_beq  ? ($src1_value == $src2_value) :
                     $is_bne  ? ($src1_value != $src2_value) :
                     $is_blt  ? (($src1_value < $src2_value)  ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bge  ? (($src1_value >= $src2_value) ^ ($src1_value[31] != $src2_value[31])) :
                     $is_bltu ? ($src1_value < $src2_value) :
                     $is_bgeu ? ($src1_value >= $src2_value) :
                                1'b0;

         $valid_taken_br = $valid && $taken_br;
         $valid_load     = $valid && $is_load;
         $valid_jal      = $valid && $is_jal;
         $valid_jalr     = $valid && $is_jalr;
         $jalr_tgt_pc[31:0] = ($src1_value + $imm) & 32'hFFFFFFFE;

      @4
         // Data memory (word access)
         $dmem_wr_en = $valid && $is_s_instr;
         $dmem_rd_en = $valid_load;
         $dmem_addr[3:0] = $result[5:2];
         $dmem_wr_data[31:0] = $src2_value;

      @5
         $ld_data[31:0] = $dmem_rd_data;

   // x15 holds the value loaded back from memory
   *passed = |cpu/xreg[15]>>5$value == (1+2+3+4+5+6+7+8+9);
   *failed = *cyc_cnt > 150;

   |cpu
      m4+imem(@1)    // Instruction memory
      m4+rf(@2, @3)  // Register file: read @2, write @3
      m4+dmem(@4)    // Data memory

   m4+cpu_viz(@4)    // Visualization
\SV
   endmodule
---

## 13. Results
<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/101f98a8-b69a-405b-bc3b-b89fdeb628ab" />


| Check | Result |
|---|---|
| Compiles | |
| x15 equals 45 | |
| Passed message in log | |

---



---

## Author
**B.Madhulika**  
B.Tech ECE, Anurag University
