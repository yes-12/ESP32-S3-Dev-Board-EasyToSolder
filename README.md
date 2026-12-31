# ESP32-S3-Dev-Board-EasyToSolder

![License: CERN-OHL-P v2](https://img.shields.io/badge/License-CERN--OHL--P%20v2-blue)
![Designed in KiCad 10](https://img.shields.io/badge/Designed%20in-KiCad%2010-314CB0)
![Status: Tested & Working](https://img.shields.io/badge/Status-Tested%20%26%20Working-brightgreen)

An easy to solder board with (almost) all through hole components. It is made for beginners just soldering their first boards. It is easy to debug, cheap to have manufactured, and, best of all, easy to assemble.

![3D Render of the ESP32-S3 Dev Board](Images/ESP32-S3-devBoard.png)

---

## ✨ Key Features

* **(Almost) All Through-Hole Components:** Every supporting capacitor, resistor, regulator, LED, and switch is through-hole—zero microscopic `0402`/`0603` SMD passives to lose or struggle with. Only the `ESP32-S3-WROOM-1` module itself is surface-mount, with large, beginner-friendly castellated pads.
* **Built Like a Tank:** Uses a full-size **USB-B connector** (`J1`) that won't rip off the PCB pads during repeated plugging and unplugging.
* **Thumb-Friendly Reset Switch:** Features a full-size `6x6mm` tactile reset button (`SW2`) instead of tiny, painful SMD micro-switches.
* **Easy Diagnostics & Probing:** Large through-hole leads and clearly labeled silkscreen pinouts (`GND`, `3V3`, `5V`, and all exposed GPIOs) make multimeter and oscilloscope probing straightforward.
* **Native USB Programming:** Connects directly to the ESP32-S3's native USB (`USB_D+` / `USB_D-`)—no external USB-to-UART bridge chip required.

---

## 📂 Repository Structure

```text
ESP32-S3-Dev-Board-EasyToSolder/
├── Hardware/
│   ├── ESP32-S3-WROOM-devBoard.kicad_pro   # KiCad project file
│   ├── ESP32-S3-WROOM-devBoard.kicad_sch   # Schematic source
│   ├── ESP32-S3-WROOM-devBoard.kicad_pcb   # PCB layout source
│   ├── Docs/
│   │   ├── ESP32-S3-DevBoard-Schematic.pdf # Printable vector schematic
│   │   └── ESP32-S3-DevBoard-BOM.csv       # Bill of Materials
│   └── Fabrication/
│       └── ESP32-S3-DevBoard-Gerbers.zip   # Ready-to-order Gerbers & Drill files
├── 3D-Models/
│   └── ESP32-S3-DevBoard.step              # Full PCB + components 3D STEP model
├── Images/
│   └── ESP32-S3-devBoard.png                       # 3D board preview
├── LICENSE                                 # CERN-OHL-P v2 License
└── README.md
```


##🛠️ Bill of Materials (BOM)

| Ref | Qty | Value / Part | Specifications | Package / Footprint | Notes |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **U1** | 1 | `ESP32-S3-WROOM-1` | 3.3V Wi-Fi + BLE MCU Module | SMD Module (Castellated) | Main microcontroller |
| **U2** | 1 | `LD1117V33` | 3.3V Fixed LDO Regulator (800mA) | TO-220-3 (Through-Hole) | Steps 5V USB down to 3.3V |
| **J1** | 1 | `USB_B` | Full-Size USB Type-B Receptacle | Through-Hole USB-B | Power & native USB data |
| **J2, J3** | 2 | `1x16 Pin Header` | 2.54mm (0.1") Pitch Male/Female | Through-Hole 1x16 | GPIO & power breakout headers |
| **C1** | 1 | `47µF` | ±20%, 25V Aluminum Electrolytic Capacitor | Radial Through-Hole | 5V input bulk decoupling |
| **C2** | 1 | `1µF` | ±20%, 50V Aluminum Electrolytic Capacitor | Radial Through-Hole | 3.3V regulator output stability |
| **C3, C4** | 2 | `100nF` | ±10%, 50V X7R Ceramic Capacitor | Radial Through-Hole, P=2.54mm | 3.3V decoupling (`C3`) & `EN` reset delay (`C4`) |
| **R2, R3** | 2 | `470Ω` | ±1%, 1/4W Metal Film Resistor | Axial Through-Hole | `EN` pull-up (`R2`) & power LED resistor (`R3`) |
| **D1** | 1 | `LED` (Green) | Standard Diffused Indicator LED | 5mm (T-1 3/4) Through-Hole | 3.3V power indicator |
| **SW2** | 1 | `Tactile Pushbutton` | SPST-NO Momentary Switch | 6x6mm Through-Hole | Hardware `EN` reset button |
