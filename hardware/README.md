# rŵan carrier PCB, v0.5.6 (20 Dec 2026)

A round Ø62 mm, 2-layer, 1.6 mm FR4 board. The Seeed XIAO nRF52840 Sense plugs into two socket
strips in the centre. The Adafruit 16-LED NeoPixel ring sits above it on supports, with at least
8 mm between the board and the underside of the ring. The XIAO, the ring, the battery and the
charge input each plug in with a JST-PH lead. The XIAO's own USB-C port stays free.

**Angles** on this board and in this file are measured clockwise from 12 o'clock, seen from the
top. 0° is the BATTERY socket, and the XIAO's USB-C points to 90°. The screw-hole angles are printed on the top silkscreen, and the
support-slot angles on the bottom silkscreen.

Changes in v0.5.6 (from v0.5.5):
- Q2 is now a 2N7002 in SOT-23, like Q1 and Q3, instead of the 2N7000 in TO-92. It works the same,
  stands about 1.1 mm tall instead of about 5 mm, and sits in the same spot next to R1 and R3.
- Back silkscreen now reads "rŵan v0.5.6". Nothing else moved.

Changes in v0.5.5 (from v0.5.4):
- **Full ring brightness is now possible.** SW1 no longer carries the battery current. A new
  P-MOSFET **Q3** (AO3401A, SOT-23, the same part as Q1) sits in the battery + line, next to BATTERY.
  SW1 only switches Q3's gate: ON pulls the gate to GND (Q3 on), and **R4** 100k holds Q3 off
  otherwise. The battery current, up to about 1 A with the ring at full white, goes BATTERY → Q3 →
  Q1 on short, wide tracks.
- SW1 is the Adafruit 805 breadboard-friendly SPDT slide switch (The Pi Hut). Its pin 1 is unused,
  pin 2 (middle) goes to Q3's gate, and pin 3 (the "ON" end) goes to GND.
- SW1's 3D model is a simple approximate block (8.6 × 3.6 × 3.6 mm body, lever on top), stored in
  `kicad/3d/`. Check the real switch before using its height in the enclosure.
- Back silkscreen now reads "rŵan v0.5.5". SW1, the outline, the slots, the holes and every other part
  are where they were in v0.5.4.

Changes in v0.5.4 (from v0.5.3):
- Back silkscreen: "rŵan v0.5.4" and the dŵr ŵ logo (9 mm tall, behind the antenna end, where there is no copper).
- XIAO BAT (J6) now opens towards 270° (9 o'clock).
- SW1 moved counter-clockwise along the rim, from 225° to 210° (still r = 25.5 mm, along the circumference), to keep clear of J6's plug.

Changes in v0.5.3 (from v0.5.2):
- R1, R2 and R3 now lie flat: mini 0204 resistors (about Ø1.8 × 3.6 mm), holes 5.08 mm apart.
  Standard 1/4 W (0207) resistors do not fit.
- BT1 moved 0.3 mm towards 270° to make room for R1 (its plug still sits over the 0° wire slot).
- The M3 footprints now use a 5.7 mm head outline (pan/button head). The Ø7 copper-free area is unchanged.

Changes in v0.5.2 (from v0.5.1):
- Screw #2 moved from 150° to 158°, which leaves about 5.8 mm of board between the hole and the 130° slot.
- C1 moved to 107°, r = 26.5 mm, which leaves about 2.2 mm between its body and the slot.

Changes in v0.5.1 (from v0.5):
- Support slots turned 15° counter-clockwise, to 130° and 310°, with the round ends moved out to r = 20.5 mm.
- C1 moved to about 110°, just below the USB-C. The 120° screw moved to 150°.
- SW1 now runs along the circumference, as agreed (v0.5 had it along the radius by mistake).

Changes in v0.5 (from v0.4):
- **Ø62 mm outline**, with four cut-outs:
  - Two **wire slots**, 5 mm wide, at 0° and 180°. Each has an R2.5 round end centred at r = 28 mm
    and runs out through the edge.
  - Two **support slots** for the ring supports, 10 mm wide, at 130° and 310° (exactly 180°
    apart). Each has a round end centred at r = 20.5 mm and runs out through the edge.
- **Three M3 holes** (Ø3.2 mm, unplated) at r = 26.5 mm, at **30°, 158° and 255°**. Each has a
  Ø7 mm copper-free area for a pan head or standoff. They sit outside the ring, so you can reach
  the screws with the ring fitted.
- **New CHARGE socket J7** (JST-PH 2-pin) at 180°, for a USB-C power pigtail.
  - It feeds the XIAO's 5V pin through **D1** (1N5817), which goes to the XIAO's own charger.
  - D1 is optional. If you leave it out, solder a wire link across its two holes.
- **BATTERY (BT1)** moved to 0°.
  - BATTERY and CHARGE both sit at the ring's outer edge and open outwards. Each plug lies over
    its wire slot.
- **SW1** sits at 225° (centre at r = 25.5 mm) and runs along the circumference. Its lever is just outside the ring.
- (v0.5–v0.5.2 had upright resistors; v0.5.3 lays them flat.)
- Pins are unchanged: D0 = RING_EN, D1 = DIN.

| File | What it is |
|---|---|
| `kicad/rwan.kicad_pro/.kicad_sch/.kicad_pcb` | KiCad project (saved in KiCad 7 format; KiCad 8/9 open and upgrade it) |
| `rwan-pcb-v0.5.6-gerbers.zip` | Gerbers + Excellon drills (PTH and NPTH), ready for JLCPCB |
| `rwan-schematic.pdf` | Schematic |
| `BOM.csv` | Parts list (all through-hole except Q1, Q2 and Q3) |
| `rwan-pcb-v0.5.6.step` | 3D STEP model of the board with all parts mounted (KiCad library models, an approximate SW1, and Seeed's XIAO model; the LED ring is not included) |
| `kicad/3d/` | 3D models used by the board file through `${KIPRJMOD}`: the approximate SW1, and Seeed's XIAO nRF52840 STEP (shown on J1, its underside 5.5 mm above the board: about 3.0 mm of low-profile socket plus 2.5 mm of male-header spacer). The socket strips are drawn squashed to about 3 mm tall to match low-profile strips. |
| `renders/` | Top view, bottom view (mirrored), back silkscreen, 3D views from the STEP (`rwan-pcb-3d-*.png`), and the earlier outline sketch (the renders are the up-to-date reference) |

## Placement

- **XIAO and ring centred** on the board. The IMU sits 4.8 mm off-axis. The per-revolution mean
  removal cancels the constant offset this adds.
- **Ring outline** is on the silkscreen (Ø31.75 / Ø44.45 mm). It has gaps where the support slots
  cut through. You can turn the ring on its supports until they land between its solder pads.
- **Antenna end** (270°): no copper pour, tracks or vias. The 255° M3 hole is about 17 mm from the
  antenna. An unplated hole is fine there, but a metal screw slightly detunes it. If the BLE range
  looks short, try a nylon screw.
- **The board is one piece.** Its two halves join through the centre under the XIAO, where it is
  about 29 mm wide. VBAT runs under the XIAO's USB end on the bottom layer, and along the top edge of J1
  from Q3 to Q1. The SW1 gate line (PWR_G) runs between the socket pins on the top layer.

## Connectors (all JST-PH 2.0 mm, side entry)

| Ref | Silkscreen | Pin 1 | Pin 2 | Pin 3 | Where / plug direction |
|---|---|---|---|---|---|
| BT1 | BATTERY | + | − | | 0°, at the ring edge; the plug points out over the top wire slot |
| J7 | CHARGE | +5 V | GND | | 180°, at the ring edge; the plug points out over the bottom wire slot |
| J6 | XIAO BAT | + (to XIAO BAT+) | − (to XIAO BAT−) | | About 205°, under the ring; the plug points towards 270° (9 o'clock) |
| J3 | RING | DIN | GND | VCC | About 60°, above the USB-C; the plug points to the board edge (90° direction) |

All three 2-pin sockets look the same. Pin 1 is the square pad, and "+" is printed next to it on
each one. **Plugging the CHARGE pigtail into BATTERY or XIAO BAT puts 5 V on the LiPo line**, so
check the label every time. **LiPo polarity:** check that the battery's red wire lands on BT1's "+"
pin.

## Pin assignments

| XIAO pin | Net | Use |
|---|---|---|
| D0 (P0.02) | RING_EN | Ring power: HIGH = on, LOW or floating = off |
| D1 (P0.03) | DIN_MCU → R2 330 Ω → J3 pin 1 | NeoPixel ring data |
| 5V | XIAO_5V ← D1 ← J7 | Charge input (feeds the XIAO's charger) |
| GND | GND | Via the socket |
| BAT+ / BAT− (underside pads) | J6 | Your soldered JST-PH lead |
| D2–D10, 3V3 | not connected | Free |

## Power path

`battery → BT1 → Q3 (on while SW1 is ON) → VBAT → J6 (XIAO BAT) and Q1 → ring`

`SW1 (middle = common; ON towards the "ON" mark, the end nearer 180°): ON = Q3 gate to GND`

`USB-C pigtail → J7 CHARGE → D1 (or link) → XIAO 5V pin → XIAO charger → XIAO BAT → J6 → VBAT`

- **Charging needs SW1 on**, because Q3 then connects the battery. With SW1 off, Q3's internal
  diode still lets the XIAO's charger top the battery up slowly to about 3.5 V, but it does not
  charge it fully. The battery never powers anything while SW1 is off.
- **Keep D1 fitted** if the pigtail and the XIAO's own USB-C may ever be plugged in at the same
  time. Without it, the two 5 V sources are tied directly together.
- **The pigtail:** a 2-wire USB-C pigtail only gets 5 V from a USB-C-to-C charger if it has the
  5.1 kΩ CC resistors built in. Otherwise it only works with a USB-A-to-C cable.
- **Ring switch:** Q1 AO3401A (P-MOSFET, high side, SOT-23) with an R1 100k gate pull-up. Q2
  2N7002 (SOT-23) pulls Q1's gate low when D0 is HIGH. R3 100k holds D0 low during boot and sleep.
  C1 220 µF sits just below the USB-C, at 107°, r = 26.5 mm.
- **Main power switch:** Q3 AO3401A (P-MOSFET, SOT-23) between BATTERY + and VBAT, with an R4
  100k gate pull-up. SW1 ON pulls the gate to GND.

## Firmware notes for v0.6

- Before RING_EN (D0) goes LOW, drive D1 (DIN) LOW. Otherwise the ring is back-powered through DIN.
- Before System OFF, set D0 LOW (or as an input; R3 then holds it low).
- No brightness cap is needed for SW1 any more, since it only switches a gate. At full white the
  ring draws about 1 A, which the battery, Q3, Q1 and the tracks can supply.

## Check before ordering

1. **Print the top view 1:1.** Check the XIAO and socket strips, the ring, the support slots
   against your supports, and the M3 holes against your enclosure.
2. **Height under the ring (≥ 8 mm):**
   - The USB-C plug overmold is the tallest, about 8–10 mm.
   - C1 must be ≤ 7 mm tall (for example 6.3 × 5.4 mm).
   - Q1, Q2 and Q3 (SOT-23) are about 1.1 mm. The flat resistors are about 2 mm.
   - The JST sockets and plugs are about 5 mm.
3. **Plugs:**
   - Each plug sticks out about 5 mm from its socket.
   - BATTERY and CHARGE land over their wire slots.
   - J3's plug points to the edge just above the USB-C.
   - J6's lead has to loop back up to the XIAO's underside pads.
4. **Slide switch:** Adafruit 805 (2.54 mm pitch). Check with a meter which lever position joins the
   middle pin to the pin at the "ON" end; that position is ON. If it is the other way round, it only
   changes which end means ON. It sits at 210° and slides along the circumference; ON is the end nearer the CHARGE socket.
5. **Run DRC in your KiCad.** Here: 0 errors, 0 unconnected pads, and the schematic and board nets
   match. The remaining warnings are silkscreen overlaps (mostly the ring outline crossing other
   silkscreen). The "library not in table" messages come from my setup, not the board.
6. **JLCPCB:** upload the zip. Use 2 layers, 1.6 mm, HASL or ENIG. The slots are in the outline
   (Edge.Cuts), so no separate milling layer is needed.

No hardware test has been done; this is a draft for review.

## Key dimensions (v0.5.6)

| Feature | Angle | r |
|---|---|---|
| Wire slot (5 mm wide, R2.5 end) | 0° and 180° | round-end centre 28 mm |
| Support slot (10 mm wide, R5 end) | 130° and 310° | round-end centre 20.5 mm (inner edge 15.5 mm) |
| M3 hole (Ø3.2, Ø7 copper-free) | 30°, 158°, 255° | 26.5 mm |
| C1 (Ø6.3) | 107° | 26.5 mm |
| SW1 (centre pin) | 210°, along the circumference | 25.5 mm |
