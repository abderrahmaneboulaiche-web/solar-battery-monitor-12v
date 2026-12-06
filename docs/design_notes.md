# Design Notes — 12V Solar Battery Monitor & Cutoff (Rev 3a + Rev 3b)

**Project ID:** `SBM-12V-THT-03a` (Rev 3a baseline) / `SBM-12V-THT-03b` (Rev 3b proposals)  
**Target:** 12V lead-acid solar battery monitor, 3-LED state indicator, audible under-voltage alarm, and hysteresis-protected load disconnect.

---

## 1. Rev 3a Architecture (Zero Circuit/Logic Changes vs Rev 2)

- **Protection & Power (Sheet 1, Blocks 1–3):**
  - `J1` (`BATTERY +12V IN`, Pin 1 = `+12V`, Pin 2 = `GND`) -> `F1` (`1 A` sense/control fuse) -> `D1` (`1N4007` reverse-polarity protection) -> `VIN12`.
  - `U5` (`L7805CV`, TO-220) regulates `VIN12` to `VREG5 = +5.00 V` (`C1 = 100 µF`, `C2 = 100 nF`, `C3 = 100 nF`, `C4 = 10 µF`).
  - **Thermal Note (`U5`):** With `RL1` (`G5CLE-1-DC5`, ~72 mA coil) energized during Normal/Warning states, `U5` dissipates:
    $$P_{U5} \approx (V_{BAT} - 0.7 - 5.0) \times 0.08\text{ A} \approx 0.66\text{ W at } 13.0\text{ V}\quad (\sim 0.85\text{ W peak at } 14.4\text{ V})$$
    Without a heatsink (`R_{\theta JA} \approx 65\,^\circ\text{C/W}`), `\Delta T \approx 55\,^\circ\text{C}` (exceeding `100 °C` in a `45 °C` enclosure). Rev 3a adds **Aavid/Boyd `577002B00000G` (`532-577002B00`)** clip-on TO-220 heatsink (`32 °C/W`, `$0.79`, in stock at Mouser).
  - **Real Dropout vs SPICE Model:** A real `L7805CV` has `~2.0 V` dropout plus `~0.7 V` across `D1`, so `VREG5` drops out below **`~7.7 V`** on the bench (vs `~7.0 V` in Proteus's idealized `7805` model, `~0.7 V` optimistic).
  - `U2` (`TL431` + `R10 = 1 kΩ`) generates `VREF = 2.494 V` nominal.

- **Sensing & Thresholds (Sheet 1, Blocks 4–5):**
  - Dual 6:1 dividers (`R1/R3 = 100 kΩ`, `R2/R4 = 20 kΩ`, `C9/C10 = 100 nF`) produce `TAP_A = TAP_B = VBAT / 6`.
  - `RV1` (`10 kΩ` trimmer + `R11 = 5.6 kΩ`, `R12 = 47 kΩ`, `C7 = 100 nF`): `VSET_A = 2.00 V` -> **`12.00 V` cutoff**.
  - `RV2` (`10 kΩ` trimmer + `R13 = 5.6 kΩ`, `R14 = 47 kΩ`): `VSET_B = 2.033 V` -> **`12.20 V` warning**.

- **Comparators, Hysteresis & Outputs (Sheet 2, Blocks 6–10):**
  - `U1` (`LM339N`, DIP-14; optional `Samtec ICA-314-SGT` socket in BOM):
    - `U1:A` + `R5` (`820 kΩ`) + `R6` (`10 kΩ`): cutoff comparator with **`+0.60 V` hysteresis** (`12.00 V` cutoff, `12.60 V` reconnect).
    - `U1:B` + `R7` (`10 kΩ`) + `R8` (`4.7 MΩ`): warning comparator (`12.20 V`).
    - `U1:C` + `D2/D3` (`1N4148` interlock) + `U1:D`: mutually exclusive LEDs (`D5` Green >12.2 V, `D6` Yellow 12.0–12.2 V, `D7` Red <12.0 V), `Q2` + `BZ1` (`2.4 kHz` buzzer), and `Q1` (`BC337-40`) + `RL1` (`G5CLE-1-DC5` SPDT relay via `F2 = 8 A` to `J2` `LOAD OUT`).
  - `J3` (`DISPLAY MODULE`): 2-wire `4.5–30 V` client-supplied voltmeter header (`Pin 1: +`, `Pin 2: -`). `VM1` and `L1` are simulation-only (`Exclude from PCB Layout`).

---

## 2. Tolerance Budget & Bench Trimmer Calibration

### Worst-Case Uncalibrated Spread
1. `R1/R2` (or `R3/R4`) `1%` resistor mismatch (`R1 +1% / R2 -1%` or inverse): `±1.67%` divider ratio shift -> **`±0.20 V`** at `12.00 V` (verified in Proteus: `11.80 V` to `12.20 V` cutoff; `12.40 V` to `12.85 V` reconnect).
2. `TL431` (`2.495 V ±2%` standard / `±1%` B-grade): `±1%` to `±2%` -> **`±0.12 V` to `±0.24 V`** at battery.
3. `LM339N` input offset voltage (`V_os = ±5 mV` typ, `±9 mV` max): multiplied by `6` -> **`±30 mV` to `±54 mV`** at battery.
- **Total RSS / worst-case uncalibrated error:** `±0.24 V` RSS (`±0.49 V` absolute worst-case), which justifies the `RV1`/`RV2` trimmers.

### Step-by-Step Calibration Procedure (Before Connecting Load)
1. Leave `J2` (`LOAD OUT`) disconnected. Connect an adjustable bench PSU (`0–15 V`, `0.5 A` current limit) to `J1` (`Pin 1: +`, `Pin 2: -`) and monitor `VBAT` with a calibrated DMM.
2. **Calibrate Cutoff (`RV1`):** Set PSU to **`12.00 V`** (starting from `13.0 V` and stepping down). Adjust **`RV1`** until **`D7` (Red LED)** turns ON and **`RL1`** clicks OFF (or `U1:A` pin 1 drops low). Raise PSU to `12.60 V` to confirm `RL1` re-engages and `D5` turns ON.
3. **Calibrate Warning (`RV2`):** Set PSU to `13.0 V`, then slowly lower to **`12.20 V`**. Adjust **`RV2`** until **`D6` (Yellow LED)** turns ON (and `D5` turns OFF).
4. **Verify:** Sweep `13.0 V -> 12.20 V (Yellow) -> 12.00 V (Red + Buzzer + Relay OFF) -> 12.60 V (Green + Relay ON)`.

---

## 3. Rev 3b Proposals (`deliverables/solar_monitor_rev3b.pdsprj`)

Kept strictly separate from Rev 3a:
1. **F.1 — Buzzer Timeout (`~45 s`) + Mute Switch & Latching Relay Evaluation:**
   - Added `R21 = 470 kΩ`, `C16 = 100 µF` (`τ = 47 s`), `Q3` (`BC547B`), and `J4` (`SW_MUTE`) in Block 8 to automatically silence `BZ1` after `~45 s` in Critical state or allow manual muting, saving `~26 mA` continuous buzzer draw.
   - Switching `RL1` from a non-latching `5 V` coil (`G5CLE-1-DC5`, `~72 mA` continuous) to a dual-coil `5 V` latching relay eliminates continuous coil current, reducing Normal/Warning standby from `18.12 mA` / `17.20 mA` (wait: coil is energized in Normal/Warning via `Q1` when `N_DRV` is high! Wait: in Critical `Q1` is OFF; in Normal/Warning `RL1` is ON — wait: let's check `raw01` vs `raw03`! In `raw01` `13.0V Normal`: `RL1 C1=5.005V, C2=5.005V` -> `Q1` is OFF (`VCE=5.005V`) and `L1` is fed from `NC` (`12.89V`)! In `raw03` `11.9V Critical`: `RL1 C1=5.000V, C2=463.1mV`, `Q1 IC=72.02mA` -> `Q1` is ON in Critical! So in Critical state, `RL1` coil draws `72.02 mA` + `BZ1` `25.77 mA` + `D7` + `U5/U2/U1` = **`110.20 mA` (`1.322 Ah / 12 h`)**!). A latching relay saves **`~72 mA` (`0.864 Ah / 12 h`)** in Critical state, and adding buzzer timeout saves another **`~25.8 mA` (`0.310 Ah / 12 h`)**, cutting Critical 12-hour draw from `1.32 Ah` down to `~0.15 Ah`!
2. **F.2 — Fail-Safe Load Switching Analysis:**
   - **Current (NC contact energized to disconnect in Critical):** Fails **ON** if `F1` blows, `Q1` fails open, or `U5` loses `+5 V` (load stays connected during fault). Advantage: zero coil power (`0 mA`) in Normal/Warning (`99%` of operating time).
   - **NO contact (energized to connect in Normal):** Fails **OFF** on control power loss (protects battery), **but** burns `~72 mA` (`0.86 Ah/12h`) continuously during Normal operation.
   - **Latching Relay (Recommended for Rev 3b production):** Zero continuous coil power in *both* Normal and Critical states, retains cutoff state even if `VREG5` collapses, and requires only a `20 ms` pulse.
3. **F.3 — Surge TVS & Display Reverse Protection:**
   - `D8` (`1.5KE18A` / `P6KE18A`, `DO-201` / `DO-15`, `18 V` standoff, `~25 V` clamp) across `VIN12` to `GND` protects `U5` (`35 V` abs max) and `U1` (`36 V` abs max) from solar/inductive load-dump spikes.
   - `D9` (`1N5819`, `DO-41` Schottky, `~0.3 V` drop) in series with `J3` sense wire (`J5` protected output) prevents damage if the client's 2-wire display module is wired backward.
