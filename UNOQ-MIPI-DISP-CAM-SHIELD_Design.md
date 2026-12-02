# UNOQ-MIPI-DISP-CAM-SHIELD (KiCad 10 Project)

This document summarizes the complete KiCad 10 hardware design `(relative to repository root)` (`REV 1.0  2026/12`, `devpet`) interfacing the **Arduino UNO Q** (`JMEDIA` and `JMISC` 60-pin high-speed headers) to:
- **1× 22-Pin 4-Lane MIPI-DSI Display Port (`J7` / `DSI0`)** — 100% compatible with the **Arduino UNO Media Carrier (`ASX00083`)** `DISPLAY` port (Waveshare DSI Touch "A" 5", 8", and 10.1" displays).
- **2× 22-Pin 4-Lane MIPI-CSI Camera Ports (`J3` / `CAM0` & `J4` / `CAM1`)** — compatible with **Sony IMX219** and Raspberry Pi 5 / 22-pin camera modules.

---

## 1. Project Files & Exports `(relative to repository root)`

| File / Directory | Purpose |
| :--- | :--- |
| [UNOQ-MIPI-DISP-CAM-SHIELD.kicad_pro](./UNOQ-MIPI-DISP-CAM-SHIELD.kicad_pro) | Main KiCad 10 Project File (configured with 4-layer stackup & 100 Ω MIPI differential pair rules) |
| [UNOQ-MIPI-DISP-CAM-SHIELD.kicad_sch](./UNOQ-MIPI-DISP-CAM-SHIELD.kicad_sch) | Complete KiCad Schematic (**0 ERC violations**, **0 schematic-to-PCB parity issues**) |
| [UNOQ-MIPI-DISP-CAM-SHIELD.kicad_pcb](./UNOQ-MIPI-DISP-CAM-SHIELD.kicad_pcb) | 4-Layer Routed KiCad PCB Layout (**0 DRC violations**, **0 unconnected nets**, length-matched `DSI0`, `CSI0` & `CSI1` differential pairs, 4× M3 mounting holes) |
| [UNO_Q_Lib.kicad_sym](./UNO_Q_Lib.kicad_sym) & [UNO_Q_Footprints.pretty](./UNO_Q_Footprints.pretty) | Self-contained project symbol & footprint libraries linked via [sym-lib-table](./sym-lib-table) and [fp-lib-table](./fp-lib-table) |
| [UNOQ-MIPI-DISP-CAM-SHIELD_Schematic.pdf](./exports/UNOQ-MIPI-DISP-CAM-SHIELD_Schematic.pdf) | Exported PDF Schematic |
| [UNOQ-MIPI-DISP-CAM-SHIELD_BOM.csv](./exports/UNOQ-MIPI-DISP-CAM-SHIELD_BOM.csv) | Production Bill of Materials with Manufacturer & LCSC Part Numbers |
| [UNOQ-MIPI-DISP-CAM-SHIELD_CPL.pos](./exports/UNOQ-MIPI-DISP-CAM-SHIELD_CPL.pos) | Pick-and-Place (Centroid / CPL) assembly file |
| [exports/gerbers/](./exports/gerbers) | Complete 4-Layer Gerber & Excellon Drill Manufacturing Package |
| [erc_report.txt](./erc_report.txt) & [drc_report.txt](./drc_report.txt) | Clean Verification Reports (**0 ERC violations**, **0 DRC violations**, **0 parity issues**) |

---

## 2. 3D PCB Layout Renders (Top & Bottom)

- **Top 3D View**: [PCB_3D_Top.png](./exports/PCB_3D_Top.png)
- **Bottom 3D View**: [PCB_3D_Bottom.png](./exports/PCB_3D_Bottom.png)

![Top 3D Render of UNOQ-MIPI-DISP-CAM-SHIELD](exports/PCB_3D_Top.png)

![Bottom 3D Render of UNOQ-MIPI-DISP-CAM-SHIELD](exports/PCB_3D_Bottom.png)

---

## 3. Hardware Architecture & Electrical Design

```mermaid
flowchart LR
    subgraph UNOQ["Arduino UNO Q (QRB2210 SoC)"]
        JM["JMEDIA (60-Pin 1.27mm)<br/>1.8V High-Speed Domain"]
        JMC["JMISC (60-Pin 1.27mm)<br/>Power & SoC GPIO Domain"]
    end

    subgraph PCB["UNOQ-MIPI-DISP-CAM-SHIELD"]
        J1["J1: Samtec FTSH-130-01-L-DV-TR<br/>(JMEDIA Top Mate)"]
        J2["J2: Samtec FTSH-130-01-L-DV-TR<br/>(JMISC Top Mate)"]
        J5["J5: Samtec FLE-130-01-G-DV<br/>(JMEDIA Bottom Passthrough)"]
        J6["J6: Samtec FLE-130-01-G-DV<br/>(JMISC Bottom Passthrough)"]

        U1["U1: TCA9406DCTR<br/>1.8V ↔ 3.3V I2C0 Translator"]
        U2["U2: TCA9406DCTR<br/>1.8V ↔ 3.3V I2C1 Translator"]

        Q1["Q1: BSS816NW + R1/R3<br/>CSI0_PWDN Level Shifter"]
        Q2["Q2: BSS816NW + R2/R4<br/>CSI1_PWDN Level Shifter"]

        J7["J7: 22-Pin 0.5mm FPC<br/>DSI0 Display (4-Lane MIPI-DSI)"]
        J3["J3: 22-Pin 0.5mm FPC<br/>CAM0 (4-Lane CSI0)"]
        J4["J4: 22-Pin 0.5mm FPC<br/>CAM1 (4-Lane CSI1)"]
    end

    JM --> J1
    JMC --> J2
    J1 -->|"JMEDIA Passthrough"| J5
    J2 -->|"Audio/MCU Passthrough"| J6

    J1 -->|"DSI0 L0..L3, CLK (100Ω Diff, 33.40mm Matched)"| J7
    J1 -->|"CSI0 D0..D3, CLK, MCLK (100Ω Diff)"| J3
    J1 -->|"CSI1 D0..D3, CLK, MCLK (100Ω Diff)"| J4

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

### Key Signal & Pinout Mappings

1. **MIPI DSI0 Display (`J1` JMEDIA → `J7` 22-Pin FPC `DSI0`, Arduino UNO Media Carrier Equivalent)**:
   - **Data Lanes**: `DSI_L0_M`/`P` (`J1` Pins 12/10 → `J7` Pins 21/20), `DSI_L1_M`/`P` (`J1` Pins 6/4 → `J7` Pins 18/17), `DSI0_L2_M`/`P` (`J1` Pins 9/11 → `J7` Pins 12/11), `DSI0_L3_M`/`P` (`J1` Pins 15/17 → `J7` Pins 9/8)
   - **Clock Lane**: `DSI0_CLK_M`/`P` (`J1` Pins 3/5 → `J7` Pins 15/14)
   - **Touch & Display Control I²C**: Connected to the **3.3 V** side of `U1` (`CSI0_SDA` → `J7` Pin 2, `CSI0_SCL` → `J7` Pin 3), identical to the Arduino UNO Media Carrier (`ASX00083` `DSI_FLAT.SchDoc`)
   - **Power & Decoupling**: `VDD3.3` on `J7` Pin 1 with local bulk (`C9`, 10 µF) and high-frequency (`C10`, 100 nF) decoupling; `J7` Pins 5 & 6 (`NC`), Pins `4, 7, 10, 13, 16, 19, 22, M1, M2` (`GND`)
   - **Length Matching**: All 5 differential pairs (`10` high-speed nets) are routed at `0.20 mm` width / `0.15 mm` gap (`100 Ω` differential) and matched to **`33.401 mm` (`0.000 mm` intra-pair and inter-pair skew)**

2. **MIPI CSI0 (`J1` JMEDIA → `J3` 22-Pin FPC `CAM0`)**:
   - **Data Lanes**: `CSI0_MDN0`/`MDP0` (`J1` Pins 21/23 → `J3` Pins 21/20), `CSI0_MDN1`/`MDP1` (`J1` Pins 27/29 → `J3` Pins 18/17), `CSI0_MDN2`/`MDP2` (`J1` Pins 39/41 → `J3` Pins 12/11), `CSI0_MDN3`/`MDP3` (`J1` Pins 45/47 → `J3` Pins 9/8)
   - **Clock Lane & MCLK**: `CSI0_MCN`/`MCP` (`J1` Pins 33/35 → `J3` Pins 15/14), `CSI0_MCLK` (`J1` Pin 16 → `J3` Pin 5)
   - **CCI I²C0 & PWDN**: `CSI0_SCL_L`/`SDA_L` (1.8 V) translated via `U1` (**TCA9406DCTR**) to 3.3 V (`J3` Pins 3/2); `SOC_IO28` (`J2` Pin 51) via `Q1` (**BSS816NW**) + `R1` (10 kΩ) → `J3` Pin 6

3. **MIPI CSI1 (`J1` JMEDIA → `J4` 22-Pin FPC `CAM1`)**:
   - **Data Lanes**: `CSI1_MDN0`/`MDP0` (`J1` Pins 54/52 → `J4` Pins 21/20), `CSI1_MDN1`/`MDP1` (`J1` Pins 48/46 → `J4` Pins 18/17), `CSI1_MDN2`/`MDP2` (`J1` Pins 36/34 → `J4` Pins 12/11), `CSI1_MDN3`/`MDP3` (`J1` Pins 30/28 → `J4` Pins 9/8)
   - **Clock Lane & MCLK**: `CSI1_MCN`/`MCP` (`J1` Pins 42/40 → `J4` Pins 15/14), `CSI1_MCLK` (`J1` Pin 18 → `J4` Pin 5)
   - **CCI I²C1 & PWDN**: `CSI1_SCL_L`/`SDA_L` (1.8 V) translated via `U2` (**TCA9406DCTR**) to 3.3 V (`J4` Pins 3/2); `SOC_IO18` (`J2` Pin 49) via `Q2` (**BSS816NW**) + `R2` (10 kΩ) → `J4` Pin 6

> [!IMPORTANT]
> **Ribbon Cable Contact Orientation**: Unlike the Arduino UNO Media Carrier (`ASX00083`), which mounts bottom-contact FPC connectors on the bottom PCB side, this shield mounts top-contact **Würth Elektronik `68712214022`** connectors (`J3`, `J4`, `J7`) on the **Top (`F.Cu`)** layer with reversed pin numbering (`Pin 1 = VDD3.3` .. `Pin 22 = GND`). In 3D world space, the connector contacts face **upward** just like on the Media Carrier, providing direct 1:1 ribbon-cable compatibility with Waveshare DSI Touch "A" displays and 22-pin Raspberry Pi / IMX219 cameras.

---

## 4. Bill of Materials (BOM)

| Ref | Qty | Value / Part | Package / Footprint | Manufacturer | MPN | LCSC PN |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| `J1, J2` | 2 | `FTSH-130-01-L-DV-TR` | 2×30 1.27mm SMD Header | Samtec | `FTSH-130-01-L-DV-TR` | `C2858894` |
| `J5, J6` | 2 | `FLE-130-01-G-DV` | 2×30 1.27mm SMD Socket | Samtec | `FLE-130-01-G-DV` | `C5155551` |
| `J3, J4, J7` | 3 | `68712214022` | 22-Pin 0.5mm FPC Top-Contact | Würth Elektronik | `68712214022` | `C132506` |
| `U1, U2` | 2 | `TCA9406DCTR` | SSOP-8 (`DCT`) | Texas Instruments | `TCA9406DCTR` | `C337496` |
| `Q1, Q2` | 2 | `BSS816NWH6327XTSA1` | `SOT-323` | Infineon | `BSS816NWH6327XTSA1` | `C22366684` |
| `R1, R2` | 2 | `10k 1%` | `0402` | Uniroyal | `0402WGF1002TCE` | `C25744` |
| `R3, R4` | 2 | `1k 1%` | `0402` | Uniroyal | `0402WGF1001TCE` | `C11702` |
| `C1, C3, C9` | 3 | `10uF 6.3V/10V X5R` | `0402` | Samsung | `CL05A106MQ5NUNC` | `C15525` |
| `C2, C4, C5, C6, C7, C8, C10` | 7 | `100nF 16V X7R` | `0402` | Samsung | `CL05B104KO5NNNC` | `C1525` |
