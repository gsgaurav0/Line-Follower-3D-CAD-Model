# Mark 1 Line Follower

An editable Autodesk Fusion reconstruction of the TechGeeks Mark 1 line-following robot. Two N20 gearmotors drive the wheels. A sliding spine carries the ARC-8 infrared array ahead of the axle, so you can explore how sensor position changes the chassis layout.

[Open the CAD model](Mark1.f3d) · [Get the P1S print plate](PrintBed/Mark1-R2-Mechanical-P1S.3mf) · [Browse individual STLs](Print) · [Read the illustrated review](Mark1-Review.pdf) · [Download the parts register](Mark1-Register.xlsx)

![Mark 1 assembly viewed from the front right](Mark1-front-right.png)

> **Prototype status** — The model combines published dimensions, derived values and estimated interfaces. Check the fit against your hardware before printing a full set. This repository covers mechanical design and component placement. Firmware and electrical schematics are outside its scope.

## Design dimensions

| Feature | Nominal value |
| --- | --- |
| Width across tyres | 140 mm |
| Wheel centre spacing | 120 mm |
| Complete wheel | 30 mm diameter × 20 mm wide, with ±10% size variation |
| Motor output | 3 mm D-shaft |
| Sliding spine | 112 × 34 × 3 mm |
| Axle to ARC-8 mounting line | 110, 120 or 130 mm in the example positions |
| Blueprint 01 board | 60 × 50 mm |

| Top view | Underside |
| --- | --- |
| ![Top](Photos/Mark1-12-views/White/Mark1-04-Top.png) | ![Underside](Photos/Mark1-12-views/White/Mark1-08-Underside.png) |

## Print the mechanical parts

Open the [R2 mechanical plate](PrintBed/Mark1-R2-Mechanical-P1S.3mf) to start with all nine pieces arranged together. For a custom layout, import the STLs below in **millimetres at 100% scale**. The material suggestions come from the original design register.

| Part | Quantity | Suggested material | What to check |
| --- | ---: | --- | --- |
| [F01 drive tray](Print/F01-Tray.stl) | 1 | Black PLA+ | Motor case fit and tyre clearance |
| [F02 guide arch](Print/F02-Guide.stl) | 1 | Red PLA+ | Free movement of the spine |
| [F03L left cap](Print/F03L-T-cap.stl) and [F03R right cap](Print/F03R-T-cap.stl) | 1 each | Red PLA+ | Keyed seats and M3 hole alignment |
| [S01 sliding spine](Print/S01-Spine.stl) | 1 | Black PETG | Straight rails and sliding clearance |
| [S02 sensor saddle](Print/S02-Saddle.stl) | 1 | Red PLA+ | ARC-8 mounting holes and header access |
| [W01 wheel hub](Print/W01-Hub-x2.stl) | 2 | Black PLA | Test one D-bore on the actual shaft first |
| [K01 optional skid](Print/K01-Optional-skid.stl) | 1 if needed | Black PETG | Ground contact and sensor height |

The plate already contains both hubs. Skip them if you have complete compatible wheels. The rubber tyres are separate purchased parts. Review the printer, filament, orientation and supports in your slicer before printing.

## Hardware and assembly

The [24-line parts register](Mark1-Register.xlsx) lists quantities, sourcing notes, fit assumptions, mass estimates and tool-access checks. Use the [illustrated review](Mark1-Review.pdf) alongside it when comparing the model to your parts.

1. **Fit the drive unit.** Trial-fit two N20 gearmotors (6 V, 600 rpm in the model) in the tray. Match each T-cap to its side and check that both wheels turn freely.
2. **Position the sensor.** Slide the spine through the guide and check the saddle fit. The ARC-8 mount uses two proposed M2 × 6 screws from below and two M2 nuts. Check sensor height and cable clearance. The guide has no positive clamp or stop, so verify retention before a running test.
3. **Check the controller stack.** Align the Blueprint 01 board over the caps. The model uses four M3 × 10 screws, four spacers and four nuts. Check thread engagement and clearance around the USB-C Nano module and TB6612FNG driver.
4. **Check the running layout.** Allow room for the motor leads, 10-way sensor loom and removable battery strap. The 2S battery is an example envelope. Measure your pack and check lead reach across the full intended spine travel.

| Drive unit | Fastener access | Wheel detail |
| --- | --- | --- |
| ![Drive unit](Photos/Mark1-12-views/White/Mark1-10-Drive-unit.png) | ![Fastening detail](Photos/Mark1-12-views/White/Mark1-09-Fastening-detail.png) | ![Wheel detail](Photos/Mark1-12-views/White/Mark1-12-Wheel-detail.png) |

## Edit or regenerate in Autodesk Fusion

Open [Mark1.f3d](Mark1.f3d) for the native parts and design history. The local archive starts without the seven-row configuration table.

1. Put [Mark1.py](Mark1.py) and [Mark1.manifest](Mark1.manifest) together in a folder named `Mark1`.
2. In Fusion, open **Scripts and Add-Ins**, add the script folder with the supplied archive active. The script uses Fusion's Python API.
3. Choose the `ACTION` setting at the top of the script according to the task, then run **Mark1**.

| Setting | Behaviour |
| --- | --- |
| `AUTO` (default) | Adds configurations to the active unconfigured Mark 1 archive. Otherwise builds a new design. |
| `TABLE` | Adds only the configuration rows to the unconfigured project archive. |
| `BUILD` | Creates a new design using the dimensions in `master()` and writes local exports beside the script. |

Return the slider to zero travel before changing `E_H`. Enter the absolute distance from the axle to the sensor mounting line. The three sample positions are design checks, not mechanical limits.

A fresh build generates native CAD, STEP files, meshes, views and a check log. The PDF and spreadsheet describe the original build and stay unchanged when you edit the model. In the parameter names, `P_` means published, `D_` means derived and `E_` means estimated or proposed.

## Gallery

[Full-size contact sheet](Mark1-gallery.png) · [12 white-background renders](Photos/Mark1-12-views/White) · [12 transparent PNGs](Photos/Mark1-12-views/Transparent)

| Front right | Front left | Rear quarter |
| --- | --- | --- |
| ![Front right](Photos/Mark1-12-views/White/Mark1-01-Front-right.png) | ![Front left](Photos/Mark1-12-views/White/Mark1-02-Front-left.png) | ![Rear quarter](Photos/Mark1-12-views/White/Mark1-03-Rear-quarter.png) |
| **Front** | **Right side** | **Rear** |
| ![Front](Photos/Mark1-12-views/White/Mark1-05-Front.png) | ![Right side](Photos/Mark1-12-views/White/Mark1-06-Right-side.png) | ![Rear](Photos/Mark1-12-views/White/Mark1-07-Rear.png) |

![Front low](Photos/Mark1-12-views/White/Mark1-11-Front-low.png)
