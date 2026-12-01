# 04 RTL Coding Guidelines and Lint-Safe Design

Write portable, bug-resistant RTL that follows industry coding conventions and passes static lint checks cleanly.

## Topic progression
Naming conventions and file/module organization -> width matching and signed/unsigned arithmetic rules -> single-driver rules and avoiding multiple drivers -> latch-free combinational coding -> reset hygiene and clean clock/reset boundaries -> running lint checks and resolving warnings.

## Hands-on drill
Audit one of your earlier Verilog modules against lint rules—fix bit-width mismatches, unused signals, or ambiguous assignments and re-run simulation.

## Readiness check
Identify common lint warnings in Verilog RTL, explain why width mismatches or multiple drivers cause subtle bugs, and keep RTL clean without suppressing real issues carelessly.
