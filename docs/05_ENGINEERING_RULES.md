# 05_ENGINEERING_RULES.md — Safe Code Changes & Architecture

## 1. Directory & Module Boundaries
* `src/sim/` — **Pure Simulation Layer:** Physics wrapper (`Rapier3D`), spider controller, web pendulum solver, egg warmth state, enemy state machines, puzzle triggers. **Zero Three.js imports allowed.**
* `src/render/` — **Presentation Layer:** Three.js scene graph, toon/outline material factory, procedural/GLTF mesh loaders, particle systems (silk strands, dust motes, spider-sense ripples).
* `src/ui/` — **HUD & Input Layer:** HTML/CSS crisp vector overlay (Web Wheel SVG, Compass, Contextual Prompts, Mobile Touch Controls) bound to read-only simulation snapshots.
* `src/levels/` — **JSON Data-Driven Layouts:** Every lab room is defined in JSON (`anchors`, `props`, `patrolSplines`, `warmZones`, `triggers`) so rooms load/unload cleanly without memory bloat.

## 2. Performance Budgets (Browser & Mobile APK Target)
* **Draw Calls:** `< 120` per frame (use `THREE.InstancedMesh` for cables, bolts, test tubes, and Ant swarms).
* **Triangle Count:** `< 45,000` active triangles per loaded region.
* **Memory:** Dispose geometries and materials immediately upon passing each Vent Checkpoint (`renderer.info.memory` checked on every transition).
