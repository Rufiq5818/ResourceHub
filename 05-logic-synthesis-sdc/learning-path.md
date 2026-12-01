# 05 Logic Synthesis and Timing Constraints (SDC Basics)

Understand how RTL maps to standard cells and how timing constraints define design targets.

## Topic progression
RTL-to-gate synthesis flow -> standard cell libraries, drive strength, and area/power/delay trade-offs -> clock definitions (create_clock) and clock uncertainty -> input/output delay constraints (set_input_delay, set_output_delay) -> false paths and multicycle paths -> reading synthesis area and timing reports.

## Hands-on drill
Map a small RTL block (such as an adder/pipeline stage or FSM) and write basic clock and I/O timing constraints, then inspect slack and cell count.

## Readiness check
Explain what synthesis actually does to RTL, how setup and hold slack are defined, and when false or multicycle paths apply.
