# SKILL_DESIGN.md — Player Skills, Physics & Controls

## 1. Movement & Surface Traversal
* **Omni-Surface Crawling:** 6-ray downward/forward surface detection smoothly aligns the spider's up-vector to desks, vertical glass beakers, cylindrical cables, and undersides of metal shelves.
* **Precision Leap (`Space` / Button A):** Chargeable micro-jump with a predictive parabolic arc reticle so players never miss small ledges.
* **Stealth Creep (`Shift` / `LT`):** Lowers profile, silences footstep vibrations on cables, and shrinks enemy detection radius by 60%.

## 2. Web-Swinging & Silk Economy
* **Pendulum Swing (`Left-Click Hold` / `RT`):**
  * Auto-locks onto the best overhead grapple anchor within `12m` in front of the camera (indicated by a crisp white diamond reticle).
  * Applies spring-damper pendulum physics; releasing near the upward apex (`Space`) converts angular momentum into a forward launch boost.
* **Silk Economy ("The Burden"):**
  * **Web Wheel (100 units):** Regenerates slowly (`2/sec`) only when resting in warm light zones.
  * **Overdraw Sacrifice:** If Web Wheel = `0`, swinging still works—but drains **Brood Warmth** (`-8/sec`), shrinking the egg sac's outer silk layer and turning its glow from warm amber to pale frost-blue.

## 3. Tactical Powers (Unlocked Across Regions)
1. **Web-Snare Glob (`Right-Click` / `X` — Unlocked Region 1):** Fires a sticky silk ball (`15 Silk`) that glues a Fire-Ant in place for 6s or blinds a Wasp's spotlight lens.
2. **Tether-Yank (`Hold X` — Unlocked Region 2):** Attaches a heavy silk line to loose pins, glass beakers, or frayed cables and pulls them down to crush hazards or create bridges.
3. **Vibrational Spider-Sense (`Passive` — Unlocked Region 3):** Holding Creep reveals enemy footsteps and sightlines through glass/walls as crisp white comic-ink ripples.
4. **Slingshot Vault (`RT + A` — Unlocked Region 4):** Anchors two front web-lines to catapult horizontally across massive Terrarium gaps to evade the Lizard.

## 4. Universal Input Mapping (Browser, Gamepad, Touch APK)
| Action | Keyboard / Mouse | Gamepad | Mobile Touch Overlay |
| :--- | :--- | :--- | :--- |
| Move / Steer Swing | `WASD` + Mouse | Left + Right Stick | Left Virtual Thumbstick |
| Leap / Swing Boost | `Space` | `A` (South) | Bottom-Right Large Button |
| Web-Swing (Hold) | `Left-Click` | `RT` | Top-Right Arc Trigger |
| Snare / Tether-Yank | `Right-Click` / `E` | `X` (West) | Mid-Right Action Button |
| Stealth Creep | `Shift` | `LT` | Bottom-Left Toggle |
