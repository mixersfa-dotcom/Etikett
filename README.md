**Deutsch** | [English](README.en.md)

# Etikettiermaschine (Etikett)

Halbautomatische Etikettiermaschine für Honiggläser, passend zum [Honigabfüller](https://github.com/mixersfa-dotcom/Honigabfueller).
Sie bringt ein T-förmiges Etikett **mit Gewährverschluss** an: Frontetikett, Steg über den Deckel und runder Deckelteil. Anschließend stempelt sie das MHD mit einem handelsüblichen **automatischen Datumstempel** in das Feld auf dem Deckel.

Status: **Konzept** – Mechanik als SolidCraft-Entwurf ([mechanik/](mechanik/)), Schaltplan und Stückliste Rev C (extern geprüft). Platine und Firmware folgen.

## Eckdaten

| | |
|---|---|
| Glas | steht aufrecht auf einem Drehteller, ø 45–90 mm, Höhe bis 130 mm (90 g … 500 g, DIB / Neutral / Deep) |
| Etikett | T-Form mit Gewährverschluss, eine Stanzung pro Glasgröße, **auf Rolle** (Papier matt, kein Thermopapier) |
| Etikettenmaße | Länge in Laufrichtung 50–180 mm, Höhe inkl. Steg und Kreis 60–140 mm, Bahnbreite bis 150 mm, Deckelkreis ø 20–65 mm |
| Rolle | Kern 76 mm, Außendurchmesser bis 250 mm, außen gewickelt, Etikett quer (Frontteil in Laufrichtung, Steg seitlich) |
| MHD | selbstfärbender Datumstempel, wird von oben in das Deckelfeld gedrückt; Datum stellt man am Stempel ein |
| Start | Fußtaster oder automatisch, wenn ein Glas erkannt wird (im Menü wählbar) |
| Bedienung | wie beim Abfüller: Waveshare 3,5″ Touch, Drehgeber, grüne und rote Taste, Glasmenü, OTA über die Windows-App |
| Versorgung | 24 V / 5 A (Tischnetzteil) |

Erstes Referenzetikett (500 g, Schwarmgold-Stanzung): Frontteil 105,7 × 42,9 mm, Steg 18,8 × 42,9 mm, Deckelkreis ø 39,3 mm, Gesamthöhe 122,6 mm.

## Aufbau

```
            Z2-Kopf (Spindel): Faltbürste (Servo), Stegführung (Servo), Datumstempel
                 │
   Rolle ──Tänzer──► Spendekante ──► Glas auf Drehteller ◄── 3-Rollen-Zentrierung (Servo + Feder)
   (Bremse)        │  Spaltsensor      │
   Trägerband ◄────┘  Vorschubwalze    └── Drehteller: Schrittmotor, GT2 1:3
   Aufwickler (Rutschkupplung)
            Z1-Etikettenkopf (Spindel), radial federnd mit Führungsrolle am Glas, Rückzug per Servo
```

* **Drehteller und Zentrierung**: Das Glas steht mittig auf einem gummierten Drehteller. Drei Rollen fahren konzentrisch wie eine Irisblende zu und werden von einer Feder geschlossen, ein Servo öffnet sie. Dadurch liegt die Glasmitte immer auf der Drehachse, egal wie groß das Glas ist. Die Rollen sitzen unten, zwischen 3 und 13 mm Höhe, also unter dem Etikett.
* **Etikettenkopf (Z1)**: Er trägt die Spendekante (150 mm hoch, damit Steg und Kreis mit abgelöst werden), den Spaltsensor, die Vorschubwalze und die Andruckbürste. Die Höhe stellt ein Schrittmotor mit selbsthemmender Spindel T8×2 pro Glastyp ein. Zum Glas hin ist der Kopf federnd gelagert: Eine Führungsrolle läuft am Glas mit, sodass jeder Durchmesser ohne Verstellen passt. Ein Servo zieht den Kopf beim Einsetzen des Glases zurück.
* **Oberer Kopf (Z2)**: Er fährt per selbsthemmender Spindel T8×2 auf Deckelhöhe und trägt:
  * eine **Stegführung**: Eine weiche Fahne hält Steg und Kreis senkrecht, solange sie frei stehen.
  * eine **Faltbürste**: Ein Schwenkarm mit Schaumrolle legt den Steg über die Deckelkante und rollt den Kreis auf den Deckel.
  * den **Datumstempel**: Er ist gefedert gelagert, und Z2 drückt ihn mit begrenzter Kraft auf.
* **Etikettenbahn**: Die Vorratsrolle hat eine Filzbremse. Ein Tänzerarm mit Hallsensor überwacht die Bahnspannung und das Rollenende. Der Aufwickler wird vom Vorschubmotor über eine Rutschkupplung angetrieben.

## Ablauf eines Glases

1. Das Glas wird eingesetzt. Der Sensor erkennt es, oder der Fußtaster startet. Die Zentrierung schließt, und Z1 steht auf der Etikettenhöhe. Z2 bleibt oben, bis gewickelt ist, sonst stoßen Steg und Kreis gegen den Kopf.
2. Der Etikettenkopf legt an. Teller und Vorschub laufen synchron: Die Umfangsgeschwindigkeit ergibt sich aus dem Glasdurchmesser im Menü und wird über den Spaltsensor nachgeführt. Das Frontetikett wird angerollt, Steg und Kreis stehen frei nach oben und werden von der Fahne geführt.
3. Z2 fährt auf Deckelhöhe. Der Teller dreht weiter, bis der Steg genau unter der Faltbürste steht. Die Position ist bekannt, weil die Etikettenlänge per Spaltsensor gelernt wird.
4. Die Faltbürste legt den Steg über die Kante und rollt den Kreis auf den Deckel.
5. Z2 senkt den Stempel ab, stempelt das MHD und fährt wieder hoch.
6. Der Kopf fährt zurück, die Zentrierung öffnet, und der Zähler läuft hoch. Das Glas kann entnommen werden.

## Glasmenü

Wie beim Abfüller gibt es eine Matrix aus Gewichtsklasse und Typ (DIB / Neutral / Deep). Pro Glas wird gespeichert:

* Durchmesser
* Etikettenhöhe (Z1)
* Deckelhöhe (Z2)
* Startversatz
* Neigung der Spendekante (für konische Deep-Gläser)
* Faltwinkel
* Stempelhub

Neue Gläser sind mit „!“ markiert, bis sie eingelernt sind. Die Etikettenlänge lernt der Spaltsensor selbst.

## Plan

1. ✅ **Stückliste und Schaltplan** Rev C, extern geprüft → `hardware/`
2. ✅ Mechanikentwurf in SolidCraft mit Kollisionsprüfung (offen: Unterbau-Details, kleine Gläser)
3. Firmware (ESP32-S3, PlatformIO, LVGL, FreeRTOS): Achsen, Ablauf, Glasmenü, OTA – mit gemeinsamen Teilen aus dem Abfüller
4. Windows-App: um ein Gerät „Etikettierer“ erweitern (Update, Glasdaten sichern)
5. Steuerplatine (KiCad, JLCPCB-Bestückung)
6. Aufbau, Einlernen mit den echten Stanzungen (stehen noch aus: 250 / 125 / 90 g)

## Hinweise

* Konische Deep-Gläser: Ein gerades Etikett läuft auf einem Kegel spiralig. Die Neigung der Spendekante gleicht nur kleine Abweichungen aus. Für stark konische Gläser braucht es eine bogenförmige Stanzung.
* Not-Halt (Pilz) und Abdeckungsschalter wirken in Hardware. Die Achsen werden stromlos, die Servospannung wird abgeschaltet.
