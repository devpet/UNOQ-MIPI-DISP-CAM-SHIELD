# Component Datasheets & Hardware Specifications (`./doc`)

This folder contains the complete set of component datasheets, mechanical package drawings, host board schematics, and PCB manufacturing specifications for the **UNOQ-MIPI-DISP-CAM-SHIELD** (`UNOQ-MIPI-DISP-CAM-SHIELD`, `REV 1.0  2026/12`).

---

## 1. On-Board Active & Passive Component Datasheets

| Designator | Qty | Part Number (MPN) | Manufacturer | LCSC PN | Description | Datasheet / Drawing File |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **J1, J2** | 2 | `FTSH-130-01-L-DV-TR` | Samtec | `C2858894` | 60-Pin (2×30) 1.27 mm (0.050") Pitch High-Speed SMD Micro Header (Top side — mates to Arduino UNO Q `JMEDIA` and `JMISC`) | - [J1_J2_Samtec_FTSH_Series_Datasheet.pdf](./J1_J2_Samtec_FTSH_Series_Datasheet.pdf)<br/>- [J1_J2_Samtec_FTSH-130-01-L-DV-TR_Drawing.pdf](./J1_J2_Samtec_FTSH-130-01-L-DV-TR_Drawing.pdf) |
| **J5, J6** | 2 | `FLE-130-01-G-DV` | Samtec | `C5155551` | 60-Pin (2×30) 1.27 mm (0.050") Pitch SMD Micro Socket Strip (Bottom side — passthrough for `JMEDIA` and `JMISC`) | - [J5_J6_Samtec_FLE_Series_Datasheet.pdf](./J5_J6_Samtec_FLE_Series_Datasheet.pdf)<br/>- [J5_J6_Samtec_FLE-130-01-G-DV_Drawing.pdf](./J5_J6_Samtec_FLE-130-01-G-DV_Drawing.pdf) |
| **J3, J4, J7** | 3 | `68712214022` | Würth Elektronik | `C132506` | 22-Pin 0.50 mm Pitch Horizontal SMT ZIF FPC/FFC Connector (`J3`/`J4`: `CAM0` & `CAM1` 4-Lane MIPI CSI-2; `J7`: `DSI0` 4-Lane MIPI-DSI Display matching Arduino UNO Media Carrier) | - [J3_J4_Wurth_68712214022_22Pin_FPC_Datasheet.pdf](./J3_J4_Wurth_68712214022_22Pin_FPC_Datasheet.pdf) |
| **U1, U2** | 2 | `TCA9406DCTR` | Texas Instruments | `C337496` | Dual Bidirectional 1 MHz I²C-Bus and SMBus Voltage-Level Translator (1.8 V QRB2210 `CCI_I2C0`/`1` ↔ 3.3 V `CAM0`/`DSI0` & `CAM1` I²C, SSOP-8 `DCT`) | - [U1_U2_TI_TCA9406DCTR_Datasheet.pdf](./U1_U2_TI_TCA9406DCTR_Datasheet.pdf) |
| **Q1, Q2** | 2 | `BSS816NWH6327XTSA1` | Infineon / HXY | `C22366684` | N-Channel Small-Signal Logic-Level MOSFET (`SOT-323`, 20 V, 1.4 A, 1.8 V Gate-Drive rated) for `CSI0_PWDN` and `CSI1_PWDN` level shifting | - [Q1_Q2_BSS816NWH6327XTSA1_Datasheet.pdf](./Q1_Q2_BSS816NWH6327XTSA1_Datasheet.pdf) |
| **R1, R2**<br/>**R3, R4** | 2<br/>2 | `0402WGF1002TCE` (10 kΩ)<br/>`0402WGF1001TCE` (1 kΩ) | UNI-ROYAL | `C25744`<br/>`C11702` | Thick-Film Chip Resistors 0402, ±1%, 1/16 W (`R1`/`R2`: 10 kΩ pull-ups on `CSI0_PWDN`/`CSI1_PWDN`; `R3`/`R4`: 1 kΩ series gate resistors on `SOC_IO28`/`SOC_IO18`) | - [R1_R2_R3_R4_Uniroyal_0402WGF_10k_1k_Datasheet.pdf](./R1_R2_R3_R4_Uniroyal_0402WGF_10k_1k_Datasheet.pdf) |
| **C1, C3, C9** | 3 | `CL05A106MQ5NUNC` | Samsung Electro-Mechanics | `C15525` | 10 µF 6.3 V/10 V X5R ±20% 0402 Multilayer Ceramic Capacitor (Bulk 3.3 V supply decoupling at `J3`, `J4`, and `J7`) | - [C1_C3_Samsung_CL05A106MQ5NUNC_10uF_0402_Datasheet.pdf](./C1_C3_Samsung_CL05A106MQ5NUNC_10uF_0402_Datasheet.pdf) |
| **C2, C4, C5, C6, C7, C8, C10** | 7 | `CL05B104KO5NNNC` | Samsung Electro-Mechanics | `C1525` | 100 nF (0.1 µF) 16 V X7R ±10% 0402 Multilayer Ceramic Capacitor (High-frequency decoupling for `J3`, `J4`, `J7`, and `U1`/`U2` `VCCA` 1.8 V & `VCCB` 3.3 V rails) | - [C2_C4_C5_C6_C7_C8_Samsung_CL05B104KO5NNNC_100nF_0402_Datasheet.pdf](./C2_C4_C5_C6_C7_C8_Samsung_CL05B104KO5NNNC_100nF_0402_Datasheet.pdf) |

---

## 2. Target Display, Image Sensor & Host Platform Reference Datasheets

| Document | Part / SKU | Description | File Link |
| :--- | :--- | :--- | :--- |
| **Sony IMX219PQH5-C Datasheet** | `IMX219PQH5-C` | Official Sony 8.08 MP (3280×2464) 1/4.0" Back-Illuminated CMOS Image Sensor Datasheet (4-Lane / 2-Lane MIPI CSI-2, up to 180 FPS @ 720p, 60 FPS @ 1080p, 30 FPS @ 8MP) | [Sensor_Sony_IMX219PQH5-C_Datasheet.pdf](./Sensor_Sony_IMX219PQH5-C_Datasheet.pdf) |
| **Arduino UNO Q Datasheet** | `ABX00162` / `ABX00173` | Official Arduino UNO Q Hardware Datasheet (Qualcomm Dragonwing QRB2210 MPU + STM32U585 MCU, `JMEDIA` & `JMISC` 60-pin high-speed pinouts & electrical specifications) | [Host_Arduino_UNO_Q_ABX00162_Datasheet.pdf](./Host_Arduino_UNO_Q_ABX00162_Datasheet.pdf) |
| **Arduino UNO Q Schematics** | `ABX00162` | Official Arduino UNO Q Complete Board Schematics (showing QRB2210 MIPI DSI0 & CSI0/CSI1 routing, 1.8 V CCI I²C, and `JMEDIA`/`JMISC` connections) | [Host_Arduino_UNO_Q_ABX00162_Schematics.pdf](./Host_Arduino_UNO_Q_ABX00162_Schematics.pdf) |
| **Arduino UNO Media Carrier Datasheet** | `ASX00083` | Official Arduino UNO Media Carrier Datasheet (Reference multimedia expansion specification for 22-pin `DISPLAY` MIPI-DSI and `CAMERA0`/`CAMERA1` MIPI CSI-2 ports) | [Host_Arduino_UNO_Media_Carrier_ASX00083_Datasheet.pdf](./Host_Arduino_UNO_Media_Carrier_ASX00083_Datasheet.pdf) |
| **Arduino UNO Media Carrier Schematics** | `ASX00083` | Official Arduino UNO Media Carrier Full Schematics (including `DSI_FLAT.SchDoc` 22-pin MIPI-DSI connector circuitry) | [Host_Arduino_UNO_Media_Carrier_ASX00083_Schematics.pdf](./Host_Arduino_UNO_Media_Carrier_ASX00083_Schematics.pdf) |
| **MIPI Shield PCB Specification** | `UNO_Q_MIPI_SHIELD` | 4-Layer PCB Stackup, Impedance Control (100 Ω MIPI Differential Pairs), and Fabrication Specification Document | [UNO_Q_MIPI_Shield_PCB_Spec.pdf](./UNO_Q_MIPI_Shield_PCB_Spec.pdf) |
| **MIPI Shield Reference Schematic** | `UNO_Q_MIPI_SHIELD` | Original Dual 22-Pin MIPI-CSI Reference Schematic PDF | [UNO_Q_MIPI_Shield_Reference_Schematic.pdf](./UNO_Q_MIPI_Shield_Reference_Schematic.pdf) |
