# Part Crossing Templates
I often find myself working on component comparison spreadsheets. This repo is just a storage location for those templates, made public so I can easily access them. The naming conventions of the folders are aligned with my component [database](https://github.com/ShamrockCircuits/KiCad_Component_DB), summarized below.

# Libraries and Naming
Refer to [ShamrockCircuits/KiCad_Component_DB](https://github.com/ShamrockCircuits/KiCad_Component_DB) to understand why I selected the below naming.

I avoid empty folders, I will only add folders as I need them. I don't plan to create templates for all these families, but am listing all of them for clarity.

| Code | Short Name                 | Description                              |
|------|----------------------------|------------------------------------------|
| ANA  | Analog                     | Op-amps, Comparators, A/D, D/A           |
| CAP  | Capacitor                  | Capacitors                               |
| CNT  | Connector                  | Connectors                               |
| CPD  | Protection                 | Circuit Protection Devices (MOV, Varistor, Fuse, ect) |
| DIO  | Diode                      | Diodes (Zener, TVS, LED, Schottky, Standard)|
| FAB  | Fabrication                | Fabrication specific elements (Fiducial, Tooling Holes, Mouse Bites)           |
| ICS  | IntegratedCircuit          | General Integrated Circuits              |
| IND  | Magnetics                  | Inductors, Transformers, Chokes, Magnetics |
| MCU  | Microcontroller            | Microcontrollers, Modules, etc.          |
| MEC  | Mechanical                 | Mechanical components (Mounting holes, etc)|
| MRK  | Marking                    | Symbols, Logos and Graphics... ie Non-BOM |
| OPT  | Optoelectronic             | Optocouplers, phototransistor, SSR etc.  |
| OSC  | Oscillator                 | Oscillators, Crystals                    |
| REG  | Regulator                  | Regulators (LDO, Buck, Boost, Flyback, ect) |
| RES  | Resistor                   | Resistors                                |
| RFM  | Radio                      | RF Modules, ICs, and Related components  |
| RLY  | Relay                      | Relays, SSR, etc                         |
| SEN  | Sensor                     | Environmental Sensors                    |
| SOC  | SystemOnChip               | SOC, SOM, SBC, MPU etc.                  |
| SWI  | Switch                     | All Types of Mechanical Switch           |
| TRN  | Transistor                 | BJT, FET, IGBT                           |

---
# Base Comparison Format
| Spec          | Requirement             | Alternate 1                              | Alternate 2                              |
|-----------    |----------------------------|------------------------------------------|------------------------------------------|
| Operating Range  | 1.8-5V                | 1.2-12V          | 1.8-5V           |
| Spec 2        | VAL                  | VAL                               | VAL                               |
| Spec 3        | VAL                  | VAL                               | VAL                               |
| | | |
|Summary | n/a | Point out any issues with the part. | Point out any issues with the part. | 

