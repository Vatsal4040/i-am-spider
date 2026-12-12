# 01_SOURCE_OF_TRUTH.md — Design & Code Authority

## 1. Canonical Technical Constants (`src/sim/constants.ts`)
* **Scale Ratio:** `1.0 world unit = 1.0 spider body length (~2cm real scale)`. A standard lab beaker is `12 units` tall; a lab desk is `80 x 40 units`.
* **Fixed Timestep:** `FIXED_DT = 1 / 60` (`0.016667s`).
* **Spider Hero Specs:**
  * `CRAWL_SPEED = 8.5`
  * `CREEP_SPEED = 4.0`
  * `LEAP_IMPULSE = 14.0`
  * `MAX_WEB_SILK = 100.0`
  * `MAX_BROOD_WARMTH = 100.0`
  * `EGG_RETRIEVE_TIMEOUT = 8.0` seconds (if knocked off on hit).
* **Camera Rig:** Third-Person Behind-and-Above (`distance = 6.5`, `heightOffset = 3.2`, `pitch = -22 deg`, smooth damping `lambda = 10`).

## 2. Canonical HUD Layout (Locked to Reference Gameplay)
* **Top-Left:** Circular Web Wheel segmented into 8 silk arcs with spider-web icon + subtle bottom-left Brood Warmth bar.
* **Top-Center:** Minimal compass bar showing current objective and distance in meters (e.g., `01: ESCAPE THE CONTAINMENT WING (42m)`).
* **Bottom-Right:** Dynamic contextual button prompts (`[RT] Swing | [A] Leap`) + subtle 4-point Spider-Sense diamond indicator.
* **Center-Screen:** Zero persistent crosshair; white diamond grapple reticle appears *only* when an anchor is in valid swing range.
