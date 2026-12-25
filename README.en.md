[Deutsch](README.md) | **English**

# Labelling machine (Etikett)

Semi-automatic labelling machine for honey jars, matching the [honey filler](https://github.com/mixersfa-dotcom/Honigabfueller/blob/main/README.en.md).
It applies a T-shaped label **with tamper-evident seal**: front label, strip over the lid and round lid part. Afterwards it stamps the best-before date (MHD) into the field on the lid with a standard **self-inking date stamp**.

Status: **concept** – mechanics as a SolidCraft design ([mechanik/](mechanik/README.en.md)), schematic and bill of materials Rev C (externally reviewed). PCB and firmware will follow.

## Key data

| | |
|---|---|
| Jar | stands upright on a turntable, ø 45–90 mm, height up to 130 mm (90 g … 500 g, DIB / Neutral / Deep) |
| Label | T-shape with tamper-evident seal, one die-cut per jar size, **on a roll** (matt paper, no thermal paper) |
| Label dimensions | length in feed direction 50–180 mm, height incl. strip and circle 60–140 mm, web width up to 150 mm, lid circle ø 20–65 mm |
| Roll | core 76 mm, outer diameter up to 250 mm, wound outside, label across (front part in feed direction, strip to the side) |
| Best-before date | self-inking date stamp, pressed from above into the lid field; the date is set on the stamp |
| Start | foot switch or automatically when a jar is detected (selectable in the menu) |
| Operation | as on the filler: Waveshare 3.5″ touch, rotary encoder, green and red button, jar menu, OTA via the Windows app |
| Supply | 24 V / 5 A (desktop power supply) |

First reference label (500 g, Schwarmgold die-cut): front part 105.7 × 42.9 mm, strip 18.8 × 42.9 mm, lid circle ø 39.3 mm, total height 122.6 mm.

## Design

```
            Z2 head (lead screw): fold brush (servo), strip guide (servo), date stamp
                 │
   Roll ──dancer──► Peel edge ──► Jar on turntable ◄── 3-roller centring (servo + spring)
   (brake)        │  gap sensor      │
   Liner ◄────────┘  feed roller     └── Turntable: stepper motor, GT2 1:3
   Rewinder (slip clutch)
            Z1 label head (lead screw), radially sprung with guide roller on the jar, retracted by servo
```

* **Turntable and centring**: the jar stands centred on a rubberised turntable. Three rollers close concentrically like an iris diaphragm and are closed by a spring; a servo opens them. This keeps the jar centre on the axis of rotation whatever the jar size. The rollers sit low, between 3 and 13 mm height, i.e. below the label.
* **Label head (Z1)**: it carries the peel edge (150 mm high so that strip and circle are peeled off too), the gap sensor, the feed roller and the pressure brush. A stepper motor with self-locking T8×2 lead screw sets the height per jar type. Towards the jar the head is spring-mounted: a guide roller runs along the jar, so every diameter fits without adjustment. A servo pulls the head back while the jar is inserted.
* **Upper head (Z2)**: it moves to lid height via a self-locking T8×2 lead screw and carries:
  * a **strip guide**: a soft flag holds strip and circle upright while they stand free.
  * a **fold brush**: a swivel arm with a foam roller lays the strip over the lid edge and rolls the circle onto the lid.
  * the **date stamp**: it is spring-mounted, and Z2 presses it down with limited force.
* **Label web**: the supply roll has a felt brake. A dancer arm with Hall sensor monitors web tension and the end of the roll. The rewinder is driven by the feed motor via a slip clutch.

## Sequence for one jar

1. The jar is inserted. The sensor detects it, or the foot switch starts. The centring closes and Z1 is at label height. Z2 stays up until the label is wrapped, otherwise strip and circle hit the head.
2. The label head applies. Turntable and feed run synchronously: the surface speed follows from the jar diameter in the menu and is corrected via the gap sensor. The front label is rolled on; strip and circle stand freely upwards and are guided by the flag.
3. Z2 moves to lid height. The turntable keeps turning until the strip is exactly below the fold brush. The position is known because the label length is learned via the gap sensor.
4. The fold brush lays the strip over the edge and rolls the circle onto the lid.
5. Z2 lowers the stamp, stamps the best-before date and moves up again.
6. The head retracts, the centring opens and the counter increments. The jar can be removed.

## Jar menu

As on the filler there is a matrix of weight class and type (DIB / Neutral / Deep). Stored per jar:

* Diameter
* Label height (Z1)
* Lid height (Z2)
* Start offset
* Tilt of the peel edge (for conical Deep jars)
* Fold angle
* Stamp stroke

New jars are marked with "!" until they are taught. The gap sensor learns the label length itself.

## Plan

1. ✅ **Bill of materials and schematic** Rev C, externally reviewed → `hardware/` ([schematic](hardware/schaltplan.en.md), [BOM](hardware/stueckliste.en.md))
2. ✅ Mechanical design in SolidCraft with collision check (open: base details, small jars)
3. Firmware (ESP32-S3, PlatformIO, LVGL, FreeRTOS): axes, sequence, jar menu, OTA – sharing parts with the filler; display texts German/English
4. Windows app: add a device "labeller" (update, back up jar data), German/English
5. Control PCB (KiCad, JLCPCB assembly)
6. Build, teaching with the real die-cuts (still pending: 250 / 125 / 90 g)

## Notes

* Conical Deep jars: a straight label runs in a spiral on a cone. Tilting the peel edge only compensates small deviations. Strongly conical jars need a curved die-cut.
* Emergency stop (mushroom button) and cover switch act in hardware. The axes are de-energised and the servo supply is switched off.
