# KiCad Libraries Collection

A personal collection of **KiCad** schematic symbols (`.kicad_sym` / `.lib`), PCB footprints (`.kicad_mod` / `.pretty`), and 3D models (`.step` / `.stp` / `.wrl` / `.stl`) gathered and created across various electronics projects.

Sharing this publicly so others searching for these parts, modules, or LCSC/EasyEDA components can reuse them directly in KiCad.

---

## Repository Structure

This repository is organized into two parts:

1. **Standalone Component Folders** (`<component-name>/`) — 43 individual libraries (custom-made, or imported from SnapEDA, SamacSys / Component Search Engine, Ultra Librarian, etc.), each containing its own symbol, footprint, and/or 3D model files.
2. **`easyeda2kicad/` (`allinone` library)** — A consolidated library of **91 symbols**, **73 footprints**, and **134 3D model files** (`.step` / `.wrl`) converted from EasyEDA / LCSC parts using [`easyeda2kicad`](https://github.com/uPesy/easyeda2kicad.py), plus custom additions like `SC8812A_BREAKOUT`.

---

## How to Use in KiCad

1. Clone or download this repository:
   ```bash
   git clone https://github.com/goku-g/Kicad_libraries.git
   ```
2. **Add Symbol Libraries**:
   - In KiCad, go to **Preferences → Manage Symbol Libraries**.
   - Click the folder icon (**Add existing library to table**) and select either:
     - `easyeda2kicad/allinone.kicad_sym` for the consolidated EasyEDA/LCSC library, or
     - the `.kicad_sym` file inside any individual component folder.
3. **Add Footprint Libraries**:
   - Go to **Preferences → Manage Footprint Libraries**.
   - Add `easyeda2kicad/allinone.pretty` (set the nickname to `allinone` so footprint links in `allinone.kicad_sym` resolve automatically), or add the `.pretty` folder / component folder for individual parts.
4. **3D Models**:
   - For `easyeda2kicad`, 3D models are stored in `easyeda2kicad/allinone.3dshapes/`. If KiCad does not locate them automatically, check **Preferences → Configure Paths** or update the 3D model path in the Footprint Editor.

> **Disclaimer:** Many libraries here originate from third-party tools/sources (EasyEDA/LCSC, SnapEDA, SamacSys) or were made for specific personal builds. Always verify pinouts, pad dimensions, and 3D orientation against the official manufacturer datasheet before sending a PCB for fabrication.

---

## Standalone Component Libraries

### Development Boards, Modules & Motor Drivers

| Folder | Component / Symbol | Description | Sym | FP | 3D |
| :--- | :--- | :--- | :-: | :-: | :-: |
| [`A7682E`](./A7682E) | `A7682E` | SIMCom A7682E LTE Cat 1 / GSM / GPRS cellular transceiver module | ✅ | ✅ | ✅ |
| [`ESP32-DEVKIT-V1`](./ESP32-DEVKIT-V1) | `ESP32-DEVKIT-V1` | DOIT ESP32 DevKit V1 Wi-Fi / BLE development board | ✅ | ✅ | ✅ |
| [`ESP32-DEVKITC-32U`](./ESP32-DEVKITC-32U) | `ESP32-DEVKITC-32U` | Espressif ESP32-DevKitC-32U (ESP32-WROOM-32UE) evaluation board | ✅ | ✅ | ✅ |
| [`ESP826601`](./ESP826601) | `ESP8266-01/ESP-01` | AI-Thinker ESP8266 ESP-01 Wi-Fi module | ✅ | ✅ | ✅ |
| [`HLK-5M05`](./HLK-5M05) | `HLK-5M05` | Hi-Link HLK-5M05 5V 5W AC-DC isolated power supply module | ✅ | ✅ | ✅ |
| [`Monster_Motor_Shield`](./Monster_Motor_Shield) | `VNH2SP30_Module` | SparkFun Monster Moto Shield (dual VNH2SP30 motor driver module) | ✅ | ✅ | — |
| [`P7805_2000_S`](./P7805_2000_S) | `P7805-2000-S` | CUI Inc. P7805-2000-S 5V 2A non-isolated DC-DC switching regulator | ✅ | ✅ | ✅ |
| [`TB67H420FTG`](./TB67H420FTG) | `Pololu_2999` | Pololu #2999 TB67H420FTG dual/single motor driver carrier (+ drill DXF) | ✅ | ✅ | — |
| [`VNH5019`](./VNH5019) | `VNH5019_carrier` | Pololu VNH5019 high-power motor driver carrier board | ✅ | ✅ | ✅ |
| [`wemos_d1_mini`](./wemos_d1_mini) | `WEMOS-D1-MINI` | WeMos D1 Mini (ESP8266 / ESP32) development board & shield 3D models | ✅ | ✅ | ✅ |

### Integrated Circuits, Power Management & Semiconductors

| Folder | Component / Symbol | Description | Sym | FP | 3D |
| :--- | :--- | :--- | :-: | :-: | :-: |
| [`74HC00N_652`](./74HC00N_652) | `74HC00N_652` | NXP 74HC00N quad 2-input NAND gate (14-DIP) | ✅ | ✅ | ✅ |
| [`LIB_74HC00S14-13`](./LIB_74HC00S14-13) | `74HC00S14-13` | Diodes Inc. 74HC00S14-13 quad 2-input NAND gate (SO-14) | ✅ | ✅ | — |
| [`AH3582-SA-7`](./AH3582-SA-7) | `AH3582-SA-7` | Diodes Zetex AH3582 omnipolar Hall effect sensor (SOT-23) | ✅ | ✅ | ✅ |
| [`AOD4184A`](./AOD4184A) | `AOD4184A` | Alpha & Omega AOD4184A 40V 50A N-Channel MOSFET (TO-252 / D-Pak) | ✅ | ✅ | ✅ |
| [`CD4060BE`](./CD4060BE) | `CD4060BE` | Texas Instruments CD4060BE 14-stage binary counter/oscillator (DIP-16) | ✅ | ✅ | ✅ |
| [`CD4060BE4`](./CD4060BE4) | `CD4060BE` (`.lib`) | Texas Instruments CD4060BE legacy `.lib` symbol, DIP-16 footprint & STEP | ✅ | ✅ | ✅ |
| [`CS32G020K8U6`](./CS32G020K8U6) | `CS32G020K8U6_32` | Chipsea CS32G020K8U6 USB Type-C PD microcontroller (VQFN-32) | ✅ | ✅ | — |
| [`LIB_MPM3620AGQV-Z`](./LIB_MPM3620AGQV-Z) | `MPM3620AGQV-Z` | MPS MPM3620A 4.5–24V 2A synchronous buck converter module (QFN-20) | ✅ | ✅ | ✅ |
| [`LIB_PTN5110NHQZ`](./LIB_PTN5110NHQZ) | `PTN5110NHQZ` | NXP PTN5110 USB Type-C Rev 3.0 PD PHY / TCPC controller IC | ✅ | ✅ | ✅ |
| [`M7`](./M7) | `M7` | Diotec M7 1000V 1A rectifier diode (SMA) | ✅ | ✅ | ✅ |
| [`PC817X2NIP0F`](./PC817X2NIP0F) | `PC817X2NIP0F` | Sharp PC817 1-channel transistor-output optocoupler (4-SMD) | ✅ | ✅ | ✅ |
| [`SC8812A`](./SC8812A) | `SC8812AQDER` | SouthChip SC8812A bidirectional synchronous buck-boost charger controller (QFN-32) | ✅ | ✅ | — |
| [`SS495A`](./SS495A) | `SS495A` | Honeywell SS495A linear ratiometric Hall effect sensor | ✅ | ✅ | — |
| [`XPD720`](./XPD720) | `XPD720` | XPD720 USB PD / fast-charging protocol controller IC | ✅ | ✅ | — |

### Connectors & PCB Pads

| Folder | Component / Symbol | Description | Sym | FP | 3D |
| :--- | :--- | :--- | :-: | :-: | :-: |
| [`2171790001`](./2171790001) | `2171790001` | Molex 217179-0001 16-pin USB Type-C top-mount SMT receptacle | ✅ | ✅ | — |
| [`282837-2`](./282837-2) | `282837-2` | TE Connectivity 2-position 5.08mm pitch screw terminal block | ✅ | ✅ | ✅ |
| [`436500212`](./436500212) | `436500212` | Molex Micro-Fit 3.0 2-circuit right-angle SMT header (`43650-0212`) | ✅ | ✅ | ✅ |
| [`LIB_43650-0212`](./LIB_43650-0212) | `43650-0212` | Molex Micro-Fit 3.0 2-circuit right-angle header (SamacSys export) | ✅ | ✅ | ✅ |
| [`castellated_pad`](./castellated_pad) | `castellated_pad_1x1/1x8/1x9` | Custom 2.00mm pitch castellated edge pad footprints (1x1, 1x8, 1x9) | — | ✅ | — |
| [`jst4`](./jst4) | `S04B-PASK-2(LF)(SN)` | JST 4-pin 2.00mm right-angle through-hole header (`S4B-PH-K` / `S04B-PASK-2`) | ✅ | ✅ | — |
| [`S04B-PASK-2_LF__SN_`](./S04B-PASK-2_LF__SN_) | `S04B-PASK-2_LF__SN_` | JST S04B-PASK-2(LF)(SN) 4-pin 2.00mm right-angle header | ✅ | ✅ | ✅ |
| [`UJC-HP-3-SMT-TR`](./UJC-HP-3-SMT-TR) | `UJC-HP-3-SMT-TR` | Same Sky / CUI UJC-HP-3-SMT-TR power-only USB Type-C receptacle (20V, 3A) | ✅ | ✅ | ✅ |
| [`usbA_pad`](./usbA_pad) | `usbA_pad` | Custom PCB edge USB Type-A male pad connector | ✅ | ✅ | — |

### Relays, Switches, Buzzers & Passives

| Folder | Component / Symbol | Description | Sym | FP | 3D |
| :--- | :--- | :--- | :-: | :-: | :-: |
| [`1825910-2`](./1825910-2) | `1825910-2` | TE Connectivity ALCOSWITCH SPST tactile switch (50mA) | ✅ | ✅ | — |
| [`3361P_1_502GLF`](./3361P_1_502GLF) | `3361P-1-502GLF` | Bourns 3361P-1-502GLF 5kΩ SMD trimmer potentiometer | ✅ | ✅ | ✅ |
| [`cherry-mx-switch`](./cherry-mx-switch) | `MX-KS_981062_` | Cherry MX mechanical keyboard keyswitch | ✅ | ✅ | ✅ |
| [`KPEG242-5V`](./KPEG242-5V) | `KPEG242-5V` | Kingstate KPEG242-5V 5V active piezo buzzer (83 dB) | ✅ | ✅ | ✅ |
| [`LIB_G2RL-2A-DC5`](./LIB_G2RL-2A-DC5) | `G2RL-2A-DC5` | Omron G2RL-2A-DC5 5VDC DPST-NO general-purpose power relay | ✅ | ✅ | ✅ |
| [`PR21_12V_400_2A`](./PR21_12V_400_2A) | `PR21-12V-400-2A` | CUI Devices PR21-12V-400-2A 12V PCB power relay | ✅ | ✅ | ✅ |
| [`SRA-05VDC-CL`](./SRA-05VDC-CL) | `SRA-05VDC-CL` | Songle SRA-05VDC-CL 5VDC mini PCB relay footprint | — | ✅ | — |
| [`SRP1245CC-4R7M`](./SRP1245CC-4R7M) | `SRP1245CC-4R7M` | Bourns SRP1245CC-4R7M 4.7µH 14A shielded SMD power inductor | ✅ | ✅ | ✅ |
| [`TC33X_2_202E`](./TC33X_2_202E) | `TC33X-2-202E` | Bourns TC33X SMD trimmer potentiometer (3×3.8mm) | ✅ | ✅ | ✅ |
| [`TS-1092S-B3D2-G`](./TS-1092S-B3D2-G) | `C520860` | TS-1092S-B3D2-G tactile switch (LCSC `C520860`) | ✅ | ✅ | — |

---

## Consolidated `easyeda2kicad` (`allinone`) Library

Located in [`easyeda2kicad/`](./easyeda2kicad):
- **Symbols:** [`allinone.kicad_sym`](./easyeda2kicad/allinone.kicad_sym) (91 symbols)
- **Footprints:** [`allinone.pretty/`](./easyeda2kicad/allinone.pretty) (73 footprints, including `SC8812A_BREAKOUT`)
- **3D Models:** [`allinone.3dshapes/`](./easyeda2kicad/allinone.3dshapes) (134 `.step` & `.wrl` files)

### MCUs, Wireless & Power Management ICs

| Symbol / Part | LCSC Part | Description / Category | Footprint |
| :--- | :---: | :--- | :--- |
| `ESP-12F(ESP8266MOD)` | `C82891` | ESP-12F ESP8266 Wi-Fi Module | `WIFIM-SMD_ESP-12F-ESP8266MOD` |
| `PY32F002AF15P6TU` | `C5292059` | Puya PY32F002A ARM Cortex-M0+ MCU | `TSSOP-20_L6.5-W4.4-P0.65-LS6.4-BL` |
| `PY32F002AW15S6TU` | `C5292061` | Puya PY32F002A ARM Cortex-M0+ MCU | `SOP-16_L9.9-W3.9-P1.27-LS6.0-BL` |
| `BQ25756ERRVR` | `C22427194` | TI BQ25756 Bidirectional Buck-Boost Battery Charger | `QFN-36_L5.0-W6.0-P0.50-TL-EP` |
| `SC8812AQDER` | `C603179` | SouthChip SC8812A Bidirectional Buck-Boost Controller | `QFN-32_L4.0-W4.0-P0.40-TL-EP2.8` |
| `IP5310` | `C191176` | Injoinic IP5310 Power Bank SoC | `QFN-32_L5.0-W5.0-P0.50-BL-EP3.4` |
| `IP5568` | `C2890133` | Injoinic IP5568 Wireless/Fast-Charge Power Bank SoC | `QFN-64_L8.0-W8.0-P0.40-TL-EP6.2` |
| `IP6520_20W` | `C2982925` | Injoinic IP6520 20W Fast-Charging Buck Converter | `ESOP-8_L4.9-W3.9-P1.27-LS6.0-BL-EP` |
| `XPD720BP25` | `C2937662` | XPD720 USB-PD Fast-Charging Protocol Controller | `ESOP-8_L4.9-W3.9-P1.27-LS6.0-BL-EP` |
| `4056H` | `C2764464` | 4056H Li-Ion Battery Charger IC | `ESOP-8_L4.9-W3.9-P1.27-LS6.0-BL-EP` |
| `SCT63140FMAR` | `C509059` | SCT63140 PMIC / Power Management IC | `FCQFN-15L_L3.0-W3.0-P0.50-BL_SCT63140FMAR` |
| `SM8102ABC` | `C479069` | Silergy SM8102ABC Buck Converter IC | `SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BR` |
| `AP3004S` | `C2903770` | AP3004S DC-DC Step-Down Regulator | `SOP-8_L4.9-W3.8-P1.27-LS6.0-BL` |
| `LNK304DG-TL` | `C185829` | Power Integrations LinkSwitch-TN Off-Line Switcher | `SO-8C_7P-L4.9-W3.9-P1.27-LS6.0-BL-PE3` |
| `AMS1117-5.0_C2992571` | `C2992571` | AMS1117-5.0 5V LDO Voltage Regulator | `SOT-223-3_L6.4-W3.5-P2.30-LS7.0-BR` |
| `HT7833` | `C50936` | Holtek HT7833 3.3V LDO Voltage Regulator | `SOT-89_L4.5-W2.5-P1.50-LS4.2-BR` |
| `TPS78230DRVR` | `C2876266` | TI TPS78230 3.0V Ultra-Low-Iq LDO Regulator | `WSON-6_L2.0-W2.0-P0.65-TL-EP` |
| `XC6206P332MR_C5148692` | `C5148692` | XC6206 3.3V LDO Voltage Regulator | `SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR` |

### MOSFETs, Transistors & Diodes

| Symbol / Part | LCSC Part | Description / Category | Footprint |
| :--- | :---: | :--- | :--- |
| `AO3400A` | `C20917` | Alpha & Omega AO3400A N-Channel MOSFET | `SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR` |
| `ATM7430NDH` | `C915727` | Agertech ATM7430NDH N-Channel MOSFET | `DFN-8_L3.3-W3.3-P0.65-BL-3` |
| `BSS84PD` | `C2926187` | BSS84PD P-Channel MOSFET | `SOT-23-3_L2.9-W1.3-P0.95-LS2.4-BR-1` |
| `BSS84_C3018484` | `C3018484` | BSS84 P-Channel MOSFET | `SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR` |
| `CJ3401` | `C13799` | CJ3401 P-Channel MOSFET | `SOT-23-3_L2.9-W1.6-P1.90-LS2.8-BR` |
| `LPM9040AQVF` | `C517132` | LowPower LPM9040AQVF MOSFET | `DFN-8_L3.3-W3.3-P0.65-BL-3` |
| `RU20P7C_C605444` | `C605444` | RU20P7C MOSFET | `SOT-23-3_L2.9-W1.6-P1.90-LS2.8-BR` |
| `RU30L30M_C725148` | `C725148` | VBsemi RU30L30M MOSFET | `DFN-8_L3.0-W3.0-P0.65-BL-3` |
| `SIR880BDP-T1-RE3` | `C5900133` | Vishay SiR880BDP N-Channel Power MOSFET | `POWERPAK-SO-8_L6.2-W5.2-P1.27-BL-EP` |
| `TDM3478` | `C105508` | Techcode TDM3478 N-Channel MOSFET | `DFN-8_L3.0-W3.0-P0.65-BL-A` |
| `WSD3056DN` | `C2758429` | WSD3056DN N-Channel Power MOSFET | `POWERPAK-SO-8_L3.0-W3.0-P0.65-BL` |
| `YJL3415A` | `C699309` | Yangjie YJL3415A P-Channel MOSFET | `SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR` |
| `MMBT100` | `C274690` | onsemi MMBT100 NPN BJT Transistor | `SOT-23-3_L2.9-W1.6-P1.90-LS2.8-BR` |
| `MMBT3906` | `C2688229` | MMBT3906 PNP BJT Transistor | `SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR` |
| `MMBT4401-C2144` | `C2144` | CJ MMBT4401 NPN BJT Transistor | `SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR` |
| `1N4005W` | `C437593` | 1N4005W General-Purpose Rectifier Diode | `SOD-123FL_L2.7-W1.8-LS3.8-RD` |
| `1N5819W` | `C169540` | 1N5819W Schottky Barrier Diode | `SOD-123F_L2.8-W1.8-LS3.7-RD` |
| `1N5819W_C2988774` | `C2988774` | 1N5819W Schottky Barrier Diode | `SOD-123_L2.7-W1.6-LS3.7-RD` |
| `1N5819W_C727115` | `C727115` | TWGMC 1N5819W Schottky Barrier Diode | `SOD-123_L2.8-W1.8-LS3.7-RD` |
| `BYV26C_C2903924` | `C2903924` | BYV26C Fast Recovery Diode | `SMA_L4.4-W2.6-LS5.1-FD` |
| `BZT52C15_C2104` | `C2104` | BZT52C15 15V Zener Diode | `SOD-123_L2.8-W1.8-LS3.7-RD` |
| `DSS34` | `C84632` | DSS34 Schottky Barrier Diode | `SOD-123_L2.8-W1.8-LS3.7-RD` |
| `EDZVT2R5.6B` | `C209621` | ROHM EDZVT2R5.6B 5.6V Zener Diode | `SOD-523_L1.2-W0.8-LS1.6-RD` |
| `M7_C95872` | `C95872` | M7 1000V 1A General-Purpose Diode | `SMA_L4.3-W2.6-LS5.2-RD` |
| `RB521S-30` | `C122862` | RB521S-30 30V Schottky Barrier Diode | `SOD-523_L1.2-W0.8-LS1.6-RD` |
| `SMF18CA_C353301` | `C353301` | SMF18CA Bidirectional TVS Protection Diode | `SOD-123FL_L2.8-W1.8-LS3.7-BI` |
| `SS34_C8678` | `C8678` | SS34 40V 3A Schottky Barrier Diode | `SMA_L4.3-W2.6-LS5.2-RD` |
| `ZMM9V1_C2891750` | `C2891750` | ZMM9V1 9.1V Zener Diode | `LL-34_L3.4-W1.5-RD` |

### Connectors, Switches, Relays, Buzzers & Displays

| Symbol / Part | LCSC Part | Description / Category | Footprint |
| :--- | :---: | :--- | :--- |
| `10.0QHHTZB6.3` | `C668591` | Through-Hole USB Type-A Receptacle | `USB-A-TH_10.0QHHTZB6.3` |
| `TYPE-C-31-M-12` | `C165948` | Korean Hroparts 16-Pin USB Type-C Receptacle | `USB-C_SMD-TYPE-C-31-M-12` |
| `TYPE-C16PIN2MD(073)` | `C2765186` | 16-Pin USB Type-C SMD Receptacle | `USB-C-SMD_TYPE-C-6PIN-2MD-073` |
| `TYPE-C24PQT143` | `C5156605` | 24-Pin USB Type-C SMD Receptacle | `TYPE-C-SMD_C9900025773` |
| `TYPE-C6P` | `C456012` | SHOU HAN 6-Pin USB Type-C Power Receptacle | `TYPE-C-SMD_TYPE-C-6P_1` |
| `U254-051T-4BH83-F1S` | `C397452` | XKB Micro-USB SMD Receptacle | `MICRO-USB-SMD_U254-051T-4BH83-F1S` |
| `YX-A11-R501053-G0807(BEIJIAO)` | `C424430` | SMD Connector (`YX-A11-R501053-G0807`) | `CND-TEK-SMD_YX-A11-R501053-G0807` |
| `MK-12C01-G1.5` | `C2904924` | DEALON SMD Slide Switch | `SW-SMD_DEALON_MK-12C01-G1.5` |
| `TM-2024A` | `C561480` | XKB Multi-Directional Navigation Switch | `SW-SMD_TM-2024A` |
| `TS-1101-C-W` | `C318938` | SMD Tactile Switch | `SW-SMD_L6.0-W3.3-LS8.0` |
| `TS110926045` | `C22375351` | 4-Pin SMD Tactile Switch | `SW-SMD_4P-L4.5-W4.5-P3.00-LS6.6` |
| `YTSA006A0802501B` | `C967765` | DGBZ 4-Pin SMD Tactile Switch | `SW-SMD_4P-L3.1-W3.1-P2.20-TL` |
| `JZC-11FH005-1H1L` | `C22384971` | QLRELAY 5V Through-Hole Relay | `RELAY-TH_QLRELAY_JZC-11FH-XXX-1H1L` |
| `SRD-05VDC-SL-C` | `C35449` | Songle SRD-05VDC-SL-C 5V SPDT Relay | `RELAY-TH_SRD-XXVDC-XL-C` |
| `QMB-09B-03` | `C96256` | Through-Hole Buzzer (9mm) | `BUZ-TH_BD9.0-P4.00-D0.6-FD` |
| `SFN-12055PA6.5` | `C360607` | Through-Hole Buzzer (12.5mm) | `BUZ-TH_BD12.5-P6.50-D0.9` |
| `SR420281N_33` | `C252224` | Wuxi ARK 4-Digit 7-Segment LED Display | `LED-SEG-TH_12P-L32.1-W10.0-P2.54-S7.62-BL` |
| `Yellowgreen0805` | `C2292` | KENTO KT-0805YG Yellow-Green 0805 SMD LED | `LED0805-R-RD` |

### Passives (Capacitors, Inductors & Resistors)

| Symbol / Part | LCSC Part | Description / Category | Footprint |
| :--- | :---: | :--- | :--- |
| `0603B153K500NT` | `C1596` | 15nF 50V 0603 MLCC Capacitor | `C0603` |
| `GRM188R61E225KA12D` | `C77047` | Murata 2.2µF 25V 0603 MLCC Capacitor | `C0603` |
| `GRM188R71H104KA93D` | `C77055` | Murata 100nF 50V 0603 MLCC Capacitor | `C0603` |
| `GRT188R61E106ME13D` | `C697423` | Murata 10µF 25V 0603 MLCC Capacitor | `C0603` |
| `GRM21BR61E226ME44L` | `C86816` | Murata 22µF 25V 0805 MLCC Capacitor | `C0805` |
| `TAJA106K016RNJ` | `C7171` | Kyocera AVX 10µF 16V Case-A Tantalum Capacitor | `CAP-SMD_L3.2-W1.6-RD-C7171` |
| `RVT10UF35V67RV0176` | `C2895284` | 10µF 35V SMD Aluminum Electrolytic Capacitor | `CAP-SMD_BD4.0-L4.3-W4.3-LS5.0-FD` |
| `RVT1E100M0405` | `C3343` | 10µF 25V SMD Aluminum Electrolytic Capacitor | `CAP-SMD_BD4.0-L4.3-W4.3-FD` |
| `PCV1EVM101MF60FVTSWP` | `C2918310` | 100µF 25V SMD Electrolytic Capacitor | `CAP-SMD_BD6.3-L6.6-W6.6-LS7.3-FD` |
| `ECE2GM2R2E12OTPO` | `C525433` | Yunxing 2.2µF Through-Hole Electrolytic Capacitor | `CAP-TH_BD6.3-P2.50-D1.0-FD` |
| `MPP404J2A0701` | `C484926` | KYET 0.4µF CBB Polypropylene Film Capacitor | `CAP-TH_L10.5-W6.0-P7.50-D1.2` |
| `MPP404J2A07AJ225A1` | `C1692731` | CBB Polypropylene Film Capacitor | `CAP-TH_L9.0-W3.2-P7.50-D0.5` |
| `FHC1050-3R3M` | `C2761918` | 3.3µH SMD Power Inductor | `IND-SMD_L10.2-W10.2-LS10.5` |
| `FXL0630-2R2-M` | `C167218` | 2.2µH ±20% SMD Power Inductor | `IND-SMD_L7.0-W6.6` |
| `MDA7030-2R2M` | `C2847481` | 2.2µH SMD Power Inductor | `IND-SMD_L7.1-W6.6` |
| `PSPMAA0603-2R2M-ANP` | `C726317` | 2.2µH SMD Power Inductor | `IND-SMD_L7.1-W6.6` |
| `SPM10054T-1R0M-HZ` | `C2048948` | TDK 1.0µH SMD Power Inductor | `IND-SMD_L10.7-W10.0` |
| `SPM5030T-1R0M` | `C138582` | TDK 1.0µH ±20% SMD Power Inductor | `IND-SMD_L5.0-W5.0_SPM5030T` |
| `TECHFUSE_SL0624-4R7M` | `C22463813` | Techfuse 4.7µH SMD Power Inductor | `SL0624_L_7.1x6.6mm` |
| `YSPI0630A-1R0M` | `C497863` | YJYCOIN 1.0µH SMD Power Inductor | `IND-SMD_L7.1-W6.6` |
| `VLU0810-102K` | `C72626` | 1000µH (1mH) Radial Through-Hole Inductor | `IND-TH_BD9.5-P5.00-D0.7` |
| `0805W8F3300T5E` | `C17630` | UNI-ROYAL 330Ω ±1% 0805 SMD Resistor | `R0805` |
| `0805W8J0512T5E` | `C26023` | UNI-ROYAL 5.1kΩ ±5% 0805 SMD Resistor | `R0805` |
| `4D03WGJ0220T5E` | `C12008` | 22Ω ±5% 0603×4 SMD Resistor Array | `RES-ARRAY-SMD_0603-8P-L3.2-W1.6-BL` |
| `KNP1WS-8Ω2±2%-2T52` | `C601799` | 8.2Ω ±2% 1W Through-Hole Wirewound Resistor | `RES-TH_BD3.5-L9.5-P13.50-D0.6` |
| `KNP1_2W-100Ω±5%-XT52` | `C479298` | 100Ω ±5% 1/2W Through-Hole Wirewound Resistor | `RES-TH_BD3.5-L9.0-P13.00-D0.5` |
| `MTB10104F3950F00` | `C2687684` | 100kΩ NTC Thermistor (B=3950) | `RES-TH_MTB10104F3950F00` |

> **Bonus standalone footprint in `allinone.pretty`:** `SC8812A_BREAKOUT.kicad_mod` (SC8812A breakout board footprint).
