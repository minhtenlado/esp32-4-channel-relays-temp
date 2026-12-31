# Library of the ESP32_C3_MINI Board

This folder contains every symbol, footprint and 3D model used by the schematic and the PCB. `sym-lib-table` and `fp-lib-table` in the project root point here with `${KIPRJMOD}`, so the project opens on another computer without installing any extra library. When you share the project, keep the `lib/` folder next to the `.kicad_pro` file.

| Folder | Contents |
| --- | --- |
| `symbols/` | 21 symbols, plus `Simulation_SPICE.sp` for the varistor simulation model |
| `footprints/` | 22 footprints |
| `3dmodels/` | 19 STEP models |

Three footprints have no 3D model because they are not components: the mounting hole, the fiducial and the QR code.

## Sources and Licenses

| Item | Source | License |
| --- | --- | --- |
| TS-1187A-B-A-B push button symbol, footprint, STEP (S1, S2) | SnapEDA | Terms of SnapEDA |
| `TYPE-C_16PIN_2MD__073_.step` (J6) | SnapEDA, SHOU HAN TYPE-C 16PIN 2MD(073) USB-C connector | Terms of SnapEDA |
| `Sensirion_DFN-8-1EP_2.5x2.5mm_P0.5mm_EP1.1x1.7mm.step` (U7) | Simplified shape drawn from the dimensions in the [SHT3x-DIS datasheet](https://sensirion.com/file/datasheet_sht3x_digital), because KiCad does not have this model | Part of this project |
| `QR_phanhuynh` | QR code made for this board | Part of this project |
| Everything else | Standard KiCad 10 libraries | CC-BY-SA 4.0 with the [exception for electronic designs](https://www.kicad.org/libraries/license/) |

## Differences from the Original Libraries

- RV1 to RV4: 0.9 mm holes and 1.8 mm pads instead of 0.6 mm holes. The pins of a 07D varistor are 0.6 mm thick and do not fit into the original holes.
- J1 to J4: RND 205-00233 footprint with 1.3 mm holes and 2.4 mm pads instead of 1.1 mm holes. The 3D model is a Phoenix MKDS 1.5 terminal block: same width and pitch, with a body 1.35 mm deeper.
- U1: the 12 thermal vias use 0.3 mm holes instead of 0.2 mm.
- J6: HRO TYPE-C-31-M-12 footprint with the 3D model of the SHOU HAN part. The locating holes and pin pitch of the two parts match within about 0.05 mm.
- The footprint filters of the connectors, screw terminals and LEDs have no library name in them, so they match the single library used here.
