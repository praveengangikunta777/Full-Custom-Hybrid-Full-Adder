# ⚡ High-Speed Low-Power Hybrid Full Adder — 45 nm CMOS

> **Full-Custom VLSI Design** | Cadence Virtuoso | 45 nm CMOS Technology

![VLSI](https://img.shields.io/badge/VLSI-Full_Custom_Design-purple?style=for-the-badge)
![Cadence](https://img.shields.io/badge/Cadence-Virtuoso-orange?style=for-the-badge)
![Node](https://img.shields.io/badge/Process_Node-45nm_CMOS-green?style=for-the-badge)
![PDP](https://img.shields.io/badge/PDP_Improvement-30--40%25-red?style=for-the-badge)

---

## 📋 Overview

This project presents the **full-custom transistor-level design** of a High-Speed Low-Power Hybrid Full Adder using **Cadence Virtuoso** with a **45 nm CMOS PDK**. The design leverages an optimized **6-Transistor (6T) XOR-XNOR cell** to significantly reduce transistor count and improve critical-path delay, achieving a **30–40% Power-Delay Product (PDP) improvement** over conventional CMOS full adder topologies.

---

## 🏗️ Circuit Architecture

```
┌──────────────────────────────────────────────────┐
│            Hybrid Full Adder (45nm CMOS)         │
│                                                  │
│   Inputs: A, B, Cin                              │
│                                                  │
│   ┌────────────────┐    ┌─────────────────────┐  │
│   │  Optimized 6T  │    │   Sum & Carry       │  │
│   │  XOR-XNOR Cell │──→ │   Generation Logic  │  │
│   │  (A ⊕ B / A⊙B)│    │                     │  │
│   └────────────────┘    └─────────────────────┘  │
│                                                  │
│   Outputs: Sum, Cout                             │
└──────────────────────────────────────────────────┘
```

### Key Innovation: 6T XOR-XNOR Cell

The core innovation of this design is the **optimized 6-transistor XOR-XNOR cell** that simultaneously generates both XOR and XNOR outputs using only 6 transistors, compared to the conventional 12-transistor implementation. This results in:

- 🔋 **Reduced dynamic power** — Fewer transistors = lower switching activity
- ⚡ **Improved propagation delay** — Shorter critical path
- 📐 **Smaller silicon area** — 50% transistor reduction in XOR-XNOR stage

---

## 📊 Performance Analysis

### Comparison with Conventional CMOS Full Adder

| Parameter | Conventional CMOS | Hybrid (This Work) | Improvement |
|-----------|:-----------------:|:-------------------:|:-----------:|
| Transistor Count | 28T | Reduced (Hybrid) | Significant ↓ |
| Propagation Delay | Baseline | Lower | ✅ Improved |
| Dynamic Power | Baseline | Lower | ✅ Improved |
| **Power-Delay Product (PDP)** | **Baseline** | **30–40% Lower** | **✅ 30–40%** |

### Simulation Results

- ✅ **Propagation delay** analysis confirms faster switching
- ✅ **Dynamic power** consumption is reduced significantly
- ✅ **PDP (Power-Delay Product)** improved by **30–40%** over conventional topologies
- ✅ Post-layout simulation validates pre-layout performance

---

## 🔧 Design Flow

The full-custom design flow was executed in **Cadence Virtuoso**:

| Stage | Description |
|-------|-------------|
| **Schematic Design** | Transistor-level schematic entry in Virtuoso Schematic Editor |
| **Schematic Simulation** | Pre-layout transient and DC analysis using Spectre |
| **Layout Design** | Manual transistor-level layout in Virtuoso Layout XL |
| **DRC** | Design Rule Check for 45 nm process compliance |
| **LVS** | Layout vs. Schematic verification |
| **Post-Layout Simulation** | Extracted parasitic simulation for accurate delay/power |
| **PDP Analysis** | Power-Delay Product comparison with conventional designs |

---

## 🎯 Key Achievements

- ✅ **30–40% PDP improvement** over conventional CMOS full adder topologies
- ✅ **Optimized 6T XOR-XNOR cell** — 50% transistor reduction vs. conventional 12T
- ✅ **DRC/LVS clean layout** — Verified for 45 nm design rules
- ✅ **Post-layout simulation** confirms pre-layout performance targets
- ✅ **Validated hybrid approach** for low-power VLSI arithmetic circuits

---

## 📂 Project Structure

```
├── Schematic/              # Virtuoso schematic files
├── Layout/                 # Transistor-level layout
├── Simulation/             # Spectre simulation results
│   ├── Pre-Layout/         # Schematic-level simulation
│   └── Post-Layout/        # Extracted parasitic simulation
├── Verification/           # DRC & LVS reports
├── Results/                # Performance comparison data
├── Presentation/           # Project presentation (BATCH-11.pptx)
└── Docs/                   # Project documentation
```

---

## 🛠️ Tools & Technologies

| Category | Details |
|----------|---------|
| **Design Tool** | Cadence Virtuoso (Schematic Editor + Layout XL) |
| **Simulator** | Spectre Circuit Simulator |
| **Technology** | 45 nm CMOS PDK |
| **Design Methodology** | Full-Custom (Transistor-Level) |
| **Verification** | DRC / LVS |
| **Analysis** | Propagation Delay, Dynamic Power, PDP |
| **OS** | Linux |

---

## 📐 Design Specifications

| Parameter | Value |
|-----------|-------|
| Technology Node | 45 nm CMOS |
| Design Methodology | Full-Custom |
| Supply Voltage | 1.1V |
| XOR-XNOR Cell | Optimized 6T |
| PDP Improvement | 30–40% |
| DRC Status | Clean |
| LVS Status | Clean |

---

## 📈 Applications

The hybrid full adder design is suitable for:
- **High-speed arithmetic units** in processors
- **Low-power DSP** architectures
- **Energy-efficient IoT** edge computing
- **Battery-operated devices** requiring minimal power consumption

---

## 🚀 How to Run

### Prerequisites
- Cadence Virtuoso IC Design Suite
- 45 nm CMOS PDK (Process Design Kit)
- Spectre Circuit Simulator
- Linux Operating System

### Execution Steps
1. **Open Virtuoso**: Launch Cadence Virtuoso and set up the library
2. **Schematic Entry**: Open the hybrid full adder schematic
3. **Pre-Layout Simulation**: Run Spectre transient analysis
4. **Layout Design**: View/edit the transistor-level layout
5. **DRC/LVS**: Run physical verification checks
6. **Post-Layout Simulation**: Run extracted parasitic simulation
7. **Analysis**: Compare PDP with conventional designs

---

## 👤 Author

**Praveen Gangikunta**
- 📧 Email: gangikunta.praveen777@gmail.com
- 🔗 LinkedIn: [praveengangikunta](https://linkedin.com/in/praveengangikunta)
- 🐙 GitHub: [praveengangikunta777](https://github.com/praveengangikunta777)

---

## 📜 License

This project is part of academic coursework for **M.Tech – VLSI Design** at SRM University.

---

> *This project demonstrates full-custom VLSI design expertise using Cadence Virtuoso, achieving significant power-delay improvements through innovative circuit topology.*
