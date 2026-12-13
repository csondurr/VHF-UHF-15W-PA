# VHF-UHF-15W-PA — 70–540 MHz Wideband Dual-Band RF Power Amplifier

<p align="center">
  <img src="https://img.shields.io/badge/Frequency-70%E2%80%93540%20MHz-0052CC?style=for-the-badge" alt="Frequency">
  <img src="https://img.shields.io/badge/Output%20Power-10%E2%80%9313%20W%20CW-2EA043?style=for-the-badge" alt="Output Power">
  <img src="https://img.shields.io/badge/Total%20Gain-35%E2%80%9346%20dB-6E40C9?style=for-the-badge" alt="Gain">
  <img src="https://img.shields.io/badge/Stability-K%20%3E%2011.1%20(Unconditional)-1F883D?style=for-the-badge" alt="Stability">
  <img src="https://img.shields.io/badge/PCB-2--Layer%200.8mm%20FR--4%20(2oz)-D97706?style=for-the-badge" alt="PCB">
  <img src="https://img.shields.io/badge/KiCad%209%20ERC%20%2F%20DRC-0%20Errors%20%7C%200%20Warnings-brightgreen?style=for-the-badge" alt="ERC DRC">
  <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-D1242F?style=for-the-badge" alt="License">
</p>

> **Overview (EN):** **VHF-UHF-15W-PA** is a cost-optimized, 3-stage, dual-band wideband RF power amplifier engineered to cover **70 MHz to 540 MHz** continuously (~2.95 octaves) at **10–13 W CW** directly from low-level SDR or lab signal generator drives (`0 to +5 dBm`). Designed on an economical **2-layer `0.8 mm` FR-4 (`2 oz` Cu)** substrate, the entire cascade was verified in **Keysight ADS 2025** (`S-Parameter` & 5th-order `Harmonic Balance`), audited through independent **PDR/CDR Red-Team reviews**, and finalized in **KiCad 9** with **0 ERC/DRC Errors and 0 Warnings**.
>
> **Özet (TR):** **VHF-UHF-15W-PA**, düşük seviyeli SDR veya sinyal jeneratörü girişinden (`0..+5 dBm`) doğrudan **10–13 W** çıkış üreten, **70–540 MHz** bandını kesintisiz kapsayan, ekonomik **2 katmanlı `0.8 mm` FR-4 (`2 oz` bakır)** üzerine tasarlanmış 3 kademeli çift-bantlı RF güç yükseltecidir. Tam zincir **Keysight ADS 2025** ile doğrulanmış, bağımsız **PDR/CDR Kırmızı Takım** denetimlerinden geçirilmiş ve **KiCad 9** üzerinde **0 Hata / 0 Uyarı** ile üretime hazır hale getirilmiştir.

---

## Table of Contents

1. [Key Technical Specifications](#1-key-technical-specifications)
2. [Why Dual-Band Switched Architecture?](#2-why-dual-band-switched-architecture)
3. [System Architecture & Protection Block Diagram](#3-system-architecture--protection-block-diagram)
4. [PCB 3D Render & 2-Layer RF Layout Engineering](#4-pcb-3d-render--2-layer-rf-layout-engineering)
5. [Keysight ADS 2025 Simulation Performance](#5-keysight-ads-2025-simulation-performance)
6. [Independent Red-Team Design Reviews (PDR & CDR)](#6-independent-red-team-design-reviews-pdr--cdr)
7. [Hardware Bring-Up & Acceptance Test Procedure (ATP)](#7-hardware-bring-up--acceptance-test-procedure-atp)
8. [Repository Contents & Documentation](#8-repository-contents--documentation)
9. [Intellectual Property & Access Notice](#9-intellectual-property--access-notice)

---

## 1. Key Technical Specifications

| Parameter | Design Target | Verified Result (ADS 2025 / KiCad 9) | Status |
| :--- | :---: | :---: | :---: |
| **Operating Frequency Range** | 70 – 540 MHz | **70 – 540 MHz** (Band 1: 70–240 MHz / Band 2: 240–540 MHz) | PASS |
| **RF Input Drive Level** | 0 to +5 dBm (SDR-ready) | **0.0 to +5.0 dBm** (1 – 3.2 mW) | PASS |
| **CW Output Power ($P_{\text{out}}$)** | 10 – 15 W | **10.2 – 13.0 W** across full band | PASS |
| **Small-Signal Cascade Gain ($S_{21}$)** | > 35 dB | **41.8 – 46.6 dB** | PASS |
| **Large-Signal System Gain** | > 33 dB | **35.3 – 41.2 dB** | PASS |
| **Input Return Loss ($S_{11}$)** | $\le -12\text{ dB}$ | **$\le -23.0\text{ dB}$** (VSWR $< 1.16:1$) | PASS |
| **Rollett Stability Factor ($K$)** | $> 1.0$ | **$K_{\min} = 11.16$** (Unconditionally Stable) | PASS |
| **Total System PAE** | $> 40\%$ | **45.8% – 66.5%** | PASS |
| **DC Supply Rail** | 12.0 – 12.5 V | **12.5 V nominal** (12.0 V recommended for extra $V_{DS}$ margin) | PASS |
| **PCB Stackup & Dimensions** | Lowest-cost 2-Layer | **2-Layer, `0.8 mm` FR-4, `2 oz` Cu, `145 × 90 mm`** | PASS |
| **CAD Quality Gate (ERC & DRC)** | 0 Errors, 0 Warnings | **0 ERC Errors/Warnings \| 0 DRC Errors/Warnings** | PASS |

---

## 2. Why Dual-Band Switched Architecture?

Designing a single-path `12.5 V` silicon RF power amplifier across **70–540 MHz (~2.95 octaves)** faces three hard physical barriers proven analytically and in nonlinear Harmonic Balance simulation:

1. **Bode-Fano & Load-Line Impedance Ratio:** At `12.5 V`, achieving `10–15 W` requires a low drain load impedance, while device input/output reactances swing dramatically from capacitive at VHF to strongly inductive above `300 MHz`.
2. **Ferrite Core Loss & Leakage Resonance:** Conventional binocular ferrite transformers exhibit rapidly rising leakage inductance and core losses above `150–200 MHz`, causing output power collapse and dangerous drain voltage spikes approaching the `30 V` $V_{DSS,\max}$ limit.
3. **Passive Diplexer vs. Cold-Switched RF Relay Trade-Off:** A 5th-order Butterworth LC diplexer at `240 MHz` was simulated in ADS 2025 alongside a switched RF relay topology. While the diplexer looked flat in small-signal S-parameters, nonlinear Harmonic Balance revealed severe reactive load-pull at the `240 MHz` crossover (output dropped to `6.4 W` and peak drain voltage spiked to `30.4 V`). **Cold-switched RF relays** eliminated crossover load-pull completely and allowed DC bias shutoff of the inactive final stage.

**Resulting Solution:**
- **Band 1 (`70 – 240 MHz`):** Broadband transformer-coupled Class AB stage with resistive-inductive gain flattening and negative feedback.
- **Band 2 (`240 – 540 MHz`):** **100% Ferrite-Free** multi-section air-core reactive output network — eliminating ferrite heating while providing intrinsic harmonic suppression (`-37 to -94 dBc`).

---

## 3. System Architecture & Protection Block Diagram

```mermaid
flowchart LR
    IN["RF IN (50 Ohm, 0 to +5 dBm)"] --> PRE["Stage 1: Wideband Pre-Driver (+5 V)"]
    PRE --> PAD["Interstage Stabilization Pad"]
    PAD --> DRV["Stage 2: 1 W Wideband Driver (+7.2 V)"]
    DRV --> SW1["Input RF Switch (Cold-Switched)"]

    SW1 -- "Band 1: 70–240 MHz" --> PA1["Final PA Stage 1 (Class AB, 12.5 V)"]
    SW1 -- "Band 2: 240–540 MHz" --> PA2["Final PA Stage 2 (Ferrite-Free, 12.5 V)"]

    PA1 --> SW2["Output RF Switch (Cold-Switched)"]
    PA2 --> SW2
    SW2 --> OUT["RF OUT (50 Ohm, 10–13 W)"]

    DC["12.5 V DC + Fuse + TVS + Reverse Polarity + EMI Pi-Filter"] --> REG["Cascaded Regulation (+7.2 V / +5.0 V)"]
    REG --> BIAS["Independent Fail-Safe Bias & Heatsink Thermal Tracking"]
    CTRL["PTT_EN & BAND_SEL Interlock"] --> BIAS
    CTRL --> SW1
    CTRL --> SW2
    BIAS --> PA1
    BIAS --> PA2
```

### Integrated Protection & Reliability Features
- **DC Input Hardening:** Fast-acting input fuse, `15 V` TVS surge suppressor, low-$R_{DS(\text{on})}$ P-MOSFET reverse-polarity protection, and conducted EMI Pi-filter.
- **Fail-Safe Gate Biasing:** Independent multi-turn bias trimmers per MOSFET backed by dedicated Gate-to-GND fail-safe pull-down resistors (preventing destructive runaway if a trimmer wiper opens) and a heatsink-mounted active thermal compensation element.
- **Cold-Switching Discipline:** Band switching is interlocked to occur exclusively while `PTT = OFF` (zero RF power), protecting RF relay contacts from hot-switching arcs.

---

## 4. PCB 3D Render & 2-Layer RF Layout Engineering

![PCB 3D Top and Bottom Render](assets/pcb_3d_render.png)

### Key Physical & RF Layout Engineering Decisions
- **Why `0.8 mm` 2-Layer FR-4 (`2 oz` Cu)?** Standard `1.6 mm` FR-4 requires a wide `~2.95 mm` `50 Ω` microstrip and suffers from high via inductance at `540 MHz`. Selecting **`0.8 mm` 2-layer FR-4** halves via inductance and yields a clean **`1.48 mm` `50 Ω` microstrip width** that mates directly with SMD RF components — at the exact same standard 2-layer fabrication cost.
- **Strict RF / DC Zoning (`145 × 90 mm`):**
  - **Upper Half (`RF Zone`):** Straight, ruler-flat left-to-right RF signal path (`45°` mitered bends, zero sharp `90°` RF corners) with symmetrical `40 mm` spacing along the top heatsink edge for the two final RF MOSFETs and the central thermal sensor.
  - **Lower Half (`DC & Bias Zone`):** Cleanly separated power regulation, protection, control header, and bias trimmers beneath a dedicated silkscreen/keepout boundary.
  - **Bottom Layer (`B.Cu`):** >99% unbroken solid ground plane stitched with **291 ground vias** (`< λ/20` spacing along RF corridors and directly beneath SMD/TO-220 ground pads).

### Layout Optimization Progress (Rev1 → Rev2 Final)

| Engineering Metric | Rev1 (Initial Pass) | Rev2 (Production-Ready Final) | Improvement |
| :--- | :---: | :---: | :---: |
| **Board Footprint** | `128 × 82 mm` (104.9 cm²) | **`145 × 90 mm` (130.5 cm²)** | +24% cleaner, hand-solder friendly |
| **Heatsink Edge Symmetry** | 25 mm spacing | **40 mm exact symmetry (PA1 – Sensor – PA2)** | Improved thermal spreading |
| **RF Zone `B.Cu` Ground Interruptions** | `229.5 mm` (68 segments) | **`78.9 mm` (35 short jumps)** | **-66% ground plane cuts** |
| **RF Routing Geometry** | 90° Manhattan turns | **45° mitered linear `1.48 mm` 50 Ω path** | Lower parasitic discontinuity |
| **Ground Stitching Vias** | 264 vias | **291 vias** (`< λ/20` at 540 MHz) | Lower return-path inductance |
| **KiCad 9 Schematic ERC** | 0 Errors, 262 Warnings | **0 Errors, 0 Warnings** | **100% clean** |
| **KiCad 9 PCB DRC (`--severity-all`)** | 0 Errors, 159 Warnings | **0 Errors, 0 Warnings** | **100% clean** |

---

## 5. Keysight ADS 2025 Simulation Performance

![Keysight ADS 2025 Full-Chain Performance](assets/ads_simulation_performance.png)

All simulations were executed in **Keysight ADS 2025 (`hpeesofsim`)** using finite-$Q$ inductors/capacitors, realistic transformer coupling factors ($k < 1$), package parasitics, and 5th-order Harmonic Balance (HB) analysis.

### 5.1 Small-Signal S-Parameter & Stability Summary (`70 – 540 MHz`)

| Stage / Configuration | Frequency Band | Gain ($S_{21}$) | Worst-Case $S_{11}$ | Minimum Rollett $K$ | Stability Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **2-Stage Driver Chain** | 70 – 540 MHz | 29.7 – 31.4 dB | -23.9 dB | 4.50 | Unconditional |
| **Full 3-Stage Chain — Band 1** | 70 – 240 MHz | 45.7 – 46.6 dB | -23.0 dB | 11.16 | Unconditional |
| **Full 3-Stage Chain — Band 2** | 240 – 540 MHz | 41.8 – 44.2 dB | -23.6 dB | 18.29 | Unconditional |

### 5.2 Large-Signal 5th-Order Harmonic Balance Verification

| Frequency | Active Band | Drive $P_{\text{in}}$ | Output $P_{\text{out}}$ | System Gain | System PAE | $H_2$ / $H_3$ (dBc) | Device SOA Check |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **70 MHz** | Band 1 | 0.0 dBm | **13.02 W** | 41.15 dB | 56.6% | -19.3 / -13.1\* | PASS ($< V_{DSS}, I_D$) |
| **144 MHz** | Band 1 | +1.0 dBm | **10.21 W** | 39.09 dB | 51.6% | -13.5 / -21.5\* | PASS ($< V_{DSS}, I_D$) |
| **240 MHz** | Band 1 | 0.0 dBm | **10.49 W** | 40.21 dB | 45.8% | -20.1 / -29.2\* | PASS ($< V_{DSS}, I_D$) |
| **350 MHz** | Band 2 | +2.0 dBm | **11.24 W** | 38.51 dB | 51.3% | **-37.1 / -63.2** | PASS ($< V_{DSS}, I_D$) |
| **433 MHz** | Band 2 | +3.0 dBm | **11.04 W** | 37.43 dB | 57.0% | **-47.2 / -78.6** | PASS ($< V_{DSS}, I_D$) |
| **520 MHz** | Band 2 | +5.0 dBm | **10.78 W** | 35.32 dB | 66.5% | **-64.5 / -93.9** | PASS ($< V_{DSS}, I_D$) |

*\*Regulatory Note: Band 2 (`240–540 MHz`) achieves intrinsic harmonic filtering (`-37 to -94 dBc`) via its multi-section reactive output network. For over-the-air transmissions in Band 1 (`70–240 MHz`), an external sub-band low-pass filter (LPF) is required to meet ITU-R SM.329 / FCC Part 97 harmonic limits.*

---

## 6. Independent Red-Team Design Reviews (PDR & CDR)

Prior to finalizing the production layout, the design underwent independent adversarial **Preliminary (PDR)** and **Critical Design Reviews (CDR)** to catch field-failure modes before hardware fabrication:

- **Drain Voltage Margin Guarding:** Verified peak internal drain voltages across all 6 frequencies remain below the `30 V` absolute maximum; documented `12.0 V` regulated operation and `220 MHz` crossover guidance for extra VSWR headroom.
- **RF-Path Dielectric Safety:** Enforced high-voltage **C0G/NP0** capacitors exclusively on all high-power RF paths (banning lossy X7R ceramics that self-heat and crack under RF current).
- **Thermal Derating & LDO Cascade:** Eliminated undersized linear regulator packages in favor of heatsink-coupled cascaded regulation (`12.5 V → 7.2 V → 5.0 V`) and direct zero-insulator grounding of final MOSFET source tabs onto an aluminum heatsink ($\le 1.5\,^\circ\text{C/W}$).
- **Cold-Switching & Fail-Safe Bias:** Enforced `PTT=OFF` relay switching and hardware Gate-to-GND pull-down resistors to eliminate single-point-of-failure (SPOF) hazards.

---

## 7. Hardware Bring-Up & Acceptance Test Procedure (ATP)

| Step | Verification Stage | Test Conditions | Acceptance Criteria (PASS) |
| :---: | :--- | :--- | :--- |
| **1** | **Power-Off Inspection** | Rail continuity, MOSFET tab-to-GND resistance, pull-down & diode polarity | Zero shorts; Tab–GND $< 0.1\,\Omega$ |
| **2** | **DC & Regulator Bring-Up** | Current-limited supply (`12.5 V`, `0.2 A` limit), Gate bias = `0 V`, no RF | `+7.2 V` and `+5.0 V` rails within spec; LDO temp $< 60\,^\circ\text{C}$ |
| **3** | **Cold-Switch Interlock** | Toggle `BAND_SEL` under `PTT=ON` and `PTT=OFF` | Band switching locked during `PTT=ON`; $\ge 15\text{ ms}$ RF-off guard window |
| **4** | **Quiescent Bias Setup** | `50 Ω` 25 W dummy load, `50 Ω` input termination (`1.0 A` limit) | Smooth Class AB $I_{DQ}$ adjustment; 5-min thermal drift $< 10\%$ |
| **5** | **Small-Signal & Stability** | VNA + Spectrum Analyzer (`10 MHz – 3 GHz`), `P_in = -20 dBm` | Zero spurious oscillations; $S_{11} < -12\text{ dB}$; $S_{21} = 40\text{–}46\text{ dB}$ |
| **6** | **Stepped RF Power Test** | `30 dB` 25 W attenuator + SA + thermal camera (`-10 → 0 → +3 dBm`) | `10–13 W` across 70–520 MHz; all case temperatures $< 85\,^\circ\text{C}$ |
| **7** | **Harmonic Compliance** | Band 2 direct; Band 1 with external sub-band LPF | Band 2: $H_2/H_3 < -35\text{ dBc}$; Band 1 (w/ LPF): $< -45\text{ dBc}$ |

---

## 8. Repository Contents & Documentation

```text
VHF-UHF-15W-PA/
├── README.md                                  # Project overview, specs, renders & test plan
├── LICENSE                                    # All Rights Reserved (IP protection)
├── assets/
│   ├── pcb_3d_render.png                      # 2-Layer 0.8 mm FR-4 PCB 3D Top & Bottom render
│   └── ads_simulation_performance.png         # Keysight ADS 2025 full-chain verification plots
└── docs/
    ├── system_architecture.md                 # High-level dual-band & protection architecture
    ├── simulation_performance_summary.md      # ADS 2025 S-parameter & HB verification tables
    └── engineering_methodology.md             # V-Model, Red-Team PDR/CDR & CAD quality workflow
```

---

## 9. Intellectual Property & Access Notice

This repository is published strictly as a **public engineering portfolio and technical showcase**.  
To protect proprietary hardware intellectual property, all design, manufacturing, and simulation source artifacts are **intentionally withheld**:

- Schematics (`.kicad_sch`), PCB layout files (`.kicad_pcb`), and custom CAD symbol/footprint libraries
- Manufacturing outputs (Gerber layers, Excellon drill files, Pick-and-Place CPL)
- Detailed Bill of Materials (BOM), exact passive matching network values, and bias schematics
- Raw ADS netlists, Touchstone (`.s2p`) files, and automation scripts

**All Rights Reserved.** See [LICENSE](LICENSE) for full terms.
