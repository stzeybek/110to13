# Schematic-to-PCB Parity & Targeted Placement Comparison

## 1. Schematic-to-PCB Parity
- **Authoritative Schematic Components:** `85`
- **Synchronized PCB Footprints:** `89` (`85` schematic + `4` intentional mounting holes: `H1, H2, H3, H4`)
- **Missing Footprints:** `0` | **Footprint/Value Mismatches:** `0`
- **Numbered Pin-to-Net Parity:** **`196 / 196` pins match (`0` mismatches)**
- **Footprint & DNP Corrections:** `C15, C17, C20` upgraded to `Capacitor_THT:CP_Radial_D5.0mm_P2.50mm` (`0.51 mm` annular ring, `0.68 mm` clearance); `C22, C23, R24, R25` synced with `DNP=True`, `ExcludeFromBOM=True`, `ExcludeFromPos=True`.
- **Preserved Manual Tracks:** `8` preserved (`/+110V_RAW` 2 segs, `GND_PRI` 4 segs, `/PRI_HI` 2 segs widened to `4.00 mm` for the `Q1:3 -> D2:1` power branch).

## 2. Before vs. After Pad-to-Pad Distances (Targeted Correction)

| Critical Connection | Before (mm) | After (mm) | Change |
|---|---:|---:|---:|
| Primary HF cap C3 -> Q1 Drain (`C3:1` -> `Q1:2`) | 60.88 | 22.24 | -38.64 mm (-63%) |
| Primary HF cap C3 -> D3 Cathode (`C3:1` -> `D3:1`) | 82.46 | 46.52 | -35.94 mm (-44%) |
| Primary HF cap C3 -> D2 Anode (`C3:2` -> `D2:2`) | 61.36 | 53.86 | -7.51 mm (-12%) |
| Primary HF cap C4 -> CT Return (`C4:2` -> `T2:2`) | 48.35 | 27.12 | -21.23 mm (-44%) |
| Primary HF cap C4 -> Q1 Drain (`C4:1` -> `Q1:2`) | 71.58 | 47.75 | -23.83 mm (-33%) |
| CT Primary (`Q2:3 S` -> `T2:1`) | 52.01 | 23.06 | -28.95 mm (-56%) |
| CT Return -> D2 Anode (`T2:2` -> `D2:2`) | 57.95 | 26.91 | -31.05 mm (-54%) |
| CT Secondary -> Rectifier (`T2:3` -> `D7:2`) | 9.71 | 10.44 | +0.73 mm (+8%) |
| CT Burden (`D7:1` -> `R5:1`) | 15.44 | 9.86 | -5.57 mm (-36%) |
| High-side gate drive (`U2:7 HO` -> `R1:2`) | 12.01 | 15.93 | +3.92 mm (+33%) |
| High-side gate return (`U2:5 VS` -> `Q1:3 S`) | 23.75 | 22.03 | -1.72 mm (-7%) |
| Low-side gate drive (`U2:1 LO` -> `R2:2`) | 12.02 | 16.12 | +4.09 mm (+34%) |
| Low-side return ref (`U2:2 COM` -> `Q2:3 S`) | 36.75 | 45.16 | +8.41 mm (+23%) |
| Floating decouple (`U2:6 VB` -> `C21:1`) | 6.15 | 6.15 | +0.00 mm (+0%) |
| Low-side decouple (`U2:3 VCC` -> `C18:1`) | 6.19 | 6.19 | +0.00 mm (+0%) |
| PS2 Floating Out -> U2 VB (`PS2:13` -> `U2:6`) | 95.82 | 85.03 | -10.79 mm (-11%) |
| Sec Winding -> Rectifier (`T1:3` -> `D4:1`) | 25.08 | 21.47 | -3.61 mm (-14%) |
| Sec Rectifier -> Inductor (`D4:2 K` -> `L1:1`) | 30.06 | 25.61 | -4.45 mm (-15%) |
| Sec Freewheel Return (`D4:3` -> `T1:5`) | 43.34 | 40.29 | -3.05 mm (-7%) |
| Inductor -> Output Cap C5 (`L1:3` -> `C5:1`) | 19.45 | 16.98 | -2.47 mm (-13%) |
| Output Cap C7 -> Output Term (`C7:1` -> `J2:1`) | 22.36 | 18.97 | -3.39 mm (-15%) |
