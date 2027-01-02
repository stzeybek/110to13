# Magnetic Winding Specifications — `T1` (Main Transformer) & `L1` (Output Inductor)

**Project:** 110 VDC $\rightarrow$ 13.8 VDC / 16 A Isolated Two-Switch Forward Converter (`forward_110v_13v8_16a`)

---

## 1. Main Power Transformer (`T1`) — `COSMO CF139EE4220`

### 1.1 Core & Bobbin
- **Core Set:** COSMO Ferrites `CF139EE4220` (EE42/21/20, **ungapped**, material CF139)
  - $A_e = 240\,\text{mm}^2$, $A_{\min} = 229\,\text{mm}^2$, $L_e = 97\,\text{mm}$, $V_e = 22.7\,\text{cm}^3$, $A_L = 5700\,\text{nH/t}^2 \pm 25\%$.
- **Bobbin & PCB Footprint:** `Custom_Magnetics:Transformer_CF139EE4220_6P_Heavy` (`46 × 36 mm` body, `30.0 mm` primary-to-secondary pin separation).
  - Primary Pins `1, 2`: `1.8 mm` drill / `3.8 mm` pad (accommodates `2 × 0.8 mm` wire twisted/tinned).
  - Secondary Pins `3+4` (`SEC_DOT`) and `5+6` (`SEC_NDOT`): **dual paralleled `2.6 mm` drill / `5.2 mm` pads** (accommodates folded copper foil tabs or `3 × 1.0 mm` heavy leads).

### 1.2 Winding Schedule & Layer Stack (Interleaved `P1 – S – P2`)

| Layer | Winding | Turns | Conductor | Start Pin | Finish Pin | Insulation / Margin |
|---:|---|---:|---|---|---|---|
| **1** | **Primary Half 1 (`P1`)** | `12 T` | `2 × 0.8 mm` Grade-2 enamelled Cu (bifilar, single layer) | **Pin 1 (`DOT`)** | Splice / Hold | `3.0 mm` margin tape each side; **3 layers** `50 µm` Kapton / Mylar tape (`> 3 kVrms`) |
| **2** | **Secondary (`S`)** | `12 T` | **`0.2 × 18 mm` copper foil** (preferred) OR `3 × 1.0 mm` enamelled Cu | **Pins 3+4 (`DOT`)** | **Pins 5+6 (`NDOT`)** | `0.05 mm` Nomex/Kapton inter-turn tape on foil; `3.0 mm` margin each side; **3 layers** `50 µm` Kapton tape |
| **3** | **Primary Half 2 (`P2`)** | `12 T` | `2 × 0.8 mm` Grade-2 enamelled Cu (continued in same direction as `P1`) | Splice from `P1` | **Pin 2 (`NDOT`)** | **2 layers** outer wrap Kapton/polyester tape |

### 1.3 Mandatory Verification Tests (Before Installing on PCB)
1. **Turns Ratio & Polarity Check:** Apply `10 Vpp` `65 kHz` sine wave to Pin 1 (`+`) / Pin 2 (`-`). Measure `5.0 Vpp` **IN PHASE** at Pins 3+4 (`+`) / Pins 5+6 (`-`). *(Forward converter requires IN-PHASE dot polarity!)*
2. **Magnetizing Inductance ($L_m$):** LCR meter at `10 kHz / 1 V` across Pins 1–2 (secondary open): target **`3.28 mH ± 25%`** (`2.46–4.10 mH`).
3. **Leakage Inductance ($L_{\text{lk}}$):** LCR meter at `65–100 kHz` across Pins 1–2 with Pins 3+4 shorted to Pins 5+6: target **`< 25 µH`** (`< 0.8%` of $L_m$).
4. **DC Resistance:** Primary `≤ 55 mΩ` @ 25 °C; Secondary `≤ 8 mΩ` @ 25 °C.
5. **Hi-Pot Safety Test:** `3.0 kVrms` (`4.2 kVDC`) for 60 seconds between Primary (Pins 1–2) and Secondary (Pins 3–6) and Core — leakage `< 1 mA`, zero breakdown.

---

## 2. Output Filter Inductor (`L1`) — `ETD44` Gapped

### 2.1 Core & Bobbin
- **Core Set:** `ETD44/22/15` (TDK N87 `B66365G0000X187` or COSMO CF139 equivalent), $A_e = 173\,\text{mm}^2$, $L_e = 103\,\text{mm}$.
- **Bobbin & PCB Footprint:** `Custom_Magnetics:Inductor_ETD44_4P_Heavy` (`45 × 44 mm` body, dual paralleled `2.4 mm` drills / `4.8 mm` pads on both ends: Pins `1+2` = IN `/SW_SEC`, Pins `3+4` = OUT `/+13V8_OUT`).

### 2.2 Winding Specification (`45 µH` Selected)
- **Turns:** **`28 T`**
- **Conductor:** **`3 × 1.2 mm` enamelled Cu** (preferred: `3.39 mm²`, $R_{\text{dc},100^\circ\text{C}} = 14.4\,\text{m}\Omega$, `3.69 W` DC loss) **OR** `2 × 1.4 mm` (`3.08 mm²`, `4.07 W` DC loss).
- **Target Inductance:** **`45.0 µH ± 5%`** under `16 A` DC bias ($A_L \approx 57.4\,\text{nH/t}^2$).
- **Gap Determination Procedure (`[BENCH-VERIFY]` — DO NOT RELY ON IDEAL GAP ALONE):**
  - Ideal non-fringing gap is `3.79 mm`, but strong fringing at this gap ratio means the **actual physical center-leg gap will be `~4.4–4.8 mm`** (or `~2.2–2.4 mm` spacers on all three legs using non-magnetic Nomex/FR-4 shims!).
  - **Procedure:** Wind `28 T`, insert initial `2.2 mm` shims across all 3 legs (total magnetic path gap `4.4 mm`), clamp core halves firmly, and measure $L$ on an LCR meter at `65–100 kHz`. Adjust shim thickness in `0.1 mm` steps until $L = \mathbf{45.0\,\mu\text{H} \pm 5\%}$.
  - **Saturation Verification:** Pulse-test with `25 A` peak current (`B_pk = 232 mT` vs `390 mT` @ 100 °C) and confirm linear $dI/dt$ ramp with zero saturation knee.
  - **Keep winding `2–3 mm` clear of the center-leg air gap** (add Nomex tape sleeve over center leg) to minimize fringing-flux eddy-current heating in inner turns!

---

## 3. Primary Current Transformer (`T2`) — `COSMO CF139T2513C`

### 3.1 Core & Footprint
- **Core:** COSMO Ferrites `CF139T2513C` (Toroid `25 × 15.05 × 13 mm` OD × ID × H, **ungapped**, material CF139).
  - $A_L = 2750\,\text{nH/turn}^2$, $A_e = 63.4\,\text{mm}^2$.
  - Reference: https://www.ozdisan.com/p/Ferrite-Cores-440/cosmo-cf139t2513c-632618
- **PCB Footprint:** `Custom_Magnetics:CurrentTransformer_CF139T2513C_30x30mm` (`30 × 30 mm` reserved area; Primary Pins `1, 2`: `2.0 mm` drill / `4.4 mm` pad; Secondary Pins `3, 4`: `1.0 mm` drill / `2.4 mm` pad).

### 3.2 Winding Specification (`1 : 50`, `6.875 mH`)
- **Primary (`1 T`, Pins 1–2):** Single pass of thick insulated primary conductor (or `1.5–1.8 mm` solid Cu jumper wire) straight through the center window from `Q2` Source (Pin `1`, dot) to `GND_PRI` (Pin `2`).
- **Secondary (`50 T`, Pins 3–4):** `50` evenly distributed turns of **`0.25–0.35 mm` Grade-2 enamelled Cu wire** around the toroid circumference (start = Pin `3` dot, finish = Pin `4` `GND_PRI`).
- **Nominal Secondary Inductance:** $L_s = A_L \cdot N_s^2 = 2750\,\text{nH} \times 50^2 = \mathbf{6.875\,\text{mH}}$.
- **Sensing & Reset Network:**
  - Burden resistor `R5`: **`4.53 Ω, 0.5 W, 1%`** → nominal peak primary current limit $I_{\text{pk}} = \frac{1.00\,\text{V} \times 50}{4.53\,\Omega} = \mathbf{11.04\,\text{A}}$ (`0.10 W` worst-case dissipation).
  - Reset resistor `R26`: **`4.7 kΩ`** across secondary (`V_reset ≈ 7.1 V` nominal; full reset in `< 1.5 µs` at `65 kHz`).
  - Rectifier `D7`: `SS14` (`40 V, 1 A` Schottky); Reset Zener clamp: `D8` (`BZT52C15`, `15 V`) + `D9` (`1N4148W` blocking diode); RC filter: `R10 = 470 Ω`, `C16 = 220 pF` C0G.
  - Peak flux swing at `65 kHz`, `D = 0.45`: $\Delta B \approx 3.3\,\text{mT}$ (`< 1%` of $B_{\text{sat}}$, zero saturation risk).

