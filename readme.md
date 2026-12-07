# Mark 1 Line Follower: Fusion 360 Model and Print Package

A fully assembled 3D model of the Techgeeks **Mark 1** line following robot, built in Fusion 360 from the product photos, the **ARC-8 sensor manual** and the **Blueprint 01 controller board manual**. The printed parts are exported as STL files. Every joint has clearance holes and a modelled screw or fit.

> All dimensions are in **millimetres**. The model is approximate where the source material gave no dimensions (see [Known approximations](#known-approximations)).

![Mark 1 Line Follower — Perspective View](2.png)

<details open>
<summary><strong>Additional CAD Views</strong></summary>

| Top-Down View | Fusion 360 Isometric View |
|---|---|
| ![Mark 1 Line Follower — Top-Down View](1.png) | ![Mark 1 Line Follower — Fusion 360 Isometric View](3.png) |

</details>

---

## 1. Overview

| Item | Value |
|---|---|
| Layout | Wide rear drive section + long narrow truss boom + curved sensor array at the front |
| Overall length | ~142 mm (rear edge to sensor front) |
| Track (wheel outer to outer) | 120 mm |
| Overall height (ground to top) | ~34 mm |
| Drive | 2 x N20 D-shaft gearmotors (6 V, 600 rpm), rear wheel drive |
| Wheels | 30 mm dia x 20 mm wide, dimpled TPU tread |
| Controller | Techgeeks Blueprint 01 (Arduino Nano + TB6612FNG), 60 x 50 mm |
| Sensor | Techgeeks ARC-8, 8-channel analog IR array, 96.05 x 18.24 mm |
| Battery | 2S LiPo, 300-1000 mAh (**not modelled**) |
| Ground | Flat surface with a 19 mm black line under the sensor centre |

Coordinates used in this document (build frame): **X** = left/right, **Y** = rear to front, **Z** = up. The ground is at Z = -5, the chassis plate bottom is at Z = 0. The Fusion document itself is rotated so Y is up, to match Fusion's default view.

---

## 2. Printed parts


| File | Qty | Size (mm) | Material | Print orientation |
|---|---|---|---|---|
| `Chassis_Boom_Plate.stl` | 1 | 76 x 130.4 x 1.6 | PLA / PETG (black) | Flat on the bed |
| `Motor_Mount_Standoff_Frame.stl` | 1 | 76 x 49 x 15.6 | PLA / PETG (red) | Base down |
| `ARC8_Sensor_Holder.stl` | 1 | 94 x 19 x 4.5 | PLA / PETG (red) | Flat |
| `Motor_T_Clamp_R.stl` | 1 | 24 x 22 x 2 | PLA / PETG (red) | Flat |
| `Motor_T_Clamp_L.stl` | 1 | 24 x 22 x 2 | PLA / PETG (red) | Flat |
| `Wheel_R_TPU.stl` | 1 | 30 x 30 x 20 | TPU | Upright (axis vertical) |
| `Wheel_L_TPU.stl` | 1 | 30 x 30 x 20 | TPU | Upright (axis vertical) |

Print notes:
- The chassis plate is only 1.6 mm thick: use a brim and a slow first layer to avoid warping.
- Wheels are exported standing on their end so the tread prints without supports.
- The standoffs in the mount frame are modelled with **Ø2.6 mm tapped pilot holes**, 7 mm deep from both ends. Self-tap the M3 screws into them.
- The M2 pilots in the mount base (for the T-clamp screws) are only 3 mm deep. Use a brass insert or a drop of glue if the thread feels weak.
- The wheel D-bores have about 0.05 mm clearance against the shaft flat. If your TPU wheels fit loose or tight, adjust the bore.

---

## 3. Mechanical design

### 3.1 Chassis plate (black)
- **Rear section:** 76 mm wide, from Y = -24 to Y = 12 at full width, then angled corners taper to the boom at Y = 30.
- **Boom:** 24 mm wide, from Y = 30 to Y = 106.4, with **3 X-truss bays** cut through it (rib width 2.2 mm, 2.5 mm dividers, 9.5 mm half-width).
- Thickness 1.6 mm (Z = 0 to 1.6).

### 3.2 Motor mount frame (red, one printed body)
- Centre block (30 x 18 x 4.4 mm) where the boom meets the rear section.
- Two **motor saddles** (24 x 22 mm) that the motors rest on.
- Two side rails tying the saddles to the standoffs.
- **4 x M3 standoffs**, 6 mm diameter, from the chassis plate up to the controller PCB (Z = 1.6 to 17.2).

### 3.3 Motors
- N20 gearmotors, 12 x 10 mm cross-section: motor can 15 mm + gearbox 9 mm = 24 mm long.
- Mounted outboard: can from |X| = 14 to 29, gearbox from |X| = 29 to 38.
- **Gap between the two motors: 28 mm.**
- Axle height: 10 mm above the chassis plate (15 mm above ground).
- D-shaft: Ø3 mm with a 2.5 mm across-flats flat, 15 mm long, extending from |X| = 38 to 53.

### 3.4 Motor T-clamps (red, 2 printed)
- Each is a 22 mm bar lying along the motor (8 mm wide) with a cross bar at the inner end (6 mm x 22 mm).
- 2 mm thick, Z = 15 to 17, so it sits directly on the motor and under the controller PCB.
- Two **M2 screws** per clamp go through the cross bar (counterbored so the heads sit flush) into the motor saddle.

### 3.5 Wheels (TPU)
- Ø30 x 20 mm, inner face at |X| = 40 (outer face at 60).
- 20-around dimple tread in 9 staggered rows.
- D-shaped bore 13 mm deep matching the motor shaft.
- Gap from gearbox end to wheel inner face: 2.0 mm.

### 3.6 Controller board (Blueprint 01)
- PCB 60 x 50 x 1.6 mm, **M3 holes on a 52 x 42 mm pattern**.
- Sits 17.2 mm above the chassis plate (Z = 17.2 to 18.8), centred over the axle (about 1 mm forward).
- Layout follows the manual: sensor rail on the **front edge**, Arduino Nano forward with its USB-C pointing to the right, TB6612FNG module rearward, battery terminal front-left, Motor L and Motor R terminals at the rear corners, power switch on the left, LB and RB buttons at the rear, two LEDs beside the driver.

### 3.7 ARC-8 sensor array
- Board 96.05 x 18.24 mm with two Ø2 mm M2 holes **87.75 mm apart**.
- **8 reflective IR sensors on the underside**, 12 mm pitch, 1.32 mm tall.
- 10-pin header (+5V, GND, 7 to 0) at the centre, pins up through the board.
- Mounted flush with the chassis plate (Z = 0 to 1.6) at the end of the boom, rear edge at Y = 100.
- **Sensor height above the ground: about 3.7 mm** (the manual recommends 3 to 10 mm).
- Two blue power indicator LEDs at the board ends.

### 3.8 Sensor holder (red, one printed body)
- Two arms lying on the PCB ears, a raised centre block, and a **clamp plate** lying across the boom end and the ARC-8 board so the two are physically joined.
- A slot in the plate lets the header pins pass through.
- 2 x M2 clamp screws through plate and boom (with hex nuts under the boom) at X = +/-8 mm.
- 2 x M2 screws through the PCB ears (with hex nuts under the board).

---

## 4. Fasteners

All screw shanks pass through **clearance holes with a gap**, and thread into **tapped pilot holes** in the printed parts.

| Joint | Fastener | Qty | Clearance hole | Tapped / nut side |
|---|---|---|---|---|
| Controller PCB to standoffs (top) | M3 x 8 | 4 | Ø3.4 in the PCB | Ø2.6 pilot in each standoff |
| Standoff frame to chassis plate (underside) | M3 x 8 | 4 | Ø3.4 in the plate | Ø2.6 pilot in each standoff |
| Sensor holder to boom | M2 x 6 + hex nut | 2 | Ø2.4 in holder and boom | M2 nut under the boom |
| ARC-8 board to holder | M2 x 6 + hex nut | 2 | Ø2.4 in the holder (board has its own Ø2.0 holes) | M2 nut under the board |
| T-clamps to motor saddles | M2 x 14 | 4 | Ø2.4 + Ø4.4 counterbore | Ø1.7 pilot in the saddle |
| Wheels to shafts | D-shaft fit | 2 | n/a | D-bore, ~0.05 mm clearance |

**Bill of fasteners to buy:** 8 x M3 x 8, 8 x M2 x 6 (2 holder + 2 PCB + spares), 4 x M2 x 14, 4 x M2 hex nuts (AF 4.0).

---

## 5. Electronics reference 

### Blueprint 01 controller board
| Parameter | Value |
|---|---|
| Input voltage | 6 V to 14 V |
| Continuous current per motor channel | 1.2 A |
| On-board regulator | 5 V linear (LM7805) |
| Motor driver | TB6612FNG, 2 channels |
| MCU | Arduino Nano @ 16 MHz |
| Sensor input | 8 ADC pins (A0 to A7), 5V and GND on the rail |
| Buttons / LEDs | 2 push buttons, 2 status LEDs |
| Weight (assembled) | under 30 g |

A6 and A7 are analog-only on the Nano, so only A0 to A5 work as digital pins.

### Pin definitions
```cpp
#define PWMA  3
#define AIN2  4
#define AIN1  5
#define STDBY 6
#define BIN1  7
#define BIN2  8
#define PWMB  9
#define led1  11
#define led2  12
#define LB    2
#define RB    10
```
`STDBY` must be set HIGH in `setup()` or the motors will not run. Buttons use `INPUT_PULLUP` (pressed = LOW).

### Motor control function
```cpp
void motorControl(int speedA, int speedB) {
  if (speedA > 0)      { digitalWrite(AIN1, HIGH); digitalWrite(AIN2, LOW);  analogWrite(PWMA, speedA); }
  else if (speedA < 0) { digitalWrite(AIN1, LOW);  digitalWrite(AIN2, HIGH); analogWrite(PWMA, abs(speedA)); }
  else                 { digitalWrite(AIN1, HIGH); digitalWrite(AIN2, HIGH); analogWrite(PWMA, 0); }
  if (speedB > 0)      { digitalWrite(BIN1, HIGH); digitalWrite(BIN2, LOW);  analogWrite(PWMB, speedB); }
  else if (speedB < 0) { digitalWrite(BIN1, LOW);  digitalWrite(BIN2, HIGH); analogWrite(PWMB, abs(speedB)); }
  else                 { digitalWrite(BIN1, HIGH); digitalWrite(BIN2, HIGH); analogWrite(PWMB, 0); }
}
```

### ARC-8 sensor
| Parameter | Value |
|---|---|
| Channels | 8 analog IR transceivers |
| Supply | 3.3 to 5 V |
| Current | about 150 mA |
| Output | analog, 0 to VCC |
| Weight | 3 g |
| Mounting height | 3 to 10 mm above the track |
| Mounting holes | 2 x M2 |

Connect it to the SENSOR rail: 5V to 5V, GND to GND, signals 0 to 7 to A0 to A7. Reading and calibration code is in the ARC-8 manual (`analogRead` per pin, track the min and max per sensor).

### Battery
2S (7.4 V) LiPo, 300 to 1000 mAh, to the battery screw terminal. Mind the + and - markings.

---

## 6. Assembly order

1. Print all parts (section 2).
2. Tap the standoff pilots (M3) and the saddle pilots (M2) if needed.
3. Screw the motor mount frame to the chassis plate from underneath (4 x M3 x 8).
4. Place the two N20 motors on the saddles, with the gearboxes outboard.
5. Clamp each motor with its T-clamp (2 x M2 x 14 each).
6. Press the TPU wheels onto the D-shafts.
7. Fit the Nano and the TB6612 module onto the controller board sockets.
8. Screw the controller board onto the standoffs (4 x M3 x 8).
9. Bolt the ARC-8 into the sensor holder (2 x M2 through the PCB ears with nuts).
10. Clamp the holder to the boom end (2 x M2 through plate and boom with nuts).
11. Wire motors to the Motor L and R terminals, ARC-8 to the sensor rail, then connect the battery. Keep the power switch OFF while wiring.

---

## 7. Fusion 360 model

The model is one design with about 90 named bodies, all using appearances from the Fusion library. Main body names:

`Chassis Boom Plate`, `Motor Mount`, `Motor Can R/L`, `Gearbox R/L`, `Shaft R/L`, `Motor T-Clamp R/L`, `Wheel R/L`, `Controller PCB` (with `Arduino Nano`, `TB6612 Module`, terminals, buttons, LEDs and others), `ARC-8 PCB`, `IR Sensor 1..8`, `ARC-8 Bracket`, the `M3 Screw Top/Bottom` and `M2 ... Screw / Nut` fasteners, `Flat Surface` and `Track Line`.

Checks run on the final model:
- No part interferes with another except the intended 0.6 mm tab of the boom entering the ARC-8 PCB.
- Every body is a single solid.
- Every robot part is connected to the main assembly (nothing floats).

To export a part again: select its body in the browser, then right-click and choose "Save as Mesh", format STL, unit mm.

---

## 8. Known approximations

- The **ARC-8 outline** (arc height, ear and notch sizes) is taken from the dimension drawing and is close but not exact.
- The **chassis overall shape** (rear width, boom length, plate thickness) is estimated from photos; Techgeeks did not publish these dimensions.
- The **wheel tread** is round dimples, not the diamond knurl seen in the photos.
- The **battery, motor wires and the ribbon cable** between the sensor rail and the ARC-8 are not modelled.
- Wheel width and diameter come from the spec sheet (30 mm x 20 mm, +/-10%).
- The M2 pilot holes for the T-clamps are shallow (3 mm).
- The controller PCB sits only 0.2 mm above the T-clamps.

---

## 9. Sources

-  Mark 1 product page and gallery photos (reference for layout).
- hardware specification sheet (motors, battery, wheels, sensor, MCU).
