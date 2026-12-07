# Digital Product of Sums Circuit (Verilog & TKGate 2.1)

A digital circuit design that computes the product of two 4-bit sums $(a+b) \times (c+d)$ in a single manual clock cycle. Designed, simulated, and synthesized down to the CMOS gate level using **TKGate 2.1** and **Verilog HDL**.

## Overview

This project was developed for the **Logic Networks** (*Reti Logiche*) course at the *University of Urbino Carlo Bo* (DISPEA Department, A.Y. 2024/2025).

The system takes four 4-bit unsigned binary operands ($a, b, c, d$), computes two intermediate 5-bit sums using Ripple Carry Adders (RCA), and multiplies them via a $5 \times 5$ array multiplier to produce a 10-bit output (up to a maximum value of $30 \times 30 = 900$).

## Architectural Features

* **RTL Parallel Architecture**: Direct Data Flow Graph (DFG) pipeline with zero sequential control unit overhead, executing the full operation in a single manual clock pulse.
* **Custom Gate & Transistor Level Logic**: Built from basic CMOS transistor pairs (NMOS/PMOS) forming custom `NAND`, `NOR`, `NOT`, `AND`, and `EXOR` logic gates.
* **Synchronized I/O Registers**: 
  * 4 $\times$ 4-bit input registers (`REG4`) built with edge-triggered D flip-flops (`FFD`).
  * 1 $\times$ 10-bit output register (`REG10`).
* **5-bit Ripple Carry Adders (RCA)**: Cascaded Full Adders and Half Adders for 5-bit partial sum generation.
* **$5 \times 5$ Array Multiplier (`MUL2`)**: Realizes column multiplication logic using 25 AND gates, 5 Half Adders, and 15 Full Adders.
* **Formal Metric Evaluation**: Complete static timing and physical area calculation ($T_p$, $T_c$, total logic area).

## Circuit Performance Metrics

| Metric | Computed Value | Description |
| :--- | :--- | :--- |
| **Propagation Time ($T_p$)** | $106\text{ ns}$ | Critical path delay from input registers to output storage |
| **Contamination Time ($T_c$)** | $16\text{ ns}$ | Minimum output hold delay |
| **Total Area ($A$)** | $1212\text{ units}$ | Total gate and flip-flop silicon area count |

## Project Structure

```text
├── MUX2.v                                # Complete Verilog netlist (TKGate 2.1 compatible)
└── Relazione Prodotto di due somme.pdf   # Technical design report with schematics & simulation test cases
