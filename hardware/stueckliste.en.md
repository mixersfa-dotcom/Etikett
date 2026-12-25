[Deutsch](stueckliste.md) | **English**

# Bill of materials Rev C – labelling machine

Prices are rough estimates (as of Dec 2026, single units) for planning only. Rev C aligns the BOM with the SolidCraft model (`Documents\Etikettiermaschine\Etikettiermaschine.sc`).

## Electronics

| Item | Qty | Part | Note | approx. € |
|---|---|---|---|---|
| 1 | 1 | ESP32-S3-DevKitC-1 **v1.1, N16R8** (not "N16R8V") | RGB LED on GPIO38 | 12 |
| 2 | 1 | Waveshare 3.5″ Capacitive Touch LCD (SKU 29318) | same as filler, tilted 8° in the console | 30 |
| 3 | 1 | Rotary encoder EC11 with push button + knob ø 28 | | 3 |
| 4 | 2 | Push buttons 22 mm green / red, IP65 | start / stop | 10 |
| 4a | 1 | **Emergency-stop mushroom button 30 mm, 16 mm mounting, 1 NC positive opening (IEC 60947-5-5), latching** + yellow backing plate | hardware chain, rear left next to the display | 15 |
| 4c | 1 | Microswitch "stamp down" (Omron SS-5) | | 2 |
| 4d | 3 pairs | **Through-beam light barrier M12, 10–30 V DC, PNP, light-on**, emitter + receiver, range ≥ 0.5 m, + 6× M12 cables 4-pin | 3 beams in L-shape in front of and to the right of the turntable | 75 |
| 4e | 1 | Deflection mirror 15 × 190 mm (glass mirror or polished stainless sheet) in a printed 45° holder | corner post front right | 8 |
| 5 | 1 | Foot switch + GX12 plug/socket 2-pin | | 12 |
| 6 | 1 | Power supply Mean Well GST120A24-R7B (24 V / 5 A, 4-pin KYCON) | | 40 |
| 7 | 1 | Panel socket KYCON KPJX-4S | | 4 |
| 8 | 1 | Flat rocker switch, 2-pole, 10 A, at the rear | same as filler | 4 |
| 9 | 4 | TMC2209 stepstick (BTT V1.3 or FYSETC) + heatsink | UART mode, check PDN bridge | 26 |
| 9a | 1 | Fan 40 mm, 24 V | driver cooling | 5 |
| 10 | 2 | NEMA17 42×40, 1.5 A | M1 feed (on the head), M2 turntable (below the plate) | 24 |
| 11 | 2 | NEMA17 42×48, 2 A | M3 Z1, M4 Z2 (below the plate) | 28 |
| 11a | 1 | **Gear motor JGB37-520, 24 V, approx. 10 rpm** + motor bracket JGB37 + flange coupling 6 mm (D shaft) + 100 nF at the terminals | M5 rewinder, below the plate | 16 |
| 12 | 2 | DS3218 servo 20 kg | S1 centring, S3 fold arm | 30 |
| 13 | 1 | MG996R servo | S2 head retraction | 8 |
| 14 | 1 | MG90S servo | S4 strip guide | 5 |
| 15 | 1 | VL53L1X module **Pololu 3415** (not GY-53L1X) | jar detection | 15 |
| 15a | 1 | AS5600 module + diametric magnet 6×2.5 mm | encoder on a centring roller | 4 |
| 16 | 1 | SFH 4545 IR LED + SFH 309 FA phototransistor | gap sensor | 2 |
| 17 | 1 | DRV5055A1QLPG Hall + magnet 5×3 mm N52 | dancer | 3 |
| 18 | 2 | Microswitch with roller (Omron SS-5GL) | limit switches Z1/Z2 | 6 |
| 19 | 1 | Buzzer 5 V | | 1 |
| 19a | – | Motor and sensor cables (shielded for the gap sensor), cable chain 10×15 for the Z1 head | motors below the plate: short runs to the electronics compartment | 20 |
| 20 | 1 | Control PCB (JLCPCB, SMD assembled) | follows after review | 40 |

**Parts on the PCB (excerpt, complete with the KiCad BOM):**

| Ref | Part |
|---|---|
| U1 | TPS54560B-Q1 + 10 µH/7 A + SS54 |
| U2 | LMR36520 (65 V) + 10 µH + ceramic |
| U6 | Brake chopper: TLV3011, IRLR2905, 10 Ω/10 W power resistor on the heat sink plate |
| U7a–c | **3× PC817 (light barrier, outputs in series) + 4.7 kΩ 1206 + 1N4148 each** |
| Q9a–c | 3× DMP3098L + BSS138 (individual emitter test) |
| Q5/Q6 | BSS138 (emergency-stop OR, EN U1) |
| Q7/Q8 | **AOD4184A (rewind motor) + 1 kΩ gate, BSS138 (STOP_HW), SS14 freewheel** |
| U3 | AMS1117-3.3 |
| U4 | MCP23017-E/SO |
| U5 | 74AHCT125 |
| Q1 | SUD50P06-15 |
| D1 | SMBJ24A |
| D2 | SMAJ7.0A |
| D3 | SS34 |
| D4 | BZT52C15 |
| D5 | BAT54S |
| D6 | PESD5V0S1BL |
| F1 | Fuse holder 5×20 + 6.3 A T |
| C | 1000 µF/50 V, 4× 100 µF/50 V, 4× 470 µF/10 V, ceramic X7R |
| J | 4× stepstick socket, 4× JST-XH4 motor, 1× JST-XH2 rewind motor, 4× servo 3-pin, JST-XH4 light barrier, sensors JST-XH |

## Mechanics – purchased parts

| Item | Qty | Part | Note | approx. € |
|---|---|---|---|---|
| 30 | 1 | Base plate stainless steel 1.4301, 3 mm, 450 × 350 mm, laser-cut | cut-outs: control console 125×130, emergency stop 34×32, shafts/lead screws ø 16–22 | 60 |
| 31 | 2 | **Aluminium profile 2040, 320 mm** (columns Z1/Z2) + brackets | | 15 |
| 32 | 2 | Linear rail MGN12, 250 mm, with carriage MGN12H | | 30 |
| 33 | 2 | **Trapezoidal lead screw T8×2, 330 mm** + brass nut | self-locking | 20 |
| 33a | 2 | Coupling 5 → 8 mm, ø 20 × 25 | motor below the plate → lead screw | 6 |
| 33b | 2 | Ball bearing 608ZZ | upper lead-screw bearing in the head piece | 2 |
| 33c | 2 | **Axial fixed bearing** on the plate, e.g. flange bearing KFL08 with set collars | takes the axial force (stamp spring 40 N) so it does not go into the motor bearing | 8 |
| 35 | 1 | Turntable ø 110 mm aluminium, rubber pad 2 mm, bearings 2× 6001-2RS + shaft 12 mm | | 20 |
| 36 | 1 | GT2 closed belt (approx. 200 mm) + pulley 20 T / 60 T | turntable, below the plate | 8 |
| 37 | 3 | Centring rollers ø 20 mm with ball bearing 625ZZ | | 6 |
| 37a | 1 | Tension spring for the control ring (approx. 20 mm, light) | holding force of the centring | 2 |
| 37b | 6 | Shafts/pins ø 6–8 mm (pivots, guide pins) | stainless steel | 8 |
| 38 | 1 | Rubber roller ø 25 × 138 mm | feed | 20 |
| 39 | 1 | Foam roller ø 30 × 138 mm | pressing the front label | 10 |
| 39a | 1 | Foam roller ø 18 × 34 mm | fold roller | 3 |
| 39b | 2 | Guide rod ø 8 mm + 2 compression springs | sprung contact of the head | 6 |
| 41 | 2 | Felt discs (unwinder brake, rewinder slip clutch) | | 4 |
| 43 | 1 | Peel plate stainless steel 1 mm, 138 mm high, bent | sharp tear-off edge | 20 |
| 45 | 1 | Self-inking date stamp, small (e.g. Trodat Printy 4810 / 4820) | print width ≤ 30 mm, fits in ø 39 mm | 20 |
| 46a | 1 | Compression spring approx. 40 N, 25 mm travel | stamp holder | 3 |
| 47 | 1 | **Polycarbonate 3 mm, approx. 240 × 130 mm** | roof of the partial cover | 10 |
| 48 | – | Screws, threaded inserts M3/M4, bearings 625/608, spacers, rubber feet | | 25 |

## Mechanics – 3D-printed parts (PETG)

| Assembly | Parts |
|---|---|
| Label head | Upper head plate, lower head plate, head back, Z1 carriage, gap sensor fork, head deflection roller, liner deflection roller, pinch roller, guide wheel |
| Columns | 2× head piece with lead-screw bearing, 2× nut holder, 2× limit switch holder |
| Upper head | Z2 carriage, boom, fold cross-member, fold arm carrier, fold arm, stamp sleeve, strip guide flag |
| Centring | 3× centring arm, control ring with lug, servo lever, coupling rod, 3× guide roller |
| Web | Roll plate, core adapter 76 mm, dancer arm, rewind plate, driver |
| Controls | Console insert with display wedge (8°), electronics housing, emergency-stop insert + housing |
| Safety | 3× light barrier posts (emitter, mirror, receiver) with sensor holders, partial cover: rear wall, left wall, right wall, intermediate wall, head side part (tall walls in two parts for the 256 mm printer) |
| Base | 4 corner segments 225 × 175 × 90 mm (details to follow) |

**Total:** roughly €900 without 3D printing and tools.
