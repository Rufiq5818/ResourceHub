# Learning Path 3: Self-Checking Testbenches & Waveform Simulation

## Overview
Covers verifying RTL designs systematically using testbenches that generate stimuli, automatically check expected behavior, and expose bugs through cycle-accurate waveform inspection.

## What Should Be Learned

### 1. Testbench Architecture
* Create a dedicated non-synthesizable testbench module that instantiates the Design Under Test (DUT) and connects ports cleanly.
* Write clean clock generators (with explicit clock period definitions) and reset sequences (asserting reset initially and de-asserting cleanly relative to clock edges).
* Drive structured input stimulus sequences covering normal operation, edge cases, invalid/unexpected inputs, and back-to-back transactions.

### 2. Self-Checking Verification
* Build reference/expected behavior or golden checks inside the testbench rather than relying only on visual inspection.
* Compare actual DUT outputs against expected values (`!==` / `!=` checks) and log clear diagnostic messages showing simulation time, stimulus inputs, expected output, and actual output.
* Track pass/fail counts and print a clear final summary (`PASS` or `FAIL` with error count) at the end of simulation.

### 3. Waveform Debugging
* Configure waveform dumping (`$dumpfile` and `$dumpvars`) and run simulations using `iverilog` / `vvp` or EDA Playground.
* Open `.vcd` files in GTKWave or EPWave, group related signals (clock, reset, state, inputs, outputs), and set meaningful radix formats (binary, hex, unsigned, decimal).
* Trace bugs backward from the failing cycle in the waveform to the exact signal or state transition that caused it.
