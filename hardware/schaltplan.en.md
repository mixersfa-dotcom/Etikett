[Deutsch](schaltplan.md) | **English**

# Schematic Rev C – labelling machine

Rev C brings the electronics in line with the mechanics from SolidCraft. Rev B contained the results of the external review of Rev A. Both change logs are at the end.

The control PCB carries an **ESP32-S3-DevKitC-1 v1.1 (N16R8)** on socket strips. On v1.1 the RGB LED sits on GPIO38. The four TMC2209 stepsticks plug into sockets with heatsinks, the four servos have 3-pin headers. Everything is supplied from 24 V.

**Why ESP32-S3:** the classic ESP32 does not have enough pins for display, 4 stepper motors, 4 servos, sensors and controls. The S3 also brings 8 MB PSRAM for LVGL. The firmware base stays the same (Arduino-ESP32 2.0.17 + LVGL 8.4 + LovyanGFX). Flashing is done via the UART USB port, updates come via OTA. The native USB on GPIO19/20 is not used.

## 1 Power supply

| Ref | Function | Part / value | Note |
|---|---|---|---|
| J1 | Input 24 V | KYCON KPJX-4S (Mean Well GST120A24-R7B) | |
| SW1 | Main switch | Flat rocker switch, 2-pole, 10 A, at the rear | before F1 |
| F1 | Fuse | 6.3 A slow-blow, 5×20 | |
| Q1 | Reverse polarity protection | SUD50P06-15 (P-FET −60 V) | gate 10k → GND, BZT52C15 + 100k G–S |
| D1 | TVS (last stage) | SMBJ24A | |
| U6 | **Brake chopper / overvoltage clamp** | TLV3011 (comparator with ref.) + IRLR2905 + 10 Ω / 10 W load resistor on the heat sink plate | switches on at 27.0 V and off at 26.0 V. Keeps the 24 V rail below 28 V (TMC2209 withstands max. 29 V) |
| C1 | Buffer | 1000 µF / **50 V** standard electrolytic (ESR damps) + 2× 10 µF / 50 V X7R; 100 µF / 50 V per driver | |
| U1 | Servo supply **+6V0** | TPS54560B-Q1, **6.0 V** / 5 A, 10 µH / 7 A, SS54 | max. 6.0 V for MG90S. EN pin controlled by the emergency-stop chain |
| U2 | +5V | **LMR36520** (65 V input, 5 V / 2 A) + 10 µH + ceramic | replaces AP63205, which only tolerates 32 V. Supplies the ESP 5V pin via SS34 (D3), 74AHCT125 and the buzzer |
| U3 | +3V3_LCD | AMS1117-3.3 from +5V | display only |
| – | +3V3 | regulator on the DevKit | ESP, MCP23017, VL53L1X, AS5600, DRV5055, gap sensor receiver |
| R1/R2 | 24 V measurement | 100k / 12k, 100 nF, BAT54S → GPIO4 | |
| FAN1 | Driver fan | 40 mm, 24 V | always on |

**Current at 24 V (peak):** 4 stepper motors approx. 2.5 A, servos via U1 approx. 1.5 A (one after another), rewind motor 0.3 A (stalled approx. 1 A), logic approx. 0.3 A. The 5 A power supply is sufficient.

## 2 Emergency stop (hardware)

* The chain consists of the **emergency-stop mushroom button (30 mm, 16 mm mounting)**. It has positive opening according to IEC 60947-5-5, latches and has a yellow backing plate. It sits at the rear left next to the display and is freely accessible. The chain runs from +3V3 to node NH.
* There is no longer a cover switch. The partial cover is screwed on firmly and has no door. The open front is protected by the light barrier (chapter 5a).
* When the chain opens, it switches independently of the ESP:
  * Via Q5 (BSS138, OR with GPIO47) **EN of all TMC2209 goes high**.
  * Via Q6 the **EN pin of U1 is pulled low**, so the +6V0 of the servos is off.
  * Via the common inhibit signal STOP_HW (chapter 5a) the **rewind motor M5** is switched off as well.
* A broken wire acts like a triggered emergency stop. The ESP only reads the state via MCP GPB5.
* The red 22 mm button remains as a normal software stop button (GPIO18).
* Z1 and Z2 have **T8×2 lead screws (self-locking)**, so the heads do not drop when the motors are de-energised.

## 3 Stepper motors (4× TMC2209 stepstick, UART, StealthChop)

| Axis | Motor | Drive | Current (RMS) | Address |
|---|---|---|---|---|
| M1 feed | NEMA17 42×40 | rubber roller ø 25 mm, sits on top of the label head and moves with it | 0.8 A | 0 |
| M2 turntable | NEMA17 42×40 | GT2 20 → 60 T, below the plate | 0.8 A | 1 |
| M3 Z1 label head | NEMA17 42×48 | **T8×2**, MGN12, motor below the plate | 0.9 A | 2 |
| M4 Z2 upper head | NEMA17 42×48 | T8×2, MGN12, motor below the plate | 0.9 A | 3 |

* STEP and **DIR are wired directly to the ESP**, no longer via I²C. EN is shared on GPIO47, with 10k pull-up and the emergency-stop OR.
* The single-wire UART runs via GPIO42 with 1k. Check the PDN bridge for UART on the stepstick. Set `pdn_disable` and `mstep_reg_select` in the firmware.
* **Z2 force limit:** the stamp holder has 25 mm of sprung travel with an approx. 40 N spring, stiffer than the stamp spring. A microswitch "stamp down" (SW_ST) triggers as soon as the holder has compressed 20 mm. Z2 then stops. The force therefore depends on the spring and not on the lead-screw torque. StallGuard is only an additional measure.

## 4 Servos (+6V0)

| Servo | Task | Type | GPIO |
|---|---|---|---|
| S1 | Open centring (spring closes) | DS3218 | 16 |
| S2 | Retract label head | MG996R | 17 |
| S3 | Swivel fold brush | DS3218 | 21 |
| S4 | Strip guide (flag) | MG90S | 38 (RGB LED v1.1, flickers along harmlessly) |

* The signals run via 74AHCT125 (at +5V) and 100 Ω in series. Each servo GPIO has a 10k pull-down, each connector 470 µF / 10 V.
* The firmware moves the servos one after another. The stall currents combined would be about 9 A; the regulator delivers 5 A.

## 5 Sensors

| Sensor | Part | Connection |
|---|---|---|
| Gap sensor | IR LED SFH 4545 (950 nm) + SFH 309 FA, darkened fork, gap 3 mm, in the zone of the front label | LED via 150 Ω (approx. 23 mA) at +5V, BC847 via MCP GPB3. Receiver with 10k to +3V3 → GPIO1. Measured **differentially** (LED on minus LED off) against ambient light. Threshold by teach-in |
| Dancer / end of roll | DRV5055A1 **at +3V3** + magnet | GPIO2 |
| Jar detection | VL53L1X **Pololu 3415** (not GY-53L1X) | I²C 0x29. XSHUT at MCP GPB2, open-drain only (input = released, output low = off) |
| Jar rotation / diameter | **AS5600** magnetic encoder on a centring roller | I²C 0x36. Measures slip and from it the diameter: jar ø = roller ø × roller revolutions ÷ jar revolutions |
| Limit switches Z1, Z2 | Microswitch, normally closed to GND | **GPIO3, GPIO46** directly, 10k pull-up, 100 nF. Low in normal state, matches the strapping levels |
| Stamp down | Microswitch on the stamp holder | MCP GPB6 |
| Foot switch | GX12, 1k, 10k pull-up, 100 nF, PESD5V0S1BL | MCP GPB0 |

## 5a Rewind motor and light barrier (new in Rev C)

**Rewind motor M5:** 24 V gear motor JGB37-520 (approx. 10 rpm) below the plate. It replaces the belt from the feed motor, because M1 moves with the head.

* Low-side switch Q7: **AOD4184A (40 V, logic level, DPAK)**. The AO3400A with 30 V would have too little margin to the TVS clamping voltage. The gate is connected via **1 kΩ** to MCP GPA3, with 100k pull-down so that the motor is off while booting.
* Q8 (BSS138) pulls the gate to GND on STOP_HW. Emergency stop and light barrier therefore switch off M5 in hardware.
* Freewheeling diode D7 SS14 on the PCB. 100 nF are soldered **directly to the motor terminals**, the motor cable is twisted so that AS5600 and gap sensor stay undisturbed. Connector J_M5: JST-XH 2-pin.
* The firmware switches it on while labelling. The slip clutch compensates the speed; no control loop is needed.

**Light barrier LS1–LS3 (variant 2: three beams in L-shape):** three through-beam sensors M12, 10–30 V, PNP, light-on. Their output is on as long as the beam arrives.

* The emitters sit on the front left post in front of the turntable.
* A deflection mirror on the front right post turns the beams by 90° to the receivers on the rear right post. This covers the front and the right side.
* The beams are at **60, 140 and 220 mm** above the plate. The beam path is about 250 mm long.
* Each pair is connected via J_LS1…3, 4-pin.

**Evaluation:**
* Each receiver output goes via 4.7 kΩ (1206, 0.25 W) to its own optocoupler U7a–c (PC817), each with a 1N4148 in anti-parallel.
* The three optocoupler transistors are connected **in series** (AND). MCP GPA4 is only **low** when all three beams are clear. 10k pull-up to +3V3.
* If a beam is interrupted, a cable breaks or the supply fails, GPA4 goes high. The firmware treats this as "hand in the work area".
* STOP_HW evaluates the same node in hardware (see below).

* **Shutdown in hardware as well:** the node also feeds **STOP_HW**, the OR of emergency stop and interrupted light barrier. STOP_HW causes:
  * Via Q5 EN of all TMC2209 goes high, all axes stop.
  * The **OE pins of the 74AHCT125 for S2, S3 and S4** go high; the servo side has 10k pull-downs. Head retraction, fold arm and strip guide then no longer receive a signal.
  * **S1 (centring) is not inhibited.** The centring stays open, the spring does not close on the hand.
  * Q8 switches off the rewind motor M5.
* Only the emergency stop switches off the servo supply U1, not the light barrier.
* After an intervention the firmware shows "hand in the work area". It continues only after a new press of Start.
* **Cyclic test:** each emitter has its own high-side switch Q9a–c (DMP3098L + BSS138), switched via MCP GPA5, GPA6 and GPB7. Before every jar the firmware briefly switches the emitters off **one at a time** and checks each time whether GPA4 goes high. A stuck optocoupler or a misaligned mirror is thus detected for each beam individually.

## 6 Controls and display

Controls and display are the same as on the filler: Waveshare 3.5″ Capacitive (ST7796S + FT6336U), rotary encoder, green and red button. Everything sits in a printed console recessed into the stainless steel plate. The display is tilted 8° forwards. The PCB sits in the printed electronics compartment directly below it, keeping the display cables short. The emergency-stop mushroom button (30 mm) has its own insert at the rear left.

## 7 GPIO assignment ESP32-S3-DevKitC-1 v1.1

Not used: 0 and 45 (strapping), 26–37 (flash/PSRAM) and 43/44 (UART0 for flashing).

| GPIO | Signal | Note |
|---|---|---|
| 1 | ADC gap sensor | ADC1 |
| 2 | ADC dancer Hall | ADC1 |
| 3 | Limit switch Z1 | strapping (JTAG), NC → low |
| 4 | ADC 24 V | ADC1 |
| 5 | I²C SDA | touch 0x38, MCP23017 0x20, VL53L1X 0x29, AS5600 0x36; 4k7 |
| 6 | I²C SCL | 400 kHz |
| 7 | DIR M3 Z1 | |
| 8 | DIR M4 Z2 | |
| 9 | LCD DC | |
| 10 | LCD CS | |
| 11 | LCD MOSI | |
| 12 | LCD SCK | |
| 13 | LCD backlight PWM | |
| 14 | Rotary encoder A | |
| 15 | Rotary encoder B | |
| 16 | Servo S1 | |
| 17 | Servo S2 | |
| 18 | Red button (stop) | |
| 19 | DIR M1 feed | USB D− (not used) |
| 20 | DIR M2 turntable | USB D+ (not used) |
| 21 | Servo S3 | |
| 38 | Servo S4 | RGB LED v1.1 |
| 39 | STEP M2 turntable | |
| 40 | STEP M3 Z1 | |
| 41 | STEP M4 Z2 | |
| 42 | TMC UART | |
| 46 | Limit switch Z2 | strapping, NC → low |
| 47 | Driver EN (active low) | 10k pull-up + emergency stop |
| 48 | STEP M1 feed | |

Channels used: LEDC 5 of 8 (4 servos + backlight), RMT 4 of 4 (STEP). Feed and turntable run a **common ramp**: the turntable is master, the feed follows scaled and leads by 1–2 %. The AS5600 corrects the slip.

**MCP23017 (U4, 0x20, +3V3):** according to the datasheet GPA7 and GPB7 can only be used as outputs.

| Pin | Signal |
|---|---|
| GPA0 | LCD RESET + touch RESET |
| GPA1 | Touch INT (input, polled) |
| GPA2 | Green button |
| GPA3 | Rewind motor M5 (output, Q7) |
| GPA4 | Light barrier (input, low = beam clear) |
| GPA5 | Emitter LS1 on (test, Q9a) |
| GPA6 | Emitter LS2 on (test, Q9b) |
| GPA7 | Spare, output only |
| GPB0 | Foot switch |
| GPB1 | Buzzer |
| GPB2 | VL53 XSHUT |
| GPB3 | Gap LED |
| GPB4 | Rotary encoder button |
| GPB5 | Emergency stop status |
| GPB6 | Stamp down |
| GPB7 | Emitter LS3 on (test, Q9c), output |

## 8 Safety

* The emergency-stop chain works in hardware (chapter 2).
* Columns, lead screws, label head and upper head are behind a fixed partial cover of printed parts with a polycarbonate roof. It is open at the front and to the right of the turntable so that jars can be inserted.
* This opening is protected by the light barrier (chapter 5a). In addition the forces are limited: Z2 moves slowly and with low current onto the lid, the centring spring holds only lightly, and the fold arm has a foam roller.
* While booting the drivers are off via the EN pull-up. The servos only get PWM after initialisation.

## Changes Rev B → Rev C (alignment with the SolidCraft model)

- Rewind motor M5 (24 V gear motor) with MOSFET at MCP GPA3, instead of a belt from the feed motor
- Light barrier variant 2: three through-beams (60/140/220 mm) in L-shape via deflection mirror, optocouplers in series at MCP GPA4, light-on, emitters testable individually
- Cover switch removed: the partial cover is fixed and can only be removed with tools (captive screws). Emergency-stop mushroom 30 mm, positive opening
- After external review: light barrier and emergency stop act in hardware via STOP_HW on TMC EN, servo OE (S2–S4) and M5. Cyclic emitter test. Q7 as 40 V FET with 1 kΩ gate resistor, 4.7 kΩ in 1206, 1N4148 as reverse protection
- Motors M2, M3, M4 and M5 below the plate: longer motor cables to the PCB in the electronics compartment
- Control console with the PCB directly below

## Changes Rev A → Rev B (external review)

**Critical**
- Brake chopper at 27 V, LMR36520 instead of AP63205, electrolytics rated 50 V
- Emergency stop in hardware (EN of the drivers + EN of the servo regulator), switch on the cover
- Z1 with T8×2 (self-locking), Z2 force limited via spring travel and "stamp down" switch
- MCP GPA7 no longer used as input
- Servo supply 6.0 V

**Important**
- DIR and limit switches directly at the ESP
- AS5600 for slip and diameter, common ramp
- Z2 moves to lid height only after wrapping
- Gap sensor: 150 Ω, differential, 950 nm
- DRV5055 at +3V3
- GY-53L1X dropped
- Heatsinks and fan
- RGB LED: board revision fixed, servo instead of STEP on GPIO38
