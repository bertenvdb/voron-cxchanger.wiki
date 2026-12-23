# Electronics and wiring

Nothing on this page has been tested.

## Wire count

| Cable | Wires | Which |
|---|---:|---|
| Per hotend module | 4 | 2x heater (24 V, 48 W for a P1 style heater, 2 A), 2x thermistor |
| Toolhead umbilical | 4 | 24 V, GND/shield, USB D+, USB D- |

## Tool controller

One [FYSETC Chameleon X5](https://docs.fysetc.com/en/article/chameleon-x5-12smdty/) (main board and IO board) in the [enclosure](Design#enclosure-controller-assembly). Per board: 5 heater outputs (5 A max), 5 NTC inputs, 5 fan outputs, 10 general purpose I/O pins for filament monitoring, 24 V input 15 A max.

- One board is enough for four tools, with one channel spare. **Eight tools need a second board.** That one connects over CAN, and the enclosure needs a redesign.
- The board connects to the Klipper host over USB and runs as USB-to-CAN bridge. One USB cable to the host.
- With a second board, CAN needs 120 ohm termination at both ends. Check it on both boards.
- One fuse per heater output: the board only has a single 15 A input fuse.
- The Klipper configuration still assumes a CAN tool module per tool, see [Firmware](Firmware).

## Filament sensors

One [Mellow MDM](https://mellow.klipper.cn/en/docs/ProductDoc/ExtensionBoard/fly-mdm/build) per lane, in the enclosure. It is modified so that eight fit side by side in the width of the standard rear wall cutout. Housing parts: `3D/STL/Filament motion sensors`.

- An MDM gives two signals: filament runout and motion (clog). Per lane that is two inputs, so eight sensors need 16, and one board has 10. Pins not chosen yet.
- The MDM is not under a license that allows redistribution, see [SOURCES.md](https://github.com/bertenvdb/voron-cxchanger/blob/main/Docs/SOURCES.md).

## 24 V power

| | Power | Current at 24 V |
|---|---:|---:|
| One P1 style heater | 48 W | 2 A |
| Four heaters at the same time | 192 W | 8 A |
| Six heaters at the same time | 288 W | 12 A |
| Eight heaters at the same time | 384 W | 16 A |
| Mean Well LRS-200-24 | 200 W | 8.8 A |
| Mean Well LRS-450-24 | 450 W | 18.8 A |
| Mean Well LRS-600-24 | 600 W | 25 A |

Reference: an **LRS-600-24** in the electronics bay instead of the 200 W supply. With eight tools the load is about 480 W: 384 W heaters, about 6 W for the two tool boards and about 90 W for the rest of the printer (the last two are estimates). An LRS-450-24 is too small for that. With four tools the load is about 290 W by the same estimate: too much for the LRS-200-24, within the LRS-450-24. Which supply to use for the first build is not decided.

- One 24 V cable, 2.5 mm², with XT60 from the supply to the enclosure. Fuse it at the supply: 20 A. With eight heaters on, this cable carries about 16 A (about 8 A with four), 80 % of the fuse: little margin, so check the continuous rating of the fuse used.
- Dock fans: planned on a separate small board at the front (Adafruit Feather series). Its power and data runs are not designed.
- Mains inlet fuse: 10 A slow-blow on 230 V, never above the inlet rating. The LRS-600-24 data sheet gives 7.5 A at 230 V, and the bed heater comes on top. The figures differ on 115 V.
- Set the 115/230 V selector of the supply before first power-up.
- Size is 225 x 124 x 41 mm against 215 x 115 x 30 mm for the LRS-200-24. New brackets are needed. It has a fan: keep the airflow free.

## Safety rules

- Fuse the 24 V feed to the enclosure **at the power supply**, rated for the wire used.
- Fuse every heater output separately.
- A tool module's USB-C socket carries heater power. Never connect it to a USB device, and label both ends.
- Never plug or unplug under power.
- Strain relief on every cable at the enclosure and at the module.
- Keep Klipper `verify_heater` active and test that it trips with a tool cable disconnected.

## Toolhead umbilical

The reference is the LDO Nitehawk USB umbilical. It has an XT30(2+2) on the toolboard side and a Micro-Fit 3.0 on the USB adapter side ([pinout](https://docs.ldomotors.com/en/Toolboard/nitehawk-sb-v2)).

Route in this build: from the head past the rear right A/B drive and through the Z chain to the electronics bay, in one piece, with no connector on the gantry. Check the cable length and the room in the Z chain.
