# Quantum Teleportation Simulator

Step through the quantum teleportation protocol one gate at a time: **https://myhlow.github.io/quantum-teleportation-simulator/**

- Choose any single-qubit state |ψ⟩ (presets or θ, φ sliders).
- Step through the Bell pair, Alice's Bell measurement (CNOT, H, measure) and Bob's X and Z corrections, with the current gate highlighted on the circuit.
- Watch all 8 amplitudes |q0 q1 q2⟩ (probability and phase colour) and Bob's Bloch vector: it shrinks to the centre (maximally mixed) until the classical bits arrive, then returns to |ψ⟩ with fidelity 1.
- Force a particular measurement outcome, or run 1,000 shots to compare average fidelity with and without the two classical bits (1 versus 1/2).

Single HTML file, no dependencies, exact state-vector simulation in the browser.

Background: [Quantum Teleportation Circuit Explained with Qiskit](https://malcolmlow.com/2026/06/24/quantum-teleportation-and-why-it-isnt-cloning/) · More tools: [malcolmlow.com/tools](https://malcolmlow.com/tools/)

By [Malcolm Low](https://malcolmlow.com/about/). MIT licence.
