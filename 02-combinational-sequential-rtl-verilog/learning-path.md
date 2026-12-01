# Learning Path 2: Combinational & Sequential RTL in Verilog

## Overview
Focuses on translating hardware logic and FSM diagrams into clean, synthesizable Verilog code that behaves predictably in simulation and maps cleanly to real logic gates and registers.

## What Should Be Learned

### 1. Synthesizable Coding & Bit-Widths
* Learn which Verilog constructs are synthesizable versus simulation-only (`initial` delays, `#` delays in design blocks, file I/O, non-constant loop bounds).
* Explicitly specify bit-widths on all ports, `wire`s, and `reg`s, and match widths across assignments and arithmetic operations.
* Use `parameter` and `localparam` for configurable widths, bus sizes, and FSM state encodings instead of hardcoding magic numbers.

### 2. Blocking (`=`) vs. Non-Blocking (`<=`) Assignments
* Learn how event-driven simulation evaluates `=` (immediate update within the procedural block) versus `<=` (scheduled update at the end of the time step/delta cycle).
* Use blocking assignments (`=`) inside combinational blocks (`assign` or `always @(*)`) and non-blocking assignments (`<=`) inside sequential blocks (`always @(posedge clk ...)`).
* Practice spotting race conditions and simulation-vs.-synthesis mismatches caused by mixing `=` and `<=` improperly.

### 3. Reset & Latch Prevention
* Implement clean reset behavior (synchronous or asynchronous, active-high or active-low consistently across a module) so registers start in a known state.
* Ensure every signal assigned in a combinational block is assigned on **every** execution path (`if / else if / else` and `case` with a `default` branch) to prevent unintended latches.
* Practice structuring FSMs cleanly—such as separating state register updates, next-state logic, and output logic—and verify that all states and transitions are well-defined.
