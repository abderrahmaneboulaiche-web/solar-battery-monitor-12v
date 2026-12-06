# 12V Solar Battery Monitor & Low-Voltage Cutoff

A pure-analog, through-hole (THT) **12V lead-acid solar battery monitor, 3-state LED indicator, audible alarm, and hysteresis-protected load disconnect** designed and verified in Proteus 9.2.

![Normal State](sim_screenshots/raw/raw_01_13v0_normal.png)

## Features

- **Zero-MCU Analog Design:** Built around `LM339N` quad comparator, `TL431` precision `2.50 V` reference, and `L7805CV` `+5 V` regulator.
- **3-State Visual & Audible Indication:**
  | Battery Voltage | State | Green (`D5`) | Yellow (`D6`) | Red (`D7`) | Buzzer (`BZ1`) | Load (`RL1`) |
  | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
  | `> 12.20 V` | **Normal** | ON | OFF | OFF | OFF | **ON** |
  | `12.00 – 12.20 V` | **Warning** | OFF | ON | OFF | OFF | **ON** |
  | `< 12.00 V` | **Critical** | OFF | OFF | **ON** | **ON** | **OFF** (latched until `12.60 V`) |
- **Chatter-Free Hysteresis:** `+0.60 V` positive feedback (`R5 = 820 kΩ`) prevents relay oscillation when battery voltage rebounds after disconnecting the load (`12.00 V` cutoff, `12.60 V` reconnect).
- **2-Wire External Display Header (`J3`):** Supports standard `4.5–30 V` 2-wire panel voltmeters.
- **Two Hardware Revisions Included:**
  - **Rev 3a (`hardware/solar_monitor.pdsprj`):** Verified baseline with `L7805CV` clip-on heatsink (`32 °C/W`) and `1%` resistor dividers.
  - **Rev 3b (`hardware/solar_monitor_rev3b.pdsprj`):** Adds `1.5KE18A` `18 V` TVS surge protection, `1N5819` display reverse-polarity Schottky, and `~45 s` buzzer timeout + manual mute (`SW_MUTE`).

---

## Architecture

```mermaid
flowchart LR
    J1["J1: 12V Battery In"] --> F1["F1: 1A Fuse"] --> D1["D1: 1N4007"] --> U5["U5: L7805CV (+5V)"]
    U5 --> U2["U2: TL431 (2.50V Ref)"]
    F1 --> DIV["6:1 Divider (R1-R4)"]
    DIV --> U1["U1: LM339N Comparators + R5 Hysteresis"]
    U2 --> TRIM["RV1 (12.00V) / RV2 (12.20V)"] --> U1
    U1 --> LEDS["D5 Grn / D6 Yel / D7 Red"]
    U1 --> BZ["Q2 + BZ1 (2.4 kHz)"]
    U1 --> RELAY["Q1 + RL1 (5V SPDT) -> J2 Load Out"]
```

---

## Simulation & Stress-Test Highlights

All simulations were run in Proteus 9.2 (`GRAPHSIM` + VSM interactive):

- **Hysteresis Sweep (`14 V → 11 V → 14 V`):** Clean cutoff at `12.00 V`, warning at `12.20 V`, reconnect at `12.60 V`.
- **Battery Internal Resistance (`5 A` Load):**
  - `R_s = 50 mΩ` (`+0.25 V` rebound): single clean cutoff, no chatter.
  - `R_s = 150 mΩ` (`+0.75 V` rebound): exceeds `0.60 V` hysteresis and chatters (keep harness/battery impedance `< 100 mΩ` at `5 A`).
  - **Control (`R5` disabled):** even `50 mΩ` (`+0.25 V`) chatters continuously without hysteresis.
- **Standby Current:** `18.12 mA` (Normal), `17.20 mA` (Warning), `110.20 mA` (Critical, `1.322 Ah / 12 h`).

![Hysteresis Sweep](sim_screenshots/raw/raw_06_sweep_14_11_14_graph.png)

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `hardware/solar_monitor.pdsprj` | Proteus 9.2 schematic — Rev 3a baseline |
| `hardware/solar_monitor_rev3b.pdsprj` | Proteus 9.2 schematic — Rev 3b (TVS, Schottky, buzzer timeout/mute) |
| `hardware/schematic.pdf` | 2-sheet A3 color schematic PDF |
| `bom/BOM.xlsx`, `bom/BOM.csv` | Complete THT Bill of Materials |
| `docs/design_notes.md` | Component sizing, thermal notes, tolerance budget & trimmer calibration |
| `docs/report.md` | Full simulation & stress-test report |
| `docs/how_to_simulate.md` | Step-by-step Proteus 9.2 simulation guide |
| `sim_screenshots/raw/` | Direct Proteus 9.2 VSM & `GRAPHSIM` captures |
| `sim_screenshots/summary/` | Data summary cards |

---

## License

MIT License — see [LICENSE](LICENSE).
