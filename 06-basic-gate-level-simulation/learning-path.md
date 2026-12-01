# 06 Basic Gate-Level Simulation (GLS) and CDC Awareness

Verify post-synthesis gate-level behavior and handle signals crossing between different clock domains safely.

## Topic progression
Gate-level netlist structure and standard cell pin timing -> zero-delay vs timing-annotated gate-level simulation (SDF) -> X-propagation and uninitialized flip-flop handling -> clock domain crossing (CDC) metastability basics -> 2-FF synchronizers for control signals and handshakes/FIFOs for multi-bit data.

## Hands-on drill
Run a basic gate-level simulation on a synthesized block (including reset/X checks) and trace a single-bit signal crossing from one clock domain to another through a 2-FF synchronizer.

## Readiness check
Explain why metastability occurs on asynchronous clock crossings, why a 2-FF synchronizer isn't enough for multi-bit buses, and what gate-level simulation checks beyond RTL simulation.
