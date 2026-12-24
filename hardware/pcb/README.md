# rŵan carrier PCB, v0.5.15

A round Ø62 mm, 2-layer, 1.6 mm FR4 board. The Seeed XIAO nRF52840 Sense plugs into two socket strips in the centre. The Adafruit 16-LED NeoPixel ring sits above it on supports, with at least 8 mm between the board and the underside of the ring.

The XIAO, the ring, the battery and the charge input each plug in with a JST-PH lead. The XIAO's own USB-C port stays free.

**Angles** on this board and in this file are measured clockwise from 12 o'clock, seen from the top. 0° is the BATTERY socket, and the XIAO's USB-C points to 90°. The screw-hole angles are printed on the top silkscreen, and the support-slot angles on the bottom silkscreen.

| File | What it is |
|---|---|
| `kicad/rwan.kicad_pro/.kicad_sch/.kicad_pcb` | KiCad project (saved in KiCad 7 format; KiCad 8/9 open and upgrade it) |
| `rwan-pcb-gerbers.zip` | Gerbers + Excellon drills (PTH and NPTH), ready for JLCPCB |
| `rwan-schematic.pdf` | Schematic |
| `BOM.csv` | Parts list (resistors, C1, C2, D1 and the MOSFETs are SMD; the connectors, SW1 and the XIAO sockets are through-hole) |
| `jlcpcb/` | JLCPCB assembly files: BOM with LCSC part numbers, and the placement (CPL) file. Every part is fitted, including SW1 and the XIAO sockets. Check the SOT-23, D1, C1 and SW1 rotations in JLCPCB's preview before ordering |
| `rwan-pcb-model.step` | 3D STEP model of the board with all parts mounted (KiCad library models, an approximate SW1, and Seeed's XIAO model; the LED ring is not included) |
| `kicad/3d/` | 3D models used by the board file through `${KIPRJMOD}`: the approximate SW1, and Seeed's XIAO nRF52840 STEP (shown on J1, its underside 5.5 mm above the board: about 3.0 mm of low-profile socket plus 2.5 mm of male-header spacer). The socket strips are drawn squashed to about 3 mm tall to match low-profile strips. |


## Placement

- **XIAO and ring centred** on the board. The IMU sits 4.8 mm off-axis. The per-revolution mean removal cancels the constant offset this adds;
- **Ring outline** is on the silkscreen (Ø31.75 / Ø44.45 mm). It has gaps where the support slots cut through. You can turn the ring on its supports until they land between its solder pads;
- **Antenna end** (270°): no copper pour, tracks or vias. The 255° M3 hole is about 17 mm from the antenna. An unplated hole is fine there, but a metal screw slightly detunes it. If the BLE range looks short, try a nylon screw;
- **The board is one piece.** Its two halves join through the centre under the XIAO, where it is about 29 mm wide. VBAT runs under the XIAO's USB end on the bottom layer, and along the top edge of J1 from Q3 to Q1. The SW1 gate line (PWR_G) runs between the socket pins on the top layer, and SW1's OFF line runs between them on the bottom layer, to R6 just left of R4.

## Connectors (JST-PH 2.0mm)

| Ref | Silkscreen | Pin 1 | Pin 2 | Pin 3 | Where / plug direction |
|---|---|---|---|---|---|
| BT1 | BATTERY | + | − | | 0°, at the ring edge; the plug points out over the top wire slot |
| J7 | CHARGE | +5 V | GND | | 180°, at the ring edge; the plug points out over the bottom wire slot |
| J6 | XIAO BAT | + (to XIAO BAT+) | − (to XIAO BAT−) | | About 205°, under the ring; the plug points towards 270° (9 o'clock) |
| J3 | RING | DIN | GND | VCC | About 60°, above the USB-C; the plug points to the board edge (90° direction) |

All three 2-pin sockets look the same. Pin 1 is the square pad, and "+" and "−" are printed beside the pins, outside the housing, so they stay visible once the sockets are fitted.

**Plugging the CHARGE pigtail into BATTERY or XIAO BAT puts 5 V on the LiPo line**, so check the label every time. 

**LiPo polarity:** check that the battery's red wire lands on BT1's "+" pin.

## Pin Assignments

| XIAO pin | Net | Use |
|---|---|---|
| D0 (P0.02) | RING_EN | Ring power: HIGH = on, LOW or floating = off |
| D1 (P0.03) | DIN_MCU → R2 330 Ω → J3 pin 1 | NeoPixel ring data |
| 5V | XIAO_5V ← D1 ← J7 | Charge input (feeds the XIAO's charger) |
| GND | GND | Via the socket |
| BAT+ / BAT− (underside pads) | J6 | Your soldered JST-PH lead |
| D2–D10, 3V3 | not connected | Free |

## Power Path

`battery → BT1 → Q3 (on while SW1 is ON) → VBAT → J6 (XIAO BAT) and Q1 → ring`

`SW1 (middle = common; ON towards the "ON" mark, the end nearer 180°): ON = Q3 gate to GND, OFF = Q3 gate to BATTERY + through R6 10k`

`USB-C pigtail → J7 CHARGE → D1 (or link) → XIAO 5V pin → XIAO charger → XIAO BAT → J6 → VBAT`

- **Charging needs SW1 on**, because Q3 then connects the battery. With SW1 off, Q3's internal diode still lets the XIAO's charger top the battery up slowly to about 3.5 V, but it does not charge it fully. The battery never powers anything while SW1 is off;
- **Keep D1 fitted** if the pigtail and the XIAO's own USB-C may ever be plugged in at the same time. Without it, the two 5 V sources are tied directly together;
- **The pigtail:** a 2-wire USB-C pigtail only gets 5 V from a USB-C-to-C charger if it has the 5.1 kΩ CC resistors built in. Otherwise it only works with a USB-A-to-C cable;
- **Ring switch:** Q1 AO3401A (P-MOSFET, high side, SOT-23) with an R1 100k gate pull-up. Q2 2N7002 (SOT-23) pulls Q1's gate low through R5 10k when D0 is HIGH. C2 2.2 µF slows Q1's turn-on to about 10 ms, so C1's inrush peaks at about 0.65 A; R1 turns the ring off slowly, in about 0.3 s. R3 100k holds D0 low during boot and sleep. C1 220 µF sits just below the USB-C, at 107°, r = 26.5 mm;
- **Main power switch:** Q3 AO3401A (P-MOSFET, SOT-23) between BATTERY + and VBAT, with an R4 1M gate pull-up (about 4 µA while SW1 is on). SW1 ON pulls the gate to GND; OFF ties it to BATTERY + through R6 10k, so Q3 stays firmly off. R6 also limits the current to about 0.4 mA if the switch briefly joins both ends as it slides.

## Check

1. **Print the top view 1:1.** Check the XIAO and socket strips, the ring, the support slots against your supports, and the M3 holes against your enclosure;
2. **Plugs:**
- Each plug sticks out about 5 mm from its socket;
- BATTERY and CHARGE land over their wire slots;
- J3's plug points to the edge just above the USB-C;
- J6's lead has to loop back up to the XIAO's underside pads;
3. **Slide switch:** Adafruit 805 (2.54 mm pitch). Check with a meter which lever position joins the middle pin to the pin at the "ON" end; that position is ON. If it is the other way round, it only changes which end means ON. It sits at 210° and slides along the circumference; ON is the end nearer the CHARGE socket.

No hardware test has been done; this is a draft for review.

## Key Dimensions

| Feature | Angle | Radius |
|---|---|---|
| Wire slot (5 mm wide, R2.5 end) | 0° and 180° | round-end centre 28 mm |
| Support slot (10 mm wide, R5 end) | 130° and 310° | round-end centre 20.5 mm (inner edge 15.5 mm) |
| M3 hole (Ø3.2, Ø7 copper-free) | 30°, 158°, 255° | 26.5 mm |
| C1 (Ø6.3) | 107° | 26.5 mm |
| SW1 (centre pin) | 210°, along the circumference | 25.5 mm |