# Bill of materials, 4 tools first, 8 later

Same data as CSV: [bom.csv](https://github.com/bertenvdb/voron-cxchanger/blob/main/Docs/bom.csv). Head quantities come from the 6.11 CAD assembly.

Quantities are given for four tools (the first build) and for eight tools (later). Parts that are not per tool have the same quantity in both columns.

Column **Funssor kit** refers to the [Funssor CxChanger 6.11 CNC kit](https://funssorlab.com/products/funssor-cxchanger-cnc-machined-parts-silver-color). The shop only says it includes what is in the photo:
**Visible** = seen in the product photo, **Check** = verify when it arrives (do not order yet), **No** = buy separately.

## Head: CNC mechanism

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| Back plate, CNC | 1 | 1 | Visible | Ordered with the CNC head |
| Swing lever outer, CNC | 1 | 1 | Visible | Ordered with the CNC head |
| Swing lever inner, CNC | 1 | 1 | Visible | Ordered with the CNC head |
| Cover left, CNC | 1 | 1 | Visible | Ordered with the CNC head |
| Cover right, CNC | 1 | 1 | Visible | Ordered with the CNC head |
| Top magnet plate, CNC | 1 | 1 | Check | Ordered with the CNC head |
| Spring support plate, CNC | 1 | 1 | Check | Ordered with the CNC head |

## Head: drive

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| 36T extruder drive gear | 2 | 2 | Visible | CAD shows 3; the third belongs to the printed-arm alternative |
| Compression spring | 1 | 1 | Visible |  |
| Dowel pin 1.5 x 5 (coupling grooves) | 6 | 6 | Visible |  |
| HGX 17T-44T compound gear | 1 | 1 | Check |  |
| Dowel pin 3 x 16 | 2 | 2 | Check |  |
| Dowel pin 3 x 24 | 1 | 1 | Check |  |
| Bearing MR63ZZ 3 x 6 x 2.5 | 3 | 3 | Check |  |
| Bearing 683ZZ 3 x 7 x 3 | 2 | 2 | Check | CAD count includes both arm alternatives |
| N52 magnet 6 x 4 | 3 | 3 | Check | Conflict: ers-ye BOM lists 2x 6 x 6 in the back plate. Measure the pockets |
| NEMA14 36 mm pancake stepper | 1 | 1 | No | Ordered with the CNC head |

## Head: fasteners

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| Button head screw M3 x 22 | 4 | 4 | Check |  |
| Button head screw M3 x 16 | 1 | 1 | Check |  |
| Countersunk screw M3 x 16 | 1 | 1 | Check |  |
| Socket head screw M3 x 15 | 2 | 2 | Check |  |
| Socket head screw M3 x 8 | 2 | 2 | Check | CAD count includes both arm alternatives |
| Socket head screw M2.5 x 14 | 2 | 2 | Check |  |
| M3 nut | 3 | 3 | Check |  |
| Washer 3.2 x 6 x 0.5 | 2 | 2 | Check | CAD count includes both arm alternatives |
| M4 lock nut | 1 | 1 | Check |  |
| M4 hollow bolt (spring rod) | 1 | 1 | Check |  |
| M4 hex standoff 10 mm | 2 | 2 | Check |  |
| M4 hex standoff 14 mm | 1 | 1 | Check |  |

## Head: cooling and sensors

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| 2510 fan 24 V (heatsink) | 1 | 1 | No |  |
| 4020 blower 24 V (part cooling) | 1 | 1 | No |  |
| Micro switch (filament / pickup detection) | 1 | 1 | No | Upstream uses an Omron type |
| Cartographer probe | 1 | 1 | No | Replaces the eddy probe in the CAD; mounted on the X carriage |

## X carriage (being designed)

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| Printed carriage: nozzle depth to match crossbar and dock, belt anchors, Cartographer mount | 1 | 1 | No | Not needed if TAP is kept; hardware follows from the design |

## Hotend modules

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| Bambu P1 style hotend: heatsink, heatbreak + nozzle, heater, thermistor, sock | 4 | 8 | No |  |
| Socket head screw M3 x 22 | 8 | 16 | No |  |
| Socket head screw M3 x 10, ferromagnetic (12.9) | 8 | 16 | No | Docking hooks; stainless will not hold |
| M3 nut | 16 | 32 | No |  |
| N52 magnet 6 x 4 | 12 | 24 | No |  |
| Round head pin 3 x 4 (coupling balls) | 12 | 24 | No |  |
| PTFE tube ID 2 / OD 4 | TBD | TBD | No | Length follows from routing |

## USB-C and tube coupling per module (module design open)

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| USB-C breakout board | 4 | 8 | No | Board of the external module design is not named |
| USB-C cable, screw lock, e-marked 5 A | 4 | 8 | No | Length follows from routing |
| ECAS04 push-in collet with retaining clip | 4 | 8 | No | Proposed; needs its own seat in the module |
| PC4-M6 fitting and M6 heat-set insert | 4 | 8 | No | Only if the module keeps PC4-M6 instead of ECAS04 |

## Front crossbar on the gantry

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| Crossbar, 2020 extrusion, about 426 mm | 1 | 1 | No | Length derived from CAD: measure on the printer before cutting. Carried by the Chunky Alpaca based front idlers. Parts in hand |
| Front idler and crossbar hardware: bearings, pins, screws, inserts, nuts | TBD | TBD | No | Parts in hand |

## Docks (from CxChanger for RatRig, to be completed)

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| Round head pin with M3 female thread, OD 5, length 18-20 | 4 | 8 | No | Sources disagree: 18 (upstream BOM) or 20 (upstream README). Upstream dock BOM; check against 3D/Designs/tools_and_docks.step |
| N52 magnet 6 x 4 | 4 | 8 | No | Upstream dock BOM; check against 3D/Designs/tools_and_docks.step |
| 2510 fan 24 V (dock cooling) | 4 | 8 | No | Upstream dock BOM; check against 3D/Designs/tools_and_docks.step |
| Silicone strip 10 x 2 mm, about 160 mm | TBD | 1 | No | Scaled from 120 mm for six stations; check against 3D/Designs/tools_and_docks.step |
| Dock screws, inserts and T-nuts | TBD | TBD | No | To be completed from 3D/Designs/tools_and_docks.step |
| Controller board for the dock fans | 1 | 1 | No | Idea: Adafruit Feather series board at the front; wiring not designed |

## Enclosure (controller assembly)

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| Printed parts: case, lids, panels, strain relief, plugs, sensor housings | 1 | 1 | No | 15 STL files in 3D/STL/Enclosure, Panels and Filament motion sensors; plug quantities are in the file names (x14, x7) |
| Fan 2510 24 V (electronics cooling) | 1 | 1 | No | The CAD model is a McMaster-Carr 1939K18; the fan type is not chosen |
| FYSETC Chameleon X5 (main board and IO board) | 1 | 2 | No | One board has 5 heater outputs and 5 thermistor inputs: enough for four tools (five with one spare). A second board over CAN is needed for eight tools. On USB as USB-to-CAN bridge. The Klipper config does not support it yet |
| Mellow FLY-MDM filament motion sensor, modified | 4 | 8 | No | Printed housing from 3D/STL/Filament motion sensors. Which Mellow parts are reused: to be completed |
| Encoder disk 5 slots (Mellow encoder_5_3.5mm) | 4 | 8 | No | Check: bought or printed |
| PC4-M6 fitting | 4 | 8 | No | Check against the bowden panel in controller_assembly.step |
| XT60 panel connector (24 V) | 1 | 1 | No | Carried over from the earlier fanny pack design: check against the enclosure |
| USB-C panel socket | 1 | 1 | No | Carried over from the earlier fanny pack design: check against the enclosure |
| Inline fuse and holder, one per heater output | 4 | 8 | No | Carried over from the earlier fanny pack design. Heater draws 2 A at 24 V; rating to be chosen |

## Toolhead electronics

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| USB toolboard with its own umbilical | 1 | 1 | No | Nitehawk-36 or Nitehawk SB v2; neither fit checked in CAD |

## Power

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| Mean Well LRS-600-24 power supply | 1 | 1 | No | Replaces an LRS-200-24. About 480 W with eight tools: an LRS-450-24 is too small |
| Fuse for the 24 V feed, at the power supply | 1 | 1 | No | 20 A with 2.5 mm2 wire |
| Printed mounting brackets for the power supply | TBD | TBD | No | To be designed; larger than an LRS-200 |
| 24 V cable 2.5 mm2 to the enclosure | TBD | TBD | No | Length follows from routing |
| Mains inlet fuse, 10 A slow-blow | 1 | 1 | No | 230 V. Do not exceed the inlet rating |

## Nozzle offset calibration (open)

| Item | Qty 4 tools | Qty 8 tools | Funssor kit | Note |
|---|---:|---:|---|---|
| XY/Z offset calibrator for 8 nozzles: switch or ball probe, or camera | 1 | 1 | No | Not chosen. Cartographer does not measure XY offsets between tools |
