# xela-tmp-sensor-module
Hardware design and PCB layout for a TMP118-based I2C temperature sensor array
# XELA Sensor Board - TMP118 Tactile Array

![Enclosure Design](Docs/Exterior_Screenshot.png)

## 🎯 Project Overview
This repository contains the complete mechatronic design (electrical and mechanical) for a compact tactile sensor module. It features a 2x2 array of Texas Instruments TMP118 temperature sensors, strictly optimized for high thermal precision and seamless mechanical integration into a robotic end-effector.

![PCB Layout](Docs/PCB_Layout_Screenshot.png)

## ⚡ Electrical & PCB Design Highlights

### I2C Bus Architecture
To ensure a compact footprint and reliable communication, the four TMP118 WCSP sensors share a single I2C bus routed to a 4-pin connector. To prevent bus collisions without adding the complexity and footprint of an I2C multiplexer, the design utilizes **factory pre-programmed address variants** (TMP118A, TMP118B, TMP118C, TMP118D). The bus is stabilized with 5k pull-up resistors.

### Signal Integrity & Decoupling
* **Daisy-Chain Routing:** All 10nF decoupling capacitors are strictly routed using a daisy-chain approach. The VDD trace passes *through* the capacitor pad before reaching the sensor IC, ensuring maximum filtering of high-frequency noise.
* **Low-Inductance Grounding:** Stitching vias are placed directly adjacent to the GND pads of the capacitors.

### Advanced Thermal Management (TI Golden Rules)
A critical challenge in precision temperature sensing is isolating the sensor from the PCB's thermal mass. This layout strictly adheres to Texas Instruments' Golden Rules for thermal isolation:
1. **Copper Keepout Zones:** A strict rule area prohibits copper pours (GND/VDD planes) directly underneath the sensor array, minimizing thermal mass.
2. **Thermal Relief Traces:** The final trace segments connecting to the sensor pins (VDD, GND, SDA, SCL) have been deliberately necked down to a width of **0.15 mm**. This acts as a thermal resistor, preventing heat conduction from the rest of the board.
3. **Physical Thermal Isolation:** Texas Instruments recommends mechanical routing cutouts to separate the sensors from the main board mass. However, due to the strict spatial constraints and high density of the 2x2 sensor array, this specific guideline was bypassed to preserve the minimal footprint required for the robotic integration.

## ⚙️ Mechanical Integration
The PCB outline and component placement were designed in parallel with a custom enclosure in Fusion 360 to ensure a perfect fit. 
* The board features standard **M3 mounting holes** (3.2mm) for secure structural attachment.
* 3D CAD models (`.STEP` and `.f3d`) can be found in the `/Mechanics` folder.

## 📂 Repository Structure
* `/Hardware`: KiCad 10.0.2 source files (Schematic, PCB layout, and custom footprint libraries).
* `/Mechanics`: Fusion 360 3D CAD exports.
* `/Manufacturing`: Ready-to-produce Gerber and NC Drill files (`.zip`).
* `/Docs`: High-resolution PDF schematics and layout screenshots.

---
*Designed and developed by Shahin Fardzadeh.*
