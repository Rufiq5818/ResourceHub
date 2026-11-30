# Learning Path 1: Digital Logic & FSM Fundamentals

## Overview
Builds the foundational hardware thinking required before writing RTL—covering combinational/sequential elements, timing basics, and Finite State Machines (Moore and Mealy) as the bridge from problem logic to hardware architecture.

## What Should Be Learned

### 1. Boolean & Combinational Logic
* Review Boolean algebra identities, De Morgan's laws, and Karnaugh map (K-map) simplification to reduce logic depth.
* Practice constructing truth tables and logic equations for multiplexers, decoders, encoders, priority encoders, adders, subtractors, and comparators.
* Draw gate-level and block-level representations so you can see how expressions turn into physical gates.

### 2. Sequential Elements & Timing Basics
* Study the difference between level-sensitive latches and edge-triggered flip-flops (D-FF), including asynchronous vs. synchronous clear/preset behavior.
* Learn the definitions and timing relationships of clock-to-Q delay ($T_{cq}$), setup time ($T_{su}$), hold time ($T_{hold}$), and combinational path delay ($T_{comb}$).
* Practice writing out the setup and hold timing inequalities on paper to see how clock period limits maximum operating frequency and how fast paths can cause hold violations.

### 3. Control vs. Datapath & FSM Modeling
* Practice splitting a problem into **control** (decisions, modes, sequencing) and **datapath** (counters, registers, arithmetic/shift operations).
* Learn the exact distinction between **Moore FSMs** (output depends only on current state) and **Mealy FSMs** (output depends on current state and current inputs), including trade-offs in state count, output timing, and glitch susceptibility.
* Practice drawing State Transition Diagrams (states, reset entry, transition conditions, and outputs) and converting them into State Transition Tables before writing any HDL.
