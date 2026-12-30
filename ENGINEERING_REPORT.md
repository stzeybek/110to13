# Concise Engineering Calculations & Prototype Notes (Rev 2.0)

**Project:** `forward_110v_13v8_16a` — 110 VDC (`77–137 VDC`) $\rightarrow$ 13.8 VDC / 16 A (`220.8 W`) Single-Sided Manual-Etch Prototype  
**Recoverable Rev 1.0 Backup:** `backups/rev1_0/` and git commit `aae1c7a`.  
**Read-Only Reference Inspected:** `C:\suleyman\flyback\flyback72to24v\flyback_72v_24v_3a` (unchanged).

---

## 1. Primary MOSFET Recalculation (`IRFP250N` vs `IRFP4332PbF`)

`Q1`/`Q2` use horizontal tab-down `TO-247-3_Horizontal_TabDown` (`IRFP250N` primary selection, pin-compatible with `IRFP4332PbF`).  
`IRFP250N` `[DATASHEET]`: $V_{\text{DSS}} = 200\,\text{V}$, $I_D = 30\,\text{A}$, $R_{\text{DS(on)}} = 75\,\text{m}\Omega$ max @ `25 °C` $\rightarrow \mathbf{124\,\text{m}\Omega}$ @ `100 °C`, $Q_g = 123\,\text{nC}$ max, $R_{\theta JC} = 0.70\,^\circ\text{C/W}$.

| Input Voltage | $D$ (`IRFP250N`) | Reset Margin ($1-2D$) | $I_{\text{pri,rms}}$ / $I_{\text{pri,pk}}$ | `IRFP250N` Loss (Each / Pair) | `IRFP4332PbF` Alt (Each) |
|---|---:|---:|---:|---:|---:|
| `77 VDC` (Min) | `0.402` | `19.5%` | `5.13 A` / `8.88 A` | `3.26 W cond + 1.01 W sw` = **`4.27 W` (`8.54 W`)** | `2.33 W` |
| `110 VDC` (Nom) | `0.278` | `44.4%` | `4.27 A` / `9.04 A` | `2.26 W cond + 1.45 W sw` = **`3.71 W` (`7.42 W`)** | `2.36 W` |
| `137 VDC` (Max) | `0.222` | `55.6%` | `3.81 A` / `9.11 A` | `1.80 W cond + 1.82 W sw` = **`3.62 W` (`7.25 W`)** | `2.55 W` |

- **Voltage Stress & TVS Trade-Off (`[CRITICAL RISK]`):** Steady-state clamped $V_{\text{DS}} = 137 + 1.8 = \mathbf{138.8\,\text{V}}$ (`61.2 V` margin below `200 V`). However, with `200 V` `IRFP250N`, no standard TVS has both $V_{\text{RWM}} \ge 137\,\text{V}$ and peak $V_C \le 200\,\text{V}$. **`D1 = 1.5KE160A`** ($V_{\text{RWM}} = 136\,\text{V}$, $V_{\text{BR}} = 152\text{–}168\,\text{V}$, $V_C = 219\,\text{V}$ @ `6.9 A`) is selected as the tightest bench clamp. For full `137 VDC` + surge immunity, populate **`IRFP4332PbF` (`250 V`) + `1.5KE180A`**.
- **Thermal & Electrical Isolation:** Mount `Q1`/`Q2` (`8.5 W` pair) on a `≤ 5 °C/W` heatsink with **sil-pads + nylon shoulder washers** (`Q1` tab = `+VIN_BUS`, `Q2` tab = `PRI_LO`). Mount `D4` (`MBR60200PT`, `~12–14 W`) on a separate `≤ 3.5 °C/W` heatsink with electrical isolation (`D4` tab = `/SW_SEC`).

---

## 2. VIPer22A Dual-Output Auxiliary Flyback (`CS234090U6378-00`, `~3 W`)

- **Winding Spec:** `Np = 100 T` (`0.25 mm`), `Ns1 = 36 T` (`0.35 mm`, `GND_PRI` ref), `Ns2 = 36 T` (`0.35 mm`, `PRI_HI` ref), $L_p \approx 760\,\mu\text{H}$, $n = 2.778$.
- **Operating Mode (`[ANALYTICAL]` @ `3.0 W`, `60 kHz`, $\eta = 78\%$):** Clean **DCM** across `77–137 VDC` ($D = 0.243 \rightarrow 0.137$, $I_{\text{pk}} = 0.411\,\text{A} < 0.56\,\text{A}$ `VIPer22A` min current limit, $V_{\text{DS,pk}} \approx 231\,\text{V} \ll 730\,\text{V}$ with `47 kΩ / 1 W` + `2.2 nF / 400 V` + `UF4007` RCD clamp).
- **Regulation & Startup:** `D10` (`18 V` Zener) + `R15` (`1 kΩ`) regulate raw `V_RAW_PRI` & `V_RAW_FLT` to `~18.5 V` (`VDD` fed via `R14 = 10 Ω` + `C24 = 22 µF`). Two **`L7815CV`** regulators (`U5`, `U6`) deliver rock-solid **`+15V_PRI`** (`~50 mA`, `0.18 W`) and **`+15V_FLOAT`** (`~15 mA`, `0.05 W`) simultaneously before main PWM starts — **NO bootstrap**. Remove jumper `J4` to test the auxiliary supply independently; install jumper `J3` to manually disable `IR2113` (`SD` pin 11).

---

## 3. Single-Sided 16 A Copper Capacity & Busbar Reinforcement

- At `16 A` continuous on bare `1 oz` (`35 µm`) etched copper, IPC-2221 requires `~9 mm` width for $\Delta T = 20\,^\circ\text{C}$.
- **Layout Implementation:** `/SEC_AC`, `/SW_SEC`, `/+13V8_OUT`, and `/GND_SEC` are routed as wide `3.6 mm` `B.Cu` trunks in direct `T1 → D4 → L1 → C5..C7 → J2` order. **Mandatory assembly step:** solder-tin and reinforce these four secondary `B.Cu` paths with **`12–14 AWG` (`2.0–2.5 mm²`) bare tinned copper wire** along the etched tracks!

---

## 4. ERC & DRC Results + Outstanding Engineering Uncertainties

- **Schematic ERC (`ERC_REPORT.rpt`):** **`0` Errors**, `1` harmless `lib_symbol_mismatch` warning on `UC3845_DIP8`. All `87/87` components resolved (`0` missing footprints); verified `STTH5R06D` (`1=K, 2=A`), `MBR60200PT` (`1=A1, 2=K, 3=A2`), `TL431DBZ` (`1=K, 2=REF, 3=A`), `MMBT3906` (`1=B, 2=E, 3=C`), and `IRFP250N` (`1=G, 2=D, 3=S`).
- **Single-Sided PCB DRC (`DRC_REPORT.rpt`):** `220 × 155 mm`, **`0` courtyard overlaps**, **`0` `annular_width` errors**, **`0` `tracks_crossing`**, **`0` `F.Cu` or `B.Cu` tracks crossing the `8 mm` isolation moat**. Remaining items for quick manual cleanup in KiCad PCB Editor before etching:
  - **`3` unconnected signal stubs:** `U1:1 → Q3:2` (`/COMP`), `R11:1 → U2:11` (`SD`), `R1:2 → U2:7` (`/HO_DRV`).
  - **`1` shorting item + `44` clearance / `19` moat-edge touch-ups** (tight DIP/1206 exits and `U7`/`C10` pad exits near the keepout boundary).
  - **`37` `F.Cu` physical jumpers** (`1.0 mm` drill / `2.6 mm` pad vias) — can be reduced further during manual KiCad polish around `U1`/`U2`.
- **Bench Verification Required (`[BENCH-VERIFY]`):**
  1. Test `VIPer22A` aux supply independently with `J4` open (`V_RAW ≈ 18.5 V`, `+15V_PRI = 15.0 V`, `+15V_FLOAT = 15.0 V` at `77–137 VDC`).
  2. Trim `L1` (`ETD44`) air gap by LCR meter to `45 µH ± 5%` and pulse-test to `25 A`.
  3. Verify `T1` (`CF139EE4220`) dot polarity, $L_m \approx 3.28\,\text{mH}$, $L_{\text{lk}} < 25\,\mu\text{H}$, and `3 kVrms` Hi-Pot.
  4. **Reduced-protection prototype warning:** No input UVLO/OVP, no OTP, no independent secondary OVP, and no sustained short-circuit hiccup — use a current-limited bench DC supply during bring-up!
