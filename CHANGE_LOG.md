# Change Log — `forward_110v_13v8_16a`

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
