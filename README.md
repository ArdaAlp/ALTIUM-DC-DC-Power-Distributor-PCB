# Multi-Rail DC-DC Power Distributor PCB<br>(24V to 12V / 5V / 3.3V)

![Altium Designer](https://img.shields.io/badge/ECAD-Altium%20Designer-A5915F?style=flat-square&logo=altiumdesigner&logoColor=white)
![Layers](https://img.shields.io/badge/Layers-2--Layer%20PCB-00599C?style=flat-square)
![Status](https://img.shields.io/badge/Status-Design%20Completed-success?style=flat-square)

A compact, practical **multi-rail DC-DC power distribution board** designed in **Altium Designer**. It steps down a **24V DC** input into regulated **+12V**, **+5V**, and **+3.3V** output rails using high-efficiency switching buck converters and a linear LDO regulator.

![3D Render of Power Distributor PCB](render.jpeg)

## Overview

This project was developed to serve as a reliable bench/project power distribution module and a hands-on hardware design portfolio piece. It integrates switching step-down stages for higher-current rails (12V and 5V) and a low-dropout (LDO) linear stage for the 3.3V logic rail, with screw/terminal block connectors for easy wiring.

## Key Features

* **Input Voltage:** 24V DC (via terminal block `J1`)
* **Regulated Outputs:**
  * **+12V DC** (via `J2` — `TBP01R1-508-02BE` terminal connector)
  * **+5V DC** (via `J3` — `TBP01R1-508-02BE` terminal connector)
  * **+3.3V DC** (via `J4` — `TBP01R1-508-02BE` terminal connector)
* **Topologies Used:**
  * **+12V Rail:** Buck Converter (`LM2596S-12` / `220 µH` inductor)
  * **+5V Rail:** Buck Converter (`LM2596S-5.0` / `220 µH` inductor)
  * **+3.3V Rail:** LDO Linear Regulator (`AZ1117CH-3.3TRG1`)
* **Protection & Filtering:** Input/output electrolytic bulk capacitors, 100 nF 50V ceramic decoupling (`GMC31Y5V104Z50NT`), and Schottky catch diodes (`D1`, `D2`).
* **PCB Design:** Designed in **Altium Designer** with 0603 SMD passive footprints, polygon pours for power/GND planes, and clear silkscreen labeling.

## Hardware Specifications

| Rail | Regulator IC | Topology | Inductor | Connector |
| :--- | :--- | :--- | :--- | :--- |
| **Input** | — | 24V DC Input | — | `J1` (2-Pin Screw Terminal) |
| **+12V** | LM2596S-12 | Step-Down (Buck) | 220 µH | `J2` (`TBP01R1-508-02BE`) |
| **+5V** | LM2596S-5.0 | Step-Down (Buck) | 220 µH | `J3` (`TBP01R1-508-02BE`) |
| **+3.3V** | AZ1117CH-3.3TRG1 | Linear (LDO) | — | `J4` (`TBP01R1-508-02BE`) |

## Download Here
[Download (.zip)](./DC_DC_Power_Distributor_PCB.zip?raw=true)

## Project Structure

```text
├── Hardware/
│   ├── Schematics/      # Altium Designer schematic sheets (.SchDoc)
│   ├── PCB/             # PCB layout file (.PcbDoc)
│   └── Libraries/       # Custom integrated component libraries (.IntLib)
└── Fabrication/         # Gerber, NC Drill, and BOM files
