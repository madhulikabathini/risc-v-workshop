# Assignment 2: Pipelined Arithmetic Using TL-Verilog

**Name:** B. Madhulika
**Roll No:** 24EG104D01
**Five-digit ID used:** 10401 (the last five digits of my roll number, leaving out the letter)

**Q: How did you get your five-digit ID from your roll number?**

**A:** My roll number is 24EG104D01. I removed the letters (EG and D), which gave 2410401. I then took the last five digits, **10401**.

## 1. My ID and operands
| Value | How I got it | Result |
|---|---|---|
| A | First two digits | 10 |
| B | Middle digit | 4 |
| C | Last two digits (01) | 1 |
| D | 1 + 0 + 4 + 0 + 1 | 6 |

## 2. Operation
My last digit is 1, so I had to implement **Y = (A + B) × C**. D isn't needed here.

## 3. Pipeline depth
My second-last digit is 0, so I used **two stages**. Inputs come in at @0, the addition happens at @1 and the multiplication at @2.

## 4. Valid condition
My first digit is 1, so the pipeline **accepts input every cycle** once reset is off.

## 5. Design and simulation
I wrote the design in TL-Verilog and simulated it in Makerchip. The code is in `pipeline.tlv`.

## 6. Manual calculation
Y = (10 + 4) × 1 = **14**, which shows up as `e` in hex.


## 7. Code and waveform
Code ( `pipeline.tlv`):

```
\m5_TLV_version 1d: tl-x.org
\m5
   
   // ============================================
   // Welcome, new visitors! Try the "Learn" menu.
   // ============================================
   
   //use(m5-1.0)   /// uncomment to use M5 macro library.
\SV
   // Macro providing required top-level module definition, random
   // stimulus support, and Verilator config.
   m5_makerchip_module   // (Expanded in Nav-TLV view.)
\TLV
   // Connect SV inputs to TLV pipesignals.
   |calc
      @0
         $valid = ! *reset;
         ?$valid
            $a[6:0] = 7'd10;
            $b[3:0] = 4'd4;
            $c[6:0] = 7'd1;
      @1
         ?$valid
            $sum[7:0] = $a + $b;
      @2
         ?$valid
            $y[14:0] = $sum * $c;
         $valid_out = $valid;
   
   //...
   
   // Assert these to end simulation (before the cycle limit).
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```



<img width="1911" height="1015" alt="Screenshot 2026-12-21 232956" src="https://github.com/user-attachments/assets/286ba121-c92d-470d-b2c2-701a555bcc14" />
   
<img width="1907" height="962" alt="Screenshot 2026-12-21 233040" src="https://github.com/user-attachments/assets/93e51344-128a-418d-a3d7-4afd0a93fb30" />



## 8. Understanding the waveform
While reset is high, `$valid` stays 0, so nothing new enters the pipeline. When reset goes low at cycle 0, `$valid` turns on and the inputs are a = 10 (`a` in hex), b = 4 and c = 1. One cycle later the sum is 14. One cycle after that, y becomes 14 and `valid_out` goes high. This matches my manual answer.

You can also see a short `valid_out` pulse before cycle 0. This is because `$valid` was 1 for one cycle before reset started, and that data still came out two cycles later.

## 9. How data moves cycle by cycle
| Cycle | What happens | valid_out |
|---|---|---|
| 0 | Inputs enter and valid is 1 | 0 |
| 1 | sum = 14 | 0 |
| 2 | y = 14 | 1 |
| 3 onwards | A result comes out every cycle | 1 |

## 10. Why I split the pipeline this way
The multiplication needs the sum first, so it made sense to add in one stage and multiply in the next. This keeps the logic in each stage short, which helps the circuit run at a higher clock speed. TL-Verilog adds the registers between stages on its own, so data and valid stay in step. I also chose signal widths large enough to avoid overflow.



---

**Name:** B. Madhulika  
**Roll No:** 24EG104D01
