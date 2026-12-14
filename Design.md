# Design

## Concept

- One CxChanger 6.11 head with the extruder drive. Only the hotend module changes.
- Eight hotend modules parked in [docks at the front](Docks), on a crossbar carried by replacement front idlers on the moving gantry.
- Stock XY joints and frame. The front idlers are replaced.
- A Cartographer probe on the head. The upstream design probes with a microswitch and needs an empty head for that; with Cartographer the machine can also probe with a tool mounted, so one tool works without any dock.
- Open: how far the head has to sit from the X beam with this crossbar and dock. See [X carriage](#x-carriage-and-probe).

## Filament and tool cables

```mermaid
flowchart LR
    S[8 spools] -->|PTFE| FP1[Fanny pack PC4-M6]
    FP1 --> DF[8 filament sensors]
    DF --> RW[Rear wall PC4-M6]
    RW -->|PTFE| M[8 hotend modules]
    M ---|4 wires per tool| A[Chameleon X5 no. 1]
    M ---|4 wires per tool| B[Chameleon X5 no. 2]
    A ---|CAN| B
    PSU[24 V PSU] -->|one XT60 cable| SPLIT[24 V split in the fanny pack]
    SPLIT --> A
    SPLIT --> B
    PI[Raspberry Pi] -->|USB-C| A
```

## Rear wall panel (being designed)

- 8x PC4-M6 for filament.
- Holes for the tool cables. No electrical connectors in the wall.
- Every cable needs strain relief at the wall. The cables move with the gantry and end directly on the board terminals.
- Line the holes (grommets or a brush) against chafing and heat loss.
- Room on the top hat rear wall, from a CAD model: 90 mm free height next to the cutout, 54 mm above it.
- The eight cables and tubes run from here over the gantry to the front. See [Docks](Docks).

## Fanny pack (being designed)

An enclosure on the outside of the rear wall, out of the heated chamber.

- Outside: 8x PC4-M6, 1x XT60 (24 V), 1x USB-C.
- Inside: two [tool controller boards](Electronics-and-wiring), a fuse per heater output and 8 filament sensors, each an Omron D2F microswitch pushed by a bearing ball.

## Toolhead

- USB toolboard on the head, fed by one 4-wire umbilical that is separate from the tool wiring.
- The umbilical runs past the rear right A/B drive and through the Z chain to the electronics bay, in one piece. No connector on the gantry.
- The Cartographer connects to the toolboard's USB port.
- Toolboard choice is open: the [Nitehawk-36](https://docs.ldomotors.com/en/Toolboard/nitehawk-36) is made for 36 mm pancake motors like the one in this head; the Nitehawk SB v2 is shaped for StealthBurner and its fan ports are on a second board. Neither fit has been checked in CAD.

## X carriage and probe

The crossbar bracket and dock set how far the head has to sit from the X beam. That has not been determined yet. Two options, not decided:

- An own carriage with Cartographer that has this depth and holds the belts.
- TAP, after checking the depth.

Details: [cad/x-carriage](https://github.com/bertenvdb/voron-cxchanger/tree/main/cad/x-carriage).

## Open points

- [Dock spacing](Docks) with the USB-C module, and the bottom part of the dock.
- Clearances of the new crossbar.
- X carriage: own with Cartographer, or TAP.
- Method for nozzle XY/Z offset calibration.
- Power and wiring of the dock fans.
