# PROJECT: ARACHNE-00
**A Pre-Peter Parker Macro-Scale Escape Adventure**

## Overview
* **Genre:** 3D Physics-Driven Stealth-Platformer & Environmental Escape (inspired by *I Am Fish* + *Spider-Man* traversal/burden).
* **Setting:** Oscorp Genetics & Bio-Containment Wing (pre-Peter Parker era).
* **Playtime:** 3-4 Hours across 6 interconnected Lab Regions (10 modular build parts).
* **Primary Target:** Browser-First (`Three.js` + `Rapier3D` WASM / WebGL), decoupled for future export to Android (APK) and PC (Godot 4 / Unity).
* **Visual Identity:** Believable stylized toon/cel-shading with crisp ink outlines. Desaturated, flat-shaded cool-grey lab environments contrasting sharply against the vibrant crimson-and-blue jumping spider hero and warm amber brood sac.

## Repository Structure
```text
/
├── README.md
├── CLAUDE.md
├── STORY.md
├── SKILL_DESIGN.md
└── docs/
    ├── 00_MASTER_GUARDRAILS.md
    ├── 01_SOURCE_OF_TRUTH.md
    ├── 02_STYLE_BIBLE_ADAPTER.md
    ├── 03_GAME_DESIGN_ADDENDUM.md
    ├── 04_SIX_REGION_WORLD_BIBLE.md
    ├── 05_ENGINEERING_RULES.md
    ├── 06_PRESERVATION_REGISTER.md
    ├── 07_ACCEPTANCE_AND_VISUAL_QA.md
    ├── 08_ASSET_AND_LICENSE_RULES.md
    ├── 09_WORKFLOW_AND_PART_GATES.md
    └── parts/
        ├── PART_01_CORE_MOVEMENT_AND_CAMERA.md
        ├── PART_02_WEB_SWINGING_AND_SILK_ECONOMY.md
        ├── PART_03_EGG_SAC_PHYSICS_AND_SACRIFICE.md
        ├── PART_04_REGION_01_CRYO_CONTAINMENT.md
        ├── PART_05_ENEMY_AI_ANTS_AND_WASPS.md
        ├── PART_06_REGION_02_CHEMICAL_AND_CENTRIFUGE.md
        ├── PART_07_REGION_03_OPTICS_AND_MANTIS_BOSS.md
        ├── PART_08_REGION_04_TERRARIUM_AND_LIZARD_BOSS.md
        ├── PART_09_REGIONS_05_06_EXHAUST_AND_SKYLIGHT.md
        └── PART_10_AUDIO_SAVE_SYSTEM_AND_WEB_POLISH.md
```

## Session-Readiness Prompt (Copy & Paste at Start of Every AI Coding Session)
> "You are the lead gameplay programmer and technical artist for **PROJECT: ARACHNE-00**. Before writing or modifying any code, read `CLAUDE.md`, `docs/00_MASTER_GUARDRAILS.md`, `docs/01_SOURCE_OF_TRUTH.md`, `docs/02_STYLE_BIBLE_ADAPTER.md`, and `docs/06_PRESERVATION_REGISTER.md`. Confirm:
> 1. You will maintain our decoupled Browser-First (`Three.js` + `Rapier3D`) architecture.
> 2. You will strictly preserve the muted greyscale cel-shaded lab aesthetic and crimson/blue/amber hero contrast.
> 3. You will only execute the specific `PART_XX` file requested in this session and verify all gates in `docs/07_ACCEPTANCE_AND_VISUAL_QA.md` before finishing.
> Acknowledge readiness and state the active Part number."
