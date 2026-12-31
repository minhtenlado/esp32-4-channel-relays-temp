<div align="center">

# ESP32-C3 MINI

### Wi-Fi & Bluetooth LE IoT Control Board · 4 Relay Channels · SHT31 Sensor

**A 2-layer PCB designed in KiCad, with an ESP32-C3, 4 relay outputs, an SHT31 temperature/humidity sensor, a USB Type-C port and a GPIO/UART expansion header.**

![3D model of the ESP32-C3 MINI board](Images/board_3D%281%29.png)

![ESP32-C3](https://img.shields.io/badge/MCU-ESP32--C3-3C8DAD?style=flat-square)
![KiCad](https://img.shields.io/badge/EDA-KiCad%2010-2C3E91?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-2%20Layers-00897B?style=flat-square)
![Relay](https://img.shields.io/badge/Outputs-4%20Relays-7B61FF?style=flat-square)
![Sensor](https://img.shields.io/badge/Sensor-SHT31-4B9CD3?style=flat-square)

**[Introduction](#-introduction) · [PCB Images](#pcb-images) · [Hardware](#-hardware-architecture) · [Pinout](#-pin-assignment) · [Project Structure](#-project-structure) · [Getting Started](#-getting-started)**

</div>

---

## 📖 Introduction

**ESP32-C3 MINI** is a custom IoT control board for switching devices and monitoring the environment. It is built around the **ESP32-C3-WROOM-02** module, with **4 SPDT relays** and a **Sensirion SHT31-DIS** temperature and humidity sensor.

The design suits automation projects that use Wi-Fi, collect sensor data and switch loads through relays. The project includes the **hardware design, the PCB and the production files**. It has no application firmware yet.

### ✨ Key Features

- **ESP32-C3-WROOM-02:** supports 2.4 GHz Wi-Fi and Bluetooth Low Energy (BLE).
- **4 SPDT relay channels:** each channel uses a PC817 and an MMBT3904 transistor to drive the relay coil.
- **NO / COM / NC connections:** each relay has a 3-pin terminal on the bottom edge of the board for the load.
- **SHT31-DIS:** I²C temperature and humidity sensor, placed between two slots to reduce the heat coming from the board.
- **USB Type-C:** supplies 5 V and connects to the USB data lines built into the ESP32-C3.
- **BOOT and RESET buttons:** for booting, programming and testing.
- **2 × 4 expansion header:** provides UART, GPIO0, GPIO1, 3.3 V, 5 V and GND.
- **Protection parts:** a 1.5 A fuse, a Schottky diode on the 5 V input, ESD protection for USB, flyback diodes for the relay coils and MOVs on the contact side.
- **100 × 100 mm 2-layer PCB:** all components on the top side, 4 M3 mounting holes, and the Wi-Fi antenna fully inside the board outline, in a cut-out near the top edge.

---

<a id="pcb-images"></a>

## 🖼️ PCB Images

### 3D Model

| Terminal and USB side | Antenna and expansion header side |
| :---: | :---: |
| ![ESP32-C3 MINI - 3D view of the terminal side](Images/board_3D%282%29.png) | ![ESP32-C3 MINI - 3D view of the antenna side](Images/board_3D%283%29.png) |

### Component Placement and Copper Layers

| All PCB layers | Footprint placement |
| :---: | :---: |
| ![PCB overview](Images/ALL_layers.png) | ![Footprint placement](Images/footprint.png) |

| Front copper layer (F.Cu) | Back copper layer (B.Cu) |
| :---: | :---: |
| ![F.Cu layer](Images/F_cu.png) | ![B.Cu layer](Images/B_cu.png) |

All copper layer images are seen from the top side, including B.Cu.

---

## 🧩 Hardware Architecture

### Block Diagram

```mermaid
flowchart TB
    USB["USB Type-C / 5 V Input"] --> PWR["F1 1.5 A Fuse + SS34 Diode + 5 V Rail"]
    PWR --> LDO["LDL1117S33R 3.3 V Regulator"]
    LDO --> ESP["ESP32-C3-WROOM-02"]
    PWR --> RELAYPOWER["Relay Coil Power Supply"]
    USB <-->|"USB D+ / D−"| ESP
    ESP <-->|"I²C: SDA / SCL"| SHT["SHT31-DIS Temperature & Humidity Sensor"]
    ESP <-->|"UART + GPIO"| HDR["2 × 4 Expansion Header"]
    ESP --> DRV["4 × PC817 + MMBT3904 Relay Drivers"]
    DRV --> COILS["4 Relay Coils"]
    RELAYPOWER --> COILS
    COILS -. "Mechanical Actuation" .-> CONTACTS["4 × NO / COM / NC Output Terminals"]
    MOV["MOV Surge Protection"] --- CONTACTS
```

### Specifications

| Parameter | Value / design |
|---|---|
| Project name | `ESP32_C3_MINI`, REV 2.1 |
| Microcontroller / module | Espressif `ESP32-C3-WROOM-02` |
| Wireless | 2.4 GHz Wi-Fi, Bluetooth LE (module capability) |
| PCB layers | 2 copper layers: `F.Cu` and `B.Cu` |
| Board size | 100 × 100 mm, 1.6 mm thick |
| Mounting holes | 4 M3 holes, centers 4 mm from each edge (92 × 92 mm between centers) |
| Antenna area | 28 × 8 mm cut-out, no copper within 15 mm on both sides of the antenna |
| Input power | USB Type-C, 5 V, use an adapter rated for 1 A or more (calculated need: about 0.65 A with all 4 relays on and Wi-Fi transmitting) |
| Logic supply | 3.3 V from `LDL1117S33R` |
| Relay channels | 4 SPDT channels, `SANYOU SRD-S-105D`, 5 V coils |
| Relay drivers | 4 × `PC817` and 4 × `MMBT3904` |
| Relay protection | 4 × `1N4007` and 4 × `07D471K` MOV (between COM and NO) |
| Sensor | `SHT31-DIS`, I²C |
| Programming / development interface | Built-in USB of the ESP32-C3, and UART on the expansion header |
| Buttons | BOOT (`S1`), RESET (`S2`) |
| Expansion connector | 2 × 4 header, 2.54 mm pitch (`J5`) |
| Design tool | KiCad 10 |

### Antenna Area

The antenna of the ESP32-C3-WROOM-02 sits in a 28 × 8 mm cut-out, 5 mm from the edge of the cut-out on both sides and 2 mm at the front. The 4 mm strip of board in front of the cut-out and the areas on both sides of it have no copper. The PCB has an `ANTENNA_NO_COPPER` keep-out area, so DRC reports an error if a track is routed there.

For the enclosure, use plastic and keep metal, screws and wires away from the `ANTENNA` label. The Wi-Fi range has not been measured yet.

---

## 🔌 Pin Assignment

### ESP32-C3 GPIO

| Function | ESP32-C3 pin | Signal name / note |
|---|---|---|
| Relay 1 control | `GPIO3` | `RL1` |
| Relay 2 control | `GPIO4` | `RL2` |
| Relay 3 control | `GPIO5` | `RL3` |
| Relay 4 control | `GPIO6` | `RL4` |
| SHT31 SDA | `GPIO7` | `SDA` |
| SHT31 SCL | `GPIO10` | `SCL` |
| USB D− | `GPIO18` | `D-` |
| USB D+ | `GPIO19` | `D+` |
| UART RX | `GPIO20` | `RX` |
| UART TX | `GPIO21` | `TX` |
| BOOT button | `GPIO9` | `IO9`, 10 kΩ pull-up |
| Expansion GPIO | `GPIO0` | `IO0` |
| Expansion GPIO | `GPIO1` | `IO1` |
| 10 kΩ pull-up only | `GPIO2`, `GPIO8` | Not available on a connector |

> **Boot pins:** GPIO2, GPIO8 and GPIO9 are *strapping* pins of the ESP32-C3. External circuits must not change the level of these pins during boot.

### Expansion Header J5

Seen from the top side, with the USB port on the right. The signal names are printed on the board.

| Row | Column 1 | Column 2 | Column 3 | Column 4 |
|---|:---:|:---:|:---:|:---:|
| **Top** (pins 2, 4, 6, 8) | GND | GND | +3.3 V | +5 V |
| **Bottom** (pins 1, 3, 5, 7) | GPIO0 | GPIO1 | RX (GPIO20) | TX (GPIO21) |

The +5 V pin is taken after the fuse and the diode, so it is a few hundred mV below the USB voltage.

> [!WARNING]
> The GPIO pins of the ESP32-C3 use **3.3 V** logic. Do not connect 5 V signals directly to a GPIO.

### SHT31 Temperature / Humidity Sensor

| Function | Connection |
|---|---|
| SDA | GPIO7 |
| SCL | GPIO10 |
| SDA/SCL pull-up resistors | 4.7 kΩ to 3.3 V (`R25`, `R26`) |
| I²C address | `0x44` (ADDR pin connected to GND) |
| Supply | 3.3 V |

### Relay Channels

Channels 1 to 4 run from left to right. On each terminal, the order from left to right is NO, COM, NC.

| Channel | GPIO | Relay | Terminal | Pin 1 | Pin 2 | Pin 3 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | GPIO3 | `K1` | `J1` | NO | COM | NC |
| 2 | GPIO4 | `K2` | `J2` | NO | COM | NC |
| 3 | GPIO5 | `K3` | `J3` | NO | COM | NC |
| 4 | GPIO6 | `K4` | `J4` | NO | COM | NC |

A **HIGH** level on the GPIO turns on the relay and the LED of that channel.

---

## ⚡ Power Supply and Protection

### Power Section

**5 V from USB Type-C** goes through fuse `F1` (1.5 A, slow-blow) and Schottky diode `D1` (`SS34`) to the 5 V rail of the board. The `LDL1117S33R` generates **3.3 V** for the ESP32-C3 and the SHT31.

A `PRTR5V0U2X` provides electrostatic discharge (ESD) protection on the USB lines.

### Relay Drivers

Each channel has these main parts:

1. A GPIO signal from the ESP32-C3.
2. A `PC817` optocoupler.
3. An `MMBT3904` transistor that drives the relay coil.
4. A `1N4007` diode that suppresses the reverse voltage spike when the coil is switched off.
5. A status LED and its resistors.
6. A load terminal with the three contacts NO, COM and NC.

The four MOVs `RV1` to `RV4` are connected between COM and NO. If a MOV fails short, the load stays powered even when the relay is off, so each load needs its own external fuse.

### PCB Clearances on the Contact Side

| From the contact copper to | Distance in the PCB file |
|---|---|
| GND, 3.3 V, signals | 6.3 mm |
| Relay coil pins | 3.4 mm through air, 6.3 mm along the surface thanks to a 1 mm slot |
| Other contacts of the same relay | 2.5 mm |
| Contacts of the neighboring relay | 5.2 mm |

> [!CAUTION]
> **Electrical safety:** the board has not been safety tested. The PC817 on this board does not provide isolation, because both of its sides share +5V and GND. The SANYOU SRD relay is rated for only 1500 VAC between coil and contacts, and the circuit GND is connected directly to the USB connector shell. Before switching 110/220/240 VAC mains, check clearance, creepage and insulation against the standard that applies, add a fuse for each load, put the board in a closed enclosure, and do not touch the USB port or the header while mains voltage is present. Run the first tests with a low-voltage load and a current limit.
>
> The first version of the board (88 × 89.5 mm) has only 0.5 mm between the contact copper and GND. **Do not connect mains voltage to that version.**

---

## 📁 Project Structure

```text
ESP32_C3_MINI/
├── README.md                         # Project documentation
├── ESP32_C3_MINI.kicad_pro           # KiCad project settings
├── ESP32_C3_MINI.kicad_sch           # Schematic
├── ESP32_C3_MINI.kicad_pcb           # PCB design
├── ESP32_C3_MINI.kicad_dru           # Custom DRC rules: clearances on the relay contact side
├── sym-lib-table                     # Symbol library table, points to lib/
├── fp-lib-table                      # Footprint library table, points to lib/
├── schematic.pdf                     # Schematic exported to PDF
├── Images/
│   ├── ALL_layers.png                # All PCB layers
│   ├── F_cu.png                      # Front copper layer
│   ├── B_cu.png                      # Back copper layer
│   ├── footprint.png                 # Footprint placement
│   ├── board_3D(1).png               # 3D top view
│   ├── board_3D(2).png               # 3D view of the terminal side
│   └── board_3D(3).png               # 3D view of the antenna side
├── lib/
│   ├── README.md                     # Library sources and licenses
│   ├── symbols/                      # 21 symbols
│   ├── footprints/                   # 22 footprints
│   └── 3dmodels/                     # 19 STEP models
└── production/
    ├── ESP32_C3_MINI.zip             # Gerber and drill data exported from the PCB
    ├── bom.csv                       # Bill of materials (BOM)
    ├── positions.csv                 # Component positions / rotations
    ├── designators.csv               # List of reference designators
    └── netlist.ipc                   # IPC-D-356 connection data
```

The `lib/` folder contains every symbol, footprint and 3D model used by the schematic and the PCB. All paths are relative to the project folder, so the project opens on another computer without installing any extra library. Just keep `lib/` and the two `*-lib-table` files next to `ESP32_C3_MINI.kicad_pro`.

### Important Files

| File | Link |
|---|---|
| Schematic PDF | [View schematic](schematic.pdf) |
| KiCad schematic | [`ESP32_C3_MINI.kicad_sch`](ESP32_C3_MINI.kicad_sch) |
| PCB layout | [`ESP32_C3_MINI.kicad_pcb`](ESP32_C3_MINI.kicad_pcb) |
| Library sources and licenses | [`lib/README.md`](lib/README.md) |
| Bill of materials | [`production/bom.csv`](production/bom.csv) |
| Component positions | [`production/positions.csv`](production/positions.csv) |
| Gerber/drill package | [`production/ESP32_C3_MINI.zip`](production/ESP32_C3_MINI.zip) |

---

## 🚀 Getting Started

### Step 1: Get the Project

On GitHub, choose **Code → Download ZIP** and extract everything to one place, or use Git:

```bash
git clone https://github.com/minhtenlado/esp32-4-channel-relays-temp.git
cd esp32-4-channel-relays-temp
```

Do not separate the `lib/` folder from the project.

### Step 2: Open the Project in KiCad

1. Install **KiCad 10** or later. Older versions cannot read this file format.
2. Open **`ESP32_C3_MINI.kicad_pro`** with the KiCad Project Manager.
3. Open the **Schematic Editor** to view and edit the schematic.
4. Open the **PCB Editor** to view and edit the board. Press **Alt+3** for the 3D view.

### Step 3: Check the Design Before Production

1. In the Schematic Editor, run the **Electrical Rules Checker (ERC)**.
2. In the PCB Editor, choose **Tools → Update PCB from Schematic (`F8`)** if you changed the schematic.
3. Refill the copper zones with the **`B`** key.
4. Run the **Design Rules Checker (DRC)** to find connection, clearance and design rule errors.
5. Compare the **relay coil / COM / NO / NC** pins, the terminal pin size and the USB connector with the parts you will buy.
6. Export the **Gerber and drill files** again. The `production/` folder does not update itself when the design changes.

In the current version, ERC and DRC in KiCad 10.0.6 both report 0 errors and 0 warnings, even on a system without the KiCad libraries installed. The REV 2.1 board has not been assembled or measured yet.

### Step 4: Test the Assembled Board

Use a low-voltage supply with a current limit. Check in this order:

- The 5 V and 3.3 V supplies, and the current consumption at startup.
- The BOOT and RESET buttons and the USB connection.
- Detection of the SHT31 sensor over I²C.
- Each relay channel with a low-voltage test load.
- The actual NO / COM / NC state when the relay is on and off.

### Step 5: Develop the Firmware

You can develop the firmware with **ESP-IDF** or another tool that supports the ESP32-C3. The built-in USB uses `GPIO18 (D−)` and `GPIO19 (D+)`. The UART uses `GPIO20 (RX)` and `GPIO21 (TX)`, which are available on header `J5`.

If the board does not enter download mode: hold BOOT, press and release RESET, then release BOOT.

---

## 🏭 PCB Production and Assembly

| File name | Purpose |
|---|---|
| `ESP32_C3_MINI.zip` | Gerber and drill files for the manufacturer |
| `bom.csv` | List of components, values and footprints |
| `positions.csv` | Component positions and rotations for assembly |
| `designators.csv` | List of reference designators |
| `netlist.ipc` | Connection data for comparison and testing |

These files were exported from the REV 2.1 board on 30 December 2026 with the Fabrication Toolkit plugin, in the JLCPCB format.

PCB order settings: 2 layers, 1.6 mm thick, 35 µm copper. Minimum track 0.25 mm, minimum gap 0.15 mm, minimum hole 0.3 mm.

**Before ordering:**

- Check that the manufacturer's preview shows the antenna cut-out and the 1 mm slots at the four relays and around the SHT31.
- Measure the pins of the terminals you will buy. The footprint of `J1` to `J4` follows the RND 205-00233, with 5.08 mm pitch and 1.3 mm holes.
- For assembly orders: fill in the missing LCSC part numbers in `bom.csv` and check the component orientation in the preview.

---

## 💡 Suggested Applications

- Switching **low-voltage** devices over Wi-Fi.
- Monitoring temperature and humidity, and switching relays at set thresholds.
- Learning and experimenting with the ESP32-C3, USB, I²C, UART and relay control.
- A development platform for IoT devices that connect to external software or systems.

---

## 📚 References

- [Espressif: ESP32-C3-WROOM-02 Datasheet](https://documentation.espressif.com/esp32-c3-wroom-02_datasheet_en.html)
- [Espressif: ESP32-C3 Hardware Design Guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/index.html)
- [Sensirion: SHT3x-DIS Datasheet](https://sensirion.com/file/datasheet_sht3x_digital)
- [STMicroelectronics: LDL1117 Datasheet](https://www.st.com/resource/en/datasheet/ldl1117.pdf)
- [SANYOU: SRD Relay Datasheet](https://static.chipdip.ru/lib/010/DOC042010841.pdf)
- [KiCad Documentation](https://docs.kicad.org/)

---

## 👨‍💻 Author

**[@minhtenlado](https://github.com/minhtenlado)**  
Hardware and PCB design, **ESP32-C3 MINI**.

The project has no general license yet. The libraries in `lib/` follow the licenses listed in [`lib/README.md`](lib/README.md).
