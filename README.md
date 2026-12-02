# UNOQ-MIPI-DISP-CAM-SHIELD

**4-Layer High-Speed MIPI-DSI Display & Dual MIPI-CSI Camera Shield for Arduino UNO Q**

[![Hardware Revision](https://img.shields.io/badge/Hardware-REV%201.0-blue)](#specifications)
[![EDA Tool](https://img.shields.io/badge/KiCad-10.0-314CB0)](UNOQ-MIPI-DISP-CAM-SHIELD.kicad_pro)
[![ERC / DRC](https://img.shields.io/badge/ERC%20%2F%20DRC-0%20Violations-brightgreen)](drc_report.txt)
[![Interactive 3D Viewer](https://img.shields.io/badge/3D%20PCB-Interactive%20Viewer-00A86B)](https://3dviewer.net/#model=https://raw.githubusercontent.com/devpet/UNOQ-MIPI-DISP-CAM-SHIELD/main/exports/UNOQ-MIPI-DISP-CAM-SHIELD.glb)
[![License](https://img.shields.io/badge/License-Apache--2.0-orange)](LICENSE)

**UNOQ-MIPI-DISP-CAM-SHIELD** is an open-source 4-layer multimedia expansion shield designed in **KiCad 10** for the **Arduino UNO Q** (`ABX00162` / `ABX00173`, powered by the Qualcomm Dragonwing **QRB2210** MPU + **STM32U585** MCU). It breaks out the Arduino UNO Q's high-density 60-pin `JMEDIA` and `JMISC` headers into industry-standard **22-pin 0.5 mm FPC** interfaces for **one 4-lane MIPI-DSI touch display** and **two 4-lane MIPI CSI-2 cameras**, while preserving full stackable passthrough connectivity.

---

## 3D Board Preview

> **Interactive 3D Rotation in Browser (Click to Open & Spin/Zoom):**
>
> [![Open Full-Color 3D PCB Viewer (GLB)](https://img.shields.io/badge/Open%20Interactive%203D%20PCB%20(Full--Color%20GLB)-00A86B?style=for-the-badge)](https://3dviewer.net/#model=https://raw.githubusercontent.com/devpet/UNOQ-MIPI-DISP-CAM-SHIELD/main/exports/UNOQ-MIPI-DISP-CAM-SHIELD.glb)
> [![Open 3D STEP Viewer](https://img.shields.io/badge/Open%20Interactive%203D%20CAD%20(STEP)-0078D4?style=for-the-badge)](https://3dviewer.net/#model=https://raw.githubusercontent.com/devpet/UNOQ-MIPI-DISP-CAM-SHIELD/main/exports/UNOQ-MIPI-DISP-CAM-SHIELD.step)
> [![Download STEP File](https://img.shields.io/badge/Download%20STEP%20CAD-555555?style=for-the-badge)](exports/UNOQ-MIPI-DISP-CAM-SHIELD.step)

### Isometric 3D Views (Top & Bottom — Click Image for Interactive 3D)

| Top Isometric View | Bottom Isometric View |
| :---: | :---: |
| [![3D Isometric Top View](exports/PCB_3D_Iso_Top.png)](https://3dviewer.net/#model=https://raw.githubusercontent.com/devpet/UNOQ-MIPI-DISP-CAM-SHIELD/main/exports/UNOQ-MIPI-DISP-CAM-SHIELD.glb) | [![3D Isometric Bottom View](exports/PCB_3D_Iso_Bottom.png)](https://3dviewer.net/#model=https://raw.githubusercontent.com/devpet/UNOQ-MIPI-DISP-CAM-SHIELD/main/exports/UNOQ-MIPI-DISP-CAM-SHIELD.glb) |

### Orthographic 3D Layout Views (Top & Bottom)

| Top Side (`F.Cu`) | Bottom Side (`B.Cu`) |
| :---: | :---: |
| ![3D Top View](exports/PCB_3D_Top.png) | ![3D Bottom View](exports/PCB_3D_Bottom.png) |

---

## Key Functionalities

- **1× 4-Lane MIPI-DSI Display Interface (`J7` / `DSI0`)**
  - 22-pin 0.5 mm pitch FPC ZIF connector, **100% pin- and ribbon-compatible** with the official **Arduino UNO Media Carrier (`ASX00083`)** `DISPLAY` port.
  - Supports **Waveshare DSI Touch "A"** displays (5", 8", and 10.1" capacitive touch panels) out of the box.
  - Routes 4 high-speed MIPI-DSI data lanes (`DSI0_L0`–`DSI0_L3`) + 1 clock lane (`DSI0_CLK`), 3.3 V power rail with local bulk/HF decoupling (`10 µF` + `100 nF`), and 3.3 V capacitive-touch / display control I²C.
  - All 5 differential pairs (10 high-speed nets) are length-matched to **`33.401 mm`** (`0.000 mm` intra-pair and inter-pair skew).

- **2× 4-Lane MIPI CSI-2 Camera Interfaces (`J3` / `CAM0` & `J4` / `CAM1`)**
  - Dual independent 22-pin 0.5 mm pitch FPC ZIF connectors supporting **Sony IMX219** (8 MP, up to 4-lane / 2-lane MIPI CSI-2) and **Raspberry Pi 5 / Compute Module 22-pin** camera modules.
  - Each port provides 4 MIPI CSI-2 differential data lanes (`MDN0/MDP0`–`MDN3/MDP3`), 1 differential clock lane (`MCN/MCP`), dedicated master clock (`CSI0_MCLK` / `CSI1_MCLK`), 3.3 V supply decoupling, 3.3 V CCI I²C bus, and dedicated `PWDN` / camera enable control.

- **On-Board 1.8 V ↔ 3.3 V Level Translation & Camera Control**
  - **Dual Bidirectional I²C Translators (`U1`, `U2` — TI `TCA9406DCTR`)**: Bridges the Qualcomm QRB2210 SoC's 1.8 V `CCI_I2C0` and `CCI_I2C1` buses to 3.3 V peripheral I²C buses (`U1` serves `CAM0` + `DSI0`; `U2` serves `CAM1`) at up to 1 MHz.
  - **Camera Power-Down / Enable Level Shifters (`Q1`, `Q2` — Infineon `BSS816NW`)**: 1.8 V gate-drive MOSFET stages translate SoC control GPIOs (`SOC_IO28` on `J2` Pin 51 and `SOC_IO18` on `J2` Pin 49) to 3.3 V `CSI0_PWDN` and `CSI1_PWDN` signals.

- **Stackable High-Speed `JMEDIA` & `JMISC` Passthrough**
  - Uses paired **Samtec `FTSH-130-01-L-DV-TR`** top micro-headers (`J1`, `J2`) and **Samtec `FLE-130-01-G-DV`** bottom socket strips (`J5`, `J6`) on the 60-pin 1.27 mm pitch `JMEDIA` and `JMISC` interfaces, passing power, audio, MCU, and expansion signals vertically across stacked boards.

- **1:1 Media Carrier Ribbon Cable Orientation**
  - Top-mounted, top-contact **Würth Elektronik `68712214022`** FPC connectors (`J3`, `J4`, `J7`) keep the metallic ribbon contacts facing **upward** in 3D space—matching the Arduino UNO Media Carrier connector contact orientation for direct 1:1 ribbon-cable installation without cable twists.

- **Controlled-Impedance 4-Layer Design & Hardware Bring-Up Support**
  - Classic Arduino UNO mechanical footprint (**`68.58 mm × 53.34 mm`**, `1.6 mm` thickness, 4× M3 mounting holes).
  - 4-layer stackup (`F.Cu` / `In1.Cu` solid reference plane / `In2.Cu` / `B.Cu`) engineered for **`100 Ω` differential MIPI impedance** (`0.20 mm` trace width / `0.15 mm` pair gap).
  - Dedicated bottom-side test points for quick rail verification (`TP1: 3.3V`, `TP2: 1.8V`, `TP3/TP4: GND`).

---

## Hardware Architecture

```mermaid
flowchart LR
    subgraph UNOQ ["Arduino UNO Q (QRB2210 SoC)"]
        JM["JMEDIA 60-Pin (1.8V High-Speed)"]
        JMC["JMISC 60-Pin (Power and SoC GPIO)"]
    end

    subgraph PCB ["UNOQ-MIPI-DISP-CAM-SHIELD"]
        J1["J1: Samtec FTSH-130-01-L-DV-TR (JMEDIA Top)"]
        J2["J2: Samtec FTSH-130-01-L-DV-TR (JMISC Top)"]
        J5["J5: Samtec FLE-130-01-G-DV (JMEDIA Bottom)"]
        J6["J6: Samtec FLE-130-01-G-DV (JMISC Bottom)"]

        U1["U1: TCA9406DCTR (1.8V to 3.3V I2C0)"]
        U2["U2: TCA9406DCTR (1.8V to 3.3V I2C1)"]

        Q1["Q1: BSS816NW + R1/R3 (CSI0_PWDN Shifter)"]
        Q2["Q2: BSS816NW + R2/R4 (CSI1_PWDN Shifter)"]

        J7["J7: DSI0 Display (22-Pin 4-Lane MIPI-DSI)"]
        J3["J3: CAM0 Camera (22-Pin 4-Lane MIPI-CSI0)"]
        J4["J4: CAM1 Camera (22-Pin 4-Lane MIPI-CSI1)"]
    end

    JM --> J1
    JMC --> J2
    J1 -->|"JMEDIA Passthrough"| J5
    J2 -->|"Audio / Power / GPIO Passthrough"| J6

    J1 -->|"DSI0 L0..L3, CLK (100 Ohm Diff, 33.40mm)"| J7
    J1 -->|"CSI0 D0..D3, CLK, MCLK (100 Ohm Diff)"| J3
    J1 -->|"CSI1 D0..D3, CLK, MCLK (100 Ohm Diff)"| J4

    J1 -->|"CSI0_SCL_L / SDA_L (1.8V)"| U1
    U1 -->|"CSI0_SCL / SDA (3.3V)"| J3
    U1 -->|"CSI0_SCL / SDA (3.3V)"| J7

    J1 -->|"CSI1_SCL_L / SDA_L (1.8V)"| U2
    U2 -->|"CSI1_SCL / SDA (3.3V)"| J4

    J2 -->|"SOC_IO28 (Pin 51)"| Q1
    Q1 -->|"CSI0_PWDN (3.3V)"| J3

    J2 -->|"SOC_IO18 (Pin 49)"| Q2
    Q2 -->|"CSI1_PWDN (3.3V)"| J4
```

---

## Interface & Signal Mapping Summary

| Port | Connector | High-Speed Lanes (`100 Ω` Diff) | Clock / MCLK | I²C Bus (`3.3 V`) | Control / Power |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`DSI0` (Display)** | `J7` (22-Pin 0.5 mm FPC) | `DSI_L0` (`J1` 12/10 → `J7` 21/20)<br/>`DSI_L1` (`J1` 6/4 → `J7` 18/17)<br/>`DSI0_L2` (`J1` 9/11 → `J7` 12/11)<br/>`DSI0_L3` (`J1` 15/17 → `J7` 9/8) | `DSI0_CLK` (`J1` 3/5 → `J7` 15/14) | `CSI0_SDA` (`J7` Pin 2)<br/>`CSI0_SCL` (`J7` Pin 3)<br/>*(via `U1`)* | `VDD3.3` (`J7` Pin 1)<br/>`C9` (`10 µF`), `C10` (`100 nF`) |
| **`CAM0` (Camera 0)** | `J3` (22-Pin 0.5 mm FPC) | `CSI0_MD0` (`J1` 21/23 → `J3` 21/20)<br/>`CSI0_MD1` (`J1` 27/29 → `J3` 18/17)<br/>`CSI0_MD2` (`J1` 39/41 → `J3` 12/11)<br/>`CSI0_MD3` (`J1` 45/47 → `J3` 9/8) | `CSI0_MC` (`J1` 33/35 → `J3` 15/14)<br/>`CSI0_MCLK` (`J1` 16 → `J3` 5) | `CSI0_SDA` (`J3` Pin 2)<br/>`CSI0_SCL` (`J3` Pin 3)<br/>*(via `U1`)* | `CSI0_PWDN` (`J3` Pin 6 via `Q1` / `SOC_IO28`)<br/>`VDD3.3` (`J3` Pin 1), `C3`/`C4` |
| **`CAM1` (Camera 1)** | `J4` (22-Pin 0.5 mm FPC) | `CSI1_MD0` (`J1` 54/52 → `J4` 21/20)<br/>`CSI1_MD1` (`J1` 48/46 → `J4` 18/17)<br/>`CSI1_MD2` (`J1` 36/34 → `J4` 12/11)<br/>`CSI1_MD3` (`J1` 30/28 → `J4` 9/8) | `CSI1_MC` (`J1` 42/40 → `J4` 15/14)<br/>`CSI1_MCLK` (`J1` 18 → `J4` 5) | `CSI1_SDA` (`J4` Pin 2)<br/>`CSI1_SCL` (`J4` Pin 3)<br/>*(via `U2`)* | `CSI1_PWDN` (`J4` Pin 6 via `Q2` / `SOC_IO18`)<br/>`VDD3.3` (`J4` Pin 1), `C1`/`C2` |

---

## Specifications

| Parameter | Specification |
| :--- | :--- |
| **Target Host Board** | Arduino UNO Q (`ABX00162` / `ABX00173`) via `JMEDIA` & `JMISC` (2×60-pin 1.27 mm) |
| **Board Dimensions** | `68.58 mm × 53.34 mm` (Arduino UNO standard outline, 4× M3 mounting holes) |
| **Layer Count & Thickness** | 4 Layers (`F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`), `1.6 mm` nominal thickness |
| **High-Speed Impedance** | `100 Ω` differential (`0.20 mm` width / `0.15 mm` spacing over solid ground reference) |
| **Display Interface** | 1× 4-Lane MIPI-DSI (`J7`, 22-pin 0.5 mm FPC, Arduino UNO Media Carrier `ASX00083` pinout) |
| **Camera Interfaces** | 2× 4-Lane MIPI CSI-2 (`J3` `CAM0`, `J4` `CAM1`, 22-pin 0.5 mm FPC, RPi 5 / IMX219 pinout) |
| **Voltage Domains** | `3.3 V` peripheral power & I/O, `1.8 V` QRB2210 SoC MIPI / CCI interface |
| **Verification Status** | **0 ERC violations** ([`erc_report.txt`](erc_report.txt)), **0 DRC violations** ([`drc_report.txt`](drc_report.txt)) |

---

## Bill of Materials (BOM)

Full production CSV is available in [`exports/UNOQ-MIPI-DISP-CAM-SHIELD_BOM.csv`](exports/UNOQ-MIPI-DISP-CAM-SHIELD_BOM.csv).

| Ref | Qty | Value / Part | Footprint | Manufacturer | MPN | LCSC PN |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| `J1, J2` | 2 | `FTSH-130-01-L-DV-TR` | 2×30 1.27 mm SMD Header | Samtec | `FTSH-130-01-L-DV-TR` | `C2858894` |
| `J5, J6` | 2 | `FLE-130-01-G-DV` | 2×30 1.27 mm SMD Socket | Samtec | `FLE-130-01-G-DV` | `C5155551` |
| `J3, J4, J7` | 3 | `68712214022` | 22-Pin 0.5 mm FPC Top-Contact | Würth Elektronik | `68712214022` | `C132506` |
| `U1, U2` | 2 | `TCA9406DCTR` | `SSOP-8 (DCT)` | Texas Instruments | `TCA9406DCTR` | `C337496` |
| `Q1, Q2` | 2 | `BSS816NWH6327XTSA1` | `SOT-323` | Infineon | `BSS816NWH6327XTSA1` | `C22366684` |
| `R1, R2` | 2 | `10 kΩ 1%` | `0402` | UNI-ROYAL | `0402WGF1002TCE` | `C25744` |
| `R3, R4` | 2 | `1 kΩ 1%` | `0402` | UNI-ROYAL | `0402WGF1001TCE` | `C11702` |
| `C1, C3, C9` | 3 | `10 µF X5R` | `0402` | Samsung | `CL05A106MQ5NUNC` | `C15525` |
| `C2, C4–C8, C10` | 7 | `100 nF 16V X7R` | `0402` | Samsung | `CL05B104KO5NNNC` | `C1525` |

---

## Repository Structure & Manufacturing Outputs

```text
UNOQ-MIPI-DISP-CAM-SHIELD/
├── UNOQ-MIPI-DISP-CAM-SHIELD.kicad_pro   # KiCad 10 Project File
├── UNOQ-MIPI-DISP-CAM-SHIELD.kicad_sch   # Complete KiCad Schematic
├── UNOQ-MIPI-DISP-CAM-SHIELD.kicad_pcb   # 4-Layer Routed PCB Layout
├── UNO_Q_Lib.kicad_sym                   # Project Symbol Library
├── UNO_Q_Footprints.pretty/              # Project Footprint Library (+ 3D Models)
├── sym-lib-table / fp-lib-table          # Self-contained KiCad Library Tables
├── UNOQ-MIPI-DISP-CAM-SHIELD_Design.md   # Detailed Hardware Design Notes
├── erc_report.txt / drc_report.txt       # Clean KiCad ERC & DRC Verification Logs
├── exports/
│   ├── UNOQ-MIPI-DISP-CAM-SHIELD.step           # 3D Mechanical CAD Assembly (STEP)
│   ├── UNOQ-MIPI-DISP-CAM-SHIELD.glb            # Full-Color 3D PCB Model (Binary glTF)
│   ├── UNOQ-MIPI-DISP-CAM-SHIELD_Schematic.pdf  # Exported PDF Schematic
│   ├── UNOQ-MIPI-DISP-CAM-SHIELD_BOM.csv        # Production Bill of Materials
│   ├── UNOQ-MIPI-DISP-CAM-SHIELD_CPL.pos        # Pick-and-Place (Centroid) File
│   ├── PCB_3D_Iso_Top.png / PCB_3D_Iso_Bottom.png # 3D Isometric Renders
│   ├── PCB_3D_Top.png / PCB_3D_Bottom.png       # 3D Orthographic Renders
│   └── gerbers/                                 # 4-Layer Gerber + Excellon Drill Package
└── doc/                                         # Component & Host Datasheets / Schematics
```

- **3D Mechanical CAD (`.step`)**: [`exports/UNOQ-MIPI-DISP-CAM-SHIELD.step`](exports/UNOQ-MIPI-DISP-CAM-SHIELD.step)
- **Full-Color 3D Model (`.glb`)**: [`exports/UNOQ-MIPI-DISP-CAM-SHIELD.glb`](exports/UNOQ-MIPI-DISP-CAM-SHIELD.glb)
- **PDF Schematic**: [`exports/UNOQ-MIPI-DISP-CAM-SHIELD_Schematic.pdf`](exports/UNOQ-MIPI-DISP-CAM-SHIELD_Schematic.pdf)
- **Gerbers & Drill Files**: [`exports/gerbers/`](exports/gerbers/)
- **Pick-and-Place (CPL)**: [`exports/UNOQ-MIPI-DISP-CAM-SHIELD_CPL.pos`](exports/UNOQ-MIPI-DISP-CAM-SHIELD_CPL.pos)
- **Component & Host Datasheets**: [`doc/README.md`](doc/README.md)
- **Detailed Design Notes**: [`UNOQ-MIPI-DISP-CAM-SHIELD_Design.md`](UNOQ-MIPI-DISP-CAM-SHIELD_Design.md)

---

## License

This project is licensed under the **Apache License 2.0** — see [`LICENSE`](LICENSE) for details.
