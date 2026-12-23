# Hotend module with USB-C

One module per tool: the CxChanger hotend module with a tube coupling and a USB-C board that carries heater and thermistor.

## Where to get it

Not included in this repository. Download it yourself (MakerWorld login required):

- [Original: Bowden connector + USB-C board](https://makerworld.com/en/models/3136895-multi-color-hotend-module-for-heat-exchanger-cx330) by windy0220, released 2026-08-05
- [Variant: heat-set insert for a PC4-M6 fitting](https://makerworld.com/en/models/3162478-multi-color-hotend-module-cx330-txy) by camaratab155, released 2026-08-12

License on MakerWorld: **CC BY-NC-SA**. The design is a remix of GPL-3.0 work, so the two licenses conflict. This repository is public and GPL-3.0, so these files are not included.

The designer states that it takes the Bambu Lab (P1 style) hotend and that the USB-C board is an off-the-shelf part from Taobao. The exact board is not named.

## Tube coupling: ECAS04 (proposed)

An ECAS04 collet instead of a PC4-M6 fitting on the module:

- lower and lighter on the tool
- play of the tube in the collet does not affect retraction, because the tool's coupling sits upstream of the drive gears

Neither external design is drawn for it. The module needs its own seat and a clip that keeps the collet closed. A module drawn from the GPL-3.0 holder, not from the CC BY-NC-SA files, can be published in this repository. Whether the enclosure keeps PC4-M6 fittings is still to be checked.

## Check before buying all modules

1. **Fit on 6.11.** The remix was published three days after the first 6.11 head and predates the corrected one (2026-09-29). Compare its coupling balls, magnets and hooks with [the 6.11 head](https://github.com/bertenvdb/voron-cxchanger/blob/main/3D/Designs/toolhead/printhead-6.11.step).
2. **Board pinout.** Find out which contacts carry the heater and which the thermistor, and the current rating.
3. **Heater current** of the hotend you buy, against the board and cable rating.
4. **Width** with plug and tube coupling. It sets the [station pitch](Docks).

## Electrical rules

This puts 24 V heater power on a connector that looks like USB. Heater and thermistor share one moving cable.

- Never plug a tool cable into a real USB device, or a USB device into the printer's tool ports. Label and colour both ends.
- Never plug or unplug under power. USB-C contacts are not made to break a 24 V load.
- Use cables with screw lock, or clamp the plug. An intermittent contact heats the connector and disturbs the thermistor.
- Use e-marked 5 A cables with a temperature rating suited to the chamber.
- Fuse each heater channel at the controller side.
- See also [Electronics and wiring](Electronics-and-wiring).
- Keep Klipper `verify_heater` active and test that it trips with a tool cable disconnected.
