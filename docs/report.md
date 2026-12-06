# Verification & Review Report — 12V Solar Battery Monitor (Rev 3)

**Project:** `SBM-12V-THT-03a` (Rev 3a) & `SBM-12V-THT-03b` (Rev 3b)  
**Date:** 2026-12-06  
**Deliverable Schematic (Rev 3a):** `deliverables/solar_monitor.pdsprj`  
**SHA-256 (`deliverables/solar_monitor.pdsprj`):** `8D8EDC00F4E1AA218FA042D2B118A838977FEDED0CA128208FBB5CBED1BACB22`  
*(Verified unchanged before and after all Part D simulation runs.)*

---

## 1. Changes in Rev 3

Rev 3 separates **non-invasive review fixes (`Rev 3a` in `solar_monitor.pdsprj`)** from **proposed circuit changes (`Rev 3b` in `solar_monitor_rev3b.pdsprj`)**:

| Review Remark | Fix Implemented | Evidence / Verification |
| :--- | :--- | :--- |
| **A.1 / A.2** Synthetic screenshot cards presented as Proteus captures | Replaced with direct Proteus 9.2 MCP outputs in `sim_screenshots/raw/` (`interactive_get_component_image` VSM renders + operating point tables, and verbatim `graph_get_image` `GRAPHSIM` SVGs rendered to PNG). Summary cards moved to `sim_screenshots/summary/` and explicitly labeled `"DATA SUMMARY (from Proteus 9.2 simulation)"` with `raw/` cross-references. *(Note: Proteus ran in headless/background mode without a desktop HWND, so `raw/` contains direct Proteus 9.2 MCP visual/graph outputs rather than OS window frames.)* | `deliverables/sim_screenshots/raw/raw_01..10*.png`, `deliverables/sim_screenshots/summary/summary_01..10*.png` |
| **B.1 / B.2** Unverified BOM prices/stock marked `VERIFIED` | Added `Verification status` (`VERIFIED-SNAPSHOT` vs `UNVERIFIED`) and blanked `Date Checked` on all 32 unverified rows. Added Sheet 2 `"To check manually"` with ready Mouser search links (`https://www.mouser.com/c/?q=<MPN>`). | `deliverables/BOM.xlsx`, `deliverables/BOM.csv` |
| **B.3** Missing heatsink for `U5`, optional `U1` socket, `J3` display row | Added `532-577002B00` (Aavid/Boyd `577002B00000G`, `$0.79`, In Stock), optional `Samtec ICA-314-SGT` DIP-14 socket, and non-Mouser `DISPLAY MODULE` row. | `deliverables/BOM.xlsx` (36 rows) |
| **C.1–C.6** Sheet 2 `R19` border overlap, color-coding, flow cues, polarities, bold labels, `VBAT_IN = 13.0 V` | Nudged `R19`/`D7` left (`x=2200`) clear of Block 7 border; added 4 distinct border styles + `[INPUT]`/`[POWER]`/`[LOGIC]`/`[OUTPUT]` tags + Block Border Key; added inter-block & inter-sheet flow arrows; added `J1`/`J2`/`J3` pin polarities; enabled bold `COMPONENT VALUE` text; saved `VBAT_IN = 13.0 V DC` on `F1.1`. | `deliverables/schematic.pdf` (visually inspected) |
| **D.1–D.7** Missing cold-start, `R_s` rebound, no-hysteresis control, standby current, dropout, tolerance, temp tests | Executed all 14 Proteus 9.2 tests on the identical Rev 3a electrical netlist (`solar_monitor.pdsprj` SHA-256 locked). | Section 3 below & `raw/raw_08..10*.png` |
| **F.1–F.3** Buzzer timeout/mute, latching relay, fail-safe analysis, TVS + `J3` reverse protection | Implemented in separate `deliverables/solar_monitor_rev3b.pdsprj` (`D8` `1.5KE18A`, `D9` `1N5819` + `J5`, `R21/C16/Q3/J4` `~45 s` timeout/mute) and evaluated quantitatively. | `deliverables/solar_monitor_rev3b.pdsprj`, Section 4 |

---

## 2. Core Operating States & Thresholds (Part A, Rev 3a)

| State | `VBAT_IN` | `VM1` Readout | `D5` (Grn) | `D6` (Yel) | `D7` (Red) | `RL1` / `L1` | `VREG5` (`U5.VO`) | Raw Capture |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Normal | `13.0 V` | `13.00 V` | **ON** (`104.0 mV`) | OFF (`5.005 V`) | OFF (`12.28 V`) | **ON** (`12.89 V`) | `5.005 V` | `raw_01_13v0_normal.png` |
| Warning | `13.0->12.1 V` | `12.10 V` | OFF (`4.999 V`) | **ON** (`101.3 mV`) | OFF (`11.39 V`) | **ON** (`12.00 V`) | `5.005 V` | `raw_02_12v1_warning.png` |
| Critical | `11.9 V` | `11.89 V` | OFF (`4.630 V`) | OFF (`5.000 V`) | **ON** (`859.7 mV`) | **OFF** (`2.86 µV`) | `5.000 V` | `raw_03_11v9_critical.png` |
| Cold Start 9V | `9.0 V` | `8.990 V` | OFF (`4.629 V`) | OFF (`5.000 V`) | **ON** (`644.3 mV`) | **OFF** (`2.16 µV`) | `5.000 V` | `raw_04_9v0_cold_start.png` |
| Cold Start 8V | `8.0 V` | `7.990 V` | OFF (`4.628 V`) | OFF (`4.999 V`) | **ON** (`569.9 mV`) | **OFF** (`1.92 µV`) | `4.999 V` | `raw_05_8v0_cold_start.png` |

- **14–11–14 V Sweep (`raw_06_sweep_14_11_14_graph.png`) & 13–9–13 V Ramp (`raw_07_ramp_13_9_13_graph.png`):** Cutoff at **`12.00 V`**, Warning at **`12.20 V`**, Reconnect at **`12.60 V`** (`+0.60 V` hysteresis).

---

## 3. Part D — Additional Behaviour & Stress Tests

### D.1 Cold Starts in Hysteresis Band (`12.1 V – 12.7 V`)
| Cold-Start `VBAT_IN` | `VM1` | `D5` (Grn) | `D6` (Yel) | `D7` (Red) | `L1` Load | State |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `12.1 V` | `12.09 V` | OFF (`4.630 V`) | OFF (`5.000 V`) | **ON** (`874.6 mV`) | **OFF** (`2.90 µV`) | Critical (latched OFF until 12.6 V) |
| `12.3 V` | `12.29 V` | OFF (`4.630 V`) | OFF (`5.001 V`) | **ON** (`889.4 mV`) | **OFF** (`2.95 µV`) | Critical (latched OFF until 12.6 V) |
| `12.5 V` | `12.49 V` | OFF (`4.632 V`) | OFF (`5.001 V`) | **ON** (`904.3 mV`) | **OFF** (`3.00 µV`) | Critical (latched OFF until 12.6 V) |
| `12.7 V` | `12.70 V` | **ON** (`105.7 mV`) | OFF (`5.005 V`) | OFF (`11.98 V`) | **ON** (`12.60 V`) | Normal |

### D.2 & D.3 Battery Internal Resistance (`5 A` Load) & Hysteresis Control
- **`R_s = 50 mΩ` (`+0.25 V` rebound at `5 A` cutoff):** Single clean `CUTOFF` at `12.00 V` (`t=0.815 s`), single `RECONNECT` at `12.60 V` (`t=1.795 s`) — **no chatter** (`raw_08_batt_50mohm_5A_sweep.png`).
- **`R_s = 150 mΩ` (`+0.75 V` rebound at `5 A` cutoff):** Rebound (`12.75 V`) exceeds `+0.60 V` hysteresis (`12.60 V` reconnect) -> **8 crossings (continuous chatter)** observed (`raw_09_batt_150mohm_5A_sweep.png`). *Mitigation: keep battery/harness impedance `< 100 mΩ` at `5 A` or increase `R5` hysteresis.*
- **Control (`R5 = 100 MΩ`, hysteresis disabled, `R_s = 50 mΩ`):** Even `+0.25 V` rebound causes **8 crossings (continuous chatter)** around `~12.3–12.5 V` (`raw_10_no_hysteresis_chatter.png`), proving `R5` (`820 kΩ`) is essential.

### D.4 Standby Current (Measured on `D1.A` + `R1..R4`, Excluding Load `L1`)
- **Normal (`13.0 V`):** **`18.12 mA`** (`RL1` coil OFF, `D5` ON).
- **Warning (`12.1 V`):** **`17.20 mA`** (`RL1` coil OFF, `D6` ON).
- **Critical (`11.9 V`):** **`110.20 mA`** (`RL1` coil energized `~72.0 mA` + `BZ1` `~25.8 mA` + `D7` + control) -> **`1.322 Ah` over 12 hours**.

### D.5 Real `L7805CV` Dropout Note
- Proteus's behavioral `7805` model regulates down to `~7.0 V`; a physical `L7805CV` (`~2.0 V` dropout) plus `D1` (`~0.7 V`) drops out below **`~7.7 V`** (`~0.7 V` optimistic in simulation).

### D.6 Tolerance Corners & Calibration
- **Corner 1 (`R1 +1% = 101 kΩ, R2 -1% = 19.8 kΩ`):** Cutoff = **`12.20 V`**, Reconnect = **`12.85 V`** (`+0.20 V / +0.25 V` shift).
- **Corner 2 (`R1 -1% = 99 kΩ, R2 +1% = 20.2 kΩ`):** Cutoff = **`11.80 V`**, Reconnect = **`12.40 V`** (`-0.20 V / -0.20 V` shift).
- **Corner 3 (`R3 +1% = 101 kΩ, R4 -1% = 19.8 kΩ`):** Warning = **`12.40 V`** (`+0.20 V` shift); Cutoff/Reconnect unchanged (`12.00 V / 12.60 V`).
- Combined with `TL431` (`±1–2%` -> `±0.12–0.24 V`) and `LM339` `V_os` (`5–9 mV` -> `30–54 mV`), uncalibrated worst-case spread is `±0.49 V` (`±0.24 V` RSS), which is calibrated out using `RV1`/`RV2` per `design_notes.md`.

### D.7 Temperature Sweep (`-10 °C`, `25 °C`, `60 °C` via `Set Simulation Options`)
- Proteus simulation (`2 ms` step): **`12.00 V` cutoff / `12.20 V` warning / `12.60 V` reconnect** at all three temperatures (`< 6 mV` model drift, as Proteus's macro-models omit physical tempcos). Physically, `TL431` (`~50 ppm/°C`) + `1%` metal-film resistors (`~50 ppm/°C`) contribute `~±45 mV` across `-10 °C..60 °C`.

---

## 4. Known Behaviours & Limitations (Rev 3a)
1. **Critical-state standby draw (`110.20 mA` / `1.322 Ah / 12 h`):** Energizing the NC relay coil and continuous buzzer in Critical state drains `1.32 Ah` overnight if left unattended (addressed in Rev 3b).
2. **High-impedance battery chatter (`R_s ≥ 120 mΩ` at `5 A`):** Rebound `> 0.60 V` exceeds `R5` hysteresis.
3. **`L7805CV` physical dropout (`~7.7 V` vs `7.0 V` sim)** and **Verify Packagings:** `0` PCB packaging errors across all 52 physical parts (`15` `'NULL'` notices strictly on `Exclude from PCB Layout` annotation/simulation symbols `ANNO_*`, `LAMP`, `DC_VOLTMETER_V3`).

---

## 5. Rev 3b Proposals (`deliverables/solar_monitor_rev3b.pdsprj`)
- **F.1 Buzzer Timeout (`~45 s`) + Mute & Latching Relay:** `R21 = 470 kΩ`, `C16 = 100 µF` (`τ = 47 s`), `Q3` (`BC547B`), `J4` (`SW_MUTE`) silence `BZ1` after `~45 s`, saving `~25.8 mA` (`0.31 Ah/12h`). Replacing `G5CLE-1-DC5` with a dual-coil `5 V` latching relay saves `~72.0 mA` (`0.86 Ah/12h`), cutting 12h Critical draw from `1.32 Ah` to `~0.15 Ah`.
- **F.2 Fail-Safe Load Switching:** Current NC arrangement fails ON if `VREG5` collapses; a **latching relay** is recommended because it retains cutoff state on power loss with `0 mA` holding current.
- **F.3 Surge & Display Protection:** `D8` (`1.5KE18A` `DO-201` TVS across `VIN12–GND`) + `D9` (`1N5819` `DO-41` Schottky in series with `J3` sense wire via `J5`).
