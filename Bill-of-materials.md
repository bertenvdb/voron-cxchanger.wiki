# Bill of materials, 8 tools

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
| Printed carriage: nozzle depth to match crossbar and dock, belt anchors, Cartographer mount | 1 | No | Not needed if TAP is kept; hardware follows from the design |

## Hotend modules (8x)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Bambu P1 style hotend: heatsink, heatbreak + nozzle, heater, thermistor, sock | 8 | No |  |
| Socket head screw M3 x 22 | 16 | No |  |
| Socket head screw M3 x 10, ferromagnetic (12.9) | 16 | No | Docking hooks; stainless will not hold |
| M3 nut | 32 | No |  |
| N52 magnet 6 x 4 | 24 | No |  |
| Round head pin 3 x 4 (coupling balls) | 24 | No |  |
| PTFE tube ID 2 / OD 4 | TBD | No | Length follows from routing |

## USB-C and tube coupling per module (module design open)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| USB-C breakout board | 8 | No | Board of the external module design is not named |
| USB-C cable, screw lock, e-marked 5 A | 8 | No | Length follows from routing |
| ECAS04 push-in collet with retaining clip | 8 | No | Proposed; needs its own seat in the module |
| PC4-M6 fitting and M6 heat-set insert | 8 | No | Only if the module keeps PC4-M6 instead of ECAS04 |

## Front crossbar on the gantry (to be completed)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Crossbar, 2020 extrusion, about 426 mm | 1 | No | Length derived from CAD: measure on the printer before cutting. Carried by the Chunky Alpaca based front idlers |
| Front idler and crossbar hardware: bearings, pins, screws, inserts, nuts | TBD | No | To be completed |

## Dock, 8 stations (to be completed)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Round head pin with M3 female thread, OD 5, length 18-20 | 8 | No | Sources disagree: 18 (upstream BOM) or 20 (upstream README). Upstream dock BOM; check against the new dock |
| N52 magnet 6 x 4 | 8 | No | Upstream dock BOM; check against the new dock |
| 2510 fan 24 V (dock cooling) | 8 | No | Upstream dock BOM; check against the new dock |
| Silicone strip 10 x 2 mm, about 160 mm | 1 | No | Scaled from 120 mm for six stations; check against the new dock |
| Dock screws, inserts and T-nuts | TBD | No | To be completed with the bottom part of the dock |
| Controller board for the dock fans | 1 | No | Idea: Adafruit Feather series board at the front; wiring not designed |

## Toolhead electronics

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| USB toolboard with its own umbilical | 1 | No | Nitehawk-36 or Nitehawk SB v2; neither fit checked in CAD |

## Rear wall panel (being designed)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| PC4-M6 fitting | 8 | No |  |
| Grommet or brush for the cable holes, with strain relief | TBD | No | Follows from the panel design |

## Fanny pack (being designed)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| FYSETC Chameleon X5 tool controller | 2 | No | 10 heater and 10 thermistor channels. One on USB as USB-to-CAN bridge, one on CAN |
| Omron D2F microswitch (filament sensor) | 8 | No | Suggested: D2F-01F, gold contacts and low operating force |
| Bearing ball for the filament sensor | 8 | No | Diameter follows from the sensor housing design |
| PC4-M6 fitting | 8 | No |  |
| XT60 panel connector (24 V) | 1 | No |  |
| USB-C panel socket | 1 | No |  |
| Fuse for the 24 V feed, at the power supply | 1 | No | 20 A with 2.5 mm2 wire |
| Inline fuse and holder, one per heater output | 8 | No | Heater draws 2 A at 24 V; rating to be chosen |
| CAN cable between the two tool controllers | 1 | No | Short; 120 ohm termination at both ends |

## Power

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| Mean Well LRS-600-24 power supply | 1 | No | Replaces an LRS-200-24. About 480 W with eight tools: an LRS-450-24 is too small |
| Printed mounting brackets for the power supply | TBD | No | To be designed; larger than an LRS-200 |
| 24 V cable 2.5 mm2 to the fanny pack | TBD | No | Length follows from routing |
| Mains inlet fuse, 10 A slow-blow | 1 | No | 230 V. Do not exceed the inlet rating |

## Nozzle offset calibration (open)

| Item | Qty | Funssor kit | Note |
|---|---:|---|---|
| XY/Z offset calibrator for 8 nozzles: switch or ball probe, or camera | 1 | No | Not chosen. Cartographer does not measure XY offsets between tools |
