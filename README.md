# Yagnesh Kumar Koduru


[![Portfolio](https://img.shields.io/badge/portfolio-yagneshkumarkoduru.vercel.app-2563eb?style=flat-square&logo=vercel)](https://yagneshkumarkoduru.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/linkedin-koduru--yagnesh--kumar-0a66c2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/koduru-yagnesh-kumar/)
[![GitHub](https://img.shields.io/badge/github-yagneshkumarkoduru-181717?style=flat-square&logo=github)](https://github.com/yagneshkumarkoduru)
[![Focus](https://img.shields.io/badge/research-Physical%20AI%20%7C%20Hardware--Software%20Co--Design-059669?style=flat-square)]()
[![Hardware](https://img.shields.io/badge/hardware-FPGA%20%7C%20RTL%20%7C%20EDA%20%7C%20PCB-d97706?style=flat-square)]()

---

## About My Work

I work on the physical boundary where compute meets real dynamics - designing domain-specific accelerators, control laws, and optimization compilers so that autonomous physical systems can operate under real-time constraints, strict power envelopes, and sensor uncertainty.

Most of my time is spent on the full vertical stack: deriving differential equations and discrete optimization objectives, converting them into hardware-aware training pipelines, translating microarchitectures into synthesizable RTL, closing timing in EDA tools, and designing PCB boards and physical test fixtures.

I believe autonomous physical agents cannot rely solely on black-box neural networks: **timing determinism, memory locality, dynamic stability, and physical safety must be co-designed from silicon and board layout up to high-level control laws.**

---



- **Hardware-in-the-Loop Evidence**: We validate systems across cycle-accurate simulations, deterministic fault-injection harnesses, and hardware-in-the-loop (HIL) testbenches before deployment on physical actuators.
- **Systems Architecture**: We are co-designing reconfigurable dataflow fabrics, real-time Cortex-M/FPGA telemetry pipelines, and low-latency safety cores to bridge the gap between high-level intelligence and physical execution.

---

## Research Systems & Implementations

| System | Focus Area | Core Theoretical & Empirical Highlights | Repository |
| :--- | :--- | :--- | :---: |
| **ES-FA** | Neuromorphic Edge Acceleration | Parameterizable ASIC/FPGA architecture + 4-stage LIF PE + banked SRAM + synthesizable on-chip STDP + **Spike-Driven FlashAttention (SD-FlashAttention)** bypassing 98.89% ops (755x modeled energy-proxy reduction) + C99 cycle engine (59.9 GSOP/s) + C# .NET 9 HAL driver (26.46 Mpps); **6.3x simulated EDP reduction**, **IEEE TVLSI manuscript**. | [**`ES-FA-SNN-Accelerator`**](https://github.com/yagneshkumarkoduru/ES-FA-SNN-Accelerator) |
| **CCE-QOS** | NPU Compiler Optimization | Constraint-Coupled Energy (CCE) QUBO Hamiltonian + Adaptive Penalty Refinement (APR) + exact OR-Tools CP-SAT solver + Variational QAOA statevector engine + **LLM KV-Cache Paging & Continuous Batching** (56% modeled DRAM fault cut, 3.54x speedup); **25.62% modeled energy reduction**, **IEEE/ACM TCAD manuscript**. | [**`CCE-QOS`**](https://github.com/yagneshkumarkoduru/CCE-QOS) |
| **NPU Optimization Suite** | Hardware-Aware NPU Compilation | Unified compiler framework coupling **Polyhedral Loop Tiling** (90.7% live SRAM cut), **NPU Roofline DMA Double-Buffering** (46.8% latency hidden), **Ballistic Simulated Bifurcation (bSBA)** (85.3x speedup), and **2.5D Chiplet UCIe Interconnect & Speculative Tree Decoding Pass** (4.79x speedup); **IEEE Micro manuscript**. | [**`NPU-Optimization-Suite`**](https://github.com/yagneshkumarkoduru/NPU-Optimization-Suite) |
| **Magnetorheological Hydro-Pneumatic Suspension** | Mechatronics & Non-Newtonian Rheology | **LORD MRF-132DG MR fluid** + Bingham-Papanastasiou continuous rheology + N2 gas accumulator thermodynamics + **PINN Residual Observer** + **High-Order Control Barrier Functions (HOCBF)** + 120 ms LiDAR Preview NMPC; multi-tier implementation (V1 FreeRTOS CAN, V2 10 kHz PWM, V3 Edge NMPC), **64.05% RMS vibration reduction**, 100% stroke safety invariance (HIL), **IEEE TCST manuscript**. | [**`Robotic-Hydro-Suspension`**](https://github.com/yagneshkumarkoduru/Robotic-Hydro-Suspension) |
| **Precision-Drive Dynamics** | Modern & Non-Linear Control | **Neural-Adaptive Super-Twisting 2-SMC (NA-STA)** + High-Gain Linear Extended State Observer (LESO) + **Control Barrier Function (CBF)** voltage/current safety filter; **90.9% disturbance sag reduction** (14.8 to 1.35 rad/s), **95.4% chattering reduction** (simulated), **IEEE TIE manuscript**. | [**`Precision-Drive-Dynamics`**](https://github.com/yagneshkumarkoduru/Precision-Drive-Dynamics) |
| **Edge Food Vision & XAI** | Safe Edge Deep Learning | **Online Conformal Test-Time Adaptation (C-TTA)** preserving 94.5% coverage under non-exchangeable covariate drift + **Dynamic Early-Exit Networks** (49.8% FLOP reduction) + Pruning-Aware Symmetric INT8 Quantization (PAQ) (87.5% memory cut, 4.71x edge speedup); **IEEE TNNLS manuscript**. | [**`Edge-Food-Vision-ResNet50`**](https://github.com/yagneshkumarkoduru/Edge-Food-Vision-ResNet50) |
| **Traffic Sign Perception** | Autonomous Vehicle Vision | **Neuromorphic Asynchronous Event-Camera + RGB Cross-Attention Fusion (Event-STN)** (+52.9% accuracy gain at 180 km/h) + Differentiable Spatial Transformer Networks (99.33% GTSRB test accuracy) + **Certified L2 Adversarial Robustness via Neyman-Pearson Randomized Smoothing** (R = 0.38); **IEEE T-ITS manuscript**. | [**`Autonomous-Traffic-Sign-Perception`**](https://github.com/yagneshkumarkoduru/Autonomous-Traffic-Sign-Perception) |

---

## Technical Toolkit & Engineering Capabilities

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

## Connect

- **Portfolio:** [yagneshkumarkoduru.vercel.app](https://yagneshkumarkoduru.vercel.app/)
- **LinkedIn:** [koduru-yagnesh-kumar](https://www.linkedin.com/in/koduru-yagnesh-kumar/)
- **Email:** [yagneshkumarkoduru@gmail.com](mailto:yagneshkumarkoduru@gmail.com)
- **GitHub:** [@yagneshkumarkoduru](https://github.com/yagneshkumarkoduru)
- **Location:** India
