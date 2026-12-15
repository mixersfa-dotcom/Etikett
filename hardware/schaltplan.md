# Schaltplan Rev A – Etikettiermaschine

Steuerplatine mit ESP32-S3-DevKitC-1 (N16R8) auf Buchsenleisten. Die vier TMC2209-Stepsticks stecken in Sockeln, die vier Servos haben 3-Pol-Stiftleisten. Alles wird aus 24 V versorgt.

**Warum ESP32-S3 statt ESP32 wie beim Abfüller:** Für Display, 4 Schrittmotoren, 4 Servos, 3 Analogsensoren und die Bedienelemente reicht der klassische ESP32 nicht aus. Der S3 bringt dazu 8 MB PSRAM für LVGL mit. Die Firmware-Basis bleibt gleich (Arduino-ESP32 2.0.17 + LVGL 8.4 + LovyanGFX).

## 1 Versorgung

| Ref | Funktion | Bauteil / Wert | Hinweis |
|---|---|---|---|
| J1 | Eingang 24 V | 4-pol. KYCON KPJX-4S (Mean Well GST120A24-R7B) | Hohlstecker sind für 5 A zu knapp |
| F1 | Sicherung | 6,3 A träge, 5×20 im Halter | |
| Q1 | Verpolschutz | SUD50P06-15 (P-FET −60 V, 15 mΩ, DPAK) | Drain → J1, Source → +24V; Gate 10k → GND, Zener 15 V (BZT52C15) G–S, 100k G–S |
| D1 | TVS Eingang | SMBJ26A | nach Q1, vor den Reglern |
| C1 | Puffer | 470 µF / 35 V low-ESR + 2× 10 µF / 50 V X7R | Rückspeisung der Schrittmotoren beim Bremsen |
| U1 | Servospannung +6V5 | TPS54560B-Q1 (wie Abfüller), 6,5 V / 5 A, L = 10 µH 7 A | 4 Servos; SMAJ7.0A (D2) auf +6V5 |
| U2 | +5V | AP63205WU, 5 V / 2 A | ESP32-S3-5V-Pin über SS34 (D3, kein Rückspeisen bei USB), Hall, 74AHCT125, Summer |
| U3 | +3V3_LCD | AMS1117-3.3 aus +5V | Display allein (Waveshare: Versorgung = Logikpegel) |
| – | +3V3 | 3,3-V-Regler auf dem DevKit | ESP, MCP23017, VL53L1X, Spaltsensor-Empfänger, Pull-ups |
| R1/R2 | 24-V-Messung | 100k / 12k, 100 nF, BAT54S Klemme → GPIO4 | Unterspannung → Halt |

## 2 Schrittmotoren (4× TMC2209-Stepstick, UART)

| Achse | Motor | Antrieb | Strom (RMS) | UART-Adresse (MS1/MS2) |
|---|---|---|---|---|
| M1 Vorschub | NEMA17 42×40 | Gummiwalze ø 25 mm, Trägerband geklemmt; Aufwickler über GT2 + Rutschkupplung | 0,8 A | 0 (L/L) |
| M2 Drehteller | NEMA17 42×40 | GT2 20 → 60 Z | 0,8 A | 1 (H/L) |
| M3 Z1 Etikettenkopf | NEMA17 42×48 | T8 × 8 mm Steigung, MGN12 | 1,0 A | 2 (L/H) |
| M4 Z2 oberer Kopf | NEMA17 42×48 | T8 × 2 mm (selbsthemmend, Stempelkraft), MGN12 | 1,0 A | 3 (H/H) |

* VM = +24V, für jeden Treiber 100 µF / 35 V + 100 nF direkt am Sockel. VIO = +3V3.
* STEP: eigener GPIO je Achse (RMT/MCPWM-Pulse). DIR über MCP23017, da Richtungswechsel zeitlich unkritisch sind.
* EN: gemeinsam GPIO47, 10k Pull-up auf +3V3, damit die Treiber beim Booten aus sind.
* UART: Eindraht-UART von GPIO42 (TX über 1k, RX direkt), an PDN_UART aller vier Treiber.
* Motoranschlüsse: JST-XH 4-pol.

## 3 Servos (+6V5)

| Servo | Aufgabe | Typ | GPIO |
|---|---|---|---|
| S1 | Zentrierung öffnen (Feder schließt) | DS3218 (20 kg) | 16 |
| S2 | Etikettenkopf zurückziehen | MG996R | 17 |
| S3 | Faltbürste schwenken | DS3218 | 21 |
| S4 | Stegführung (Fahne) | MG90S | 48 |

* Signale gehen über 74AHCT125 (U5, an +5V) auf 5-V-Pegel, mit 100 Ω in Reihe. Jeder GPIO hat 10k Pull-down, damit die Servos beim Booten nicht zucken.
* Jeder Servostecker hat 470 µF / 10 V an +6V5.

## 4 Sensoren

| Sensor | Bauteil | Anschluss |
|---|---|---|
| Spaltsensor (Etikett/Lücke) | IR-LED SFH 4545 (850 nm) + Fototransistor SFH 309 FA in gedruckter Gabel, Spalt 3 mm | LED: 20 mA über 100 Ω an +5V, geschaltet mit BC847 über MCP GPB3. Empfänger: 10k nach +3V3 → GPIO1 (ADC1), 10 nF. Schwelle wird eingelernt (Teach-in). |
| Tänzer / Rollenende | DRV5055A1 (Hall, ratiometrisch an +3V3) + Magnet am Tänzerarm | GPIO2 (ADC1), 10 nF |
| Glaserkennung | VL53L1X-Modul (Pololu 3415 oder GY-53L1X) | I²C 0x29, XSHUT an MCP GPB2 |
| Endschalter Z1, Z2 | Mikroschalter (Öffner gegen GND, kabelbruchsicher) | MCP GPA4, GPA5, 10k Pull-up, 100 nF |
| Fußtaster | wie Abfüller, GX12-Buchse | MCP GPB0, 1k in Reihe, 10k Pull-up, 100 nF, ESD-Diode (PESD5V0S1BL) |

## 5 Bedienung und Display

Bedienung und Display sind dieselben wie beim Abfüller: Waveshare 3,5″ Capacitive (ST7796S + FT6336U), Drehgeber und grüne/rote Taste.

## 6 GPIO-Belegung ESP32-S3-DevKitC-1

Nicht verwendet werden die Strapping-Pins 0, 3, 45 und 46, USB 19/20, Flash/PSRAM 26–37 und UART0 43/44.

| GPIO | Signal | Hinweis |
|---|---|---|
| 1 | ADC Spaltsensor | ADC1 |
| 2 | ADC Tänzer-Hall | ADC1 |
| 4 | ADC 24 V | ADC1 |
| 5 | I²C SDA | Touch 0x38, MCP23017 0x20, VL53L1X 0x29; 4k7 Pull-up |
| 6 | I²C SCL | 400 kHz |
| 7 | Touch INT | 10k Pull-up |
| 8 | LCD RESET + Touch RESET | gemeinsam |
| 9 | LCD DC | |
| 10 | LCD CS | |
| 11 | LCD MOSI | FSPI |
| 12 | LCD SCK | FSPI |
| 13 | LCD Backlight PWM | |
| 14 | Drehgeber A | 10k Pull-up, 10 nF |
| 15 | Drehgeber B | 10k Pull-up, 10 nF |
| 16 | Servo S1 | über 74AHCT125 |
| 17 | Servo S2 | über 74AHCT125 |
| 18 | Taste rot (Stopp) | Schließer gegen GND, 10k Pull-up, sofortiger Halt |
| 21 | Servo S3 | über 74AHCT125 |
| 38 | STEP M1 Vorschub | bei DevKitC-1 v1.1 hängt hier die RGB-LED → Lötbrücke RGB trennen oder v1.0 verwenden |
| 39 | STEP M2 Drehteller | |
| 40 | STEP M3 Z1 | |
| 41 | STEP M4 Z2 | |
| 42 | TMC-UART | Eindraht, 1k |
| 47 | Treiber EN (aktiv low) | 10k Pull-up |
| 48 | Servo S4 | bei v1.0 hängt hier die RGB-LED (s. o.) |

**MCP23017 (U4, 0x20, an +3V3):**

| Pin | Signal |
|---|---|
| GPA0 bis GPA3 | DIR für M1 bis M4 |
| GPA4 | Endschalter Z1 |
| GPA5 | Endschalter Z2 |
| GPA6 | Taste grün |
| GPA7 | Drehgeber-Taster |
| GPB0 | Fußtaster |
| GPB1 | Summer (BC847 + Diode) |
| GPB2 | VL53L1X XSHUT |
| GPB3 | Spaltsensor-LED |
| GPB4 bis GPB7 | Reserve, auf Stiftleiste |

Der MCP-RESET liegt über 10k an +3V3. Der INT-Ausgang wird nicht benötigt, die Eingänge werden mit 1 kHz abgefragt.

## 7 Sicherheit

* Die rote Taste stoppt per Software alle Achsen und setzt EN auf high. Fahrbewegungen mit Quetschgefahr (Zentrierung, Z2, Faltarm) laufen nur mit begrenztem Motorstrom (TMC-Stromabsenkung, StallGuard als zusätzliche Erkennung) und hinter einer Abdeckung.
* Die Treiber sind beim Booten über den EN-Pull-up abgeschaltet. Die Servos bekommen erst nach der Initialisierung ein PWM-Signal.
* Die Platine wird lackiert. Teile, die das Glas berühren, sind aus Edelstahl oder lebensmittelechtem Kunststoff, haben aber keinen direkten Honigkontakt.
