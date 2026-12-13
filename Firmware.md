# Firmware

[`firmware/klipper/reference`](https://github.com/bertenvdb/voron-cxchanger/tree/main/firmware/klipper/reference) holds other people's configuration, for reference. **Do not load it on a printer.**

- `upstream/`: the CxChanger configs for **front** docks, **4** tools (T0-T3) and a microswitch probe.
- `rear-dock-motion-parameters.cfg`: motion values for a rear layout, not verified.

This project needs rear docks, 5 tools, Cartographer, a toolboard for the head and a second board for the five heaters. Nozzle offset calibration upstream uses [klipper-toolchanger](https://github.com/viesturz/klipper-toolchanger).
