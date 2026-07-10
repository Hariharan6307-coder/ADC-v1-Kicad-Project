# Audio ADC (Analog-to-Digital Converter) Board

A 2-layer mixed-signal printed circuit board (PCB) designed in KiCad. This board takes an analog audio signal and converts it into a digital I2S audio stream. 

## Core Components
* **ADC:** PCM1808 (Analog-to-Digital Converter)
* **Clock:** TXC-7C (12.288 MHz Oscillator)
* **Power:** 5V to 3.3V LDO Regulator

## Project Structure
This repository contains the complete design and manufacturing files for the board:

* **`/KiCad_Files`**
  * `.kicad_sch`: The logical schematic of the circuit.
  * `.kicad_pcb`: The physical 2-layer board layout and routing.
* **`/Gerbers`**
  * Contains the `.gbr` (Gerber) and `.drl` (Drill) files required for industrial PCB fabrication. 

## Viewing the Project
To view or edit the native design files, open the project using [KiCad EDA](https://www.kicad.org/). Alternatively, you can view the board layers by uploading the `.zip` file found in the `/Gerbers` folder to any standard online Gerber viewer.
