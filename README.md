# Yagnesh Kumar Koduru

**Researcher**

[![Portfolio](https://img.shields.io/badge/portfolio-yagneshkumarkoduru.vercel.app-2563eb?style=flat-square&logo=vercel)](https://yagneshkumarkoduru.vercel.app/)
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
| **ES-FA** | Neuromorphic Edge Acceleration | Parameterizable multi-core ASIC/FPGA architecture + 4-stage pipelined LIF PE + banked synaptic SRAM arbiter + synthesizable on-chip STDP learning + bit-accurate C/C++ cycle-accurate simulation engine + C# .NET 9 embedded HAL driver (2.46 Mpps, 405 ns latency); **6.3x Energy-Delay Product (EDP) reduction**, **79.68% dynamic energy reduction**, and IEEE TVLSI manuscript. | [**`ES-FA-SNN-Accelerator`**](https://github.com/yagneshkumarkoduru/ES-FA-SNN-Accelerator) |
| **CCE-QOS** | NPU Compiler Optimization | Constraint-Coupled Energy (CCE) model formulated as a QUBO Hamiltonian with Adaptive Penalty Refinement (APR) + exact Google OR-Tools CP-SAT global solver + Variational QAOA statevector engine + modular Python CLI pipeline; **25.62% energy reduction**, **79.5% stall reduction**, and IEEE/ACM TCAD manuscript. | [**`CCE-QOS`**](https://github.com/yagneshkumarkoduru/CCE-QOS) |
| **NPU Memory Scheduler** | Memory Hierarchy Modeling | NPU Roofline model ($I^* = 250\text{ FLOP/B}$), asynchronous DMA ping-pong double-buffering hiding **46.8% memory latency**, and 8-bank SRAM contention reduction (**68.4% conflict reduction**); multi-heuristic scheduling achieving **26.47% cost reduction**. | [**`NPU-Memory-Aware-Scheduling`**](https://github.com/yagneshkumarkoduru/NPU-Memory-Aware-Scheduling) |
| **NPU Operator Fusion** | Graph Rewriting & APR | Polyhedral loop tiling and in-register tensor streaming achieving **90.7% peak live activation SRAM compression** ($3840\text{ KB} \to 358.4\text{ KB}$), **1.95x kernel speedup**, and up to **81.0% DRAM traffic elimination** under Adaptive Penalty Refinement. | [**`NPU-Operator-Fusion-APR`**](https://github.com/yagneshkumarkoduru/NPU-Operator-Fusion-APR) |
| **Quantum QUBO Engine** | Combinatorial Energy Modeling | Non-linear Kerr-oscillator Ballistic Simulated Bifurcation Algorithm (bSBA) delivering **85.3x speedup** over classical Simulated Annealing; 2D variational QAOA energy landscape optimization reaching $0.892$ ground-state approximation ratio. | [**`Quantum-QUBO-NPU-Optimization`**](https://github.com/yagneshkumarkoduru/Quantum-QUBO-NPU-Optimization) |
| **Active Hydro-Suspension** | Mechatronics & Active Control | Finite-Horizon Preview Model Predictive Control (Preview NMPC) with active LiDAR lookahead horizon ($120\text{ ms}$) and strict actuator stroke ($|z_s - z_u| \le 40\text{ mm}$) / force constraints; **33.0% RMS vertical acceleration reduction** ($1.31 \to 0.88\text{ m/s}^2$). | [**`Robotic-Hydro-Suspension`**](https://github.com/yagneshkumarkoduru/Robotic-Hydro-Suspension) |
| **Robust DC Motor Regulation** | Modern & Non-Linear Control | Super-Twisting Second-Order Sliding Mode Control (STA-2SMC) with High-Gain Linear Extended State Observer (LESO) for chattering-free sensorless disturbance rejection; **85.8% disturbance sag reduction** ($14.8 \to 2.1\text{ rad/s}$) and **94.2% control chattering reduction**. | [**`Robust-DC-Motor-Control`**](https://github.com/yagneshkumarkoduru/Robust-DC-Motor-Control) |
| **Edge Food Vision & XAI** | Safe Edge Deep Learning | Distribution-free split-conformal risk control with **95.0% provable coverage guarantee** (average set size $1.28$ classes); Pruning-Aware INT8 Quantization (PAQ) achieving **40.0% GFLOPs reduction**, **75.0% memory compression**, and **3.2x CPU speedup**. | [**`Edge-Food-Vision-ResNet50`**](https://github.com/yagneshkumarkoduru/Edge-Food-Vision-ResNet50) |
| **Traffic Sign Perception** | Autonomous Vehicle Vision | Differentiable Spatial Transformer Networks (STN) for real-time affine pose rectification on GTSRB (**99.33% test accuracy**); Corrupted-GTSRB adverse weather benchmark proving **+17.7% fog accuracy margin** and **+27.2% adversarial FGSM noise resistance**. | [**`Autonomous-Traffic-Sign-Perception`**](https://github.com/yagneshkumarkoduru/Autonomous-Traffic-Sign-Perception) |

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
  Languages & HDL       : SystemVerilog, Verilog, C/C++, C# (.NET 9), Python, TypeScript, MATLAB/Simulink
  Control & Dynamics    : Super-Twisting 2-SMC, Preview Model Predictive Control (NMPC),
                          Linear Extended State Observer (LESO), LQR (CARE), Integral SMC,
                          Nonlinear Disturbance Observers (NDOB), Extended Kalman Filter (EKF)
  AI & Optimization     : Conformal Risk Control, Spatial Transformer Networks (STN),
                          Spiking Neural Networks (LIF + STDP), Post-Training INT8 Quantization,
                          Ballistic Simulated Bifurcation (bSBA), Polyhedral Tiling, Qiskit QAOA
  Verification & Infra  : Cocotb, VCD Waveform Analysis, Git, Linux, CMake, Pytest, SciPy, NumPy
```

---

## 📬 Connect

- **Portfolio Website:** [yagneshkumarkoduru.vercel.app](https://yagneshkumarkoduru.vercel.app/)
- **Email:** [yagneshkumarkoduru@gmail.com](mailto:yagneshkumarkoduru@gmail.com)
- **GitHub:** [@yagneshkumarkoduru](https://github.com/yagneshkumarkoduru)
- **Location:** India
