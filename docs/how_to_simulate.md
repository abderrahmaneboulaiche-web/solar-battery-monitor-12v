# How to Simulate — 12V Solar Battery Monitor (Proteus 9.2)

## 1. Opening & Interactive Simulation (`deliverables/solar_monitor.pdsprj`)
1. Open `deliverables/solar_monitor.pdsprj` in Proteus 9.2. Sheet 1 already includes `VBAT_IN = 13.0 V DC` on `F1.1`.
2. Press **Play (F12)** for `13.0 V Normal`: `VM1` reads `13.00 V`, Green LED `D5` lights, `RL1` stays de-energized (NC closed), and `L1` glows (`12.89 V`).
3. **Warning (`12.1 V`):** Replace `VBAT_IN` with a `PWLIN` generator (`t=0: 0 V`, `20 ms: 13.0 V`, `0.2 s: 13.0 V`, `0.3 s: 12.1 V`, `10 s: 12.1 V`). Press **F12** -> Yellow `D6` lights, `L1` stays ON (`12.00 V`).
4. **Cold-Start Rule (`≤ 12.5 V`):** Always ramp `VBAT_IN` from `0 V` over `20 ms` (`PWLIN`: `V(0)=0`, `V(20m)=V_target`, `V(10)=V_target`) rather than a fixed `DC` source at `t=0` to avoid PROSPICE source-stepping convergence stalls near the `12.00 V` trip knee.

## 2. Hysteresis & Deep-Discharge Graph Sweeps (`GRAPHSIM`)
1. Place an `ANALOGUE` graph on Sheet 1 (`TSTART=0`, `TSTOP=2.4 s`).
2. Add voltage probes on `F1.2` (`VBAT`), `L1.1` (`LOAD_OUT`), `U5.VO` (`VREG5`), and `D5.K` / `D6.K` / `D7.K`.
3. Set `VBAT_IN` to `PWLIN`: `0->14 V (0.05 s) -> 14 V (0.15 s) -> 11 V (1.15 s) -> 11 V (1.25 s) -> 14 V (2.25 s)`. Press **Space** to simulate: verify cutoff at `12.00 V`, warning at `12.20 V`, reconnect at `12.60 V`.

## 3. Reproducing Part D Tests
- **D.1 Cold-Start Hysteresis (`12.1, 12.3, 12.5, 12.7 V`):** Use the `20 ms` `PWLIN` ramp above; `12.1–12.5 V` stay OFF (`D7` Red ON), `12.7 V` turns ON (`D5` Green ON).
- **D.2 & D.3 Battery `R_s` Rebound & Chatter Control:**
  - Model `50 mΩ × 5 A` (`+0.25 V` step at `12.00 V` cutoff -> `12.25 V < 12.60 V`): single clean cutoff.
  - Model `150 mΩ × 5 A` (`+0.75 V` step at `12.00 V` cutoff -> `12.75 V > 12.60 V`): continuous chatter.
  - Control: temporarily set `R5 = 100MEG` (use `100MEG`, **not** `100M`, which SPICE parses as `100 mΩ`); even `+0.25 V` rebound chatters continuously.
- **D.4 Standby Current:** Place a `CURRENT` probe on `D1.A` and run `13.0 -> 12.1 -> 11.9 V`, adding `2 × VBAT / 120 kΩ` (`~0.2 mA`) for `R1–R4`.
- **D.6 Tolerance Corners:** Test `R1=101k, R2=19.8k` (`12.20/12.85 V`), `R1=99k, R2=20.2k` (`11.80/12.40 V`), and `R3=101k, R4=19.8k` (`12.40 V` warning).
- **D.7 Temperature Sweep:** Open **System → Set Simulation Options (`TEMP`)**, set `-10`, `25`, and `60 °C`, and re-run the `14-11-14 V` graph.

## 4. Rev 3b Proposals (`deliverables/solar_monitor_rev3b.pdsprj`)
Open `deliverables/solar_monitor_rev3b.pdsprj` separately to inspect `D8` (`1.5KE18A` TVS on `VIN12`), `D9`/`J5` (`1N5819` display reverse protection), and `R21/C16/Q3/J4` (`~45 s` buzzer timeout/mute).
