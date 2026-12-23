# Design

## Concept

- One CxChanger 6.11 head with the extruder drive. Only the hotend module changes.
- Four hotend modules first, eight later, parked in [docks at the front](Docks), on a crossbar carried by replacement front idlers on the moving gantry.
- Stock XY joints and frame. The front idlers are replaced.
- A Cartographer probe on the head. The upstream design probes with a microswitch and needs an empty head for that; with Cartographer the machine can also probe with a tool mounted, so one tool works without any dock.
- Open: how far the head has to sit from the X beam with this crossbar and dock. See [X carriage](#x-carriage-and-probe).

## Filament and tool cables

```mermaid
flowchart LR
    S[Spools] -->|PTFE| E[Enclosure: filament sensors]
    E -->|PTFE through the bowden panel| M[Hotend modules]
    M ---|4 wires per tool| A[Chameleon X5]
    PSU[24 V PSU] -->|one XT60 cable| A
    PI[Raspberry Pi] -->|USB-C| A
```

A second Chameleon X5 on CAN is needed for more than five tools.

## Enclosure (controller assembly)

An enclosure on the back of the top hat, drawn in [`3D/Designs/controller_assembly.step`](https://github.com/bertenvdb/voron-cxchanger/blob/main/3D/Designs/controller_assembly.step). Components and file names: [3D/Designs/README.md](https://github.com/bertenvdb/voron-cxchanger/blob/main/3D/Designs/README.md).

- The top hat rear wall has the same cutout as the standard Voron 2.4 rear wall, but at the bottom of the panel. The enclosure closes the print chamber there and is the inlet for the bowden tubes and tool umbilicals of eight tools.
- Holds the Chameleon X5 main board and IO board, and a 2510 fan that cools the electronics.
- Room for eight Mellow MDM filament runout/motion sensors, modified to fit side by side in the width of the standard cutout.
- Printed plugs close the positions that are not used. Printed strain relief for the cables.
- Meshes in `3D/STL/Enclosure`, `3D/STL/Panels` and `3D/STL/Filament motion sensors`, see the [Print list](Print-list).
- The cables move with the gantry and end directly on the board terminals, so every cable needs strain relief.
- The cables and tubes run from here over the gantry to the front. See [Docks](Docks).
- It is drawn for eight tools. Going from four to eight tools needs a second tool controller and a redesign of the enclosure.

## Toolhead

- USB toolboard on the head, fed by one 4-wire umbilical that is separate from the tool wiring.
- The umbilical runs past the rear right A/B drive and through the Z chain to the electronics bay, in one piece. No connector on the gantry.
- The Cartographer connects to the toolboard's USB port.
- Toolboard choice is open: the [Nitehawk-36](https://docs.ldomotors.com/en/Toolboard/nitehawk-36) is made for 36 mm pancake motors like the one in this head; the Nitehawk SB v2 is shaped for StealthBurner and its fan ports are on a second board. Neither fit has been checked in CAD.

## X carriage and probe

The crossbar bracket and dock set how far the head has to sit from the X beam. That has not been determined yet. Two options, not decided:

- An own carriage with Cartographer that has this depth and holds the belts.
- TAP, after checking the depth.

## Open points

- [Dock spacing](Docks) with the USB-C module.
- Clearances of the new crossbar.
- X carriage: own with Cartographer, or TAP.
- Method for nozzle XY/Z offset calibration.
- Power and wiring of the dock fans.
- Klipper configuration for the Chameleon X5 and the filament sensors, see [Firmware](Firmware).
