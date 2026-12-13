# Docks

Six stations at the front, on a crossbar that is part of the moving gantry. The docks move with the gantry in Z and have a fixed position in X and Y, in front of the bed. Stock XY joints and frame stay.

**Nothing here has been printed or tested. All numbers come from CAD.**

## Front rail

From [minimal3dp/m3dp-changer](https://github.com/minimal3dp/m3dp-changer), files in [cad/dock/front-rail](https://github.com/bertenvdb/voron-cxchanger/tree/main/cad/dock/front-rail).

- Two printed supports carry a 400 mm length of 2020 extrusion and pass around the vertical Z belts.
- Stock front idlers and upper Z belt clamps stay.
- On the gantry, four M5x40 screws replace four M5x16.
- Print `front-gantry-fit-coupon.stl` first.

The other route is a front idler with an integrated crossbar bracket, for example [this adapter on Printables](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) for "Chunky Alpaca" idlers (no license shown).

## Clearances in the source CAD (350)

| What | Value |
|---|---:|
| Bare rail to closed front door | 3.5 mm |
| Parked nozzle pad to front edge of the bed | 3.9 mm |
| Rail clamp to front upper frame bar, at Z 310 | 4.2 mm |
| Support arm to Z belt | 2.1 mm |
| Usable Y | about 324 mm |
| Rear of the bed out of nozzle reach | about 6 mm |

These apply to the source's modules and a head on TAP with an 11 mm adapter. Measure your own door, bed position and belts. Nothing may stick out past the front face of the rail, including dock fans and screws.

## Six stations

| Build | Station pitch |
|---|---|
| Upstream front dock, plain holder, 4 stations | 30 mm |
| minimal3dp, plain holder, 6 stations | 34 and 38 mm |
| windy0220, USB-C modules, Trident | about 55 mm |

At 55 mm, six stations take about 330 mm. The free rail between the two support clamps is 352 mm (from the source's bracket script). It fits on paper with about 11 mm on each side; check with the real module. minimal3dp reports interference with a loaded neighbour at 30 mm.

The USB-C modules are bulkier at the top than the plain holder, with a plug and a tube coupling. Check pickup and neighbour clearance with the real part.

## Cables and tubes

Every tool keeps its USB-C cable and PTFE tube, both coming from the rear wall panel. That is about the longest possible run. The loops must:

- clear the top at maximum Z
- not snag on the toolhead umbilical, the parked tools or each other
- reach the whole bed when the tool is on the head

## Dock motion parameters

| Parameter | Upstream front dock |
|---|---:|
| `dock_shift_x` | -3 |
| `dock_dodge_y` | 14 |
| `dock_safe_y` | 30 |

Starting values only. They belong to another machine and module.

## Docks at the rear (parked)

If the front position turns out to be too much in the way, the docks could move to the rear. That is more than moving the rail: the rear layout puts the changer on the rear side of the X beam, with its own XY joints, another head mounting and about 300 mm of usable Y. Files and measurements: [alternatives/rear-docks](https://github.com/bertenvdb/voron-cxchanger/tree/main/alternatives/rear-docks).
