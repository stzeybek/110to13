# Design Review Report — Schematic & Preliminary PCB Placement (Rev 1.0)

**Project:** `forward_110v_13v8_16a` (110 VDC $\rightarrow$ 13.8 VDC / 16 A Isolated Two-Switch Forward Converter)  
**Review Gate:** **Pre-Routing Engineering Review (Section 12, Step 8)** — *Routing has NOT been started yet, pending approval of schematic, placement, and PCB manufacturing constraints.*

---

## 1. Schematic Verification Summary

| Check | Result | Notes |
|---|---|---|
| KiCad 10 ERC (`ERC_REPORT.rpt`, `--severity-all`) | **0 Errors, 0 Warnings** | Clean single-sheet A2 landscape (`594 × 420 mm`) |
| Programmatic XML Netlist Connectivity Audit | **45/45 Nets Verified** | Caught & fixed two real pre-review netlist issues (`U7` comparator wire-OR bus & `LNK306PN` AN-37 feedback divider) |
| Symbol-to-Footprint Resolution Audit | **107/107 Components Resolved** | `0` missing footprints; 5 custom footprints created in `Custom_Magnetics.pretty/` |
| Primary-to-Secondary Isolation Integrity | **PASS** | `/GND_PRI` and `/GND_SEC` share ZERO copper nets; bridged only by `T1`, `C10` (Y1), `U6`, and `U9` |
| Schematic Organization (Section 9) | **PASS** | Single A2 sheet, 6 clearly framed functional sections, left-to-right power flow, visible dashed isolation barrier |

---

## 2. Verified Pinouts & Footprint Mapping

- **`Q1, Q2` (`IRFP4332PbF`, `TO-247-3_Vertical`):** `1 = Gate`, `2 = Drain (Live Metal Tab)`, `3 = Source` — matches schematic & datasheet.
- **`D2, D3` (`STTH5R06D`, `TO-220-2_Vertical`):** `1 = Anode`, `2 = Cathode (Live Metal Tab)` — matches schematic & datasheet.
- **`D4` (`PANJIT MBR60200PT_T0_00001`, `TO-247-3_Vertical`):** `1 = Anode 1 (Forward)`, `2 = Common Cathode (Live Tab = /SW_SEC)`, `3 = Anode 2 (Freewheel)` — matches schematic & datasheet.
- **`U1` (`UC2845N`, `DIP-8_W7.62mm`):** `1=COMP, 2=VFB, 3=ISENSE, 4=RT/CT, 5=GND, 6=OUT, 7=VCC, 8=VREF`.
- **`U2` (`IR2113PBF`, `DIP-14_W7.62mm`):** `1=LO, 2=COM, 3=VCC, 5=VS, 6=VB, 7=HO, 9=VDD, 10=HIN, 11=SD, 12=LIN, 13=VSS` (`4,8,14` omitted/NC).
- **`U3` (`B1515S-2WR3`, `Converter_B1515S_2WR3_SIP4`):** `1=-VIN, 2=+VIN, 3=-VOUT (VS), 4=+VOUT (VB)`.
- **`U5, U8` (`TL431ILPR`, `TO-92_Inline_Wide`):** `1=REF, 2=ANODE, 3=CATHODE` (TI LP flat-face pinout).
- **`U6, U9` (`VO617A-3`, `DIP-4_W7.62mm`):** `1=Anode, 2=Cathode, 3=Emitter, 4=Collector`.

---

## 3. Preliminary PCB Placement Review (`215.0 × 150.0 mm`)

- **Courtyard Overlap Audit (`DRC_PLACEMENT_CHECK.rpt`):** **`0` courtyard overlaps** across all `111` placed footprints (`107` components + `4× M3` corner mounting holes).
- **Power Flow & Switching Loops:**
  - **Primary Loop:** `C3/C4` (`2 × 2.2 µF` MKP) sit immediately beside `Q1`, `Q2`, `D2`, `D3`, `R5`, and `T1` primary pins (`X = 50..102 mm`), keeping the high-$di/dt$ switching & reset loops compact.
  - **Secondary Power-Flow Order:** Strict physical sequence `T1 Sec (X=141)` $\rightarrow$ `D4 (X=162, Y=14)` $\rightarrow$ `L1 (X=180, Y=48)` $\rightarrow$ `C5–C7 (X=152..184, Y=88)` $\rightarrow$ `J2 (X=204, Y=86)`.
  - **Control & Kelvin Sense:** `U1` (`UC2845N`) and `U2`/`U3` (`IR2113PBF` + `B1515S-2WR3`) sit cleanly below `Q1`/`Q2`/`R5`, with `R10`/`C16` right next to `U1:3` and `R1..R4` right next to `Q1`/`Q2`.
- **Thermal & Mechanical Alignment:**
  - **Top Edge Heatsink Rail:** `Q1` and `Q2` face OUTWARD TOP (`Y = 14 mm`) for a clean primary heatsink (mandatory sil-pads + insulating shoulder washers!).
  - **Dedicated Secondary Heatsink:** `D4` (`MBR60200PT`, `12–14 W`) sits on the secondary top edge (`X = 162, Y = 14 mm`) with unobstructed space for a `≤ 3.5 °C/W` extruded heatsink (isolated tab recommended, or heatsink tied to `/SW_SEC` with caution — **isolated mounting strongly recommended for EMI and safety!**).
  - **Electrolytic Lifetime:** `C1/C2` and `C5–C7` are positioned well away from `Q1`, `Q2`, `D4`, and `R5`.
  - **Isolation Moat:** `8.0 mm` copper keepout zone (`X = 122..130 mm`) across both `F.Cu` and `B.Cu`, crossed ONLY by `T1` (`30 mm`), `C10` (`10 mm`), `U6`, and `U9` (`7.62 mm`).

---

## 4. Items Requiring User Confirmation Before Routing (Approval Gate)

Please review `forward_110v_13v8_16a_schematic.pdf` and `forward_110v_13v8_16a_placement_preview.pdf` and confirm:

1. **PCB Stackup & Fabrication Process:**
   - **Recommended:** **2-layer FR-4, 2 oz (`70 µm`) copper**, fab-house manufactured (e.g., JLCPCB/PCBWay, `0.25 mm` min signal trace, `1.2–1.5 mm` primary HV clearance, heavy `F.Cu + B.Cu` paralleled pours + via stitching for `16 A` secondary bus).
   - *Alternative A:* 4-layer 2 oz (lower EMI, easier grounding, higher fab cost).
   - *Alternative B:* 2-layer 1 oz + solder-wick / copper wire busbar reinforcement on `/SEC_AC`, `/SW_SEC`, `/+13V8_OUT`, `/GND_SEC`.
2. **Board Outline (`215 × 150 mm`) & Heatsink Form Factor:** Confirm whether `215 × 150 mm` with top-edge heatsinks fits your enclosure, or if you want a different mechanical envelope.
3. **Input Reverse-Polarity Protection:** Confirm whether the rugged **`F1` (`6.3 A / 250 VDC` ceramic) + `D1` (`1.5KE180A` crowbar)** is acceptable, or if you prefer a non-destructive series MOSFET circuit.
4. **Fault Shutdown Mode:** Currently configured as **auto-retry hiccup** for sustained short-circuit and auto-recovery for UVLO/OVP/OTP. Confirm if you prefer **latched shutdown** (power-cycle reset) for Output OVP (`U8/U9`).

Once you approve these items, I will proceed to **Step 9–10**: full copper routing, Kelvin sensing, heavy `16 A` secondary pours, DRC verification, and Gerber/drill manufacturing package generation!
