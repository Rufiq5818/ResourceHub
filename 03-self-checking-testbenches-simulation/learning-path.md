# 03 Self-Checking Testbenches and Simulation Verification

Verify RTL behavior systematically using testbenches, stimulus, and automated checks instead of manual waveform guessing.

## Topic progression
Non-synthesizable testbench structure -> clock and reset generation -> directed stimulus vs constrained/randomized stimulus -> tasks and functions for reusable drivers/monitors -> golden reference models and scoreboards -> self-checking assertions and waveform debugging (iverilog / vvp / GTKWave or EDA tool).

## Hands-on drill
Build a self-checking testbench for your counter or FSM that applies directed corner cases plus randomized sequences and automatically flags mismatches.

## Readiness check
Explain how a self-checking testbench catches bugs automatically, separate stimulus generation from result checking, and trace a failing simulation from log to waveform.
