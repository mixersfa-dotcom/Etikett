[Deutsch](README.md) | **English**

# Mechanics – labelling machine

Designed in **SolidCraft**. The working copy is on the laptop under `Documents\Etikettiermaschine`.

| File | Content |
|---|---|
| `Etikettiermaschine.sc` | SolidCraft model with all features (open and keep editing) |
| `Etikettiermaschine.step` | the same as STEP for other CAD programs |
| `Etikettiermaschine.glb` | 3D view with colours (e.g. in the Windows 3D Viewer or on gltf-viewer.donmccurdy.com) |
| `bilder/` | Views of the assemblies |

**Coordinates:** the origin is in the centre of the base plate, the top of the plate at z = 3 mm. +x points right, +y to the rear, the operating side is at the front (−y). The turntable centre is at (120, −49).

**Colours in the model:** orange = 3D-printed parts (PETG), grey = stainless steel/aluminium, black = motors and rubber, blue = servos and sensors, light blue = polycarbonate.

## Assemblies

| Assembly | Image | Status |
|---|---|---|
| Complete with partial cover | `gesamt_offen.png`, `lichtschranke.png` | Draft |
| Turntable (bearing, belt, motor below the plate) | `drehteller.png` | Draft |
| Centring ø 45–120 mm (control ring, spring, servo) | `zentrierung.png`, `zentrierung_bereich.png` | Draft |
| Label head (peel edge, rollers, gap sensor) | `etikettenkopf.png`, `etikettenkopf_oben.png` | Draft |
| Web (unwinder, dancer, rewinder) | `bahnverlauf_oben.png`, `bahn_3d.png` | Draft |
| Upper head (date stamp, fold arm, strip guide) | `oberer_kopf.png`, `falter_seite.png` | Draft |
| Columns Z1/Z2 (2040, MGN12, T8×2, motors at the bottom) | `saeulen.png` | Draft |
| Control panel (recessed, display tilted 8°, emergency stop rear left) | `bedienpult.png` | Draft |
| Light barrier with 3 beams in L-shape | `lichtschranke_oben.png` | Draft |
| Base (4 printed segments) | `unterbau.png` | Rough draft, details to follow |

Each assembly has been checked for interference in SolidCraft.

## Open

- Base: screw connections, ventilation, rear connectors, holders for PCB and power supply
- Check with the smaller jars (250/125/90 g) as soon as the die-cut files are available. The lower head plate of the label head reaches down to about 26 mm above the jar bottom at the lowest.
- Tilt of the peel edge for conical Deep jars
- Design details: holes, screws, bearing seats; split tall cover walls for the 256 mm printer
