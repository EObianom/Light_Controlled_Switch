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

## Notes for Future PCB / Iteration
- Several THT and terminal-block footprints are already assigned in the `.kicad_sch` file; if you spin a PCB later, run **ERC** and **DRC**, assign footprints to any unfootprinted parts (`F1`, `D1`–`D3`), and verify exact transformer/relay/terminal pinouts.
- If switching fluctuates near a twilight threshold, adding light hysteresis around the comparator can help prevent rapid relay chattering.

---

## Author
Designed by **Dr. Ekenedirichukwu Obianom**
