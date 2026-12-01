# Learning Path 4: Coding Guidelines, Linting & CDC Basics

## Overview
Focuses on catching subtle design flaws early through static lint checks and understanding Clock Domain Crossing (CDC) risks when signals move across different clock domains.

## What Should Be Learned

### 1. Coding Guidelines & Linting
* Set up a static lint tool (such as `verilator --lint-only` with warnings enabled) and run it regularly on every RTL file before moving forward.
* Learn to read and triage common lint warnings: bit-width mismatches/truncations, unused or undriven signals, inferred latches, multiple drivers, and case/blocking style issues.
* Fix root causes in the RTL rather than blindly suppressing warnings, and document any intentional waivers with a clear technical reason.
* Follow consistent naming conventions (such as active-low `_n` suffixes, clock/reset naming, and clear module/signal names) and keep module interfaces clean and documented.

### 2. Clock Domains & Metastability
* Identify every clock signal in a design and map which flip-flops and logic belong to which clock domain (synchronous vs. asynchronous/unrelated clocks).
* Understand what **metastability** is: when an asynchronous data/control signal changes close to a receiving flip-flop's setup/hold window, the flip-flop output can linger at an intermediate voltage or resolve unpredictably after the resolution window.
* Learn why combinational logic placed right before a synchronizer or feeding multiple flip-flops directly can worsen CDC issues.

### 3. Basic CDC Synchronization
* Learn how a **2-flip-flop synchronizer** works for single-bit control/level signals crossing into another clock domain, including its latency cost and why it is not a cure-all for fast pulses or multi-bit buses.
* Study **multi-bit CDC** problems (where different bits of a bus can arrive in different clock cycles, causing skew/corrupted values) and learn how **handshake protocols** or **asynchronous FIFOs** (using Gray-coded pointers) transfer multi-bit data safely.
* Practice checking every signal crossing a clock boundary to verify it has an appropriate synchronization structure.
