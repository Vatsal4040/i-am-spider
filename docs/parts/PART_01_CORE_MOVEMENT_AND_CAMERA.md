# PART_01_CORE_MOVEMENT_AND_CAMERA.md
## Objective
Initialize the Vite + TypeScript + Three.js + Rapier3D project, build the toon-ink render pipeline, create the red/blue spider hero mesh with procedural 6-leg IK animation, and implement omni-surface crawling + predictive leap + behind-and-above TPP camera.

## Deliverables
* `src/render/ToonPipeline.ts` (3-band cel shader + inverted-hull black outline + desaturated grey fog).
* `src/sim/SpiderController.ts` (surface-normal alignment across flat desks and vertical cylinders, `WASD` movement, `Space` predictive leap).
* `src/render/CameraRig.ts` (behind-and-above camera matching reference framing).

## Execution Prompt
> "Execute `PART_01_CORE_MOVEMENT_AND_CAMERA.md`. Initialize the decoupled `src/sim/` and `src/render/` architecture using Three.js and Rapier3D. Build a test desk with a vertical glass beaker and C-clamp using our 3-band toon shader and black ink outlines. Implement the red-and-blue jumping spider hero with procedural 6-leg movement, omni-surface wall crawling, predictive leap arc, and behind-and-above third-person camera. Verify all gates in `docs/07_ACCEPTANCE_AND_VISUAL_QA.md`."
