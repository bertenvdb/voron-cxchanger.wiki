# Bill of materials, 6 tools

Same data as CSV: [bom.csv](https://github.com/bertenvdb/voron-cxchanger/blob/main/bom/bom.csv). Head quantities come from the 6.11 CAD assembly.

Column **Funssor kit** refers to the [Funssor CxChanger 6.11 CNC kit](https://funssorlab.com/products/funssor-cxchanger-cnc-machined-parts-silver-color). The shop only says it includes what is in the photo:
**Visible** = seen in the product photo, **Check** = verify when it arrives (do not order yet), **No** = buy separately.

Parts for the parked [rear docks option](https://github.com/bertenvdb/voron-cxchanger/tree/main/alternatives/rear-docks) are not listed.

## Head: CNC mechanism

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Back plate, CNC | 1 | Visible |  |
| Swing lever outer, CNC | 1 | Visible |  |
| Swing lever inner, CNC | 1 | Visible |  |
| Cover left, CNC | 1 | Visible |  |
| Cover right, CNC | 1 | Visible |  |
| Top magnet plate, CNC | 1 | Check |  |
| Spring support plate, CNC | 1 | Check |  |

## Head: drive

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| 36T extruder drive gear | 2 | Visible | CAD shows 3; the third belongs to the printed-arm alternative |
| Compression spring | 1 | Visible |  |
| Dowel pin 1.5 x 5 (coupling grooves) | 6 | Visible |  |
| HGX 17T-44T compound gear | 1 | Check |  |
| Dowel pin 3 x 16 | 2 | Check |  |
| Dowel pin 3 x 24 | 1 | Check |  |
| Bearing MR63ZZ 3 x 6 x 2.5 | 3 | Check |  |
| Bearing 683ZZ 3 x 7 x 3 | 2 | Check | CAD count includes both arm alternatives |
| N52 magnet 6 x 4 | 3 | Check | Conflict: ers-ye BOM lists 2x 6 x 6 in the back plate. Measure the pockets |
| NEMA14 36 mm pancake stepper | 1 | No |  |

## Head: fasteners

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Button head screw M3 x 22 | 4 | Check |  |
| Button head screw M3 x 16 | 1 | Check |  |
| Countersunk screw M3 x 16 | 1 | Check |  |
| Socket head screw M3 x 15 | 2 | Check |  |
| Socket head screw M3 x 8 | 2 | Check | CAD count includes both arm alternatives |
| Socket head screw M2.5 x 14 | 2 | Check |  |
| M3 nut | 3 | Check |  |
| Washer 3.2 x 6 x 0.5 | 2 | Check | CAD count includes both arm alternatives |
| M4 lock nut | 1 | Check |  |
| M4 hollow bolt (spring rod) | 1 | Check |  |
| M4 hex standoff 10 mm | 2 | Check |  |
| M4 hex standoff 14 mm | 1 | Check |  |

## Head: cooling and sensors

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| 2510 fan 24 V (heatsink) | 1 | No |  |
| 4020 blower 24 V (part cooling) | 1 | No |  |
| Micro switch (filament / pickup detection) | 1 | No | Upstream uses an Omron type |
| Cartographer probe | 1 | No | Replaces the eddy probe in the CAD; mounted on the X carriage |

## X carriage (being designed)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Printed carriage: TAP-equivalent depth, belt anchors, Cartographer mount | 1 | No | Not needed if TAP is kept; hardware follows from the design |

## Hotend modules (6x)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Bambu P1 style hotend: heatsink, heatbreak + nozzle, heater, thermistor, sock | 6 | No |  |
| Socket head screw M3 x 22 | 12 | No |  |
| Socket head screw M3 x 10, ferromagnetic (12.9) | 12 | No | Docking hooks; stainless will not hold |
| M3 nut | 24 | No |  |
| N52 magnet 6 x 4 | 18 | No |  |
| Round head pin 3 x 4 (coupling balls) | 18 | No |  |
| PTFE tube ID 2 / OD 4 | TBD | No | Length follows from routing |

## USB-C and tube coupling per module (module design open)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| USB-C breakout board | 6 | No | Board of the external module design is not named |
| USB-C cable, screw lock, e-marked 5 A | 6 | No | Length follows from routing |
| ECAS04 push-in collet with retaining clip | 6 | No | Proposed; needs its own seat in the module |
| PC4-M6 fitting and M6 heat-set insert | 6 | No | Only if the module keeps PC4-M6 instead of ECAS04 |

## Front rail on the gantry (350)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| 2020 extrusion, 400 mm | 1 | No | Ends square and deburred |
| Button head screw M5 x 40 | 4 | No | Replace four M5 x 16 on the stock gantry; for the minimal3dp supports |
| Button head screw M5, rail clamp | 4 | No | Length follows from the T-nut and profile |
| T-nut M5 for 2020 | 4 | No |  |
| Washer M5, max. 10 mm outside | 4 | No |  |

## Docks (6x), design open

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Round head pin with M3 female thread, OD 5, length 18-20 | 6 | No | Sources disagree: 18 (upstream BOM) or 20 (upstream README) |
| N52 magnet 6 x 4 | 6 | No |  |
| 2510 fan 24 V (dock cooling) | 6 | No | Enclosed printer |
| Silicone strip 10 x 2 mm, about 120 mm | 1 | No | Nozzle plugs |
| Dock screws, inserts and T-nuts | TBD | No | Follows from the dock design |

## Toolhead electronics

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| USB toolboard with its own umbilical | 1 | No | Nitehawk-36 or Nitehawk SB v2; neither fit checked in CAD |

## Rear wall panel (being designed)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| PC4-M6 fitting | 6 | No |  |
| Grommet or brush for the cable holes, with strain relief | TBD | No | Follows from the panel design |

## Fanny pack (being designed)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| FYSETC Chameleon X5 tool controller | 1 | No | Five heater outputs and five thermistor inputs: tools 1 to 5 |
| Omron D2F microswitch (filament sensor) | 6 | No | Suggested: D2F-01F, gold contacts and low operating force |
| Bearing ball for the filament sensor | 6 | No | Diameter follows from the sensor housing design |
| PC4-M6 fitting | 6 | No |  |
| XT60 panel connector (24 V) | 1 | No |  |
| USB-C panel socket | 1 | No |  |
| Fuse for the 24 V feed, at the power supply | 1 | No | Size it to the wire |

## Sixth tool and power (open)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Sixth heater and thermistor channel | 1 | No | Proposed: a spare output of the mainboard |
| 24 V power supply with headroom for six heaters | 1 | No | 6 x 48 W = 288 W; a 200 W LRS-200-24 is too small |

## Nozzle offset calibration (open)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| XY/Z offset calibrator for 6 nozzles: switch or ball probe, or camera | 1 | No | Not chosen. Cartographer does not measure XY offsets between tools |
