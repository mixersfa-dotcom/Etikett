**Deutsch** | [English](stueckliste.en.md)

# Stückliste Rev C – Etikettiermaschine

Die Preise sind grobe Richtwerte (Stand Dez. 2026, Einzelstück) und dienen nur zur Planung. Rev C passt die Stückliste an das SolidCraft-Modell an (`Documents\Etikettiermaschine\Etikettiermaschine.sc`).

## Elektronik

| Pos | Anz | Bauteil | Bemerkung | ca. € |
|---|---|---|---|---|
| 1 | 1 | ESP32-S3-DevKitC-1 **v1.1, N16R8** (nicht „N16R8V“) | RGB-LED an GPIO38 | 12 |
| 2 | 1 | Waveshare 3,5″ Capacitive Touch LCD (SKU 29318) | wie Abfüller, im Pult um 8° geneigt | 30 |
| 3 | 1 | Drehgeber EC11 mit Taster + Knopf ø 28 | | 3 |
| 4 | 2 | Drucktaster 22 mm grün / rot, IP65 | Start / Stopp | 10 |
| 4a | 1 | **Not-Halt-Pilztaster 30 mm, Einbau 16 mm, 1 Öffner zwangsöffnend (IEC 60947-5-5), verrastend** + gelbes Hinterlegschild | Hardware-Kette, hinten links neben dem Display | 15 |
| 4c | 1 | Mikroschalter „Stempel unten“ (Omron SS-5) | | 2 |
| 4d | 3 Paar | **Einweg-Lichtschranke M12, 10–30 V DC, PNP, Hellschaltung**, Sender + Empfänger, Reichweite ≥ 0,5 m, + 6× M12-Anschlusskabel 4-pol. | 3 Strahlen in L-Form vor und rechts vom Teller | 75 |
| 4e | 1 | Umlenkspiegel 15 × 190 mm (Glasspiegel oder poliertes Edelstahlblech) im gedruckten 45°-Halter | Eckpfosten vorne rechts | 8 |
| 5 | 1 | Fußtaster + GX12-Stecker/Buchse 2-pol. | | 12 |
| 6 | 1 | Netzteil Mean Well GST120A24-R7B (24 V / 5 A, 4-pol. KYCON) | | 40 |
| 7 | 1 | Einbaubuchse KYCON KPJX-4S | | 4 |
| 8 | 1 | Wippschalter flach, 2-polig, 10 A, hinten | wie Abfüller | 4 |
| 9 | 4 | TMC2209-Stepstick (BTT V1.3 o. FYSETC) + Kühlkörper | UART-Modus, PDN-Brücke prüfen | 26 |
| 9a | 1 | Lüfter 40 mm, 24 V | Treiberkühlung | 5 |
| 10 | 2 | NEMA17 42×40, 1,5 A | M1 Vorschub (auf dem Kopf), M2 Teller (unter der Platte) | 24 |
| 11 | 2 | NEMA17 42×48, 2 A | M3 Z1, M4 Z2 (unter der Platte) | 28 |
| 11a | 1 | **Getriebemotor JGB37-520, 24 V, ca. 10 U/min** + Motorhalter JGB37 + Flanschkupplung 6 mm (D-Welle) + 100 nF an den Klemmen | M5 Aufwickler, unter der Platte | 16 |
| 12 | 2 | DS3218 Servo 20 kg | S1 Zentrierung, S3 Faltarm | 30 |
| 13 | 1 | MG996R Servo | S2 Kopf-Rückzug | 8 |
| 14 | 1 | MG90S Servo | S4 Stegführung | 5 |
| 15 | 1 | VL53L1X-Modul **Pololu 3415** (kein GY-53L1X) | Glaserkennung | 15 |
| 15a | 1 | AS5600-Modul + Diametral-Magnet 6×2,5 mm | Drehgeber an einer Zentrierrolle | 4 |
| 16 | 1 | SFH 4545 IR-LED + SFH 309 FA Fototransistor | Spaltsensor | 2 |
| 17 | 1 | DRV5055A1QLPG Hall + Magnet 5×3 mm N52 | Tänzer | 3 |
| 18 | 2 | Mikroschalter mit Rolle (Omron SS-5GL) | Endschalter Z1/Z2 | 6 |
| 19 | 1 | Summer 5 V | | 1 |
| 19a | – | Motor- und Sensorkabel (geschirmt für Spaltsensor), Schleppkette 10×15 für Z1-Kopf | Motoren unter der Platte: kurze Wege zum Elektronikraum | 20 |
| 20 | 1 | Steuerplatine (JLCPCB, SMD bestückt) | folgt nach Prüfung | 40 |

**Bauteile auf der Platine (Auszug, vollständig mit der KiCad-Stückliste):**

| Ref | Bauteil |
|---|---|
| U1 | TPS54560B-Q1 + 10 µH/7 A + SS54 |
| U2 | LMR36520 (65 V) + 10 µH + Keramik |
| U6 | Bremschopper: TLV3011, IRLR2905, 10 Ω/10 W Leistungswiderstand am Kühlblech |
| U7a–c | **3× PC817 (Lichtschranke, Ausgänge in Reihe) + je 4,7 kΩ 1206 + 1N4148** |
| Q9a–c | 3× DMP3098L + BSS138 (Sendertest einzeln) |
| Q5/Q6 | BSS138 (Not-Halt-ODER, EN U1) |
| Q7/Q8 | **AOD4184A (Aufwickelmotor) + 1 kΩ Gate, BSS138 (STOP_HW), SS14 Freilauf** |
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
| F1 | Sicherungshalter 5×20 + 6,3 A T |
| C | 1000 µF/50 V, 4× 100 µF/50 V, 4× 470 µF/10 V, Keramik X7R |
| J | 4× Stepstick-Sockel, 4× JST-XH4 Motor, 1× JST-XH2 Aufwickelmotor, 4× Servo 3-pol., JST-XH4 Lichtschranke, Sensoren JST-XH |

## Mechanik – Kaufteile

| Pos | Anz | Teil | Bemerkung | ca. € |
|---|---|---|---|---|
| 30 | 1 | Grundplatte Edelstahl 1.4301, 3 mm, 450 × 350 mm, gelasert | Ausschnitte: Bedienpult 125×130, Not-Halt 34×32, Wellen/Spindeln ø 16–22 | 60 |
| 31 | 2 | **Alu-Profil 2040, 320 mm** (Säulen Z1/Z2) + Winkel | | 15 |
| 32 | 2 | Linearschiene MGN12, 250 mm, mit Wagen MGN12H | | 30 |
| 33 | 2 | **Trapezspindel T8×2, 330 mm** + Messingmutter | selbsthemmend | 20 |
| 33a | 2 | Kupplung 5 → 8 mm, ø 20 × 25 | Motor unter der Platte → Spindel | 6 |
| 33b | 2 | Kugellager 608ZZ | oberes Spindellager im Kopfstück | 2 |
| 33c | 2 | **Axialfestlager** an der Platte, z. B. Flanschlager KFL08 mit Stellringen | Nimmt die Axialkraft auf (Stempelfeder 40 N), damit sie nicht ins Motorlager geht | 8 |
| 35 | 1 | Drehteller ø 110 mm Alu, Gummiauflage 2 mm, Lager 2× 6001-2RS + Welle 12 mm | | 20 |
| 36 | 1 | GT2-Riemen geschlossen (ca. 200 mm) + Pulley 20 Z / 60 Z | Teller, unter der Platte | 8 |
| 37 | 3 | Zentrierrollen ø 20 mm mit Kugellager 625ZZ | | 6 |
| 37a | 1 | Zugfeder für Steuerring (ca. 20 mm, leicht) | Haltekraft der Zentrierung | 2 |
| 37b | 6 | Wellen/Bolzen ø 6–8 mm (Drehachsen, Führungsbolzen) | Edelstahl | 8 |
| 38 | 1 | Gummiwalze ø 25 × 138 mm | Vorschub | 20 |
| 39 | 1 | Schaumrolle ø 30 × 138 mm | Andruck Frontetikett | 10 |
| 39a | 1 | Schaumrolle ø 18 × 34 mm | Faltrolle | 3 |
| 39b | 2 | Führungsstange ø 8 mm + 2 Druckfedern | federnde Anlage des Kopfs | 6 |
| 41 | 2 | Filzscheiben (Bremse Abwickler, Rutschkupplung Aufwickler) | | 4 |
| 43 | 1 | Spendeblech Edelstahl 1 mm, 138 mm hoch, gekantet | scharfe Abreißkante | 20 |
| 45 | 1 | Selbstfärbender Datumstempel, klein (z. B. Trodat Printy 4810 / 4820) | Abdruckbreite ≤ 30 mm, passt in ø 39 mm | 20 |
| 46a | 1 | Druckfeder ca. 40 N, 25 mm Weg | Stempelhalter | 3 |
| 47 | 1 | **Polycarbonat 3 mm, ca. 240 × 130 mm** | Dach der Teilabdeckung | 10 |
| 48 | – | Schrauben, Gewindeeinsätze M3/M4, Lager 625/608, Distanzhülsen, Gummifüße | | 25 |

## Mechanik – 3D-Druckteile (PETG)

| Baugruppe | Teile |
|---|---|
| Etikettenkopf | Kopfplatte oben, Kopfplatte unten, Kopfrücken, Z1-Schlitten, Spaltsensor-Gabel, Umlenkrolle Kopf, Umlenkrolle Trägerband, Klemmrolle, Führungsrad |
| Säulen | 2× Kopfstück mit Spindellager, 2× Mutterhalter, 2× Endschalterhalter |
| Oberer Kopf | Z2-Schlitten, Ausleger, Querträger Falter, Faltarmträger, Faltarm, Stempelhülse, Fahne Stegführung |
| Zentrierung | 3× Zentrierarm, Steuerring mit Nase, Servohebel, Koppelstange, 3× Führungsrolle |
| Bahn | Rollenteller, Kernadapter 76 mm, Tänzerarm, Aufwickelteller, Mitnehmer |
| Bedienung | Bedienpult-Einsatz mit Displaykeil (8°), Elektronikgehäuse, Not-Halt-Einsatz + Gehäuse |
| Sicherheit | 3× Pfosten Lichtschranke (Sender, Spiegel, Empfänger) mit Sensorhaltern, Teilabdeckung: Rückwand, Wand links, Wand rechts, Zwischenwand, Seitenteil Kopf (hohe Wände für den 256-mm-Drucker zweiteilig) |
| Unterbau | 4 Ecksegmente 225 × 175 × 90 mm (Details folgen) |

**Summe:** grob 900 € ohne 3D-Druck und Werkzeug.
