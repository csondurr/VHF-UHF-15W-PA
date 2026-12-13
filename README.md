# VHF-UHF-15W-PA — 70–540 MHz Wideband Dual-Band RF Power Amplifier

![Platform](https://img.shields.io/badge/RF%20Band-70%E2%80%93540%20MHz-blue)
![Output Power](https://img.shields.io/badge/Output%20Power-10%E2%80%9313%20W%20CW-brightgreen)
![PCB](https://img.shields.io/badge/PCB-2--Layer%200.8mm%20FR--4%20(2oz)-orange)
![EDA](https://img.shields.io/badge/Verification-Keysight%20ADS%202025%20%7C%20KiCad%209-purple)
![DRC/ERC](https://img.shields.io/badge/ERC%20%2F%20DRC-0%20Errors%20%7C%200%20Warnings-success)
![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red)

> **TR:** Bu depo, 70–540 MHz frekans bandını kapsayan, düşük seviyeli SDR/sinyal jeneratörü girişinden (`0..+5 dBm`) doğrudan `10–13 W` çıkış gücü üretebilen, maliyet-etkin 2 katmanlı geniş bant RF güç yükselteci projesinin **halka açık tanıtım ve mühendislik portföyüdür**.  
> **EN:** This repository serves as the **public engineering showcase** for a cost-optimized, 2-layer 70–540 MHz wideband RF power amplifier delivering `10–13 W` directly from low-level SDR/signal generator drives (`0..+5 dBm`).

---

## Key Highlights / Öne Çıkan Özellikler

- **Continuous Wideband Coverage:** `70 MHz – 540 MHz` (~2.95 octaves) via a dual-band switched architecture optimized for high efficiency and thermal headroom.
- **Direct SDR Compatibility:** Integrated 2-stage wideband pre-driver & driver chain achieves `35–46 dB` total system gain, enabling direct drive from `0..+5 dBm` sources (HackRF, PlutoSDR, LimeSDR, lab generators).
- **Verified Unconditional Stability:** Rollett stability factor $K_{\min} = 11.16 > 1.0$ across the entire operating band with $S_{11} \le -23\text{ dB}$ input return loss.
- **Low-Cost 2-Layer RF PCB:** Engineered on `0.8 mm` 2-layer FR-4 (`2 oz` copper) with controlled `50 Ω` microstrip geometry, >99% continuous bottom-layer ground plane, and dense $\lambda/20$ via stitching.
- **Zero-Defect Verification:** Independently audited via Preliminary & Critical Design Reviews (PDR/CDR) and verified with `0 Errors / 0 Warnings` in both Schematic ERC and PCB DRC.

---

## PCB 3D Render (Top & Bottom)

![PCB 3D Top and Bottom Render](assets/pcb_3d_render.png)

*2-Layer `0.8 mm` FR-4 (`2 oz` Cu), `145 × 90 mm` — Linear left-to-right RF signal flow on the upper half, isolated DC power/protection/bias section on the lower half, and a continuous solid bottom GND plane.*

---

## Simulation Performance Overview (Keysight ADS 2025)

![Keysight ADS 2025 Full-Chain Performance](assets/ads_simulation_performance.png)

| Metric | Target | Verified Result (ADS 2025) | Status |
| :--- | :---: | :---: | :---: |
| **Frequency Range** | 70 – 540 MHz | 70 – 540 MHz (Dual-Band) | PASS |
| **Input Drive Level** | 0 to +5 dBm | 0.0 to +5.0 dBm | PASS |
| **Output Power ($P_{\text{out}}$)** | 10 – 15 W | 10.2 – 13.0 W | PASS |
| **Small-Signal Gain ($S_{21}$)** | > 35 dB | 41.8 – 46.6 dB | PASS |
| **Input Return Loss ($S_{11}$)** | < -12 dB | <= -23.0 dB | PASS |
| **Stability Factor ($K$)** | > 1.0 | >= 11.16 (Unconditional) | PASS |
| **System PAE** | > 40% | 45.8% – 66.5% | PASS |
| **Semiconductor Stress Limits** | Within SOA | 100% within $V_{DSS,\max}$ & $I_{D,\max}$ | PASS |
| **ERC / DRC Verification** | 0 Errors | 0 Errors, 0 Warnings | PASS |

---

## Documentation / Dokümantasyon

- [General System Architecture / Genel Sistem Mimarisi](docs/system_architecture.md)
- [Simulation Performance Summary / Simülasyon Performans Özeti](docs/simulation_performance_summary.md)
- [Engineering Methodology / Mühendislik Metodolojisi](docs/engineering_methodology.md)

---

## Intellectual Property & Access Notice / Fikri Mülkiyet Bildirimi

This repository contains **publicly shareable architectural, visual, and performance summary materials only**.  
To protect proprietary hardware engineering IP, the following production and design files are **intentionally withheld** and are not included in this repository:
- Schematics (`.kicad_sch`), PCB layout files (`.kicad_pcb`), custom CAD libraries
- Manufacturing packages (Gerbers, Excellon drill files, Pick-and-Place CPL)
- Detailed Bill of Materials (BOM), exact matching network component values, and netlists
- Raw Touchstone (`.s2p`) simulation datasets and automation scripts

All rights reserved. See [LICENSE](LICENSE) for details.
