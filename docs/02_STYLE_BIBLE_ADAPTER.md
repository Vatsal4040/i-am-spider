# 02_STYLE_BIBLE_ADAPTER.md — Preserving Original Art Direction

## 1. Visual Reference Alignment
Every scene must match the locked gameplay reference:
* **Camera Framing:** Close third-person behind-and-above view so the red-and-blue spider and glowing amber egg sac dominate the lower-center foreground, establishing immediate scale against oversized lab props.
* **Toon + Ink Shader Recipe:**
  * Use `THREE.MeshToonMaterial` with a custom 3-band gradient map (`[0.35, 0.72, 1.0]`) for clean cel-shaded lighting.
  * Apply `OutlineEffect` (inverted-hull black outlines, `thickness: 0.0035`, `color: #111417`) to all foreground props, cables, and characters.
* **Minimalist Environment Discipline:**
  * Keep desks and shelves uncluttered. Use large, readable geometric silhouettes (beakers, clamps, microscope blocks, cables, wall vents).
  * Apply subtle depth-of-field / exponential fog (`THREE.FogExp2(0x6e7b82, 0.012)`) so distant shelves soften naturally without GPU cost.

## 2. Color Palette Tokens
* **Lab Surfaces (Desaturated):** `#7D888E` (Desk Top), `#4A5459` (Shadows), `#9AA5AB` (Highlights).
* **Glassware:** Semi-transparent (`opacity: 0.28`), crisp dark ink rim, subtle specular highlight.
* **Hero Carapace:** Crimson Red (`#C82828`) + Royal Blue (`#1E4B9E`) with `#111417` ink stripes.
* **Brood Egg Sac:** Emissive Warm Amber (`#FF9E22`) shifting linearly toward Frost Blue (`#66CCFF`) as warmth drops below 30%.
* **Enemy Signifiers:** Fire-Ant transponder LED (`#FF3B30`), Wasp spotlight cone (`rgba(255, 215, 130, 0.22)`).
