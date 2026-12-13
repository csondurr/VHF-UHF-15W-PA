# General System Architecture / Genel Sistem Mimarisi

> *Note: This document describes the high-level system architecture and engineering trade-offs. Exact passive component values, matching network topologies, and proprietary biasing schematics are withheld.*

## 1. Architectural Concept: Dual-Band Switched RF PA

Covering nearly **3 octaves (`70–540 MHz`)** at `10–15 W` using cost-effective low-voltage (`12.5 V`) RF MOSFETs presents fundamental Bode-Fano impedance matching and ferrite core loss limitations in a single-path wideband stage.

Instead of forcing a single high-ratio wideband transformer across 70–540 MHz (which suffers from severe leakage inductance and peak drain voltage stress above 150 MHz), this architecture splits the final power stage into **two optimized sub-bands**:

- **Low Band (`70 – 240 MHz`):** Broadband transformer-coupled Class AB stage with resistive-inductive gain flattening and negative feedback.
- **High Band (`240 – 540 MHz`):** **Ferrite-free** multi-section air-core reactive matching network, eliminating core heating while naturally suppressing 2nd and 3rd harmonics (`-37 to -94 dBc`).

## 2. High-Level System Block Diagram

```mermaid
flowchart LR
    IN["RF Input (50 Ohm, 0 to +5 dBm)"] --> PRE["Stage 1: Wideband Pre-Driver (+5 V)"]
    PRE --> PAD["Interstage Stabilization Pad"]
    PAD --> DRV["Stage 2: 1 W Wideband Driver (+7.2 V)"]
    DRV --> SW1["Input RF Switch (Cold-Switched)"]

    SW1 -- "Band 1 (70-240 MHz)" --> PA1["Final PA Stage 1 (Class AB, 12.5 V)"]
    SW1 -- "Band 2 (240-540 MHz)" --> PA2["Final PA Stage 2 (Ferrite-Free, 12.5 V)"]

    PA1 --> SW2["Output RF Switch (Cold-Switched)"]
    PA2 --> SW2
    SW2 --> OUT["RF Output (50 Ohm, 10-13 W)"]

    DC["12.5 V DC Input + Fuse + TVS + Reverse Polarity + EMI Filter"] --> REG["Cascaded Voltage Regulation (+7.2 V / +5 V)"]
    REG --> BIAS["Independent Fail-Safe Gate Bias & Thermal Compensation"]
    CTRL["PTT_EN & BAND_SEL Interlock"] --> BIAS
    CTRL --> SW1
    CTRL --> SW2
    BIAS --> PA1
    BIAS --> PA2
```

## 3. Protection, Thermal & Mechanical Architecture

- **DC & Transient Protection:** Input fuse, TVS surge suppression, low-loss P-MOSFET reverse-polarity protection, and conducted EMI Pi-filtering.
- **Fail-Safe Biasing & Thermal Tracking:** Independent multi-turn bias adjustment per RF stage with dedicated hardware pull-down protection (ensuring safe-off state on wiper failure) and heatsink-mounted active thermal compensation to prevent thermal runaway.
- **Cold-Switching Discipline:** Band selection is interlocked to occur strictly during `PTT=OFF` (zero RF power) to guarantee long RF relay contact life.
- **2-Layer RF PCB Partitioning (`145 × 90 mm`, `0.8 mm` FR-4, `2 oz` Cu):**
  - **Upper Half:** Linear left-to-right `50 Ω` RF signal path with `45°` mitered bends and direct top-edge heatsink mounting for final power devices and thermal sensor.
  - **Lower Half:** Isolated DC regulation, bias, and control circuitry separated by a clear keepout boundary.
  - **Bottom Layer (`B.Cu`):** >99% continuous solid ground reference plane stitched with dense $\lambda/20$ ground vias.
