# Yagnesh Kumar Koduru

**Researcher**

[![Portfolio](https://img.shields.io/badge/portfolio-yagneshkumar.site-2563eb?style=flat-square&logo=vercel)](https://yagnesh-portfolio-eight.vercel.app/)
[![GitHub](https://img.shields.io/badge/github-yagneshkumarkoduru-181717?style=flat-square&logo=github)](https://github.com/yagneshkumarkoduru)
[![Focus](https://img.shields.io/badge/research-Physical%20AI%20%7C%20Hardware--Software%20Co--Design-059669?style=flat-square)]()
[![Hardware](https://img.shields.io/badge/hardware-FPGA%20%7C%20RTL%20%7C%20EDA%20%7C%20PCB-d97706?style=flat-square)]()

---

## 🔭 About My Work

I work on the physical boundary where compute meets real dynamics—specifically, designing domain-specific accelerators, control laws, and optimization compilers so that autonomous physical systems can operate under real-time constraints, strict power envelopes, and sensor uncertainty.

Most of my time is spent thinking about the full vertical stack: deriving differential equations and discrete optimization objectives, converting them into hardware-aware training pipelines, translating microarchitectures into synthesizable RTL, closing timing in EDA tools, and designing PCB boards and physical test fixtures.

I believe autonomous physical agents cannot rely solely on black-box neural networks: **timing determinism, memory locality, dynamic stability, and physical safety must be co-designed from silicon and board layout up to high-level control laws.**

---



- **Hardware-in-the-Loop Evidence**: We validate our systems across cycle-accurate simulations, deterministic fault-injection harnesses, and hardware-in-the-loop (HIL) testbenches before deployment on physical actuators.
- **Systems Architecture**: We are co-designing reconfigurable dataflow fabrics, real-time Cortex-M/FPGA telemetry pipelines, and low-latency safety cores to bridge the gap between high-level intelligence and physical execution.

---

## 🔬 Research Systems & Implementations

| System | Focus Area | Core Theoretical & Empirical Highlights | Repository |
| :--- | :--- | :--- | :---: |
| **ES-FA** | Neuromorphic FPGA Acceleration | Event-driven Spiking Neural Network (SNN) hardware-aware training + 4-stage pipelined LIF PE + banked synaptic BRAM arbiter + Xilinx Kria KV260 synthesizable RTL; **79.68% dynamic energy reduction** with **56.48% spike sparsity**. | [**`ES-FA-SNN-Accelerator`**](https://github.com/yagneshkumarkoduru/ES-FA-SNN-Accelerator) |
| **CCE-QOS** | NPU Compiler Optimization | Constraint-Coupled Energy (CCE) model formulated as a QUBO Hamiltonian with Adaptive Penalty Refinement (APR); **25.62% energy reduction**, **79.5% stall reduction**, and **13-point Pareto multi-objective trade-off frontier**. | [**`CCE-QOS`**](https://github.com/yagneshkumarkoduru/CCE-QOS) |
| **NPU Memory Scheduler** | Memory Hierarchy Modeling | Classical multi-heuristic scheduling (Greedy, Lookahead Tree Search, Diversity Beam Search, Tabu Annealing) with multi-tier SRAM residency, prefetch credit, spill tracking, and dual-channel bus backlog modeling; **26.47% cost reduction**. | [**`NPU-Memory-Aware-Scheduling`**](https://github.com/yagneshkumarkoduru/NPU-Memory-Aware-Scheduling) |
| **NPU Operator Fusion** | Graph Rewriting & APR | Rule-based pair/triplet operator fusion pattern matching (Conv-BatchNorm-ReLU) coupled with dynamic Lagrangian penalty adaptation to guarantee valid memory-constrained schedules. | [**`NPU-Operator-Fusion-APR`**](https://github.com/yagneshkumarkoduru/NPU-Operator-Fusion-APR) |
| **Quantum QUBO Engine** | Combinatorial Energy Modeling | Formulation of NPU operator scheduling as an Ising binary quadratic Hamiltonian with spatial/temporal tensor reuse couplings; solved via classical annealing and Qiskit QAOA statevector circuits. | [**`Quantum-QUBO-NPU-Optimization`**](https://github.com/yagneshkumarkoduru/Quantum-QUBO-NPU-Optimization) |
| **Active Hydro-Suspension** | Mechatronics & Active Control | Scaled autonomous vehicle with 2-DOF active hydraulic suspension; continuous state-space Riccati LQR vs Skyhook damping (**35.16% RMS vertical vibration reduction**); EKF observer for IMU/ToF fusion; sliding-mode preview control. | [**`Robotic-Hydro-Suspension`**](https://github.com/yagneshkumarkoduru/Robotic-Hydro-Suspension) |
| **Robust DC Motor Regulation** | Modern & Non-Linear Control | Continuous 2-state electromechanical state-space model ($[\omega, i_a]^T$), CARE LQR synthesis with **100-sample Monte Carlo parameter perturbation robustness ($\pm 25\%$)**, and Stribeck friction NDOB-ISMC (**21.6% disturbance sag reduction**). | [**`Robust-DC-Motor-Control`**](https://github.com/yagneshkumarkoduru/Robust-DC-Motor-Control) |
| **Edge Food Vision & XAI** | Safe Edge Deep Learning | ResNet-50 fine-grained food classification (**92.83% accuracy**); post-training INT8 quantization (**75.0% memory compression**, **3.2x CPU speedup**); Grad-CAM visual interpretability; Bayesian MC-Dropout & temperature scaling (**85.0% AUROC OOD detection**). | [**`Edge-Food-Vision-ResNet50`**](https://github.com/yagneshkumarkoduru/Edge-Food-Vision-ResNet50) |
| **Traffic Sign Perception** | Autonomous Vehicle Vision | Multi-scale convolutional vision pipeline with intermediate skip connections and projective geometric invariance for traffic sign recognition on GTSRB (**99.33% test accuracy**). | [**`Autonomous-Traffic-Sign-Perception`**](https://github.com/yagneshkumarkoduru/Autonomous-Traffic-Sign-Perception) |

---

## 🛠️ Technical Toolkit & Engineering Capabilities

```text
  EDA & Synthesis Tools : Siemens EDA (QuestaSim, ModelSim, Tessent DFT),
                          Synopsys (Design Compiler, PrimeTime STA, VCS),
                          Xilinx Vivado (xsim, RTL Synthesis, Implementation, Timing Closure)
  PCB & Hardware Design : Altium Designer (Multi-Layer High-Speed Routing, Controlled Impedance,
                          Differential Signal Integrity), Digital Oscilloscopes, Logic Analyzers
  Silicon & Architectures: Xilinx Kria KV260 (Zynq UltraScale+ MPSoC), ARM Cortex-M (STM32),
                          CAN Bus (ISO 11898), SPI, I2C, UART, FreeRTOS
  Languages & HDL       : SystemVerilog, Verilog, C/C++, Python, TypeScript, MATLAB/Simulink
  Control & Dynamics    : State-Space Modeling, LQR (CARE), Integral Sliding Mode Control (ISMC),
                          Nonlinear Disturbance Observers (NDOB), Extended Kalman Filter (EKF),
                          Skyhook Damping, Stribeck Friction, Bode/Nyquist Stability Analysis
  AI & Optimization     : PyTorch, Spiking Neural Networks (LIF), Post-Training INT8 Quantization,
                          Grad-CAM, Bayesian MC-Dropout, QUBO Formulation, Qiskit QAOA, ONNX
  Verification & Infra  : Cocotb, VCD Waveform Analysis, Git, Linux, CMake, Pytest, SciPy, NumPy
```

---

## 📬 Connect

- **Portfolio Website:** [yagnesh-portfolio-eight.vercel.app](https://yagnesh-portfolio-eight.vercel.app)
- **Email:** [yagneshkumarkoduru@gmail.com](mailto:yagneshkumarkoduru@gmail.com)
- **GitHub:** [@yagneshkumarkoduru](https://github.com/yagneshkumarkoduru)
- **Location:** India
