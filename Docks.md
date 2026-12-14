# Docks

Docks at the front, on a crossbar carried by replacement front idlers, so they move with the gantry in Z and have a fixed position in X and Y in front of the bed. Stock XY joints and frame stay. **The stock front idlers are replaced.**

**Nothing here has been printed or tested.**

## Front crossbar

Based on the [Voron 2.4 CxChanger front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) by Khánh Nguyễn, a remix of the ["Chunky Alpaca" tensioners](https://www.printables.com/model/678823-voron-24-trident-chunky-alpaca-tensioners) by TheVoronModder, with the [tensioner cover](https://www.printables.com/model/817589-cover-for-chunky-alpaca-tensioners) by Zett.

The meshes are in [stl/crossbar](https://github.com/bertenvdb/voron-cxchanger/tree/main/stl/crossbar), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Names and quantities are in the [Print list](Print-list).

Not checked yet:

- door clearance, nozzle clearance to the bed and Z range with this crossbar
- profile and length of the crossbar, and the hardware (see [Bill of materials](Bill-of-materials))
- belt path, tension and gantry squareness after replacing the front idlers

## Dock

Own drawing for **eight stations**, derived from a [CxChanger dock remix](https://www.printables.com/model/1904859-cxchanger-dock): [cad/dock](https://github.com/bertenvdb/voron-cxchanger/tree/main/cad/dock) and [stl/dock](https://github.com/bertenvdb/voron-cxchanger/tree/main/stl/dock). The plate is 249 x 74.7 x 6 mm and is meant to carry dock fans. Six stations are used in this build.

**Not complete: the bottom part still has to be drawn.**

## Station spacing

| Build | Station pitch |
|---|---|
| This dock, 249 mm for 8 stations | about 31 mm |
| Upstream front dock, plain holder | 30 mm |
| minimal3dp, plain holder | 34 and 38 mm |
| windy0220, USB-C modules, Trident | about 55 mm |

**Open risk.** minimal3dp reports that a loaded approach at 30 mm pitch hits the neighbouring tool, with the plain holder, and moved to 34/38 mm for that reason. The USB-C modules are bulkier still, with a plug and a tube coupling. Check pickup and neighbour clearance with two real modules before printing the full dock.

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

Starting values only. They belong to another machine, dock and module.

## Docks at the rear (parked)

If the front position turns out to be too much in the way, the docks could move to the rear. That is more than moving the dock: the rear layout puts the changer on the rear side of the X beam, with its own XY joints, another head mounting and about 300 mm of usable Y. Files and measurements: [alternatives/rear-docks](https://github.com/bertenvdb/voron-cxchanger/tree/main/alternatives/rear-docks).
