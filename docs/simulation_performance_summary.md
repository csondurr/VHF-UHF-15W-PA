# Simulation Performance Summary / Simülasyon Performans Özeti

> *All RF performance results were obtained using **Keysight ADS 2025 (`hpeesofsim`)** with finite-Q passive models, realistic transformer coupling factors, and 5th-order Harmonic Balance (HB) analysis. Raw netlists and `.s2p` datasets are withheld.*

## 1. Full-Chain Small-Signal Performance (`70 – 540 MHz`)

| Band | Frequency Span | Small-Signal Gain ($S_{21}$) | Worst-Case Input Match ($S_{11}$) | Minimum Rollett $K$ | Stability |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **2-Stage Driver Only** | 70 – 540 MHz | 29.7 – 31.4 dB | -23.9 dB | 4.50 | Unconditional |
| **Full Chain — Band 1** | 70 – 240 MHz | 45.7 – 46.6 dB | -23.0 dB | 11.16 | Unconditional |
| **Full Chain — Band 2** | 240 – 540 MHz | 41.8 – 44.2 dB | -23.6 dB | 18.29 | Unconditional |

## 2. Large-Signal Harmonic Balance Summary (6 Frequency Points)

| Frequency (MHz) | Active Band | Drive $P_{\text{in}}$ (dBm) | Output Power $P_{\text{out}}$ (W) | System Gain (dB) | Total System PAE (%) | 2nd / 3rd Harmonics (dBc) | Device SOA Status |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **70** | Band 1 | 0.0 | **13.02 W** | 41.15 | 56.6% | -19.3 / -13.1* | PASS |
| **144** | Band 1 | +1.0 | **10.21 W** | 39.09 | 51.6% | -13.5 / -21.5* | PASS |
| **240** | Band 1 | 0.0 | **10.49 W** | 40.21 | 45.8% | -20.1 / -29.2* | PASS |
| **350** | Band 2 | +2.0 | **11.24 W** | 38.51 | 51.3% | **-37.1 / -63.2** | PASS |
| **433** | Band 2 | +3.0 | **11.04 W** | 37.43 | 57.0% | **-47.2 / -78.6** | PASS |
| **520** | Band 2 | +5.0 | **10.78 W** | 35.32 | 66.5% | **-64.5 / -93.9** | PASS |

*\*Note: For over-the-air communications in Band 1 (`70–240 MHz`), an external sub-band low-pass filter (LPF) is required to meet regulatory harmonic suppression limits. Band 2 (`240–540 MHz`) achieves intrinsic harmonic filtering via its multi-section reactive output network.*

## 3. Visual Performance Plots

![Keysight ADS 2025 Performance](../assets/ads_simulation_performance.png)
