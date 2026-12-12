# 08_ASSET_AND_LICENSE_RULES.md — Prevent Asset & Style Drift

1. **100% Original / CC0 / MIT Assets Only:** Every script, shader, model, and sound effect must be self-authored, procedurally generated in code, or verified CC0/MIT with attribution logged in `CREDITS.md`.
2. **No High-Frequency Photo Textures:** Never apply realistic wood, metal, or fabric photo textures—they clash with the toon-ink aesthetic and bloat WebGL download size.
3. **Modular Prop Kit Standard:** All 3D props (`.glb` or procedural Three.js builders) must use flat vertex colors or a shared `512x512` master color palette atlas, normalized to `1 unit = 1 spider length`, with pivot points placed cleanly at the base.
4. **Procedural Audio First:** Use Web Audio API synthesizers for silk thwips, chitin footsteps, and ambient lab hum during browser development; swap in lightweight `.ogg`/`.mp3` SFX (`< 50KB` each) in `PART_10`.
