# Digital Logic with TL-Verilog and Makerchip (RISC-V Day 3)

My Day 3 lab record: from single logic gates to pipelined, validity-aware and hierarchical designs, built in the [Makerchip IDE](https://makerchip.com/).

## Contents

| Lab | Experiment | Module |
|---|---|---|
| 1 | [Basic Logic Gates](#lab-1-basic-logic-gates) | Combinational Logic |
| 2 | [Multiplexers](#lab-2-multiplexers) | Combinational Logic |
| 3 | [Vector Addition](#lab-3-vector-addition) | Combinational Logic |
| 4 | [Combinational Calculator](#lab-4-combinational-calculator) | Combinational Logic |
| 5 | [Free-Running Counter](#lab-5-free-running-counter) | Sequential Logic |
| 6 | [Sequential Calculator](#lab-6-sequential-calculator) | Sequential Logic |
| 7 | [Errors Across a Pipeline](#lab-7-errors-across-a-pipeline) | Pipelined Logic |
| 8 | [Counter and Calculator in a Pipeline](#lab-8-counter-and-calculator-in-a-pipeline) | Pipelined Logic |
| 9 | [Two-Cycle Calculator](#lab-9-two-cycle-calculator) | Pipelined Logic |
| 10 | [Pythagorean Pipeline](#lab-10-pythagorean-pipeline) | Validity |
| 11 | [Total Distance Accumulator](#lab-11-total-distance-accumulator) | Validity |
| 12 | [Two-Cycle Calculator with Validity](#lab-12-two-cycle-calculator-with-validity) | Validity |
| 13 | [Calculator with Memory](#lab-13-calculator-with-memory) | Validity |
| 14 | [Hierarchical Pythagorean Calculator](#lab-14-hierarchical-pythagorean-calculator) | Hierarchy |

---

## Module 1: Combinational Logic

Outputs depend only on the present inputs.

### Lab 1: Basic Logic Gates

**Aim:** Build the basic gates and check every input combination.

**How it works:** Gates apply Boolean operations to binary signals. NOT inverts; AND needs all inputs high; OR needs any one high; XOR is high when inputs differ. NAND, NOR and XNOR invert AND, OR and XOR.

**Code**

```verilog
$not_out  = !$in1;
$and_out  = $in1 && $in2;
$or_out   = $in1 || $in2;
$xor_out  = $in1 ^ $in2;
$nand_out = !($in1 && $in2);
$nor_out  = !($in1 || $in2);
$xnor_out = !($in1 ^ $in2);
```

**Results**

*Screenshot*

<img width="100%" alt="Basic Logic Gates - Screenshot" src="https://github.com/user-attachments/assets/2d5e08d6-cd59-4f4d-9e3f-ff4887cd21d2?raw=true" />

*Diagram*

<img width="100%" alt="Basic Logic Gates - Diagram" src="https://github.com/user-attachments/assets/836fb407-7f03-4606-8411-2ccccd3cb26b?raw=true" />

*Waveform*

<img width="100%" alt="Basic Logic Gates - Waveform" src="https://github.com/user-attachments/assets/cc7ad8aa-72d5-4cbc-a51c-4cb3e7ad261d?raw=true" />


### Lab 2: Multiplexers

**Aim:** Design 1-bit and 8-bit 2:1 multiplexers.

**How it works:** A multiplexer forwards one of its inputs to the output. Here `$sel = 1` picks `$in1` and `$sel = 0` picks `$in2`.

**Code**

```verilog
$out = $sel ? $in1 : $in2;
```

```verilog
$out[7:0] = $sel ? $in1[7:0] : $in2[7:0];
```

**Results**

*Screenshot*

<img width="100%" alt="Multiplexers - Screenshot" src="https://github.com/user-attachments/assets/14b0b68e-9f63-4efc-9b8d-ba25878d0ad5?raw=true" />

*Diagram*

<img width="100%" alt="Multiplexers - Diagram" src="https://github.com/user-attachments/assets/091e3d5d-6451-4b63-a0d9-cad103cb8a1b?raw=true" />

*Waveform*

<img width="100%" alt="Multiplexers - Waveform" src="https://github.com/user-attachments/assets/9657dc78-1632-4de7-b439-e50eb7d29ca5?raw=true" />


### Lab 3: Vector Addition

**Aim:** Add two 4-bit vectors without losing the carry.

**How it works:** A vector groups several bits into one signal. The result is 5 bits wide so the carry is kept.

**Code**

```verilog
$out[4:0] = $in1[3:0] + $in2[3:0];
```

**Results**

*Screenshot*

<img width="100%" alt="Vector Addition - Screenshot" src="https://github.com/user-attachments/assets/75f86334-faec-4826-b975-bb8fa1e400df?raw=true" />

*Waveform*

<img width="100%" alt="Vector Addition - Waveform" src="https://github.com/user-attachments/assets/bf4aee03-d909-4e33-860c-ad1ff147444e?raw=true" />


### Lab 4: Combinational Calculator

**Aim:** Perform four arithmetic operations chosen by an opcode.

**How it works:** `$op` selects the result: `00` add, `01` subtract, `10` multiply, `11` divide. Division by zero returns 0.

**Code**

```verilog
$val1[31:0] = $rand1[3:0];
$val2[31:0] = $rand2[3:0];

$sum[31:0]  = $val1 + $val2;
$diff[31:0] = $val1 - $val2;
$prod[31:0] = $val1 * $val2;
$quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

$out[31:0] = ($op[1:0] == 2'b00) ? $sum :
             ($op[1:0] == 2'b01) ? $diff :
             ($op[1:0] == 2'b10) ? $prod :
                                   $quot;
```

**Results**

*Diagram*

<img width="100%" alt="Combinational Calculator - Diagram" src="https://github.com/user-attachments/assets/9b8f6f58-107a-44e3-9063-4f0fa3fd8ef2?raw=true" />

*Waveform*

<img width="100%" alt="Combinational Calculator - Waveform" src="https://github.com/user-attachments/assets/731b0c8f-19be-4ca0-9257-4460dedab88f?raw=true" />


---

## Module 2: Sequential Logic

Outputs also depend on stored values, updated each clock cycle.

### Lab 5: Free-Running Counter

**Aim:** Count up once every clock cycle.

**How it works:** The counter reads its own previous value with `>>1` and returns to 0 on reset. It produces 0, 1, 2, 3 and so on.

**Code**

```verilog
$reset = *reset;
$cnt[31:0] = $reset ? 0 : (>>1$cnt + 1);
```

**Results**

*Screenshot*

<img width="100%" alt="Free-Running Counter - Screenshot" src="https://github.com/user-attachments/assets/3bc65153-2865-4f8e-9605-62a5ab8a68ff?raw=true" />

*Diagram*

<img width="100%" alt="Free-Running Counter - Diagram" src="https://github.com/user-attachments/assets/01a8f6f1-5fec-48a1-b226-1dd859d5ab58?raw=true" />

*Waveform*

<img width="100%" alt="Free-Running Counter - Waveform" src="https://github.com/user-attachments/assets/b058c90b-c075-480d-b3ac-36551cfeb721?raw=true" />


### Lab 6: Sequential Calculator

**Aim:** Reuse the last result as the next operand.

**How it works:** Feeding `>>1$out` back into `$val1` gives the circuit state. Reset clears the output.

**Code**

```verilog
$reset = *reset;

$val1[31:0] = >>1$out;
$val2[31:0] = $rand2[3:0];

$sum[31:0]  = $val1 + $val2;
$diff[31:0] = $val1 - $val2;
$prod[31:0] = $val1 * $val2;
$quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

$out[31:0] = $reset ? 32'b0 :
             ($op[1:0] == 2'b00) ? $sum :
             ($op[1:0] == 2'b01) ? $diff :
             ($op[1:0] == 2'b10) ? $prod :
                                   $quot;
```

**Results**

*Screenshot*

<img width="100%" alt="Sequential Calculator - Screenshot" src="https://github.com/user-attachments/assets/3afd12e5-e025-41db-a363-30fd4c373600?raw=true" />

*Diagram*

<img width="100%" alt="Sequential Calculator - Diagram" src="https://github.com/user-attachments/assets/1ddfafeb-0596-41e0-8a25-1a28f72b1940?raw=true" />

*Waveform*

<img width="100%" alt="Sequential Calculator - Waveform" src="https://github.com/user-attachments/assets/74f916c7-1a5a-4f87-ba94-41c9b6f1d455?raw=true" />


---

## Module 3: Pipelined Logic

A long computation is split into stages that work in parallel, which can raise clock speed and throughput. Retiming moves registers to improve timing without changing behaviour.

### Lab 7: Errors Across a Pipeline

**Aim:** Collect error flags from different stages.

**How it works:** Each OR keeps the earlier errors and adds a new one: input/opcode at `@1`, overflow at `@3`, divide-by-zero at `@6`.

**Code**

```verilog
|comp
   @1
      $err1 = $bad_input || $illegal_op;

   @3
      $err2 = $err1 || $overflow;

   @6
      $err3 = $err2 || $div_by_zero;
```

**Results**

*Diagram*

<img width="100%" alt="Errors Across a Pipeline - Diagram" src="https://github.com/user-attachments/assets/27c41f56-debd-48c0-af9b-ae4102227ffb?raw=true" />

*Waveform*

<img width="100%" alt="Errors Across a Pipeline - Waveform" src="https://github.com/user-attachments/assets/fde19f55-a2f8-4b9c-b087-6c8490d9c2c0?raw=true" />


### Lab 8: Counter and Calculator in a Pipeline

**Aim:** Place both circuits in stage `@1` of `|calc`.

**How it works:** The counter advances each cycle while the calculator works on its previous output and a new operand.

**Code**

```verilog
|calc
   @1
      $reset = *reset;
      $cnt[31:0] = $reset ? 0 : (>>1$cnt + 1);

      $val1[31:0] = >>1$out;
      $val2[31:0] = $rand2[3:0];

      $sum[31:0]  = $val1 + $val2;
      $diff[31:0] = $val1 - $val2;
      $prod[31:0] = $val1 * $val2;
      $quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

      $out[31:0] = $reset ? 32'b0 :
                   ($op[1:0] == 2'b00) ? $sum :
                   ($op[1:0] == 2'b01) ? $diff :
                   ($op[1:0] == 2'b10) ? $prod :
                                         $quot;
```

**Results**

*Diagram*

<img width="100%" alt="Counter and Calculator in a Pipeline - Diagram" src="https://github.com/user-attachments/assets/725464ae-0e78-4794-b09e-fba0ed853e1e?raw=true" />

*Waveform*

<img width="100%" alt="Counter and Calculator in a Pipeline - Waveform" src="https://github.com/user-attachments/assets/aad0d137-4543-4469-9bef-3b056f8064fe?raw=true" />


### Lab 9: Two-Cycle Calculator

**Aim:** Split the calculator into two stages.

**How it works:** Stage `@1` computes all results and `@2` selects one. The output is 0 during reset or invalid cycles.

**Code**

```verilog
|calc
   @1
      $reset = *reset;
      $valid = $reset ? 1'b0 : !>>1$valid;

      $val1[31:0] = >>2$out;
      $val2[31:0] = $rand2[3:0];
      $op[1:0] = $rand1[1:0];

      $sum[31:0]  = $val1 + $val2;
      $diff[31:0] = $val1 - $val2;
      $prod[31:0] = $val1 * $val2;
      $quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

   @2
      $out[31:0] = ($reset || !$valid) ? 32'b0 :
                   ($op == 2'b00) ? $sum :
                   ($op == 2'b01) ? $diff :
                   ($op == 2'b10) ? $prod :
                                    $quot;
```

**Results**

*Diagram*

<img width="100%" alt="Two-Cycle Calculator - Diagram" src="https://github.com/user-attachments/assets/0c72c9cf-f46e-4f30-80ca-cecd4f32e3be?raw=true" />

*Waveform*

<img width="100%" alt="Two-Cycle Calculator - Waveform" src="https://github.com/user-attachments/assets/fd0af380-9be9-41c2-9f0a-61ba24c0731c?raw=true" />


---

## Module 4: Validity

A valid signal marks cycles carrying meaningful data, which simplifies control and avoids unnecessary activity.

### Lab 10: Pythagorean Pipeline

**Aim:** Compute `C = sqrt(A² + B²)` using validity.

**How it works:** `@1` squares the inputs, `@2` adds them and `@3` takes the square root (from `sqrt32.v`).

**Code**

```verilog
|calc
   ?$valid
      @1
         $aa_sq[31:0] = $aa[3:0] * $aa;
         $bb_sq[31:0] = $bb[3:0] * $bb;

      @2
         $cc_sq[31:0] = $aa_sq + $bb_sq;

      @3
         $cc[31:0] = sqrt($cc_sq);
```

**Results**

*Diagram*

<img width="100%" alt="Pythagorean Pipeline - Diagram" src="https://github.com/user-attachments/assets/2afac9cc-1d1e-41c5-aa80-6d603b8feacf?raw=true" />

*Waveform*

<img width="100%" alt="Pythagorean Pipeline - Waveform" src="https://github.com/user-attachments/assets/8026ac9d-d10e-4585-90e9-c6c472a3afe4?raw=true" />


### Lab 11: Total Distance Accumulator

**Aim:** Keep a running total of valid distances.

**How it works:** The total clears on reset, adds `$cc` when valid, and otherwise holds its value.

**Code**

```verilog
|calc
   @1
      $reset = *reset;

   ?$valid
      @1
         $aa_sq[31:0] = $aa[3:0] * $aa;
         $bb_sq[31:0] = $bb[3:0] * $bb;

      @2
         $cc_sq[31:0] = $aa_sq + $bb_sq;

      @3
         $cc[31:0] = sqrt($cc_sq);

   @4
      $tot_dist[63:0] =
         $reset ? '0 :
         $valid ? >>1$tot_dist + $cc :
                  >>1$tot_dist;
```

**Results**

*Diagram*

<img width="100%" alt="Total Distance Accumulator - Diagram" src="https://github.com/user-attachments/assets/7597f495-4843-4f25-9572-eee6d4a4da52?raw=true" />

*Waveform*

<img width="100%" alt="Total Distance Accumulator - Waveform" src="https://github.com/user-attachments/assets/f2d1d764-f2c8-4c84-a437-24f3cdc2463f?raw=true" />


### Lab 12: Two-Cycle Calculator with Validity

**Aim:** Run the calculator only for valid or reset cycles.

**How it works:** The `?$valid_or_reset` condition gates the calculation stages.

**Code**

```verilog
|calc
   @1
      $reset = *reset;
      $valid = $reset ? 1'b0 : !>>1$valid;
      $valid_or_reset = $valid || $reset;

   ?$valid_or_reset
      @1
         $val1[31:0] = >>2$out;
         $val2[31:0] = $rand2[3:0];
         $op[1:0] = $rand1[1:0];

         $sum[31:0]  = $val1 + $val2;
         $diff[31:0] = $val1 - $val2;
         $prod[31:0] = $val1 * $val2;
         $quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

      @2
         $out[31:0] = $reset ? 32'b0 :
                      ($op == 2'b00) ? $sum :
                      ($op == 2'b01) ? $diff :
                      ($op == 2'b10) ? $prod :
                                       $quot;
```

**Results**

*Diagram*

<img width="100%" alt="Two-Cycle Calculator with Validity - Diagram" src="https://github.com/user-attachments/assets/8c5e4687-388b-4683-82dc-0aad0d95a741?raw=true" />

*Waveform*

<img width="100%" alt="Two-Cycle Calculator with Validity - Waveform" src="https://github.com/user-attachments/assets/41377a87-d6d6-42bb-9d4d-ebd093f1f65b?raw=true" />


### Lab 13: Calculator with Memory

**Aim:** Store a value and recall it later.

**How it works:** A 3-bit opcode selects: `000` add, `001` subtract, `010` multiply, `011` divide, `100` recall, `101` store, `110`/`111` keep the previous result.

**Code**

```verilog
|calc
   @1
      $reset = *reset;
      $valid = $reset ? 1'b0 : !>>1$valid;
      $valid_or_reset = $valid || $reset;

   ?$valid_or_reset
      @1
         $val1[31:0] = >>2$out;
         $val2[31:0] = $rand2[3:0];
         $op[2:0] = $rand1[2:0];

         $sum[31:0]  = $val1 + $val2;
         $diff[31:0] = $val1 - $val2;
         $prod[31:0] = $val1 * $val2;
         $quot[31:0] = ($val2 != 0) ? $val1 / $val2 : 0;

      @2
         $mem[31:0] = $reset ? 32'b0 :
                      ($op == 3'b101) ? $val1 :
                                       >>2$mem;

         $out[31:0] = $reset ? 32'b0 :
                      ($op == 3'b000) ? $sum :
                      ($op == 3'b001) ? $diff :
                      ($op == 3'b010) ? $prod :
                      ($op == 3'b011) ? $quot :
                      ($op == 3'b100) ? >>2$mem :
                                        $val1;
```

**Results**

*Diagram*

<img width="100%" alt="Calculator with Memory - Diagram" src="https://github.com/user-attachments/assets/964e85c3-685a-46ac-abd9-a798f20e4ccb?raw=true" />

*Waveform*

<img width="100%" alt="Calculator with Memory - Waveform" src="https://github.com/user-attachments/assets/d0ccbc65-7040-4638-a545-96157c3792a4?raw=true" />


---

## Module 5: Hierarchy

A design is divided into small reusable blocks, reducing repeated code.

### Lab 14: Hierarchical Pythagorean Calculator

**Aim:** Reuse one block for both coordinates.

**How it works:** `/coord[1:0]` creates two instances that each square an input. Their sum is rooted in a later stage, e.g. (3, 4) gives 5 and (5, 12) gives 13.

**Code**

```verilog
\m5_TLV_version 1d: tl-x.org
\m5
\SV
   m5_makerchip_module
   `include "sqrt32.v"
\TLV
   |calc
      /coord[1:0]
         @1
            $sq[9:0] = $value[3:0] ** 2;

      @2
         $cc_sq[10:0] = /coord[0]$sq + /coord[1]$sq;

      @3
         $cc[4:0] = sqrt($cc_sq);

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

**Results**

*Diagram*

<img width="100%" alt="Hierarchical Pythagorean Calculator - Diagram" src="https://github.com/user-attachments/assets/3c9f9f07-cb56-4043-89a4-0dc03b580467?raw=true" />

*Waveform*

<img width="100%" alt="Hierarchical Pythagorean Calculator - Waveform" src="https://github.com/user-attachments/assets/ed352a73-8706-4ece-9a5f-dcd7a05d8ffb?raw=true" />

---

## What I Learned

- Writing gates, multiplexers and vector arithmetic in TL-Verilog.
- Using feedback and reset to hold state.
- Splitting logic into pipeline stages and carrying errors through them.
- Using validity to control calculations and accumulate results.
- Organising designs with hierarchy.

## References

- [Makerchip IDE](https://makerchip.com/)
- [VLSI System Design](https://www.vlsisystemdesign.com/)
- [RISC-V MYTH Workshop](https://github.com/stevehoover/RISC-V_MYTH_Workshop)
