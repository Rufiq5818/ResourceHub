# Learning Path 5: Logic Synthesis & Timing Constraints (SDC)

## Overview
Bridges RTL code and gate-level hardware by transforming Verilog into a gate-level netlist using a standard cell library and timing constraints (SDC) while balancing Area, Power, and Timing (PPA).

## What Should Be Learned

### 1. RTL-to-Netlist Conversion
* Learn what a synthesis tool does during elaboration, optimization, and technology mapping—turning RTL into standard cells (NAND, NOR, INV, MUX, DFF, etc.) from a target **standard cell library (`.lib`)**.
* Inspect the generated **gate-level netlist** and cell/area reports to see how your `if/else`, `case`, counters, and FSMs map to actual hardware cells.
* Understand how synthesis can rename/restructure internal nets and optimize away constant or unused logic.

### 2. SDC Timing Constraints
* Learn how to write basic **SDC (Synopsys Design Constraints)** commands to tell the tool about your design's timing environment: `create_clock` (defining clock period and waveform), `set_input_delay`, and `set_output_delay`.
* Understand why unconstrained I/O ports or missing clock definitions give misleading timing results.
* Learn the high-level purpose of timing exceptions/attributes (such as false paths or multicycle paths) and why they should only be used when architecturally justified.

### 3. PPA Trade-Offs & Timing Reports
* Learn how to read synthesis **timing reports** (arrival time, required time, setup slack, hold slack, and critical/worst paths) and **area/power summaries**.
* Understand **PPA (Power, Performance/Timing, Area)** trade-offs: tightening clock period or adding pipeline stages can improve timing/frequency at the cost of extra flip-flops (area and dynamic power), while heavy gate sizing can affect power and area.
* Practice improving a failing timing path by simplifying combinational logic, balancing expressions, or inserting pipeline registers.
