# 00_MASTER_GUARDRAILS.md — Rules AI Must Never Break

1. **NEVER Break Browser-First Playability:** The game must boot and run cleanly in a standard desktop/mobile browser via Vite + Three.js + Rapier3D with zero native desktop dependencies.
2. **NEVER Render Heavy Photorealistic Assets:** Do not import multi-megabyte PBR textures, normal maps, or high-poly meshes. Maintain the stylized low-poly toon + crisp black ink outline aesthetic.
3. **NEVER Invert the Color Hierarchy:** The environment must remain desaturated, cool grey-blue (`#5C6870` to `#8A969E`). High saturation is strictly reserved for the Red/Blue Spider Hero, the Amber Egg Sac, and enemy alert telegraphs.
4. **NEVER Remove the Egg Sac Burden:** The player must physically carry the egg sac at all times (unless knocked loose on hit, triggering a retrieval timer). Never turn the spider into an unburdened combat brawler.
5. **NEVER Violate Simulation/Render Decoupling:** `src/sim/` must never import `three`. All physics, AI, and silk math must run in pure TypeScript/JavaScript so future porting to Godot/Unity requires zero logic rewrites.
6. **NEVER Skip Part Gates:** Do not start `PART_0X+1` until every acceptance criterion in `PART_0X` passes visual and functional verification.
