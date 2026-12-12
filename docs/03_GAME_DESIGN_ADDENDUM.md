# 03_GAME_DESIGN_ADDENDUM.md — Approved Game Design & Loop

## 1. Core Gameplay Loop (10-15 Min Micro-Arenas)
1. **Observe & Plan:** Enter a lab sector from a safe ventilation shaft. Identify enemy patrol loops, warm light safe zones, and overhead grapple anchors.
2. **Traverse & Swing:** Chain wall-crawls and pendulum web-swings across oversized lab furniture while managing silk consumption.
3. **Solve / Evade:** Use Web-Snares, Tether-Yanks, or glass refraction shadows to bypass Ant lines, Wasp spotlights, or environmental hazards.
4. **Vent Checkpoint:** Reach the next ventilation grate to auto-save, warm the egg sac, and stream in the next room.

## 2. Damage & Failure State (*I Am Fish* Tension)
* **No Instant-Death Health Bar:** Taking a hit from an Ant bite, Wasp stinger, or falling from extreme height **detaches the Egg Sac**, sending it rolling across the desk.
* **Recovery Window:** The player has `8.0 seconds` to crawl/swing to the sac and press `Interact` to re-web it onto their back before it cracks or freezes.
* **Failure Conditions:** Egg Sac falls into acid/water, gets captured by a predator, or freezes to `0%` warmth -> instant respawn at the last Vent Checkpoint (`< 1.5s` reload).
