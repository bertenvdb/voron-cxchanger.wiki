# Build plan

For builders with **one printer**: never change the head and the gantry in the same step, and keep a way back.

| Phase | What | Printer / way back | Continue when |
|---|---|---|---|
| 0 | CAD: rear gantry, head, hotend module, probe mount, rear panel | prints as before | Y travel, belt heights and clearances are right |
| 1 | Print and order everything, including rear parts, docks, spares and new belts | prints as before | all parts present and test-fitted |
| 2 | Bench: head and one module on their own toolboard and tool controller, through the final connectors. Not during a print: a fault stops Klipper | prints as before | extrudes, holds print temperature for an hour, no USB drops |
| 3 | New head **at the front**, stock XY joints, one tool | refit the old toolhead | real prints are as good as before |
| 4 | Convert the gantry to the rear layout with the proven head | stock XY joints and old toolhead | one tool prints |
| 5 | One rear dock | prints with one tool | 100 tool changes, cold and hot |
| 6 | Five docks | prints with one tool | every station is reliable |
| 7 | Klipper with 5 tools and offsets | | multicolour test print succeeds |

## Keep the way back open

- Leave the old toolhead complete, **including its toolboard and umbilical**. Give the new head its own.
- Do not shorten the old belts.
- Keep the Klipper configuration of every phase in git.

Phase 3 assumes the back plate's belt slots match a 2.4. Check that in phase 0.
