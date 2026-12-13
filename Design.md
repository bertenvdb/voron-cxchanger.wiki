# Design

## Concept

- One CxChanger 6.11 head with the extruder drive. Only the hotend module changes.
- Six hotend modules parked in [docks at the front](Docks), on a 2020 crossbar on the moving gantry.
- Stock XY joints, front idlers and frame.
- A Cartographer probe on the head. The upstream design probes with a microswitch and needs an empty head for that; with Cartographer the machine can also probe with a tool mounted, so one tool works without any dock.
- Open: the front rail design comes from a build with TAP. See [X carriage](#x-carriage-and-probe).

## Filament and tool cables

```mermaid
flowchart LR
    S[6 spools] -->|PTFE| FP1[Fanny pack PC4-M6]
    FP1 --> DF[6 filament sensors]
    DF --> RW[Rear wall PC4-M6]
    RW -->|PTFE| M[6 hotend modules]
    M ---|tools 1 to 5, 4 wires each| X5[Chameleon X5]
    M ---|tool 6, open| H6[Sixth heater channel]
    PSU[24 V PSU] -->|XT60| X5
    PI[Raspberry Pi] -->|USB-C| X5
```

## Rear wall panel (being designed)

- 6x PC4-M6 for filament.
- Holes for the tool cables. No electrical connectors in the wall.
- Every cable needs strain relief at the wall. The cables move with the gantry and end directly on the board terminals.
- Line the holes (grommets or a brush) against chafing and heat loss.
- The six cables and tubes run from here over the gantry to the front. See [Docks](Docks).

## Fanny pack (being designed)

An enclosure on the outside of the rear wall, out of the heated chamber.

- Outside: 6x PC4-M6, 1x XT60 (24 V), 1x USB-C.
- Inside: tool controller board and 6 filament sensors, each an Omron D2F microswitch pushed by a bearing ball.

## Toolhead

- USB toolboard on the head, fed by one 4-wire umbilical that is separate from the tool wiring.
- The umbilical runs past the rear right A/B drive and through the Z chain to the electronics bay, in one piece. No connector on the gantry.
- The Cartographer connects to the toolboard's USB port.
- Toolboard choice is open: the [Nitehawk-36](https://docs.ldomotors.com/en/Toolboard/nitehawk-36) is made for 36 mm pancake motors like the one in this head; the Nitehawk SB v2 is shaped for StealthBurner and its fan ports are on a second board. Neither fit has been checked in CAD.

## X carriage and probe

The front rail design assumes TAP with an 11 mm adapter, which sets how far the head sits from the X beam. Two options, not decided:

- An own carriage with Cartographer that reproduces this depth and holds the belts.
- Keep TAP and use the source's adapter.

Details: [cad/x-carriage](https://github.com/bertenvdb/voron-cxchanger/tree/main/cad/x-carriage).

## Open points

- [Dock station](Docks) for the USB-C module.
- X carriage: own with Cartographer, or keep TAP.
- Sixth heater channel and 24 V supply, see [Electronics and wiring](Electronics-and-wiring).
- Method for nozzle XY/Z offset calibration.
- Power and wiring of the six dock fans.
