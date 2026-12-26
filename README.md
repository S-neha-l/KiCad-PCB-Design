# STM32F103C8T6 USB-C Dev Board : KiCad PCB Design

A compact 2-layer PCB (55 × 35 mm) built around the STM32F103C8T6 (LQFP-48),
powered via USB Type-C 5V, regulated to 3.3V, with SWD programming, an 8 MHz
HSE crystal, reset/boot circuitry, status LEDs and an I2C breakout header.

Designed in **KiCad 10.0.9**.

**Status:** Design files, BOM/CPL, Gerbers/drill files, and ERC/DRC reports
are complete and included. ERC and DRC both report 0 errors/warnings as of
the latest run (26 Dec 2026). This reflects a clean KiCad-level check, not
independent fabricator or mechanical verification, see Section 3 for what
is still an estimate v/s confirmed.

---

## 1. Component Selection Reasoning

### Voltage Regulator : AP2112K-3.3 (U2)
Chosen over AMS1117-3.3 because it is a modern LDO in a small SOT-23-5
package, has a lower dropout voltage and is rated for 600 mA, above the
300–500 mA requirement with headroom for the MCU, LEDs, and I2C peripherals
on the header. Input (C7, 1 µF) and output (C8, 1 µF) ceramic capacitors
follow the AP2112 datasheet's recommended values (1 µF, X7R/X5R dielectric).

Regulator thermal dissipation was not independently calculated for this
board's expected load current; as a rule of thumb, `P ≈ (VIN − VOUT) ×
IOUT`, so at 5V→3.3V this is roughly 1.7W per amp of load. At the low
current draws expected here (MCU + a couple of LEDs + I2C peripheral), this
is not expected to be a problem, but it hasn't been measured on hardware.

### Crystal Load Capacitor Calculation (Y1, 8 MHz HSE, C9/C10 = 27 pF)
The standard formula for crystal load capacitance is:

```
CL = (C1 × C2) / (C1 + C2) + Cstray
```

With C9 = C10 = 27 pF:

```
CL = (27 × 27) / (27 + 27) + Cstray ≈ 13.5 pF + Cstray
```

The selected crystal (ECS-80-20-5PX-TR) specifies a 20 pF nominal load
capacitance. For the 27 pF capacitors to hit that target, total stray
capacitance (MCU pin capacitance + PCB trace/pad parasitics) would need to
be ≈6.5 pF, which is a plausible but unconfirmed figure for short SMD
traces. **This is a first-order estimate, not a verified match against the
crystal's full datasheet**, the crystal's specified ESR (60Ω) and
oscillator startup margin on the STM32F103's HSE pins have not been
separately checked. If frequency accuracy or reliable startup is critical,
re-derive CL from the crystal's exact datasheet and confirm against
ST's oscillator design guidelines before fabrication.

### Protection Parts
- **F1 (500 mA PTC fuse, Littelfuse 1206L050/15YR)** on VBUS : provides
  overcurrent protection (500 mA hold / 1 A trip / 15 V max rating).
- **R1, R2 (5.1 kΩ)** : USB-C CC1/CC2 pull-downs to GND, so the board
  presents as a USB 2.0 sink/UFP device to a host or charger.
- **R6 (1.5 kΩ)** : USB D+ pull-up to 3.3V, for full-speed USB 2.0 device
  detection on PA11/PA12.
- **No TVS diode is populated.** The PTC fuse protects against sustained
  overcurrent but does **not** clamp fast ESD/transient events during
  connector insertion. This was a deliberate scope trade-off for a
  prototype/bench board; adding a VBUS TVS would be the recommended next
  step for a more robust revision.

### MCU Pin Assignments
- **NRST (pin 7)** → SW1 (RESET button); pulled to GND to reset.
- **BOOT0 (pin 44)** → SW2 (BOOT0 button), with R4 (10 kΩ) pull-down to GND
  so BOOT0 defaults low (boot from Flash); the button pulls it high to
  select system-memory bootloader mode.
- **PD0/PD1 (pins 5/6)** → HSE 8 MHz crystal Y1, with C9/C10 as load caps.
- **PA11/PA12** → USB D-/D+, routed to the USB-C receptacle.
- **PA13/PA14** → SWDIO/SWCLK, broken out to the 4-pin SWD header J1
  (3V3, GND, SWDIO, SWCLK).
- **PB6/PB7** → I2C1 SCL/SDA, broken out to J3 with R9/R10 (4.7 kΩ)
  pull-ups to 3.3V.
- **PC13** → User LED (D2) through R8 (1 kΩ), connected via a `USER_LED`
  net label (confirmed in the PCB netlist, the label on the PC13 pad and
  the label on the LED circuit share the same net name, so they are
  electrically the same net even though no wire is drawn directly between
  them on the schematic sheet).
- All VDD pins (24, 36, 48) and VSS pins (23, 35, 47) are tied to
  3.3V/GND, each with its own local 100 nF decoupling cap (C1, C2, C3).
  VDDA/VSSA (pins 9/8) get a dedicated 4.7 µF bulk cap (C4) plus the
  shared 100 nF/10 nF network (C11, C6) for ADC noise filtering.
- VBAT (pin 1) is tied to 3.3V, appropriate for a board with no separate
  coin-cell backup supply.

---

## 2. Layout & Routing Decisions

### Trace Widths
Power and signal nets are differentiated, though not with hard fixed
bands, actual widths observed in the PCB file:

| Net | Widths used | Notes |
|---|---|---|
| +3.3V / +5V | 0.2 – 0.5 mm | Wider (0.3–0.5mm) on the main supply runs near the regulator and USB input; narrows to the 0.2mm minimum on short stub connections |
| GND | 0.2 – 0.4 mm (plus full bottom-layer pour) | Most of the GND return path is via the copper pour, not traces; track widths here are mainly short stub connections |
| Signal (SWD, I2C, crystal) | 0.2 mm | Held at the standard minimum, adequate for low-current digital signals |
| USB D+/D- | 0.2 – 0.25 mm | Kept consistent between the pair |

**Note:** these are the actual widths present in the file, not a
clean min/max design rule, no formal net-class width rules beyond the
board's global minimum appear to have been explicitly set up in this
project.

### Ground Return Paths
A continuous GND copper pour is placed on the bottom layer (B.Cu),
connected to all GND pads directly beneath the board. This gives signals a
short return path without needing a second poured layer. No stitching vias
were used, since there is no top-layer GND pour to tie back to the bottom
pour, this is consistent with how the board is currently laid out, not a
gap.

### Crystal Placement
Y1 is placed immediately adjacent to the MCU's PD0/PD1 pins, with C9/C10
placed on either side of the crystal body, keeping load-cap-to-GND return
paths short.

### USB Differential Routing
D+/D- traces from the USB-C receptacle (J2) to PA12/PA11 are routed with 
matching trace widths as a coupled pair. Length matching was confirmed 
using KiCad's Net Inspector:

/USB_D+   Track Length: 13.0289 mm
/USB_D-   Track Length: 13.0561 mm
Skew: 0.0272 mm

This skew is well within acceptable tolerance for USB 2.0 full-speed 
signaling. Differential impedance (trace width/spacing v/s the board's 
actual dielectric/copper stack-up) has not been separately calculated,
length matching alone does not guarantee a controlled impedance, so 
that remains an open item if higher-speed signaling is ever needed, but 
is not a concern for standard USB 2.0 FS operation.

Differential impedance was estimated using KiCad's PCB Calculator 
(coupled microstrip model, W=0.2mm, S=0.2mm, T=0.035mm, εr=4.5), giving 
Zdiff ≈ 116Ω; noticeably above the standard 90Ω ±10% USB 2.0 target. 
(Note: this used an assumed substrate height of 0.2mm) As it stands, 
trace width/spacing have not been tuned to hit a controlled 90Ω differential 
target.

---

## 3. Verification & Trade-offs

### ERC Results
(see `Documentation/ERC.rpt`)

### DRC Results
(see `Documentation/DRC.rpt`)

**Ignored checks noted in the DRC report** (not evaluated as part of the
"0 violations" result): missing courtyard definitions, track endpoints not
centered on vias, tuning-profile track geometries, footprint/symbol filter
mismatches, and footprint-component-type mismatches. A clean DRC result
should be read alongside this list, not as proof that every possible rule
was checked.

### Fabricator (PCBPower) Rule Alignment
**Not independently verified.** PCBPower's exact design-rule minimums
(minimum trace/space, drill size, annular ring, copper-to-edge clearance)
have not been checked against this layout against their actual published
rule sheet. Before fabrication, pull PCBPower's current design rules from
their site and confirm this board's 0.2 mm minimum trace width and board
edge clearances meet them.

### Assumptions & Known Trade-offs
- Crystal load capacitance (Section 1) is a first-order estimate assuming
  ~6.5 pF of stray capacitance; not confirmed against the crystal's full
  datasheet or STM32 oscillator design guidelines.
- No TVS diode for ESD/transient protection : PTC fuse only.
- USB D+/D- length-matching is confirmed via Net Inspector (0.0272 mm skew
  ,see Section 2). Differential impedance was estimated at ≈116Ω using
  KiCad's PCB Calculator, above the 90Ω USB 2.0 target, this used an assumed
  substrate height and should be re-verified against the actual board stackup;
  trace geometry has not been tuned for controlled impedance.
- No stitching vias, since only the bottom layer carries a GND pour.
- The USB-C connector's custom footprint has not been checked against the
  HRO manufacturer's mechanical drawing (pad/slot geometry).
- This design has not yet been re-opened and re-verified (ERC/DRC/footprint
  resolution) in a fresh KiCad 10 install outside the original authoring
  environment; recommended as a final check before fabrication, since the
  project references a custom USB-C footprint library that must be present
  for the project to resolve cleanly (see note in `KiCad_Project/README.txt`).
- Gerbers and drill files have not been independently opened and inspected
  in a separate Gerber viewer; their presence confirms they were exported,
  not that they are fabrication-correct.

---

## 4. Manufacturing

`Manufacturing/` contains Gerbers (F.Cu, B.Cu, F.Mask, B.Mask,
F.Silkscreen, B.Silkscreen, Edge.Cuts) and drill files (PTH, NPTH) for a
2-layer board, 55 × 35 mm, 2× M2 mounting holes.

`BOM_CPL/` contains the Bill of Materials (with MPNs) and the Component
Placement List for assembly.

---

Revision: v1.0
Design tool: KiCad 10
MCU: STM32F103C8T6
PCB: Two-layer, 55 × 35 mm
