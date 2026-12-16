# Schaltplan Rev C – Etikettiermaschine

Rev C zieht die Elektronik an die Mechanik aus SolidCraft nach. Rev B enthielt die Ergebnisse der externen Prüfung von Rev A. Beide Änderungsprotokolle stehen am Ende.

Die Steuerplatine trägt ein **ESP32-S3-DevKitC-1 v1.1 (N16R8)** auf Buchsenleisten. Bei v1.1 sitzt die RGB-LED an GPIO38. Die vier TMC2209-Stepsticks stecken in Sockeln mit Kühlkörper, die vier Servos haben 3-Pol-Stiftleisten. Alles wird aus 24 V versorgt.

**Warum ESP32-S3:** Für Display, 4 Schrittmotoren, 4 Servos, Sensoren und Bedienelemente reicht der klassische ESP32 nicht aus. Der S3 bringt dazu 8 MB PSRAM für LVGL mit. Die Firmware-Basis bleibt gleich (Arduino-ESP32 2.0.17 + LVGL 8.4 + LovyanGFX). Geflasht wird über den UART-USB-Anschluss, Updates kommen per OTA. Der native USB auf GPIO19/20 wird nicht benutzt.

## 1 Versorgung

| Ref | Funktion | Bauteil / Wert | Hinweis |
|---|---|---|---|
| J1 | Eingang 24 V | KYCON KPJX-4S (Mean Well GST120A24-R7B) | |
| SW1 | Hauptschalter | Wippschalter flach, 2-polig, 10 A, hinten | vor F1 |
| F1 | Sicherung | 6,3 A träge, 5×20 | |
| Q1 | Verpolschutz | SUD50P06-15 (P-FET −60 V) | Gate 10k → GND, BZT52C15 + 100k G–S |
| D1 | TVS (letzte Stufe) | SMBJ24A | |
| U6 | **Bremschopper / Überspannungsklemme** | TLV3011 (Komparator mit Ref.) + IRLR2905 + 10 Ω / 10 W Lastwiderstand am Kühlblech | schaltet bei 27,0 V ein und bei 26,0 V aus. Begrenzt die 24-V-Schiene unter 28 V (TMC2209 hält max. 29 V) |
| C1 | Puffer | 1000 µF / **50 V** Standard-Elko (ESR dämpft) + 2× 10 µF / 50 V X7R; je Treiber 100 µF / 50 V | |
| U1 | Servospannung **+6V0** | TPS54560B-Q1, **6,0 V** / 5 A, 10 µH / 7 A, SS54 | Für MG90S max. 6,0 V. EN-Pin wird von der Not-Halt-Kette gesteuert |
| U2 | +5V | **LMR36520** (65 V Eingang, 5 V / 2 A) + 10 µH + Keramik | Ersatz für AP63205, der nur 32 V verträgt. Versorgt den ESP-5V-Pin über SS34 (D3), 74AHCT125 und den Summer |
| U3 | +3V3_LCD | AMS1117-3.3 aus +5V | nur Display |
| – | +3V3 | Regler auf dem DevKit | ESP, MCP23017, VL53L1X, AS5600, DRV5055, Spaltsensor-Empfänger |
| R1/R2 | 24-V-Messung | 100k / 12k, 100 nF, BAT54S → GPIO4 | |
| FAN1 | Lüfter Treiber | 40 mm, 24 V | dauernd an |

**Strombedarf an 24 V (Spitze):** 4 Schrittmotoren etwa 2,5 A, Servos über U1 etwa 1,5 A (nacheinander), Aufwickelmotor 0,3 A (blockiert etwa 1 A), Logik etwa 0,3 A. Das 5-A-Netzteil reicht.

## 2 Not-Halt (Hardware)

* Die Kette besteht aus dem **Not-Halt-Pilztaster (30 mm, Einbau 16 mm)**. Er ist zwangsöffnend nach IEC 60947-5-5, verrastend und hat ein gelbes Hinterlegschild. Er sitzt hinten links neben dem Display und ist frei zugänglich. Die Kette läuft von +3V3 zum Knoten NH.
* Einen Abdeckungsschalter gibt es nicht mehr. Die Teilabdeckung ist fest verschraubt und hat keine Tür. Die offene Front sichert die Lichtschranke (Kapitel 5a).
* Öffnet die Kette, schaltet sie unabhängig vom ESP:
  * Über Q5 (BSS138, ODER-Verknüpfung mit GPIO47) geht **EN aller TMC2209 auf high**.
  * Über Q6 wird der **EN-Pin von U1 auf low** gezogen, damit sind die +6V0 der Servos aus.
  * Über das gemeinsame Sperrsignal STOP_HW (Kapitel 5a) wird zusätzlich der **Aufwickelmotor M5** abgeschaltet.
* Ein Kabelbruch wirkt wie ein ausgelöster Not-Halt. Der ESP liest den Zustand über MCP GPB5 nur mit.
* Die rote 22-mm-Taste bleibt als normale Stopp-Taste in Software (GPIO18).
* Z1 und Z2 haben **T8×2-Spindeln (selbsthemmend)**, damit sacken die Köpfe nicht ab, wenn die Motoren stromlos werden.

## 3 Schrittmotoren (4× TMC2209-Stepstick, UART, StealthChop)

| Achse | Motor | Antrieb | Strom (RMS) | Adresse |
|---|---|---|---|---|
| M1 Vorschub | NEMA17 42×40 | Gummiwalze ø 25 mm, sitzt oben auf dem Etikettenkopf und fährt mit | 0,8 A | 0 |
| M2 Drehteller | NEMA17 42×40 | GT2 20 → 60 Z, unter der Platte | 0,8 A | 1 |
| M3 Z1 Etikettenkopf | NEMA17 42×48 | **T8×2**, MGN12, Motor unter der Platte | 0,9 A | 2 |
| M4 Z2 oberer Kopf | NEMA17 42×48 | T8×2, MGN12, Motor unter der Platte | 0,9 A | 3 |

* STEP und **DIR liegen direkt am ESP**, nicht mehr über I²C. EN ist gemeinsam über GPIO47 geführt, mit 10k Pull-up und der Not-Halt-ODER-Verknüpfung.
* Der Eindraht-UART läuft über GPIO42 mit 1k. Am Stepstick die PDN-Brücke für UART prüfen. In der Firmware `pdn_disable` und `mstep_reg_select` setzen.
* **Z2-Kraftbegrenzung:** Der Stempelhalter hat 25 mm gefederten Weg mit etwa 40 N Feder, steifer als die Stempelfeder. Ein Mikroschalter „Stempel unten“ (SW_ST) löst aus, sobald der Halter 20 mm eingefedert ist. Z2 hält dann an. Die Kraft hängt so von der Feder ab und nicht vom Spindelmoment. StallGuard dient nur zusätzlich.

## 4 Servos (+6V0)

| Servo | Aufgabe | Typ | GPIO |
|---|---|---|---|
| S1 | Zentrierung öffnen (Feder schließt) | DS3218 | 16 |
| S2 | Etikettenkopf zurückziehen | MG996R | 17 |
| S3 | Faltbürste schwenken | DS3218 | 21 |
| S4 | Stegführung (Fahne) | MG90S | 38 (RGB-LED v1.1, flackert harmlos mit) |

* Die Signale laufen über 74AHCT125 (an +5V) und 100 Ω in Reihe. Jeder Servo-GPIO hat 10k Pull-down, jeder Stecker 470 µF / 10 V.
* Die Firmware bewegt die Servos nacheinander. Die Blockierströme zusammen lägen bei etwa 9 A, der Regler liefert 5 A.

## 5 Sensoren

| Sensor | Bauteil | Anschluss |
|---|---|---|
| Spaltsensor | IR-LED SFH 4545 (950 nm) + SFH 309 FA, abgedunkelte Gabel, Spalt 3 mm, in der Zone des Frontetiketts | LED über 150 Ω (etwa 23 mA) an +5V, BC847 über MCP GPB3. Empfänger mit 10k nach +3V3 → GPIO1. Gemessen wird **differenziell** (LED an minus LED aus) gegen Fremdlicht. Schwelle per Teach-in |
| Tänzer / Rollenende | DRV5055A1 **an +3V3** + Magnet | GPIO2 |
| Glaserkennung | VL53L1X **Pololu 3415** (nicht GY-53L1X) | I²C 0x29. XSHUT an MCP GPB2, nur als Open-Drain (Eingang = frei, Ausgang low = aus) |
| Glasdrehung / Durchmesser | **AS5600** magnetischer Drehgeber an einer Zentrierrolle | I²C 0x36. Misst Schlupf und daraus den Durchmesser: Glas-ø = Rollen-ø × Rollenumdrehungen ÷ Glasumdrehungen |
| Endschalter Z1, Z2 | Mikroschalter, Öffner gegen GND | **GPIO3, GPIO46** direkt, 10k Pull-up, 100 nF. Im Normalzustand low, passt zu den Strapping-Pegeln |
| Stempel unten | Mikroschalter am Stempelhalter | MCP GPB6 |
| Fußtaster | GX12, 1k, 10k Pull-up, 100 nF, PESD5V0S1BL | MCP GPB0 |

## 5a Aufwickelmotor und Lichtschranke (neu in Rev C)

**Aufwickelmotor M5:** 24-V-Getriebemotor JGB37-520 (etwa 10 U/min) unter der Platte. Er ersetzt den Riemen vom Vorschubmotor, weil M1 mit dem Kopf mitfährt.

* Low-Side-Schalter Q7: **AOD4184A (40 V, Logic-Level, DPAK)**. Der AO3400A hätte mit 30 V zu wenig Abstand zur TVS-Klemmspannung. Das Gate hängt über **1 kΩ** an MCP GPA3, mit 100k Pull-down, damit der Motor beim Booten aus ist.
* Q8 (BSS138) zieht das Gate bei STOP_HW nach GND. Not-Halt und Lichtschranke schalten M5 so in Hardware ab.
* Freilaufdiode D7 SS14 auf der Platine. 100 nF werden **direkt an die Motorklemmen** gelötet, das Motorkabel ist verdrillt, damit AS5600 und Spaltsensor ungestört bleiben. Anschluss J_M5: JST-XH 2-pol.
* Die Firmware schaltet ihn ein, solange etikettiert wird. Die Rutschkupplung gleicht die Drehzahl aus, eine Regelung ist nicht nötig.

**Lichtschranke LS1:** Einweg-Lichtschranke M12, 10–30 V, PNP, Hellschaltung (Ausgang an, solange der Strahl ankommt). Sender und Empfänger stecken in den beiden Pfosten vor dem Teller, J_LS 4-pol. (24 V, GND, Ausgang).

* Der Ausgang geht über 4,7 kΩ (**1206, 0,25 W**) auf den Optokoppler U7 (PC817). Antiparallel zur LED liegt eine 1N4148 (D8) als Verpolschutz. Der LED-Strom liegt bei etwa 4,9 mA, der Ausgangsstrom bei rund 2,4 mA gegenüber 0,33 mA Pull-up-Strom. Der Transistor zieht MCP GPA4 gegen GND, 10k Pull-up auf +3V3.
* GPA4 ist **low, wenn der Strahl frei ist**. Wird der Strahl unterbrochen, fällt die Versorgung aus oder reißt ein Kabel, geht GPA4 auf high. Die Firmware wertet das jedes Mal wie „Hand im Arbeitsbereich“.
* **Abschaltung auch in Hardware, nicht nur über die Software:** Am Optokoppler-Ausgang hängt zusätzlich ein Komparator- bzw. Transistorpfad, der ihn auf **STOP_HW** führt. STOP_HW ist die ODER-Verknüpfung aus Not-Halt und unterbrochener Lichtschranke und bewirkt:
  * EN aller TMC2209 wird high (über Q5), alle Achsen stehen.
  * Die **OE-Pins des 74AHCT125 für S2, S3 und S4** werden high. Kopf-Rückzug, Faltarm und Stegführung bekommen dann kein Signal mehr. Auf der Servoseite liegen 10k Pull-downs, damit die Leitungen ohne Signal low bleiben und die Servos stehen bleiben.
  * **S1 (Zentrierung) wird nicht gesperrt** und behält seine Spannung. Die Zentrierung bleibt also offen, und die Feder kann nicht auf die Hand schließen.
  * M5 aus (über Q8).
* Die Servospannung U1 schaltet nur der Not-Halt ab, die Lichtschranke nicht. So bleibt die Zentrierung beim Eingriff offen.
* Die Firmware liest GPA4 zusätzlich mit, zeigt „Hand im Arbeitsbereich“ an und verlangt nach dem Eingriff einen neuen Druck auf Start.
* **Zyklischer Test:** Der Sender wird über den High-Side-Schalter Q9 (P-FET DMP3098L + BSS138) von MCP GPA5 versorgt. Vor jedem Zyklus schaltet die Firmware den Sender kurz ab und prüft, ob GPA4 auf high geht. Damit fallen ein klebender Optokoppler oder ein Kurzschluss auf.
* **Abgedeckter Bereich, noch offen (Entscheidung):** Ein einzelner Strahl lässt sich von oben übergreifen, und die rechte Seite ist offen. Das sind die Varianten: ein **L-förmiger Strahl über Umlenkspiegel** (vorne und rechts), **mehrere Strahlen übereinander** oder ein **Typ-2-Lichtvorhang mit OSSD-Ausgang**. Der Lichtvorhang würde direkt in STOP_HW eingespeist.

## 6 Bedienung und Display

Bedienung und Display entsprechen dem Abfüller: Waveshare 3,5″ Capacitive (ST7796S + FT6336U), Drehgeber, grüne und rote Taste. Alles sitzt in einem gedruckten Pult, das in die Edelstahlplatte eingelassen ist. Das Display ist um 8° nach vorn geneigt. Die Platine sitzt im gedruckten Elektronikraum direkt darunter, so bleiben die Displaykabel kurz. Der Not-Halt-Pilz (30 mm) hat einen eigenen Einsatz hinten links.

## 7 GPIO-Belegung ESP32-S3-DevKitC-1 v1.1

Nicht verwendet werden 0 und 45 (Strapping), 26–37 (Flash/PSRAM) und 43/44 (UART0 zum Flashen).

| GPIO | Signal | Hinweis |
|---|---|---|
| 1 | ADC Spaltsensor | ADC1 |
| 2 | ADC Tänzer-Hall | ADC1 |
| 3 | Endschalter Z1 | Strapping (JTAG), Öffner → low |
| 4 | ADC 24 V | ADC1 |
| 5 | I²C SDA | Touch 0x38, MCP23017 0x20, VL53L1X 0x29, AS5600 0x36; 4k7 |
| 6 | I²C SCL | 400 kHz |
| 7 | DIR M3 Z1 | |
| 8 | DIR M4 Z2 | |
| 9 | LCD DC | |
| 10 | LCD CS | |
| 11 | LCD MOSI | |
| 12 | LCD SCK | |
| 13 | LCD Backlight PWM | |
| 14 | Drehgeber A | |
| 15 | Drehgeber B | |
| 16 | Servo S1 | |
| 17 | Servo S2 | |
| 18 | Taste rot (Stopp) | |
| 19 | DIR M1 Vorschub | USB D− (nicht genutzt) |
| 20 | DIR M2 Teller | USB D+ (nicht genutzt) |
| 21 | Servo S3 | |
| 38 | Servo S4 | RGB-LED v1.1 |
| 39 | STEP M2 Teller | |
| 40 | STEP M3 Z1 | |
| 41 | STEP M4 Z2 | |
| 42 | TMC-UART | |
| 46 | Endschalter Z2 | Strapping, Öffner → low |
| 47 | Treiber EN (aktiv low) | 10k Pull-up + Not-Halt |
| 48 | STEP M1 Vorschub | |

Belegte Kanäle: LEDC 5 von 8 (4 Servos + Backlight), RMT 4 von 4 (STEP). Vorschub und Teller fahren eine **gemeinsame Rampe**: Der Teller ist Master, der Vorschub läuft skaliert mit und eilt um 1–2 % vor. Der AS5600 regelt den Schlupf nach.

**MCP23017 (U4, 0x20, +3V3):** GPA7 und GPB7 sind laut Datenblatt nur als Ausgang nutzbar.

| Pin | Signal |
|---|---|
| GPA0 | LCD-RESET + Touch-RESET |
| GPA1 | Touch INT (Eingang, wird abgefragt) |
| GPA2 | Taste grün |
| GPA3 | Aufwickelmotor M5 (Ausgang, Q7) |
| GPA4 | Lichtschranke (Eingang, low = Strahl frei) |
| GPA5 | Lichtschranke Sender ein (Test, Q9) |
| GPA6 | Reserve |
| GPA7 | Reserve, nur Ausgang |
| GPB0 | Fußtaster |
| GPB1 | Summer |
| GPB2 | VL53 XSHUT |
| GPB3 | Spalt-LED |
| GPB4 | Drehgeber-Taster |
| GPB5 | Not-Halt-Status |
| GPB6 | Stempel unten |
| GPB7 | Reserve, nur Ausgang |

## 8 Sicherheit

* Die Not-Halt-Kette arbeitet in Hardware (Kapitel 2).
* Säulen, Spindeln, Etikettenkopf und oberer Kopf liegen hinter einer festen Teilabdeckung aus Druckteilen mit Polycarbonat-Dach. Vorn und rechts vom Teller ist sie offen, damit man die Gläser einsetzen kann.
* Diese Öffnung sichert die Lichtschranke (Kapitel 5a). Dazu kommen begrenzte Kräfte: Z2 fährt langsam und mit wenig Strom auf den Deckel, die Zentrierfeder hält nur leicht, und der Faltarm hat eine Schaumrolle.
* Beim Booten sind die Treiber über den EN-Pull-up aus. Die Servos bekommen PWM erst nach der Initialisierung.

## Änderungen Rev B → Rev C (Abgleich mit dem SolidCraft-Modell)

- Aufwickelmotor M5 (24-V-Getriebemotor) mit MOSFET an MCP GPA3, statt Riemen vom Vorschubmotor
- Einweg-Lichtschranke über Optokoppler an MCP GPA4, Hellschaltung, nicht in der Not-Halt-Kette
- Abdeckungsschalter entfällt: Die Teilabdeckung ist fest und nur mit Werkzeug lösbar (unverlierbare Schrauben). Not-Halt-Pilz 30 mm, zwangsöffnend
- Nach externer Prüfung: Lichtschranke und Not-Halt wirken über STOP_HW in Hardware auf TMC-EN, Servo-OE (S2–S4) und M5. Zyklischer Sendertest. Q7 als 40-V-FET mit 1 kΩ Gate-Widerstand, 4,7 kΩ in 1206, 1N4148 als Verpolschutz
- Motoren M2, M3, M4 und M5 unter der Platte: längere Motorkabel zur Platine im Elektronikraum
- Bedienpult mit Platine direkt darunter

## Änderungen Rev A → Rev B (externe Prüfung)

**Kritisch**
- Bremschopper bei 27 V, LMR36520 statt AP63205, Elkos mit 50 V
- Not-Halt in Hardware (EN der Treiber + EN des Servoreglers), Schalter an der Abdeckung
- Z1 mit T8×2 (selbsthemmend), Z2-Kraft über Federweg und „Stempel unten“-Schalter begrenzt
- MCP GPA7 nicht mehr als Eingang genutzt
- Servospannung 6,0 V

**Wichtig**
- DIR und Endschalter direkt am ESP
- AS5600 für Schlupf und Durchmesser, gemeinsame Rampe
- Z2 fährt erst nach dem Wickeln auf Deckelhöhe
- Spaltsensor: 150 Ω, differenziell, 950 nm
- DRV5055 an +3V3
- GY-53L1X gestrichen
- Kühlkörper und Lüfter
- RGB-LED: Board-Revision festgelegt, Servo statt STEP auf GPIO38
