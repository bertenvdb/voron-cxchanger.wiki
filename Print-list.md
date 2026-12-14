# Print list

Material: ASA or ABS. Upstream settings: 4 walls, 60 % infill. None of these parts has been printed and verified for this project. Files are in [`stl`](https://github.com/bertenvdb/voron-cxchanger/tree/main/stl).

## Print now (fit test)

| File | Qty | Purpose |
|---|---:|---|
| `hotend-module/hotend-holder.stl` | 1 | Fit reference for the coupling. The eight final modules are the [USB-C version](USB-C-hotend-module) |

## Front idlers and crossbar

In [`stl/crossbar`](https://github.com/bertenvdb/voron-cxchanger/tree/main/stl/crossbar), CC BY 4.0. A `[a]` prefix means accent colour.

| File | Qty | Source |
|---|---:|---|
| `crossbar/front_idler_body_x2.stl` | 2 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/front_idler_tension_plate_x2.stl` | 2 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/front_idler_bearing_pack_x2.stl` | 2 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/crossbar_adapter_left.stl` | 1 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/crossbar_adapter_right.stl` | 1 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/[a]_front_idler_cover_x2.stl` | 2 | [tensioner cover](https://www.printables.com/model/817589-cover-for-chunky-alpaca-tensioners) |

## Do not print yet

| File | Qty | Remarks |
|---|---:|---|
| `dock/8-tool dock.stl` | 1 | Bottom part still to be drawn, and [spacing](Docks) not verified |

## Print when the CNC kit is in

| File | Qty | Remarks |
|---|---:|---|
| `toolhead/part-cooling-duct.stl` | 1 | Contains a second 0.4 mm body (28.6 x 17 mm), probably a bridging layer; check in the slicer. The carriage and probe choice may force changes |
| USB-C hotend module (external download) | 1, then 7 | Build and test one before printing the rest |

## Still to be designed

- Bottom part of the dock
- X carriage with Cartographer mount (unless TAP is kept)
- Toolboard mount
- Top hat rear panel
- Fanny pack
- Mounting brackets for the 600 W power supply
