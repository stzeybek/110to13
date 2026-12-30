# Engineering Calculations & Design Report — 110 VDC to 13.8 VDC / 16 A Isolated Two-Switch Forward Converter

**Project:** `forward_110v_13v8_16a` (Rev 1.0 — Preliminary Schematic & Placement Review Package)  
**Topology:** Isolated Two-Switch Forward Converter, Peak Current-Mode Control (`UC2845N` + `IR2113PBF`)  
**Nominal Rating:** `110 VDC` (`77–137 VDC`) $\rightarrow$ `13.8 VDC` / `16.0 A` continuous (`220.8 W`)  
**Reference Project Inspected (Unmodified):** `C:\suleyman\flyback\flyback72to24v\flyback_72v_24v_3a`

> **Evidence Tag Convention:** Every numerical claim below is explicitly tagged as `[DATASHEET]` (manufacturer specification), `[ANALYTICAL]` (first-principles calculation), `[ASSUMPTION]` (engineering assumption pending user confirmation), or `[BENCH-VERIFY]` (must be confirmed by physical measurement on the prototype).

---

## 1. Confirmed Requirements & Design Assumptions

| Parameter | Value | Status / Tag | Notes |
|---|---|---|---|
| Nominal Input Voltage ($V_{\text{in,nom}}$) | `110 VDC` | Confirmed | Railway / industrial DC bus nominal |
| Input Operating Range ($V_{\text{in,min}}$ – $V_{\text{in,max}}$) | `77 – 137 VDC` | `[ASSUMPTION]` | $\pm 30\%$ / $+25\%$ preliminary window; UVLO trips at `~70 V`, OVP at `~145 V` |
| Output Voltage ($V_{\text{out}}$) | `13.8 VDC` | Confirmed | `4.53 kΩ / 1.00 kΩ` 1% TL431 divider $\rightarrow$ `13.797 V` nominal |
| Continuous Output Current ($I_{\text{out}}$) | `16.0 A` (`220.8 W`) | Confirmed | Continuous rating at `T_amb = 40 °C` `[ASSUMPTION]` |
| Output Voltage Ripple | `< 100 mVpp` | `[ASSUMPTION]` | Calculated `~25 mVpp` with `3 × 1000 µF` low-ESR (`~37 mVpp` with `2 × 1000 µF`) |
| Switching Frequency ($f_{\text{sw}}$) | `64.7 kHz` | Confirmed | `UC2845N` (`RT = 6.04 kΩ 1%`, `CT = 2.2 nF C0G`) $\rightarrow f_{\text{osc}} = 129.4\,\text{kHz}$, $f_{\text{sw}} = f_{\text{osc}}/2$ |
| Ambient Temperature ($T_{\text{amb}}$) | `40 °C` max (`50 °C` derated) | `[ASSUMPTION]` | Natural convection + optional light airflow across edge heatsinks |
| Isolation Voltage | `3.0 kVrms` / `≥ 8.0 mm` moat | `[ASSUMPTION]` | Reinforced-grade `8.0 mm` PCB moat (`30 mm` across `T1`, `10 mm` across `C10`, `7.62 mm` DIP-4 optos) |
| PCB Manufacturing Process | **2-layer FR-4, 2 oz (`70 µm`) Cu** | `[ASSUMPTION]` | **Pending approval before routing** (see `DESIGN_REVIEW_REPORT.md` §5) |

---

## 2. Topology Explanation & Why Two-Switch Forward Fits 220.8 W

Unlike the `72 W` flyback reference project (`flyback_72v_24v_3a`), at `220.8 W / 16 A` a single-switch flyback suffers from very high secondary RMS currents, large energy-storage gap losses, and severe RCD clamp dissipation. The **two-switch forward converter** solves these cleanly:

1. **Direct Forward Energy Transfer:** When `Q1` and `Q2` (`2 × IRFP4332PbF`) turn ON **simultaneously**, input voltage $V_{\text{in}}$ is applied across `T1` primary ($N_p = 24\text{T}$), transferring power directly through `T1` secondary ($N_s = 12\text{T}$, $n = 2.0$) and forward Schottky `D4` (pin 1 $\rightarrow$ pin 2) into output inductor `L1` (`45 µH`).
2. **Lossless Clamped Core Reset:** When `Q1` and `Q2` turn OFF simultaneously, magnetizing current $I_m$ reverses transformer winding polarity and is clamped **directly back to the input bus** through ultrafast reset diodes `D2` and `D3` (`2 × STTH5R06D`).
   - **Zero RCD snubber loss:** Leakage inductance energy is also returned to `+VIN_BUS` instead of burned in a hot resistor!
   - **Clamped MOSFET stress:** Peak drain-source voltage on BOTH `Q1` and `Q2` is clamped to $V_{\text{in,max}} + V_F \approx \mathbf{139\,\text{V}}$ — giving **`111 V` (44%) voltage margin** below the `250 V` `IRFP4332PbF` rating `[DATASHEET]`.
   - **Mandatory $D < 0.50$ reset condition:** Because reset voltage equals $V_{\text{in}}$, reset time equals $t_{\text{on}}$. Full core reset every cycle requires $D < 0.50$, which is inherently enforced by the `UC2845N` (`D_max ≈ 0.47–0.48`) and our `2:1` turns ratio (`D_max = 0.392` at `77 VDC`).

---

## 3. Duty Cycle, Currents & Operating Point Summary (`[ANALYTICAL]`)

Using `L1 = 45 µH`, $f_{\text{sw}} = 64.72\,\text{kHz}$ ($T_s = 15.45\,\mu\text{s}$), $n = 2.0$, $V_{F,\text{hot}} = 0.72\,\text{V}$ (`MBR60200PT` at `16 A / 100 °C`), $R_{\text{DS(on),hot}} = 50\,\text{m}\Omega$, $R_{\text{CS}} = 91\,\text{m}\Omega$:

| Parameter | $V_{\text{in,min}} = 77\,\text{V}$ | $V_{\text{in,nom}} = 110\,\text{V}$ | $V_{\text{in,max}} = 137\,\text{V}$ | Units / Notes |
|---|---:|---:|---:|---|
| Duty Cycle ($D$) | **0.392** | **0.273** | **0.218** | Well below `0.48` UC2845 limit |
| On-Time ($t_{\text{on}}$) | `6.06` | `4.21` | `3.37` | $\mu\text{s}$ |
| Core Reset Dead-Time Margin ($1 - 2D$) | **`21.5%`** | **`45.5%`** | **`56.4%`** | Guaranteed full reset every cycle |
| Inductor Ripple ($\Delta I_L$) | `3.06` | `3.66` | **`3.93`** | $\text{A}_{\text{pp}}$ (`19–25%` of `16 A`) |
| Inductor Peak Current ($I_{L,\text{pk}}$) | `17.53` | `17.83` | **`17.97`** | A (`~18 A` design target met!) |
| Transformer Magnetizing Peak ($I_{m,\text{pk}}$) | `0.139` | `0.139` | `0.139` | A ($L_m = 3.28\,\text{mH}$) |
| Primary Switch Peak ($I_{\text{pri,pk}}$) | `8.90` | `9.05` | **`9.12`** | A ($I_{L,\text{pk}}/2 + I_{m,\text{pk}}$) |
| Primary Switch RMS ($I_{\text{pri,rms}}$) | **`5.06`** | `4.22` | `3.78` | A (each MOSFET & $R_{\text{CS}}$) |
| Forward Diode Avg / RMS (`D4` leg 1) | `6.27 / 10.02` | `4.37 / 8.37` | `3.49 / 7.48` | A |
| Freewheel Diode Avg / RMS (`D4` leg 2) | `9.73 / 12.48` | `11.63 / 13.65` | `12.51 / 14.16` | A |
| Input Cap Bank Ripple ($I_{\text{Cin,rms}}$) | **`3.95`** | `3.61` | `3.34` | $\text{A}_{\text{rms}}$ (shared by `C1–C4`) |
| Output Cap Bank Ripple ($I_{\text{Cout,rms}}$) | `0.88` | `1.06` | **`1.14`** | $\text{A}_{\text{rms}}$ |

---

## 4. Main Transformer Calculations (`COSMO CF139EE4220`)

- **Core `[DATASHEET]`:** Ungapped `COSMO CF139EE4220`, $A_e = 240\,\text{mm}^2$, $A_{\min} = 229\,\text{mm}^2$, $L_e = 97\,\text{mm}$, $V_e = 22.7\,\text{cm}^3$, $A_L = 5700\,\text{nH/t}^2$, $B_{\text{sat}}(100\,^\circ\text{C}) = 390\,\text{mT}$, $P_v \le 60\,\text{kW/m}^3$ @ `100 kHz, 100 mT, 100 °C`.
- **Turns & Inductance `[ANALYTICAL]`:** $N_p = 24\text{T}$, $N_s = 12\text{T}$ ($n = 2.0$), $L_m = 5700\,\text{nH/t}^2 \times 24^2 = \mathbf{3.283\,\text{mH}}$.
- **Flux Excursion (Unipolar $0 \rightarrow \Delta B$) `[ANALYTICAL]`:**
  $$\Delta B = \frac{V_{\text{in}} \cdot D}{N_p \cdot A_{\min} \cdot f_{\text{sw}}} = \frac{29.44}{24 \times 229\times 10^{-6} \times 64720} = \mathbf{82.9\,\text{mT}} \text{ (at } A_{\min}\text{; } 79.0\,\text{mT at } A_e\text{)}$$
  Even under worst-case startup/fault pulse ($V_{\text{in}} = 137\,\text{V}$, $D = 0.48$): $\Delta B_{\max} = \mathbf{185\,\text{mT}} \ll 390\,\text{mT}$ (`> 2×` saturation margin!).
- **Loss Estimate at `110 V / 16 A` `[ANALYTICAL]`:**
  - Core loss ($P_v \approx 25\,\text{kW/m}^3$ at `65 kHz, 41 mT` AC half-amplitude): **`0.57 W`**.
  - Primary copper (`24T`, `2 × 0.8 mm`, $A_{\text{Cu}} = 1.005\,\text{mm}^2$, $R_{\text{dc},100^\circ\text{C}} \approx 51\,\text{m}\Omega$, $R_{\text{ac}} \approx 71\,\text{m}\Omega$): **`1.26 W`** (`1.82 W` at `77 V`).
  - Secondary copper (`12T`, `0.2 × 18 mm` foil, $A_{\text{Cu}} = 3.60\,\text{mm}^2$, $R_{\text{dc},100^\circ\text{C}} \approx 7.1\,\text{m}\Omega$, $R_{\text{ac}} \approx 9.2\,\text{m}\Omega$): **`0.64 W`** (`0.92 W` at `77 V`).
  - **Total `T1` Loss:** **`~2.47 W` at `110 V`** (`~3.31 W` at `77 V`) — very cool operation ($\Delta T \approx 20\text{–}25\,^\circ\text{C}$).
- **Winding Interleaving & Leakage:** `P1 (12T) – 3× Kapton – S (12T) – 3× Kapton – P2 (12T)` reduces proximity loss and keeps leakage inductance low (`< 20 µH` `[BENCH-VERIFY]`). Any residual leakage energy is recovered losslessly via `D2`/`D3`.

---

## 5. Output Inductor Calculations (`ETD44` Gapped — `45 µH` vs `57.6 µH`)

- **Core `[DATASHEET]`:** `ETD44` (N87 / CF139 equivalent), $A_e = 173\,\text{mm}^2$, $L_e = 103\,\text{mm}$, $V_e = 17.8\,\text{cm}^3$, $B_{\text{sat}}(100\,^\circ\text{C}) \approx 390\,\text{mT}$, bobbin window $A_w \approx 213\,\text{mm}^2$, $\text{MLT} \approx 78\,\text{mm}$.

| Candidate | $N$ | Target $A_L$ | Ideal Gap $l_g$ | Est. Actual Gap (w/ Fringing) `[BENCH-VERIFY]` | $\Delta I_L$ @ `137 V` | $B_{\text{pk}}$ @ `18 A` | $B_{\text{pk}}$ @ `25 A` Fault | $P_{\text{Cu,dc}}$ (`3×1.2mm` / `2×1.4mm`) | Window Fill $K_u$ (`3×1.2mm`) | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **`45 µH` (Selected)** | **28T** | `57.4 nH/t²` | `3.79 mm` | `~4.5–4.8 mm` | `3.93 A` | **`166.8 mT`** | **`232.2 mT`** | **`3.69 W` / `4.07 W`** | `0.446` (Fits!) | **RECOMMENDED** |
| `57.6 µH` (Alt.) | 32T | `56.2 nH/t²` | `3.86 mm` | `~4.6–4.9 mm` | `3.05 A` | `182.3 mT` | `260.1 mT` | `4.22 W` / `4.65 W` | `0.510` (Tight) | Higher loss & tighter fit |

- **Conclusion:** **`45 µH (28T)` with `3 × 1.2 mm`** (`3.39 mm²` copper, `3.69 W` DC + `~0.8 W` AC/core = **`4.5 W`** total) is selected. It maintains `158 mT` saturation margin even at `25 A` fault current and `100 °C`! **Gap MUST be trimmed by LCR measurement under DC bias (`[BENCH-VERIFY]`)** because fringing flux increases $A_L$ by `~20–25%` at large gaps (`~4 mm`).

---

## 6. High-Side Gate Drive & Auxiliary Supply Engineering

- **Why Ordinary Half-Bridge Bootstrap Is Rejected:** In a two-switch forward converter, `PRI_HI` (`IR2113` `VS`) is NOT actively pulled to `GND_PRI` during standby, startup (before the first switching pulse), or after core reset finishes ($t > 2 t_{\text{on}}$). With `IR2113` `I_QBS = 230 µA` max `[DATASHEET]`, a bootstrap capacitor can fail to reach `V_BS` UVLO (`9.7 V` max) at startup or collapse during light-load/hiccup, causing a hazardous single-switch fault.
- **Engineered Floating High-Side Supply (`U3` = `B1515S-2WR3`):**
  - High-side gate power required: $P_{\text{gate}} = Q_g \cdot V_{\text{drive}} \cdot f_{\text{sw}} = 200\,\text{nC} \times 15\,\text{V} \times 64.7\,\text{kHz} = \mathbf{0.194\,\text{W}}$ (`13 mA`) + `I_QBS` + `10 kΩ` pull-down = **`~15 mA` (`0.23 W`)**.
  - `B1515S-2WR3` (`15 V → 15 V`, `2 W / 133 mA`, `1.5 kVDC` isolated) provides **8.8× current margin**, guarantees `V_BS = +15 V` BEFORE the first PWM pulse, works at 0% duty/standby/hiccup, and is clamped by `D7` (`18 V` Zener) below the `20 V` `V_GS` / `V_BS` limit.
- **Auxiliary Power Supply (`U4` = `LNK306PN` 700 V Buck):**
  - Generates regulated `+15V_AUX` (`~70 mA` load, `150 mA+` capability) directly across `77–137 VDC`, completely independent of main transformer switching. Stays alive cleanly during UVLO/OVP/short-circuit hiccup!
- **Gate Resistors & UVLO / Shutdown Behavior:**
  - `R1 = R2 = 10 Ω` (`I_pk ≈ 1.4 A`, within `IR2113` `2 A` rating; rise/fall `~45 ns`), `R3 = R4 = 10 kΩ` direct G-S pull-downs.
  - `IR2113` `HIN` (pin 10) and `LIN` (pin 12) are tied directly to `UC2845` `OUT` (pin 6) for simultaneous switching (`< 20 ns` channel delay matching `[DATASHEET]`).
  - `IR2113` `SD` (pin 11, active HIGH) is driven by `/FAULT_SD` from `U7` (`LM339N`) and `U9` (independent secondary OVP), shutting off both `HO` and `LO` within `140 ns` max `[DATASHEET]`.

---

## 7. Loss Breakdown, Efficiency & Thermal Budget (`16 A` Continuous, `T_amb = 40 °C`)

| Component | Loss @ `110 V` | Loss @ `77 V` | Package / Thermal | Thermal Requirement (`T_j ≤ 125 °C`) |
|---|---:|---:|---|---|
| `Q1 + Q2` (`2× IRFP4332PbF`) | `4.77 W` (`2.39 W` ea) | `4.82 W` (`2.41 W` ea) | TO-247AC (`R_thJC = 0.42 °C/W`) | Shared primary edge heatsink `≤ 8 °C/W` + **isolated sil-pad & shoulder washer** (live drain tabs!) |
| `D2 + D3` (`2× STTH5R06D`) | `< 0.15 W` | `< 0.15 W` | TO-220AC | Free air (negligible heating) |
| `R5` (`91 mΩ / 5 W` NI) | `1.97 W` | `2.75 W` | Axial 5 W non-inductive | `2.75 W / 5 W` (`55%` derated); elevate `5 mm` off PCB |
| **`D4` (`MBR60200PT`)** | **`11.92 W`** | **`11.92 W`** | **TO-247AD (`R_thJC ≈ 1.5 °C/W`)** | **Dedicated secondary edge heatsink `≤ 3.5 °C/W` (`T_hs ≈ 82 °C`, `T_j ≈ 105 °C`)** — Tab is live `/SW_SEC`! |
| `T1` (`CF139EE4220`) | `2.47 W` | `3.31 W` | EE42/20 ferrite | Natural convection ($\Delta T \approx 22\,^\circ\text{C}$) |
| `L1` (`ETD44 45 µH`) | `4.50 W` | `4.50 W` | ETD44 gapped (`3×1.2mm`) | Natural convection ($\Delta T \approx 35\,^\circ\text{C}$) |
| Aux, Caps & Control | `2.80 W` | `3.10 W` | — | `C1/C2` placed away from heatsinks |
| **Total Losses / Efficiency** | **`28.6 W` (`88.5%`)** | **`30.6 W` (`87.8%`)** | — | **`~88%` full-load efficiency `[ANALYTICAL]`** |

---

## 8. Current-Limit Tolerance & Sustained Short-Circuit Analysis

- **Cycle-by-Cycle Threshold (`UC2845` `V_th = 0.90 / 1.00 / 1.10 V` `[DATASHEET]`, `R5 = 91 mΩ ± 1%`):**
  - Minimum trip: `I_pri = 9.79 A` $\rightarrow$ **`I_sec = 19.58 A`** (`+9%` above `18.0 A` normal peak — zero nuisance trips).
  - Typical trip: `I_pri = 10.99 A` $\rightarrow$ **`I_sec = 21.98 A`**.
  - Maximum trip: `I_pri = 12.21 A` $\rightarrow$ **`I_sec = 24.42 A`**.
- **Propagation Delay Overshoot at `137 VDC` Dead Short:**
  - Total turn-off delay: `R10/C16` (`470 Ω / 220 pF`, `τ = 103 ns`) + `UC2845` (`200 ns`) + `IR2113` (`125 ns`) + `MOSFET` (`60 ns`) $\approx \mathbf{490\,\text{ns}}$.
  - Reflected output inductance $L_{\text{ref}} = n^2 L_1 = 180\,\mu\text{H} \implies \Delta I_{\text{ov,pri}} = (137 / 180\,\mu\text{H}) \times 0.49\,\mu\text{s} = 0.37\,\text{A}$.
  - Worst-case instantaneous peak: `I_pri,sc = 12.58 A` $\rightarrow$ **`I_sec,sc = 25.16 A`** (matches `25 A` inductor fault-validation target; `B_pk = 234 mT ≪ 390 mT`).
- **Sustained Short-Circuit Protection:** Because a dead short prevents `L1` from resetting in `t_off`, `U7D` (`LM339N` channel 4) monitors `/COMP` through `R32 = 22 kΩ` / `C28 = 1 µF` (`~22 ms` blanking). If `/COMP` stays railed `> 4.75 V` (sustained overload/short), `U7D` asserts `/FAULT_SD` to shut down `IR2113` into low-duty-cycle hiccup recovery.

---

## 9. Output Ripple, Load Transient & Feedback Compensation (`[ANALYTICAL]`)

- **Output Ripple (`3 × 1000 µF / 35 V` Panasonic `EEU-FR1V102`, `18 mΩ` each $\rightarrow 6\,\text{m}\Omega$ parallel):**
  - $\Delta V_{\text{ESR}} = 3.93\,\text{A} \times 6\,\text{m}\Omega = 23.6\,\text{mVpp}$; $\Delta V_C = 3.93 / (8 \times 64.72\,\text{kHz} \times 3000\,\mu\text{F}) = 2.5\,\text{mVpp}$.
  - **Total Estimated Output Ripple:** **`~26 mVpp`** (`~38 mVpp` with `2 × 1000 µF`), well below the `100 mVpp` target!
- **Peak Current-Mode Control Power Stage:**
  - $G_{vc\rightarrow i_L} = n / (3 R_{\text{CS}}) = 7.33\,\text{A/V}$, $R_{\text{load}} = 0.8625\,\Omega \implies G_{\text{dc}} = 6.32$ (`16.0 dB`), $f_{p,\text{load}} = 61.5\,\text{Hz}$, $f_{z,\text{ESR}} = 8.84\,\text{kHz}$.
- **Recalculated Type-II Compensator (`U5` `TL431` + `U6` `VO617A-3` CTR `100–200%`):**
  - `R18 = 4.7 kΩ`, `C26 = 100 nF` ($f_z = 339\,\text{Hz}$), `R16 = 1.0 kΩ`, `R17 = 1.0 kΩ` (`I_K,min > 1.1 mA`), `R8 = 3.3 kΩ` (`COMP` pull-up), `C14 = 4.7 nF` ($f_{p,\text{hf}} = 13.5\,\text{kHz}$).
  - **Predicted Loop Stability:** Crossover $f_c \approx 1.4\text{–}2.4\,\text{kHz}$ across CTR `1.0–2.0`, Phase Margin **`> 65°`**, Gain Margin **`> 15 dB`** (`[BENCH-VERIFY]` with 50%–100% load step!).
- **Estimated 50% Load Step Transient (`8 A ↔ 16 A`):** $\Delta V_{\text{droop}} \approx \frac{\Delta I}{2\pi f_c C_{\text{out}}} \approx \mathbf{220\text{–}300\,\text{mV}}$ recovery in `~0.8 ms`.

---

## 10. Unresolved Engineering Risks & Mandatory Bench Verification (`[BENCH-VERIFY]`)

1. **`L1` ETD44 Air Gap:** Fringing flux makes hand-calculated gap approximate; **must** trim spacers on LCR meter to `45 µH ± 5%` and verify non-saturation at `25 A` pulse.
2. **`T1` Leakage Inductance & Hi-Pot:** Measure $L_m$ (`~3.28 mH`), $L_{\text{lk}}$ (target `< 25 µH`), verify dot polarity (pin 1 dot $\leftrightarrow$ pins 3+4 dot), and perform `3 kVrms` / 60 s hi-pot test before installation.
3. **Sustained Short-Circuit Hiccup Timing:** Verify `R32`/`C28` hiccup duty cycle under hard output short at `137 VDC` to ensure `Q1`/`Q2`/`D4`/`R5` average dissipation stays well within thermal limits.
4. **Input Reverse-Polarity Crowbar Coordination:** Verify `F1` (`6.3 A / 250 VDC` ceramic) clears cleanly before `D1` (`1.5KE180A`) overheats during reverse-polarity test (or upgrade to non-destructive series MOSFET if required).
5. **Heatsink Thermal Soak:** Measure `D4` (`MBR60200PT`) and `Q1`/`Q2` case temperatures after 30 min continuous `16 A` soak at `77 V` and `137 V`.
