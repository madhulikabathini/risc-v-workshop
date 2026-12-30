# RISC-V MYTH Workshop Day 3: Digital Logic with TL-Verilog in Makerchip

This repository documents the Day 3 labs: combinational, sequential and pipelined logic, validity and state.

---

## Table of Contents
1. [Objective](#1-objective)
2. [Tools](#2-tools)
3. [Logic Gates](#3-logic-gates)
4. [Makerchip Platform](#4-makerchip-platform)
5. [Combinational Logic](#5-combinational-logic)
6. [Sequential Logic](#6-sequential-logic)
7. [Sequential Calculator](#7-sequential-calculator)
8. [Pipelined Logic](#8-pipelined-logic)
9. [Pipeline Error Conditions](#9-pipeline-error-conditions)
10. [Two-Cycle Calculator](#10-two-cycle-calculator)
11. [Validity and Clock Gating](#11-validity-and-clock-gating)
12. [Distance Accumulator](#12-distance-accumulator)
13. [Calculator with Memory](#13-calculator-with-memory)
14. [Results](#14-results)
15. [Troubleshooting](#15-troubleshooting)
16. [Repository Structure](#16-repository-structure)
17. [Conclusion](#17-conclusion)
18. [References](#18-references)

---

## 1. Objective
- Understand digital logic gates and Boolean operators.
- Design combinational, sequential and pipelined circuits in TL-Verilog.
- Use validity to build cleaner designs.
- Build a calculator step by step.

---

## 2. Tools
| Tool | Purpose |
|---|---|
| Makerchip IDE | Write and simulate TL-Verilog in the browser |
| TL-Verilog | Timing-abstract hardware description |
| SandPiper | Translates TL-Verilog to SystemVerilog |

---

## 3. Logic Gates
Basic gates and their Boolean and Verilog operators (`~`, `&`, `|`, `^`).
<img width="1337" height="707" alt="Screenshot 2026-12-28 171014" src="https://github.com/user-attachments/assets/b1fccfaf-b5d8-4915-ab3b-7b088c02d08d" />


*Figure 01: Logic gates and truth tables*

<img width="1321" height="982" alt="Screenshot 2026-12-28 171253" src="https://github.com/user-attachments/assets/dcddcfdd-f2e2-4565-9aaf-68411717eb40" />


*Figure 02: Boolean operators*

---

## 4. Makerchip Platform
Makerchip is a browser IDE for TL-Verilog with Editor, Log, Diagram, Viz and Waveform panes.

<img width="1916" height="1073" alt="Screenshot 2026-12-28 170818" src="https://github.com/user-attachments/assets/4a4d899e-9a82-4bc7-bf55-d82edb1a1503" />

*Figure 03: Workshop repository page*

<img width="1917" height="1077" alt="Screenshot 2026-12-28 171644" src="https://github.com/user-attachments/assets/f9a6f265-8fd3-41cd-a62d-e9ab62693df0" />


*Figure 04: Makerchip diagram and waveform*

---

## 5. Combinational Logic
Outputs depend only on the current inputs. This covers the full adder, ripple-carry adder, multiplexers and vectors.

Code: [`01_combinational_calculator.tlv`](labs/01_combinational_calculator.tlv)

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   m5_makerchip_module
\TLV
   $val1[31:0] = $rand1[3:0];
   $val2[31:0] = $rand2[3:0];
   $sum[31:0]  = $val1 + $val2;
   $diff[31:0] = $val1 - $val2;
   $prod[31:0] = $val1 * $val2;
   $quot[31:0] = $val1 / $val2;
   $out[31:0] = $op[1:0] == 2'd0 ? $sum  :
                $op[1:0] == 2'd1 ? $diff :
                $op[1:0] == 2'd2 ? $prod : $quot;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

<img width="1795" height="1060" alt="Screenshot 2026-12-28 171244" src="https://github.com/user-attachments/assets/873e1de0-7ec6-4eaa-be89-30c793a6ef2c" />

*Figure 05: Full adder*

<img width="1645" height="990" alt="Screenshot 2026-12-28 171310" src="https://github.com/user-attachments/assets/7af25ca5-9750-4299-add6-6b7a17bc2b8b" />


*Figure 07: Multiplexer*

<img width="1268" height="713" alt="Screenshot 2026-12-28 171427" src="https://github.com/user-attachments/assets/d35e985d-58d3-4807-84c8-d7bf5d4278a7" />


*Figure 08: Chained ternary multiplexer*

<img width="1647" height="962" alt="Screenshot 2026-12-28 171848" src="https://github.com/user-attachments/assets/49833673-47b8-4df2-97fd-8c751fba0313" />


*Figure 09: Vectors*

<img width="1728" height="1032" alt="Screenshot 2026-12-28 171913" src="https://github.com/user-attachments/assets/57426f93-4780-4660-bb50-946300d2c21d" />


*Figure 10: Combinational calculator*

---

## 6. Sequential Logic
A clock sequences flip-flops, which move the next state to the current state. `>>1$sig` is the value one cycle earlier.

Code: [`02_counter.tlv`](labs/02_counter.tlv)

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   m5_makerchip_module
\TLV
   $reset = *reset;
   $cnt[31:0] = $reset ? 0 : >>1$cnt + 1;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

<img width="1738" height="972" alt="Screenshot 2026-12-28 172123" src="https://github.com/user-attachments/assets/53592c42-68bd-4599-b2ee-ff34081b7e90" />


*Figure 11: Clock and reset*

<img width="1373" height="798" alt="Screenshot 2026-12-28 172247" src="https://github.com/user-attachments/assets/ff1c267a-e643-4403-a4a7-32c2a06b9b11" />


*Figure 12: State machine view*

<img width="1596" height="947" alt="Screenshot 2026-12-28 172333" src="https://github.com/user-attachments/assets/e9eb61a2-fed0-4bda-962e-bad94b981522" />


*Figure 13: Fibonacci series*

<img width="1768" height="1066" alt="Screenshot 2026-12-28 172504" src="https://github.com/user-attachments/assets/6623e3b7-eafa-4ec1-9f16-1cabf0014362" />

*Figure 14: Counter lab*

---

## 7. Sequential Calculator
The previous result becomes the next first operand.

Code: [`03_sequential_calculator.tlv`](labs/03_sequential_calculator.tlv)

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   m5_makerchip_module
\TLV
   $reset = *reset;
   $val1[31:0] = >>1$out;
   $val2[31:0] = $rand2[3:0];
   $sum[31:0]  = $val1 + $val2;
   $diff[31:0] = $val1 - $val2;
   $prod[31:0] = $val1 * $val2;
   $quot[31:0] = $val1 / $val2;
   $out[31:0] = $reset           ? 32'b0 :
                $op[1:0] == 2'd0 ? $sum  :
                $op[1:0] == 2'd1 ? $diff :
                $op[1:0] == 2'd2 ? $prod : $quot;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

<img width="1142" height="692" alt="Screenshot 2026-12-28 173437" src="https://github.com/user-attachments/assets/08d09d3f-d97a-495a-a656-33a1145bd3fb" />

*Figure 15: Sequential calculator*

---

## 8. Pipelined Logic
TL-Verilog places logic in stages (`@1`, `@2`, ...) and infers the flip-flops.

Code: [`05_pythagoras_pipeline.tlv`](labs/05_pythagoras_pipeline.tlv)

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   `include "sqrt32.v";
   m5_makerchip_module
\TLV
   |calc
      @1
         $aa_sq[31:0] = $aa[3:0] * $aa[3:0];
         $bb_sq[31:0] = $bb[3:0] * $bb[3:0];
      @2
         $cc_sq[31:0] = $aa_sq + $bb_sq;
      @3
         $cc[31:0] = sqrt($cc_sq);

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

<img width="1915" height="966" alt="Screenshot 2026-12-29 163515" src="https://github.com/user-attachments/assets/0e675ef1-1198-4935-85da-636b5c23bb5b" />


*Figure 16: Pythagoras pipeline*
<img width="1917" height="921" alt="Screenshot 2026-12-29 163530" src="https://github.com/user-attachments/assets/7d6636f6-6422-468d-9a4b-19f48b69adf3" />


*Figure 17: Timing-abstract view*

<img width="1898" height="1007" alt="Screenshot 2026-12-28 174240" src="https://github.com/user-attachments/assets/51e14e82-f4d2-4571-bd6a-58a1686c7ec0" />


*Figure 18: SystemVerilog vs TL-Verilog*

<img width="1915" height="1070" alt="Screenshot 2026-12-28 174350" src="https://github.com/user-attachments/assets/0ebe7817-6f5b-489e-a5e0-9dae9dce1bd5" />


*Figure 19: Retiming*

<img width="1595" height="1017" alt="Screenshot 2026-12-28 174535" src="https://github.com/user-attachments/assets/0a0b3bdb-f04b-443a-aa69-4a67e3885f5b" />


*Figure 20: High frequency*

---

## 9. Pipeline Error Conditions
Error flags are ORed together as they move down the pipeline.

Code: [`04_error_pipeline.tlv`](labs/04_error_pipeline.tlv)

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   m5_makerchip_module
\TLV
   |comp
      @1
         $err1 = $bad_input || $illegal_op;
      @3
         $err2 = $err1 || $over_flow;
      @6
         $err3 = $err2 || $div_by_zero;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

<img width="1398" height="937" alt="Screenshot 2026-12-28 180848" src="https://github.com/user-attachments/assets/196443a5-e32d-49b5-943c-1f8c69bbe959" />

*Figure 21: Error pipeline*

---

## 10. Two-Cycle Calculator
A one-bit counter marks every other cycle as valid.

Code: [`06_two_cycle_calculator.tlv`](labs/06_two_cycle_calculator.tlv)

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   m5_makerchip_module
\TLV
   |calc
      @1
         $reset = *reset;
         $valid = $reset ? 1'b0 : >>1$valid + 1'b1;
         $val1[31:0] = >>2$out;
         $val2[31:0] = $rand2[3:0];
         $sum[31:0]  = $val1 + $val2;
         $diff[31:0] = $val1 - $val2;
         $prod[31:0] = $val1 * $val2;
         $quot[31:0] = $val1 / $val2;
      @2
         $out[31:0] = ($reset || !$valid) ? 32'b0 :
                      $op[1:0] == 2'd0    ? $sum  :
                      $op[1:0] == 2'd1    ? $diff :
                      $op[1:0] == 2'd2    ? $prod : $quot;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

<img width="1758" height="1062" alt="Screenshot 2026-12-28 183001" src="https://github.com/user-attachments/assets/5d44412c-b151-4307-a37e-9e56b6ed7045" />

*Figure 22: 2-cycle calculator*

---

## 11. Validity and Clock Gating
`?$valid` computes values only when meaningful, giving easier debug and less clock toggling.

Code: [`07_calculator_validity.tlv`](labs/07_calculator_validity.tlv)

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   m5_makerchip_module
\TLV
   |calc
      @1
         $reset = *reset;
         $valid = $reset ? 1'b0 : >>1$valid + 1'b1;
         $valid_or_reset = $valid || $reset;
      ?$valid_or_reset
         @1
            $val1[31:0] = >>2$out;
            $val2[31:0] = $rand2[3:0];
            $sum[31:0]  = $val1 + $val2;
            $diff[31:0] = $val1 - $val2;
            $prod[31:0] = $val1 * $val2;
            $quot[31:0] = $val1 / $val2;
         @2
            $out[31:0] = $reset           ? 32'b0 :
                         $op[1:0] == 2'd0 ? $sum  :
                         $op[1:0] == 2'd1 ? $diff :
                         $op[1:0] == 2'd2 ? $prod : $quot;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

<img width="1832" height="957" alt="Screenshot 2026-12-29 112340" src="https://github.com/user-attachments/assets/332973af-6daa-4ae0-9437-62da2889c137" />


*Figure 23: Validity*
<img width="1831" height="955" alt="Screenshot 2026-12-29 112615" src="https://github.com/user-attachments/assets/b972d1d0-9bbf-41f7-8705-1a040defa460" />


*Figure 24: Clock gating*

---

## 12. Distance Accumulator
The hop distance is added to a running total only on valid cycles.

Code: [`08_distance_accumulator.tlv`](labs/08_distance_accumulator.tlv)

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   `include "sqrt32.v";
   m5_makerchip_module
\TLV
   |calc
      @1
         $reset = *reset;
         $valid = $rand_valid[1:0] == 2'b0;
      ?$valid
         @1
            $aa_sq[31:0] = $aa[3:0] * $aa[3:0];
            $bb_sq[31:0] = $bb[3:0] * $bb[3:0];
         @2
            $cc_sq[31:0] = $aa_sq + $bb_sq;
         @3
            $cc[31:0] = sqrt($cc_sq);
      @4
         $tot_dist[63:0] = $reset ? 64'b0 :
                           $valid ? >>1$tot_dist + $cc : >>1$tot_dist;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

<img width="1917" height="977" alt="Screenshot 2026-12-29 163908" src="https://github.com/user-attachments/assets/1a1647c8-db46-421e-b5f5-5e8a71d4b608" />


*Figure 25: Four hops*

<img width="1917" height="861" alt="Screenshot 2026-12-29 163916" src="https://github.com/user-attachments/assets/a212a6b5-25ed-4518-b689-a5ded4453485" />

*Figure 26: Accumulator pipeline*

---

## 13. Calculator with Memory
Adds store and recall operations with a 3-bit `$op`.

Code: [`09_calculator_memory.tlv`](labs/09_calculator_memory.tlv)

```tlv
\m5_TLV_version 1d: tl-x.org
\SV
   m5_makerchip_module
\TLV
   |calc
      @1
         $reset = *reset;
         $valid = $reset ? 1'b0 : >>1$valid + 1'b1;
         $valid_or_reset = $valid || $reset;
      ?$valid_or_reset
         @1
            $val1[31:0] = >>2$out;
            $val2[31:0] = $rand2[3:0];
            $sum[31:0]  = $val1 + $val2;
            $diff[31:0] = $val1 - $val2;
            $prod[31:0] = $val1 * $val2;
            $quot[31:0] = $val1 / $val2;
         @2
            $mem[31:0] = $reset           ? 32'b0 :
                         $op[2:0] == 3'd5 ? $val1 : >>2$mem;
            $out[31:0] = $reset           ? 32'b0  :
                         $op[2:0] == 3'd0 ? $sum   :
                         $op[2:0] == 3'd1 ? $diff  :
                         $op[2:0] == 3'd2 ? $prod  :
                         $op[2:0] == 3'd3 ? $quot  :
                         $op[2:0] == 3'd4 ? >>2$mem : >>2$out;

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```
<img width="1917" height="962" alt="Screenshot 2026-12-29 163646" src="https://github.com/user-attachments/assets/52631b25-31f6-4c77-a5da-03695ae65ef8" />

<img width="1762" height="987" alt="Screenshot 2026-12-30 194229" src="https://github.com/user-attachments/assets/ad749544-fb9a-40e0-adf5-032fb3794d66" />


*Figure 27: Single-value memory*

---

## 14. Results
Fill in after running each lab in Makerchip.

| Lab | Compiles | Waveform checked |
|---|---|---|
| `01_combinational_calculator.tlv` | | |
| `02_counter.tlv` | | |
| `03_sequential_calculator.tlv` | | |
| `05_pythagoras_pipeline.tlv` | | |
| `04_error_pipeline.tlv` | | |
| `06_two_cycle_calculator.tlv` | | |
| `07_calculator_validity.tlv` | | |
| `08_distance_accumulator.tlv` | | |
| `09_calculator_memory.tlv` | | |

---

## 15. Troubleshooting
| Problem | Fix |
|---|---|
| Indentation errors | Use 3 spaces, no tabs |
| Signal "used but never assigned" warning | Expected for random inputs such as `$rand2`, `$op`, `$aa` |
| `sqrt` not found | Keep the `` `include "sqrt32.v"; `` line |

---

## 16. Repository Structure
```
.
├── README.md
├── images/   # fig01.png ...
└── labs/     # 01 to 09 .tlv files
```

---

## 17. Conclusion
Day 3 moves from basic gates to a pipelined calculator with validity and memory.

---



---

## Author
**B.Madhulika**  
B.Tech ECE, Anurag University
