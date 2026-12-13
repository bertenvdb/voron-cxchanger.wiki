# Build plan

For builders with **one printer**: change one thing at a time and keep a way back.

| Phase | What | Printer / way back | Continue when |
|---|---|---|---|
| 0 | CAD: X carriage, front rail and dock station, hotend module, rear wall panel, fanny pack | prints as before | clearances, station spacing and cable loops are right |
| 1 | Print and order everything, including rail, docks, spares and spare belts | prints as before | all parts present and test-fitted |
| 2 | Bench: head and one module on their own toolboard and tool controller, through the final connectors. Not during a print: a fault stops Klipper | prints as before | extrudes, holds print temperature for an hour, no USB drops |
| 3 | New head on its carriage (own design or TAP adapter), one tool. No rail, no docks | refit the old carriage and toolhead | real prints are as good as before |
| 4 | Mount the front rail | take the rail off, refit the four M5x16 | one tool prints over the whole reachable bed |
| 5 | One dock station | prints with one tool | 100 tool changes, cold and hot |
| 6 | Six stations | prints with one tool | every station is reliable |
| 7 | Klipper with 6 tools and offsets | | multicolour test print succeeds |

## Keep the way back open

- Leave the old carriage and toolhead complete, **including toolboard and umbilical**. Give the new head its own.
- Do not shorten the old belts.
- Keep the Klipper configuration of every phase in git.
- Keep the gantry screws you take out.

In phase 3 the nozzle moves in Y. Check Y limits, homing and bed mesh before the first print.
