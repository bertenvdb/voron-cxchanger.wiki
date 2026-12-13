# Electronics and wiring

Nothing on this page has been tested.

## Wire count

| Cable | Wires | Which |
|---|---:|---|
| Per hotend module | 4 | 2x heater (24 V, 48 W for a P1 style heater, 2 A), 2x thermistor |
| Toolhead umbilical | 4 | 24 V, GND/shield, USB D+, USB D- |

## Tool controller

Reference: [FYSETC Chameleon X5](https://docs.fysetc.com/en/article/chameleon-x5-12smdty/), connected to the Klipper host over USB.

- 5 heater outputs (5 A max), 5 NTC inputs, 5 fan outputs, general purpose I/O for the filament sensors.
- Filament sensor per lane: an Omron D2F microswitch pushed by a bearing ball. Suggested variant: D2F-01F (gold contacts for signal currents, low operating force).
- Input 24 V, 15 A max.

## The sixth tool

The Chameleon X5 stops at five heaters. Not decided yet:

- A free heater output and thermistor input on the mainboard. Needs a 4-wire run from the fanny pack to the electronics bay.
- A second small board in the fanny pack.
- A controller with six or more channels instead of the X5.

## 24 V power

| | Power | Current at 24 V |
|---|---:|---:|
| One P1 style heater | 48 W | 2 A |
| Six heaters at the same time | 288 W | 12 A |
| Mean Well LRS-200-24 | 200 W | 8.8 A |

The heaters alone exceed an LRS-200-24, before motors, fans and boards. Check which supply the printer has.

## Safety rules

- Fuse the 24 V feed to the fanny pack **at the power supply**, rated for the wire used.
- A tool module's USB-C socket carries heater power. Never connect it to a USB device, and label both ends.
- Never plug or unplug under power.
- Strain relief on every cable at the rear wall and at the module.
- Keep Klipper `verify_heater` active and test that it trips with a tool cable disconnected.

## Toolhead umbilical

The reference is the LDO Nitehawk USB umbilical. It has an XT30(2+2) on the toolboard side and a Micro-Fit 3.0 on the USB adapter side ([pinout](https://docs.ldomotors.com/en/Toolboard/nitehawk-sb-v2)).

Route in this build: from the head past the rear right A/B drive and through the Z chain to the electronics bay, in one piece, with no connector on the gantry. Check the cable length and the room in the Z chain.
