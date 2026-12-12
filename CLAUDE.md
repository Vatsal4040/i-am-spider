# CLAUDE.md — Coding Discipline & AI Collaboration Rules

## 1. Prime Directive
You are building a solo-maintainable, browser-first 3D game (**PROJECT: ARACHNE-00**). Simplicity, 60 FPS WebGL performance, and strict architectural separation between **Pure Game Simulation (`src/sim/`)** and **Three.js Rendering (`src/render/`)** are non-negotiable.

## 2. Coding Discipline
* **No Monolithic Files:** Keep every module under 350 lines. Split physics math, AI state machines, UI bindings, and shader materials into dedicated files.
* **Deterministic Fixed Timestep:** All physics, silk tension, egg warmth decay, and enemy patrol timers must run inside a fixed `1/60s` (`dt = 0.01667`) simulation step—never tied to variable `requestAnimationFrame` deltas.
* **Zero Garbage Collection Spikes:** Pre-allocate `THREE.Vector3`, `THREE.Quaternion`, and `THREE.Raycaster` instances outside update loops. Never instantiate vectors inside `update(dt)`.
* **Fail-Safe Fallbacks:** Every interactive anchor point, surface normal, and checkpoint must handle edge cases gracefully (e.g., if a raycast misses, smoothly orient to world-up rather than throwing `NaN`).

## 3. Mandatory Pre-Code Checklist
Before editing any file:
1. Check `docs/06_PRESERVATION_REGISTER.md` to ensure no locked mechanics, HUD elements, or shader uniforms are overwritten.
2. Verify all variable names and constants match `docs/01_SOURCE_OF_TRUTH.md`.
3. Never introduce paid libraries, external CDN dependencies that break offline builds, or heavy PBR textures.

## 4. Diff & Verification Output
At the end of every task:
* List every file created or modified.
* Confirm zero console errors or memory leaks.
* Provide exact browser test steps matching `docs/07_ACCEPTANCE_AND_VISUAL_QA.md`.
