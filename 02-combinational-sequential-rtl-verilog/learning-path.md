# 02 Combinational and Sequential RTL Design in Verilog

Translate digital logic concepts into clean, readable, synthesizable Verilog RTL.

## Topic progression
Verilog modules, ports, and wire vs reg (or logic) -> continuous assign statements -> combinational always @(*) blocks -> sequential always @(posedge clk) blocks -> blocking (=) vs nonblocking (<=) assignments -> parameterized modules and generate blocks.

## Hands-on drill
Write synthesizable Verilog RTL for a parameterized counter with synchronous clear/load and a 2-to-1 / N-to-1 mux or barrel shifter.

## Readiness check
Explain when to use = versus <=, how incomplete sensitivity lists or missing defaults cause unintended latches, and how to write clean, modular RTL.
