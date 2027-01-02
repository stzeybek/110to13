# Change Log — `forward_110v_13v8_16a`

## Rev 2.2 (2026-12-31) — Schematic Wire Geometry & Final Presentation Cleanup (Pre-PCB Review Gate)

- **Zero Collinear Wire Overlaps & Zero Body Crossings:** Fixed rotated 2-pin symbol endpoint orientation (`angle=270` vs `90`) on `F1`, `R1`, `R2`, `C10`, `R10`, `R23`, `R18`, `C26`, `R17`, `C22`/`R24`, `J5`, `J7`, and `R19` so every wire terminates strictly at its true pin endpoint (`0` collinear overlaps, `0` pin-to-pin body crossings, down from `11` overlaps in Rev 2.1).
- **100% Netlist-Verified Parity:** Regenerated XML netlist and compared every numbered component pin against the preserved Rev. 2.2 baseline — `0` electrical diffs, preserving topology, values, footprints, `J4/J5` & `J6/J7` external VIPer22 module interfaces, `Q3/Q4` repeatable soft-start, and default-disabled `J3` RUN jumper.
- **Horizontal Readable Text & Zero Visual Overlaps (Full-Resolution Verified):** Corrected rotated-symbol property angles (`angle + prop_ang = 0° mod 360°`) and text justification so all component references and values render horizontally with zero text-to-text, text-to-symbol, or text-to-wire overlaps (specifically resolved `R7`, `C14`, `TP1`/`TP2`/`TP10`/`TP14`, `U1`, `U2`, `R10`, `R18`, `R23`, `C26`, `U8`, `D4`, `D6`, `D11`, and `C10`). Segmented the red dashed isolation barrier line cleanly around `T1`, `C10`, and `U7`.
- **Consistent Global Ground Symbols & Clean Library Sync:** Replaced remaining local `GND_PRI` net labels (`J4:2`, `J5:2`, `J6:2`) with uniform global IEC ground power symbols (`Custom_Magnetics:GND_PRI` 3-bar primary ground and `Custom_Magnetics:GND_SEC` open-triangle secondary ground); verified official `Reference_Voltage:TL431DBZ` (`1=K, 2=REF, 3=A`) and resolved `Regulator_Controller:UC3845_DIP8` property-block merge so KiCad 10 ERC reports **`0` Errors, `0` Warnings**.
- **Awaiting Schematic Approval:** PCB placement reorganization and single-sided routing intentionally held until Rev. 2.2 schematic is approved.

## Rev 2.1 (2026-12-31) — Schematic Connectivity Repair & External VIPer22 Module Interfaces

- Repaired all confirmed connectivity faults (`COMP`/`GND_PRI` merge, `Q3` collector, `C14` same-net short, `U7` C/E short, `R17` disconnect, `C26` break).
- Implemented TI UC2845 Fig. 7-12 soft-start (`SS` net) + `Q4` (`MMBT3904`) repeatable reset + default-disabled `J3` RUN jumper (`R11 = 4.7 kΩ` pull-up).
- Removed integrated VIPer22 flyback and added two off-board `54 × 34 mm` external 15 V / 100 mA module interfaces (`J4/J5` general, `J6/J7` floating ref `PRI_HI`) plus optional `DNP` RC snubbers (`R24/C22`, `R25/C23`).

## Rev 2.0 (2026-12-30) — Single-Sided Manual-Etch Engineering Prototype Revision

- **Backup Preserved:** Committed Rev 1.0 to git (`aae1c7a`) and copied full snapshot to `backups/rev1_0/`.
- **Standard KiCad 10 Libraries:** Replaced custom symbols for all standard components with official KiCad 10 library symbols (`Device`, `Regulator_Controller:UC3845_DIP8`, `Driver_FET:IR2113`, `Regulator_Switching:VIPer22ADIP-E`, `Regulator_Linear:L7815`, `Isolator:PC817`, `Reference_Voltage:TL431DBZ`, `Transistor_FET:IRF540N`, `Transistor_BJT:Q_PNP_BEC`, `power:PWR_FLAG`). Retained `Custom_Magnetics.kicad_sym` strictly for `T1`, `L1`, and `T2`.
- **Verified Pinout Fix (`STTH5R06D`):** Confirmed STMicro `TO-220AC` pinout (`1=K/Tab`, `2=A`) matching official `Device:D` (`1=K`, `2=A`).
- **Primary MOSFETs & TVS:** Switched `Q1`/`Q2` to **`IRFP250N`** (`200 V / 75 mΩ`, `IRFP4332PbF` compatible) in horizontal tab-down `TO-247-3_Horizontal_TabDown`, recalculated losses (`4.27 W` ea @ `77 V`), and changed `D1` to `1.5KE160A` (documenting `200 V` surge margin risk).
- **VIPer22A Dual-Output Aux Supply:** Removed `LNK306PN` and `B1515S-2WR3`; implemented `VIPer22A` flyback with `CS234090U6378-00` (`100:36:36`, `~760 µH`) + `2× L7815CV` generating `+15V_PRI` and `+15V_FLOAT` (referenced to `PRI_HI`, no bootstrap), with `J4` independent test disconnect header.
- **Reduced-Protection Prototype:** Removed `LM339N`, UVLO/OVP/OTP/hiccup circuits, and independent secondary OVP; retained `F1`, `D1`, `D2/D3`, `UC2845` cycle-by-cycle CS + filter, soft-start (`MMBT3906` SOT-23), and manual disable (`J3`).
- **Single-Sided PCB Layout (`220 × 155 mm`):** Mounted all SMDs (`1206`, `SOT-23`, `SOD-123`) on `B.Cu`, placed `Q1/Q2/D4` horizontal tab-down TO-247 and `D2/D3` horizontal tab-down TO-220, routed `B.Cu` tracks with `F.Cu` physical wire jumpers (`1.0 mm` drill / `2.6 mm` pad vias), preserved `8.0 mm` isolation moat (`0` copper crossings), and verified `0` courtyard overlaps.

## Rev 1.0 (2026-12-30) — Initial 2-Layer Full-Protection Design (Archived in `backups/rev1_0/`)
- Initial full-protection schematic (`UC2845N`, `IR2113PBF`, `IRFP4332PbF`, `LNK306PN`, `B1515S-2WR3`, `LM339N`, independent OVP) and preliminary `215 × 150 mm` placement.
