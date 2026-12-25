**Deutsch** | [English](README.en.md)

# Mechanik – Etikettiermaschine

Entwurf in **SolidCraft**. Die Arbeitskopie liegt auf dem Laptop unter `Documents\Etikettiermaschine`.

| Datei | Inhalt |
|---|---|
| `Etikettiermaschine.sc` | SolidCraft-Modell mit allen Features (öffnen und weiterbearbeiten) |
| `Etikettiermaschine.step` | dasselbe als STEP für andere CAD-Programme |
| `Etikettiermaschine.glb` | 3D-Ansicht mit Farben (z. B. im Windows-3D-Viewer oder auf gltf-viewer.donmccurdy.com) |
| `bilder/` | Ansichten der Baugruppen |

**Koordinaten:** Der Nullpunkt liegt in der Mitte der Grundplatte, die Plattenoberkante bei z = 3 mm. +x zeigt nach rechts, +y nach hinten, die Bedienseite ist vorn (−y). Die Drehtellermitte liegt bei (120, −49).

**Farben im Modell:** orange = 3D-Druckteile (PETG), grau = Edelstahl/Alu, schwarz = Motoren und Gummi, blau = Servos und Sensoren, hellblau = Polycarbonat.

## Baugruppen

| Baugruppe | Bild | Stand |
|---|---|---|
| Gesamt mit Teilabdeckung | `gesamt_offen.png`, `lichtschranke.png` | Entwurf |
| Drehteller (Lager, Riemen, Motor unter der Platte) | `drehteller.png` | Entwurf |
| Zentrierung ø 45–120 mm (Steuerring, Feder, Servo) | `zentrierung.png`, `zentrierung_bereich.png` | Entwurf |
| Etikettenkopf (Spendekante, Walzen, Spaltsensor) | `etikettenkopf.png`, `etikettenkopf_oben.png` | Entwurf |
| Bahn (Abwickler, Tänzer, Aufwickler) | `bahnverlauf_oben.png`, `bahn_3d.png` | Entwurf |
| Oberer Kopf (Datumstempel, Faltarm, Stegführung) | `oberer_kopf.png`, `falter_seite.png` | Entwurf |
| Säulen Z1/Z2 (2040, MGN12, T8×2, Motoren unten) | `saeulen.png` | Entwurf |
| Bedienpult (eingelassen, Display 8° geneigt, Not-Halt hinten links) | `bedienpult.png` | Entwurf |
| Lichtschranke 3 Strahlen in L-Form | `lichtschranke_oben.png` | Entwurf |
| Unterbau (4 Drucksegmente) | `unterbau.png` | Rohentwurf, Details folgen |

Jede Baugruppe ist in SolidCraft auf Durchdringungen geprüft.

## Offen

- Unterbau: Verschraubung, Lüftung, Anschlüsse hinten, Halter für Platine und Netzteil
- Prüfung mit den kleineren Gläsern (250/125/90 g), sobald die Stanzdateien vorliegen. Die untere Kopfplatte des Etikettenkopfs reicht frühestens bis etwa 26 mm über den Glasboden.
- Neigung der Spendekante für konische Deep-Gläser
- Konstruktionsdetails: Bohrungen, Schrauben, Lagersitze; hohe Abdeckwände für den 256-mm-Drucker teilen
