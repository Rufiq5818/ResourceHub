# Learning Path 6: Basic Gate-Level Simulation (GLS)

## Overview
Verifies the synthesized gate-level netlist against expected functional and reset/timing behavior before handing off the design for deeper physical implementation.

## What Should Be Learned

### 1. Gate-Level Netlist Simulation Setup
* Configure your simulation environment to compile the synthesized gate-level netlist together with the target standard cell Verilog simulation models instead of the original RTL file.
* Ensure hierarchical references or testbench connections still match properly after synthesis netlist generation.
* Run your existing self-checking testbench suite and verify that tests execute cleanly against the netlist.

### 2. Reset & `X`-Propagation Checks
* Test reset assertion and de-assertion thoroughly to confirm all sequential elements initialize cleanly without lingering unknown (`X`) states.
* Watch for `X`-pessimism or `X`-propagation through gates, multiplexers, and flip-flops when inputs or uninitialized registers are unknown.
* Fix any missing resets or uninitialized states in RTL/constraints and re-run synthesis and GLS.

### 3. Timing / SDF Basics & RTL Comparison
* Learn what an **SDF (Standard Delay Format)** file represents (cell and net delays) and how delay back-annotation works in gate-level simulation when available.
* Compare GLS simulation logs and waveforms directly against RTL simulation results to confirm identical functional behavior and catch any synthesis-introduced discrepancies early.
