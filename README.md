# Light-Controlled Switch

An automatic light-activated relay switch built around an **LM393** dual voltage comparator, an **LDR** voltage divider, a **BC327** PNP driver driving an **Omron G5LE-1 (5V SPDT)** relay, and a **5V** linear power supply stage.

> **Safety Warning:** This circuit involves AC input/switched load connections (`V1` / `T1` / `LA1` / `K1`). Ensure proper insulation, a correctly rated fuse (`F1`), creepage/clearance spacing, and safe mains-rated wiring before energizing.

---

## Project Status
- **Build Type:** Prototype
- **Schematic:** KiCad (`eeschema` v10 format, `2020-08-29`) with THT/terminal-block footprints started
- **Target Audience:** Hardware learners, students, and DIY electronics builders

---

## How It Works

### 1. Protection, Power Supply & Regulation
- **Input & Fuse:** AC source (`V1`) feeds through fuse `F1` and global net `VS1` into the primary/input stage (`T1`, `VS1`, `VS2`).
- **Rectification & Bulk Filtering:** Diodes `D2` and `D3` rectify the AC supply while `C2` (`1000 µF`) smooths the DC bus.
- **5V Regulation:** Linear regulator `U2` (**LM7805**, `TO-220-3`) provides the `+5V` supply rail, paired with decoupling capacitor `C1` (`100 µF`).

### 2. Light Sensing & Comparator Stage
- **Sensor Divider:** Light-dependent resistor `LDR1` (`100 kΩ`) and resistor `R1` (`10 kΩ`) form a voltage divider network.
- **Threshold Adjustment:** Potentiometer `RV1` (`100 kΩ`) provides an adjustable reference/threshold setting.
- **Comparison:** Comparator `U1` (**LM393**, `DIP-8`) compares the sensing and reference levels to drive the switching stage.

### 3. Relay Driver & Switched Output
- **Transistor & Flyback Diode:** PNP transistor `Q1` (**BC327**, `TO-92`) switches the `5V` coil of relay `K1` (**G5LE-1**, `SPDT 5VDC`), with diode `D1` providing coil flyback protection.
- **Switched Load:** Lamp `LA1` is connected to the switched output path controlled by relay `K1`.

---

## Bill of Materials (Schematic)

| Ref | Component | Value / Rating | Footprint in Schematic | Qty |
| :--- | :--- | :--- | :--- | :---: |
| `F1` | Fuse | Sized to circuit/load rating | — | 1 |
| `U1` | Dual Comparator | `LM393` | `Package_DIP:DIP-8_W7.62mm_Socket` | 1 |
| `U2` | Linear Voltage Regulator | `LM7805` | `Package_TO_SOT_THT:TO-220-3_Vertical` | 1 |
| `Q1` | PNP Transistor | `BC327` | `Package_TO_SOT_THT:TO-92_Inline` | 1 |
| `K1` | Relay | `SPDT 5VDC` (`G5LE-1`) | `Relay_THT:Relay_SPDT_Omron-G5LE-1` | 1 |
| `LDR1` | Light-Dependent Resistor | `100 kΩ` (`LDR03`) | `OptoDevice:R_LDR_10x8.5mm_P7.6mm_Vertical` | 1 |
| `RV1` | Potentiometer | `100 kΩ` | `TerminalBlock:TerminalBlock_bornier-3_P5.08mm` | 1 |
| `R1` | Resistor | `10 kΩ` | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P2.54mm_Vertical` | 1 |
| `C1` | Polarized Capacitor | `100 µF` | `Capacitor_THT:CP_Radial_D8.0mm_P3.80mm` | 1 |
| `C2` | Polarized Capacitor | `1000 µF` | `Capacitor_THT:CP_Radial_D10.0mm_P5.00mm` | 1 |
| `D1`, `D2`, `D3` | Diodes | General-purpose / rectifier diode | — | 3 |
| `T1` | Transformer | `Transformer_1P_SS` (`12V-0V-12V`, `500 mA`) | `TerminalBlock:TerminalBlock_bornier-3_P5.08mm` | 1 |
| `LA1` | Lamp | `Lamp` | `TerminalBlock:TerminalBlock_bornier-2_P5.08mm` | 1 |
| `V1` | AC Input Source | `VSIN` (AC supply input) | `TerminalBlock:TerminalBlock_bornier-2_P5.08mm` | 1 |

---

## Notes for Future PCB / Iteration
- Several THT and terminal-block footprints are already assigned in the `.kicad_sch` file; if you spin a PCB later, run **ERC** and **DRC**, assign footprints to any unfootprinted parts (`F1`, `D1`–`D3`), and verify exact transformer/relay/terminal pinouts.
- If switching fluctuates near a twilight threshold, adding light hysteresis around the comparator can help prevent rapid relay chattering.

---

## Author
Designed by **Dr. Ekenedirichukwu Obianom**
