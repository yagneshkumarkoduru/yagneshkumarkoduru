# Yagnesh Kumar Koduru

RTL design, embedded systems, and research on hardware-software co-design for physical AI.

[Portfolio](https://yagneshkumarkoduru.vercel.app/) | [GitHub](https://github.com/yagneshkumarkoduru) | India

---

## Research systems

Eight projects, one per line. Each entry carries the strongest verified result from its evidence artifacts.

| System | Focus | Headline result | Repo |
| :--- | :--- | :--- | :--- |
| **ES-FA** | Neuromorphic accelerator | 95.27% committee accuracy on SHD (93.95% best single model), within 1 point of the published state of the art; 890 ECP5 cells, 132.29 MHz, 97.71% attention bypass | [ES-FA-SNN-Accelerator](https://github.com/yagneshkumarkoduru/ES-FA-SNN-Accelerator) |
| **CCE-QOS** | QUBO scheduling | 67.74% to 70.96% feasibility sweep; IonQ chain3 p=3 72.7% ground state; -2.06% on real GPU, root-caused | [CCE-QOS](https://github.com/yagneshkumarkoduru/CCE-QOS) |
| **NPU Optimization** | Compiler passes | +19.20% polyhedral advantage on irregular workloads; 73.29x DRAM reduction; 30.2% chiplet D2D | [NPU-Optimization-Suite](https://github.com/yagneshkumarkoduru/NPU-Optimization-Suite) |
| **Limen** | Safety architecture | 98.83% on synthetic fault injection, 0.0000 FAR, 30/30 C conformance; real-world LOSO 23-28% | [Limen](https://github.com/yagneshkumarkoduru/Limen) |
| **Precision-Drive** | Motor control | 57% disturbance sag reduction vs PID at 0.70 Nm; NDOB-ISMC 21.6%/5.2% | [Precision-Drive-Dynamics](https://github.com/yagneshkumarkoduru/Precision-Drive-Dynamics) |
| **Robotic-Hydro** | Suspension control | 74.4% RMS vibration reduction with LQR across 6 ISO road profiles | [Robotic-Hydro-Suspension](https://github.com/yagneshkumarkoduru/Robotic-Hydro-Suspension) |
| **Edge-Food** | Edge vision | Conformal coverage collapse under 2% under drift; C-TTA recovery 100% on synthetic streams; real Food-101 measurement in progress | [Edge-Food-Vision-ResNet50](https://github.com/yagneshkumarkoduru/Edge-Food-Vision-ResNet50) |
| **Traffic-Sign** | AV perception | 96.14% / 98.35% on GTSRB; certified l2 radius R=0.6385 | [Autonomous-Traffic-Sign-Perception](https://github.com/yagneshkumarkoduru/Autonomous-Traffic-Sign-Perception) |

---

## Approach

Timing determinism, memory locality, and physical safety are co-designed from RTL up to control law. Synthetic benchmarks are labeled synthetic; real-world numbers are reported where they exist and stated as pending where they do not.

## Toolkit

SystemVerilog, Verilog, C/C++, Python, TypeScript. FPGA workflows on ECP5 with open-source CAD (Yosys, nextpnr, Icarus). PyTorch, Qiskit, Amazon Braket. Conformal prediction, QUBO formulation, sliding-mode control, polyhedral compilation.

---

The text of this README is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see [LICENSE](LICENSE)).
Each linked repository carries its own license.
