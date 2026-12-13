# Rear docks

**No rear dock CAD exists in any of the sources.** It has to be designed. This page holds what is known.

## Why the head moves to the back of the X beam

The rear layout (from ers-ye) puts the hotend-changing mechanism on the rear side of the X beam, with its own XY joints.

Position relative to the centre of the Y carriage (+ is rearward), measured from CAD:

| | Stock 2.4 with StealthBurner | ers-ye rear layout |
|---|---:|---:|
| X beam centre | +16 mm | -35 mm |
| Nozzle | -36 mm | +10 mm |

Nozzle reach moves about **46 mm rearward**. With unchanged Y endstops and limits, about **300 mm** of usable Y remains; the space behind the bed is where the docks go.

Assumption, not measured on a printer: Y endstops and travel limits stay where they are.

## Constraints for the dock design

- The docks mount on the gantry. The gantry of a 2.4 moves in Z.
- The USB-C modules are bulkier at the top than the plain holder, with a plug and a PTFE fitting. Check pickup and neighbour clearance with the real module.
- Station pitch in existing builds: 30 mm (upstream), 34/38 mm (minimal3dp), about 55 mm (windy0220, USB-C modules, Trident). minimal3dp reports interference with a loaded neighbour at 30 mm.

## Dock motion parameters

| Parameter | Upstream (front) | ers-ye (rear) |
|---|---:|---:|
| `dock_shift_x` | -3 | 3 |
| `dock_dodge_y` | 14 | -14 |
| `dock_safe_y` | 30 | -30 |

The rear values are the front values mirrored. Neither source states that the rear values were verified against a particular dock.
