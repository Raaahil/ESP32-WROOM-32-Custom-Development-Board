# ESP32-WROOM-32 Custom Development Board

## Project Overview
Designed a custom development board based on the ESP32-WROOM-32 module using KiCad. The project covers schematic design, PCB layout, component routing, design rule checking, and fabrication output generation.

## Hardware Components
- ESP32-WROOM-32 Wi-Fi and Bluetooth module
- AMS1117-3.3 voltage regulator
- USB Type-C connector
- Push buttons
- Resistors and capacitors
- LED indicator
- 4-pin connector

## Design Tools
- KiCad – Schematic and PCB design
- KiCad 3D Viewer – PCB visualization
- KiCad Gerber Viewer – Fabrication output inspection

## Design Workflow
1. Schematic design and component selection
2. PCB footprint assignment
3. Component placement and PCB routing
4. ESP32 antenna keepout area definition
5. Design Rule Check (DRC)
6. Gerber and drill file generation
7. Bill of Materials (BOM) generation
8. Component placement file generation

## Design Verification
The final KiCad DRC check reported:
- 0 violations
- 0 unconnected items
- 0 schematic parity errors

*Note: DRC results are based on the project's configured design rules. Manufacturer-specific fabrication validation has not yet been completed.*

## Generated Outputs
- Gerber files
- PTH and NPTH drill files
- Bill of Materials (CSV)
- Component Placement file (.pos)
- DRC report

## Project Status
PCB design and software-based design verification completed.

Physical PCB fabrication, assembly, and hardware testing have not yet been performed.

## Future Scope
- Manufacturer-specific design rule validation
- PCB fabrication and assembly
- Power supply testing
- ESP32 programming and functional testing
- Wi-Fi and Bluetooth connectivity testing

## Author
RAHIL KHAN 
Electronics and Computer Engineering Student

**Project:** ESP32-WROOM-32 Custom Development Board


## Project Gallery

### 1. Circuit Schematic
![ESP32 Schematic](images/schematic.png.png)

### 2. PCB Layout
![PCB Layout](images/pcb-layout.png.png)

### 3. 3D PCB Views

**Front View**

![3D Front View](images/3d-front.png.png)

**Alternate View**

![3D Alternate View](images/3d-angle.png.png)

**Back View**

![PCB Back View](images/3d-back.png.png)

### 4. Gerber Visualization
![Gerber View](images/gerber-view.png.png)

### 5. Design Rule Check
![DRC Report](images/drc-report.png.png)
