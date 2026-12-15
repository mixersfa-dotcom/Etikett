# Stückliste Rev B – Etikettiermaschine

Die Preise sind grobe Richtwerte (Stand Dez. 2026, Einzelstück), nur zur Planung.

## Elektronik

| Pos | Anz | Bauteil | Bemerkung | ca. € |
|---|---|---|---|---|
| 1 | 1 | ESP32-S3-DevKitC-1 **v1.1, N16R8** (nicht „N16R8V“) | RGB-LED an GPIO38 | 12 |
| 2 | 1 | Waveshare 3,5″ Capacitive Touch LCD (SKU 29318) | wie Abfüller | 30 |
| 3 | 1 | Drehgeber EC11 mit Taster + Knopf | | 3 |
| 4 | 2 | Drucktaster 22 mm grün / rot, IP65 | | 10 |
| 4a | 1 | Not-Halt-Pilztaster 22 mm, Öffner, mit Schutzkragen | Hardware-Kette | 12 |
| 4b | 1 | Sicherheits-Endschalter Abdeckung (Öffner, z. B. Omron D4N-Kleinbauform oder Reed + Öffner) | | 15 |
| 4c | 1 | Mikroschalter „Stempel unten“ (Omron SS-5) | | 2 |
| 5 | 1 | Fußtaster + GX12-Stecker/Buchse 2-pol. | | 12 |
| 6 | 1 | Netzteil Mean Well GST120A24-R7B (24 V / 5 A, 4-pol. KYCON) | | 40 |
| 7 | 1 | Einbaubuchse KYCON KPJX-4S | | 4 |
| 8 | 1 | Wippschalter flach, 2-polig, 10 A, hinten | wie Abfüller | 4 |
| 9 | 4 | TMC2209-Stepstick (BTT V1.3 o. FYSETC) + Kühlkörper | UART-Modus, PDN-Brücke prüfen | 26 |
| 9a | 1 | Lüfter 40 mm, 24 V | Treiberkühlung | 5 |
| 10 | 2 | NEMA17 42×40, 1,5 A (Vorschub, Teller) | | 24 |
| 11 | 2 | NEMA17 42×48, 2 A (Z1, Z2) | | 28 |
| 12 | 2 | DS3218 Servo 20 kg (Zentrierung, Faltarm) | | 30 |
| 13 | 1 | MG996R Servo (Kopf-Rückzug) | | 8 |
| 14 | 1 | MG90S Servo (Stegführung) | | 5 |
| 15 | 1 | VL53L1X-Modul **Pololu 3415** (kein GY-53L1X) | Glaserkennung | 15 |
| 15a | 1 | AS5600-Modul + Diametral-Magnet 6×2,5 mm | Drehgeber an einer Zentrierrolle | 4 |
| 16 | 1 | SFH 4545 IR-LED + SFH 309 FA Fototransistor | Spaltsensor | 2 |
| 17 | 1 | DRV5055A1QLPG Hall + Magnet 5×3 mm N52 | Tänzer | 3 |
| 18 | 2 | Mikroschalter mit Rolle (Omron SS-5GL) | Endschalter Z1/Z2 | 6 |
| 19 | 1 | Summer 5 V | | 1 |
| 19a | – | Motor- und Sensorkabel (geschirmt für Spaltsensor), Schleppkette 10×15 für Z1/Z2 | | 20 |
| 20 | 1 | Steuerplatine (JLCPCB, SMD bestückt) | folgt nach Prüfung | 40 |

**Bauteile auf der Platine (Auszug, vollständig mit der KiCad-Stückliste):**

| Ref | Bauteil |
|---|---|
| U1 | TPS54560B-Q1 + 10 µH/7 A + SS54 |
| U2 | LMR36520 (65 V) + 10 µH + Keramik |
| U6 | Bremschopper: TLV3011, IRLR2905, 10 Ω/10 W Leistungswiderstand am Kühlblech |
| Q5/Q6 | BSS138 (Not-Halt-ODER, EN U1) |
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
| J | 4× Stepstick-Sockel, 4× JST-XH4 Motor, 4× Servo 3-pol., Sensoren JST-XH |

## Mechanik

| Pos | Anz | Teil | Bemerkung | ca. € |
|---|---|---|---|---|
| 30 | 1 | Grundplatte Edelstahl 1.4301, 3 mm, ca. 450 × 350 mm, gelasert | | 60 |
| 31 | 2 | Alu-Profil 2020, 320 mm (Säulen Z1/Z2) + Winkel | | 15 |
| 32 | 2 | Linearschiene MGN12H, 250 mm | | 30 |
| 33 | 1 | Trapezspindel **T8×2**, 250 mm + Mutter + Kupplung | Z1, selbsthemmend | 12 |
| 34 | 1 | Trapezspindel T8×2, 250 mm + Mutter + Kupplung | Z2 | 12 |
| 35 | 1 | Drehteller ø 90 mm Alu/POM, Gummiauflage, Lager 6001-2RS + Welle 12 mm | | 15 |
| 36 | 1 | GT2-Riemen 200 mm geschlossen + Pulley 20 Z / 60 Z | Teller | 8 |
| 36a | 1 | GT2-Riemen + 2 Pulleys | Aufwickler | 6 |
| 37 | 3 | Zentrierrollen POM ø 20 mm, Kugellager 625ZZ, Torsionsfeder | | 6 |
| 38 | 1 | Gummiwalze ø 25 × 160 mm + Andruckrolle (Silikon) | Vorschub | 25 |
| 39 | 1 | Andruckbürste / Schaumrolle 160 mm | Frontetikett | 10 |
| 40 | 1 | Rollenhalter Kern 76 mm mit Filzbremse | | 3D-Druck |
| 41 | 1 | Aufwickler mit Rutschkupplung (Filz + Feder) | | 10 |
| 41a | 2 | Bordscheiben / Bahnführung 150 mm | | 3D-Druck |
| 42 | 1 | Tänzerarm mit Umlenkrolle | | 3D-Druck |
| 43 | 1 | Spendekante Edelstahl 1 mm, 150 mm hoch, gekantet, schwenkbar ±8° | Neigung für konische Gläser | 20 |
| 44 | 1 | Faltarm mit Schaumrolle ø 30 mm | | 3D-Druck |
| 45 | 1 | Selbstfärbender Datumstempel, klein (z. B. Trodat Printy 4810 / 4820) | Abdruckbreite ≤ 30 mm, passt in ø 39 mm | 20 |
| 46 | 1 | Stempelhalter gefedert, 25 mm Weg, Druckfeder ca. 40 N (steifer als Stempelfeder) | | 3D-Druck |
| 47 | 1 | Abdeckung Polycarbonat 3 mm | Quetschstellen | 25 |
| 48 | – | Schrauben, Lager 608/625, Distanzhülsen | | 20 |

**Summe:** grob 780 € ohne 3D-Druck und Werkzeug.
