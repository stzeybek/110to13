# Change Log — `forward_110v_13v8_16a`

## Rev 1.0 (2026-12-30) — Initial Engineering Design, Single-Sheet Schematic & Preliminary Placement

### Baseline & Reference Inspection
- Recorded baseline git commits (`"before start to 110to13"`) without modifying the reference project (`flyback_72v_24v_3a`).
- Audited `flyback_72v_24v_3a` (`UC3845N`, `TL431`, `PC817`, `ETD44`, single-sided layout, `SCHEMATIC_REVIEW.md`, `ENGINEERING_REPORT_REV3.md`) and adapted applicable best practices (Kelvin current sensing, `1 kΩ` TL431 minimum bias, explicit `8 mm` isolation moat, test-point coverage, clean schematic organization) while recalculating every power, magnetic, control, and compensation component for the `220.8 W` two-switch forward topology.

### Key Architectural & Component Decisions (Rev 1.0)
- **Power Stage:** Two-switch forward (`2× IRFP4332PbF` TO-247AC + `2× STTH5R06D` TO-220AC lossless reset diodes), `COSMO CF139EE4220` ungapped transformer (`24T:12T`, $L_m = 3.28\,\text{mH}$, $\Delta B = 82.9\,\text{mT}$), `PANJIT MBR60200PT_T0_00001` TO-247AD dual Schottky, `ETD44` gapped `45 µH / 28T` output inductor (`3 × 1.2 mm` copper, `232 mT` @ `25 A` fault).
- **Input & Output Filtering:** Added `2 × 2.2 µF / 250 V` MKP film bus capacitors (`C3, C4`) alongside `2 × 220 µF / 250 V` snap-ins (`C1, C2`) to handle `3.95 A_rms` primary ripple; upgraded output bank to `3 × 1000 µF / 35 V` low-ESR (`EEU-FR1V102`) + MLCC bypass (`~26 mVpp` ripple vs `100 mVpp` limit).
- **High-Side Gate Drive & Aux Supply:** Replaced fragile half-bridge bootstrap with dedicated isolated `15 V → 15 V 2 W` floating supply (`U3` `B1515S-2WR3`) powering `IR2113PBF` `VB–VS`; added independent `LNK306PN` 700 V buck auxiliary supply (`+15V_AUX`) so control & protection stay alive across `77–137 VDC` and during hiccup/fault states.
- **Protection Suite:** Added `6.3 A / 250 VDC` ceramic fuse (`F1`), `1.5KE180A` surge + reverse-polarity crowbar (`D1`), `LM339N` quad comparator (`U7`: Input UVLO `70 V`, Input OVP `145 V`, OTP `90 °C` via `J3` NTC, Sustained Short-Circuit Hiccup), and independent secondary `16.2 V` OVP (`U8` `TL431` + `U9` `VO617A-3`) + `1.5KE18A` TVS (`D5`).
- **Verification Fixes Applied During Rev 1.0 Build:**
  - Resolved initial ERC net collisions (`C11` decoupling orientation, `TP1/TP4` positions, `U3` floating return wire) to achieve **`0` ERC Errors, `0` ERC Warnings**.
  - Caught & fixed two subtle netlist bugs during XML netlist audit (`U7` comparator open-collector bus tie to `/FAULT_N` and `LNK306PN` AN-37 source-referenced feedback divider).
  - Expanded preliminary PCB from `200 × 140 mm` to `215 × 150 mm` and refined placement to achieve **`0` courtyard overlaps** across all `111` placed footprints (`107` components + `4× M3` mounting holes).
