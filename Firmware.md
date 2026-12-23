# Firmware

[`Code/klipper/cxchanger`](https://github.com/bertenvdb/voron-cxchanger/tree/main/Code/klipper/cxchanger) is this project's own Klipper configuration. It is **not tested**.

- It is written for **two tools**, on purpose. More tools are added by copying the per-tool blocks.
- It still assumes a CAN tool module per tool (`pins.cfg`, `extruders.cfg`) and one Mellow MDM on the shared feed (`mdm.cfg`). The planned hardware is one Chameleon X5 and one MDM per tool, so these files need to be adapted.
- Mainboard pins and dock coordinates are placeholders.
- The dock motion sequence is modelled on the upstream `toolchange.cfg` of [cx330-TXY/CxChanger](https://github.com/cx330-TXY/CxChanger/blob/main/klipper/toolchange.cfg); origin in [SOURCES.md](https://github.com/bertenvdb/voron-cxchanger/blob/main/Docs/SOURCES.md).
- The upstream configs are for front docks, **4** tools (T0-T3) and a microswitch probe. Nozzle offset calibration upstream uses [klipper-toolchanger](https://github.com/viesturz/klipper-toolchanger).

Usage: copy the `cxchanger/` folder next to `printer.cfg` and add `[include cxchanger/cxchanger.cfg]`. Do not load the config on a printer before it has been checked.
