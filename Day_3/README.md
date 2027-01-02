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

<img width="1260" height="585" alt="image" src="https://github.com/user-attachments/assets/85110996-17a8-4fb6-9263-a0b179502c68" />


*Waveform*

<img width="1262" height="582" alt="image" src="https://github.com/user-attachments/assets/a3ae4217-81b0-493d-90fa-e27eb1b315da" />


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

<img width="590" height="268" alt="image" src="https://github.com/user-attachments/assets/0068a84c-58a0-477c-9f0e-f73e63068afb" />

*Waveform*

<img width="587" height="273" alt="image" src="https://github.com/user-attachments/assets/44729ba5-8083-4621-bba7-c62f0c1dec8f" />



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

<img width="680" height="305" alt="image" src="https://github.com/user-attachments/assets/492fc078-9b61-4381-a98b-6cea47902742" />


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

<img width="687" height="317" alt="image" src="https://github.com/user-attachments/assets/2b2e55d0-8ce6-48ba-9620-2714216ecf72" />

*Waveform*

<img width="683" height="307" alt="image" src="https://github.com/user-attachments/assets/79d8bedb-beed-4993-84d4-9e2c73ea1979" />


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

<img width="1145" height="522" alt="image" src="https://github.com/user-attachments/assets/ff2e96d9-c781-429f-a731-f884c1bbe744" />

*Waveform*

<img width="1142" height="522" alt="image" src="https://github.com/user-attachments/assets/2c766db2-7e3d-4d3a-ae58-69e185662e5b" />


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

<img width="1142" height="520" alt="image" src="https://github.com/user-attachments/assets/a91394a6-af5a-4acd-b5cb-41a0a5608f35" />

*waveform*

<img width="1148" height="535" alt="image" src="https://github.com/user-attachments/assets/9f368453-3255-4029-8ae3-8c8348e0e04d" />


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

<img width="1140" height="527" alt="image" src="https://github.com/user-attachments/assets/7c88645a-bdfa-4b62-a059-469d723635d4" />


<img width="1147" height="527" alt="image" src="https://github.com/user-attachments/assets/02c7b4d3-3d56-42b3-94b2-3f4ffa677646" />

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

<img width="1147" height="536" alt="image" src="https://github.com/user-attachments/assets/114b9c31-56a3-46ff-9dca-29f278b69906" />


*Waveform*

<img width="1138" height="520" alt="image" src="https://github.com/user-attachments/assets/bccbc84c-094b-4912-ad25-4045658dfe68" />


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

<img width="1132" height="517" alt="image" src="https://github.com/user-attachments/assets/092fc79f-e50d-4a77-87a8-70b7fa26faa5" />

*Waveform*

 <img width="1157" height="522" alt="image" src="https://github.com/user-attachments/assets/d614097a-9c36-48ae-a416-5d7c1bc9d463" />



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

<img width="1128" height="508" alt="image" src="https://github.com/user-attachments/assets/681cf1a6-5876-4ac0-baa2-e112e33675f6" />

*Waveform*

<img width="1142" height="521" alt="image" src="https://github.com/user-attachments/assets/42718835-f9d1-4a1d-a4e8-87b8221367de" />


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

<img width="1142" height="531" alt="image" src="https://github.com/user-attachments/assets/b87574fd-73c5-407e-af2d-a0e91f2490ba" />

*waveform*

<img width="1147" height="533" alt="image" src="https://github.com/user-attachments/assets/28b5f193-9146-4690-9d50-a48881b5b620" />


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

<img width="1130" height="517" alt="image" src="https://github.com/user-attachments/assets/da5049f7-189e-4f27-816b-ea2680778254" />

*Waveform*

<img width="1142" height="528" alt="image" src="https://github.com/user-attachments/assets/1c5517d0-3656-496d-8316-2af1836a9519" />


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

<img width="1137" height="521" alt="image" src="https://github.com/user-attachments/assets/c7474dcc-b904-4fb5-814c-480bdbb728c3" />

*Waveform*

<img width="1140" height="520" alt="image" src="https://github.com/user-attachments/assets/36f91e89-19ad-4f36-9611-db04079126b5" />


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

<img width="1140" height="527" alt="image" src="https://github.com/user-attachments/assets/4aecab7a-a966-483a-82e0-11113f9a90df" />


*Waveform*

<img width="1147" height="532" alt="image" src="https://github.com/user-attachments/assets/e4dd5d35-681b-4bd1-9e82-4a25ef9635b9" />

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
