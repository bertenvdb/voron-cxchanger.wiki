# Design

## Concept

- One CxChanger 6.11 head with the extruder drive. Only the hotend module changes.
- Five hotend modules parked in docks at the rear of the gantry.
- The changer moves to the rear side of the X beam, with its own XY joints (layout from ers-ye).
- A Cartographer probe on the head. The upstream design probes with a microswitch and needs an empty head for that; with Cartographer the machine can also probe with a tool mounted, so one tool works without any dock.

## Filament and tool cables

```mermaid
flowchart LR
    S[5 spools] -->|PTFE| FP1[Fanny pack PC4-M6]
    FP1 --> DF[5 filament sensors]
    DF --> RW[Rear wall PC4-M6]
    RW -->|PTFE| M[5 hotend modules]
    M ---|4 wires each, through holes in the rear wall| X5[Chameleon X5]
    PSU[24 V PSU] -->|XT60| X5
    PI[Raspberry Pi] -->|USB-C| X5
```

## Rear wall panel (being designed)

- 5x PC4-M6 for filament.
- Holes for the tool cables. No electrical connectors in the wall.
- Every cable needs strain relief at the wall. The cables move with the gantry and end directly on the board terminals.
- Line the holes (grommets or a brush) against chafing and heat loss.

## Fanny pack (being designed)

An enclosure on the outside of the rear wall, out of the heated chamber.

- Outside: 5x PC4-M6, 1x XT60 (24 V), 1x USB-C.
- Inside: tool controller board and 5 filament sensors, each an Omron D2F microswitch pushed by a bearing ball.

## Toolhead

- USB toolboard on the head, fed by one 4-wire umbilical that is separate from the tool wiring.
- The Cartographer connects to the toolboard's USB port.
- Toolboard choice is open: the [Nitehawk-36](https://docs.ldomotors.com/en/Toolboard/nitehawk-36) is made for 36 mm pancake motors like the one in this head; the Nitehawk SB v2 is shaped for StealthBurner and its fan ports are on a second board. Neither fit has been checked in CAD.

## Open points

- [Rear dock design](Rear-docks).
- Belt slots of the head back plate (made for a Trident) not yet checked on a 2.4.
- Method for nozzle XY/Z offset calibration.
- Power and wiring of the five dock fans.
