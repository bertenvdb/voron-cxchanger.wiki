# Print list

Material: ASA or ABS. Upstream settings: 4 walls, 60 % infill. None of these parts has been printed and verified for this project. Files are in [`3D/STL`](https://github.com/bertenvdb/voron-cxchanger/tree/main/3D/STL).

## Front idlers and crossbar

In [`3D/STL/crossbar`](https://github.com/bertenvdb/voron-cxchanger/tree/main/3D/STL/crossbar), CC BY 4.0. A `[a]` prefix means accent colour. All parts are in hand.

| File | Qty | Source |
|---|---:|---|
| `crossbar/front_idler_body_x2.stl` | 2 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/front_idler_tension_plate_x2.stl` | 2 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/front_idler_bearing_pack_x2.stl` | 2 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/crossbar_adapter_left.stl` | 1 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/crossbar_adapter_right.stl` | 1 | [front adapter](https://www.printables.com/model/1919019-voron-24-cxchanger-front-adapter) |
| `crossbar/[a]_front_idler_tension_plate_cover_x2.stl` | 2 | [Chunky Alpaca tensioners](https://www.printables.com/model/678823-voron-24-trident-chunky-alpaca-tensioners) |

## Enclosure (controller assembly)

Exported from [`controller_assembly.step`](https://github.com/bertenvdb/voron-cxchanger/blob/main/3D/Designs/controller_assembly.step) with `3D/export_stl.py`, in assembly coordinates: turn each part to a printable orientation yourself. The quantity in the file name is the number of identical bodies in the model; the model has room for eight tools.

| File | Qty | Remarks |
|---|---:|---|
| `Enclosure/enclosure_case.stl` | 1 | |
| `Enclosure/enclosure_main_lid.stl` | 1 | |
| `Enclosure/enclosure_psu_lid.stl` | 1 | |
| `Panels/panels_frame.stl` | 1 | |
| `Panels/panels_bowden_panel.stl` | 1 | |
| `Panels/panels_cable_panel.stl` | 1 | |
| `Panels/panels_strain_relief.stl` | 1 | |
| `Panels/panels_bowden_plug_x14.stl` | 14 | one plug in the file |
| `Panels/panels_cable_plug_x7.stl` | 7 | one plug in the file |
| `Filament motion sensors/filament_motion_sensors_assembly_cover.stl` | 1 | |
| `Filament motion sensors/filament_motion_sensors_pcb_cover.stl` | 1 per sensor | |
| `Filament motion sensors/filament_motion_sensors_main_body.stl` | 1 per sensor | |
| `Filament motion sensors/filament_motion_sensors_rear_cover.stl` | 1 per sensor | includes 4 small pegs |
| `Filament motion sensors/filament_motion_sensors_upper_cover.stl` | 1 per sensor | includes 4 small pegs |
| `Filament motion sensors/filament_motion_sensors_switch_sensor_trigger_block.stl` | 1 per sensor | |

The sensor parts are the modified Mellow MDM, not under a license that allows redistribution: see [SOURCES.md](https://github.com/bertenvdb/voron-cxchanger/blob/main/Docs/SOURCES.md).

## Do not print yet

| File | Qty | Remarks |
|---|---:|---|
| Docks (`3D/Designs/tools_and_docks.step`) | 1 | No STL yet. CC BY-NC 4.0. [Spacing](Docks) not verified with the USB-C module |

## Print when the CNC head is in

| File | Qty | Remarks |
|---|---:|---|
| Part cooling duct | 1 | Part of `3D/Designs/toolhead/printhead-6.11.step` ("Part cooling duct (modified)"), no STL. The carriage and probe choice may force changes |
| USB-C hotend module (external download) | 1, then 3 or 7 | Build and test one before printing the rest. Four tools first, eight later |

## Still to be designed

- X carriage with Cartographer mount (unless TAP is kept)
- Toolboard mount
- Mounting brackets for the power supply
- A second enclosure or a redesign for eight tools, with a second tool controller
