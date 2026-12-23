# Docks

Docks at the front, on a crossbar carried by replacement front idlers, so they move with the gantry in Z and have a fixed position in X and Y in front of the bed. Stock XY joints and frame stay. **The stock front idlers are replaced.**

**Nothing here has been printed or tested.**

## Front crossbar

Based on the [Voron 2.4 CxChanger front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) by Khánh Nguyễn, a remix of the ["Chunky Alpaca" tensioners](https://www.printables.com/model/678823-voron-24-trident-chunky-alpaca-tensioners) by TheVoronModder. The idler cover is from the Chunky Alpaca tensioners.

The meshes are in [3D/STL/crossbar](https://github.com/bertenvdb/voron-cxchanger/tree/main/3D/STL/crossbar), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Names and quantities are in the [Print list](Print-list). All parts for the crossbar are in hand.

Not checked yet:

- door clearance, nozzle clearance to the bed and Z range with this crossbar
- length of the 2020 crossbar (about 426 mm from CAD, not measured) and the hardware (see [Bill of materials](Bill-of-materials))
- belt path, tension and gantry squareness after replacing the front idlers

## Docks

The docks come from [CxChanger for RatRig](https://www.printables.com/model/1939260-cxchanger-for-ratrig) by Jung Gun Ahn, licensed [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): **no commercial use**. The source file is in [Source Files](https://github.com/bertenvdb/voron-cxchanger/tree/main/Source%20Files), the extracted docks in [`3D/Designs/tools_and_docks.step`](https://github.com/bertenvdb/voron-cxchanger/blob/main/3D/Designs/tools_and_docks.step).

The extract has **four stations at a pitch of 30 mm** and is 120 mm wide (measured from the CAD). That is enough for the first four tools. For eight tools the docks have to be extended or doubled. There is no STL export of the docks yet.

## Station spacing

| Build | Station pitch |
|---|---|
| These docks, 4 stations | 30 mm |
| Upstream front dock, plain holder | 30 mm |
| minimal3dp, plain holder | 34 and 38 mm |
| windy0220, USB-C modules, Trident | about 55 mm |

**Open risk, and it decides whether the tools fit.** minimal3dp reports that a loaded approach at 30 mm pitch hits the neighbouring tool, with the plain holder, and moved to 34/38 mm for that reason. The USB-C modules are bulkier still, with a plug and a tube coupling. Check pickup and neighbour clearance with two real modules before printing the full dock.

With about 350 mm of X travel, eight stations can be at most about 50 mm apart (7 x 50 = 350). The 55 mm that windy0220 uses would not fit (7 x 55 = 385). Measure the module width with plug and tube coupling first.

## Cables and tubes

Every tool keeps its USB-C cable and PTFE tube, both coming from the [enclosure](Design#enclosure-controller-assembly). That is about the longest possible run. The loops must:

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
