# 09_WORKFLOW_AND_PART_GATES.md — Controlled Development Pipeline

## Execution Rules
* Build strictly sequentially from `PART_01` to `PART_10`.
* Each session focuses on **one Part file only**.
* Do not build Region 2 geometry until Region 1 (`PART_04`) and Enemy AI (`PART_05`) pass full browser playtesting.

## Master Gate Progression
* **Gate 1 (Parts 01-03):** Core Movement, Web-Swinging, and Egg Sac Burden working in a greybox test bench.
* **Gate 2 (Parts 04-05):** Region 01 playable end-to-end with Fire-Ant patrols, Wasp spotlights, and Vent Checkpoint save.
* **Gate 3 (Parts 06-08):** Regions 02-04 playable including Centrifuge puzzles, Mantis Boss, and Lizard Boss.
* **Gate 4 (Parts 09-10):** Ending sequence, Web Audio, Save/Load persistence, and mobile touch controls polished for Web + APK/PC export.
