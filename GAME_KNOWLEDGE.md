# Game Knowledge Base — 001: Midnight Express: Trans-Siberian

- **Game ID:** `001`
- **Slug:** `midnight-express-trans-siberian`
- **Shareable Playground Link:** https://playground.google/g/4HZ9ex
- **GitHub Repo / Pages:** _Pending backup & push_
- **Genre:** Branching Survival-Noir Visual Novel & Resource Strategy Adventure
- **Status:** `Feature-Complete` (`98%` completion)
- **Visual Style & Palette:** 1920s Art Deco Noir & Eurasian Blizzard (`#0B101B` Midnight Cobalt, `#1C1412` Mahogany, `#E5A93C` Amber-Gold, `#B8862D` Brass Trim, `#8B1E24` Crimson Velvet, `#F4EFE6` Antique Ivory)
- **Aspect Ratio:** `16:9` Widescreen Theater Frame / Responsive
- **Save System:** `localStorage` + Instant Checkpoint Rewind
- **Leaderboard Metric:** `Conductor Score (Endings Discovered × 250 + Achievements Unlocked × 100 + Satchel Artifacts × 150 + Final Coal/Trust/Composure Bonus)`

---

## Core Loop
Guide a snowbound 1920s sleeper train through a 12-hour Siberian crisis (`20:00` Krasnoyarsk to `08:00` Lake Baikal) by managing **Boiler Coal**, **Passenger Trust**, and **Conductor Composure** across **12 carriages**, collecting **8 Satchel Artifacts** to unlock secret faction choices, surviving eldritch and saboteur encounters, rewinding fatal checkpoints, and unlocking **28 categorized endings** and **65 tiered achievements**.

---

## Implemented Features
1. **12-Hour Survival Timeline (`20:00` Dusk to `08:00` Dawn):** 30+ branching story nodes.
2. **8 Distinct Characters & Rival Factions:** Dynamically sliced from two 2×2 Art Deco portrait sheets (including Colonel Orlov, Dr. Morozova, Grigori Kirov, and The Pale Harbinger).
3. **8 Collectible Satchel Artifacts:** Dynamically sliced from two 2×2 inventory sheets unlocking secret faction choices.
4. **12 Illustrated 16:9 Art Deco Scene Backdrops:** Paired with tailored 60 FPS canvas snow particles, firebox glow, lamp flicker, and carriage sway.
5. **28 Collectible Postcard Endings:** Categorized into **7 Death**, **7 Bad**, **7 Good**, and **7 True** endings.
6. **65 Tiered Achievements:** Bronze, Silver, Gold, and Platinum medals with real-time animated toast notifications and brass fanfare SFX.
7. **Instant Checkpoint Rewind (`⏪`):** Single-click recovery from Death/Bad endings or mid-run decisions.
8. **22-Language Full Native Localization:** `en`, `vi`, `es`, `fr`, `de`, `ja`, `ko`, `zh-CN`, `zh-TW`, `ru`, `pt`, `it`, `th`, `id`, `ms`, `fil`, `hi`, `ar`, `tr`, `pl`, `nl`, `sv` with zero English bleed.
9. **8-Rule Voice Acting & Linguistic Grammar Engine:** Web Speech API with 5 selectable Narrator Personas, clause chunking, dialogue-vs-narration voice switching, flat-voice blacklisting, and automatic music ducking.
10. **6-Track Adaptive Procedural Web Audio Engine:** Noir Mystery, Horror Ambush, Survival Chase, Ominous Whispers, Tragic Death, and Dawn Triumph with period railway SFX.
11. **Slim 44px Single-Row 16:9 HUD Ribbon:** Bottom widescreen split narrative/choice dock + `Hide UI / View Art` (`👁` / `H`) toggle.

---

## Controls
### Desktop
- `Click` on Choice Cards (`1`–`4`) or press Number Keys `1`, `2`, `3`, `4` for instant choice selection
- `Spacebar` / `Enter` / `Click` Narrative Box to instant-complete typewriter text
- `R` Key or Top HUD Rewind Button (`⏪`) for Instant Checkpoint Rewind
- `H` Key or Eye Button (`👁`) to toggle Hide UI / View Full Artwork
- `M` Key to toggle Music & SFX · `V` Key to toggle Voice Narrator

### Mobile
- Touch Tap on Choice Cards and 16:9 Modal Tabs
- Responsive Mobile Quick-Action Bar (`[1]`–`[4]` Choice Shortcuts, Skip Text, Ledger, Medals)
- Touch-friendly Language, Audio/Voice Popover, and Instant Checkpoint Rewind buttons

---

## Technical & Architecture Notes
- **Data-Driven Narrative State Graph (`STORY_NODES` & `ENDINGS`):** Decouples scene topology, speaker IDs, background keys, BGM mood triggers, artifact prerequisites, and resource deltas from the React rendering layer.
- **CSS Quadrant Sprite Slicing (`200% × 200%`):** Dynamically slices two 2×2 character portrait sheets (8 speakers) and two 2×2 artifact sheets (8 satchel items) with zero runtime canvas cropping overhead.
- **60 FPS Canvas Particle & Lighting Renderer:** Pre-allocated particle arrays (`requestAnimationFrame`) with scene-specific lighting shaders (roaring firebox ember oscillation, vacuum-tube dial flicker, crimson ambush vignette, sinusoidal carriage sway).
- **Multi-Clause Speech Synthesis Queue & Web Audio Synthesizer:** Custom prosody scheduler splits narrative paragraphs into punctuation-delimited breath clauses, separates quoted dialogue (`"..."`) from stage narration, and coordinates gain-node ducking with a multi-oscillator Web Audio API soundtrack generator.

### External Assets Referenced (16)
`steam_locomotive_crossing_snowy`, `trans_siberian_train_dining_car`, `first_class_sleeper_compartment`, `radio_telegraph_cabin_interior`, `locomotive_engine_firebox_cab`, `rear_observation_deck_blizzard`, `snowbound_whistle_stop_station`, `sealed_baggage_vault_carriage`, `medical_infirmary_quarantine_car`, `tunguska_crater_frozen_trestle`, `armored_command_garrison_car`, `baikal_icebreaker_ferry_dock`, `art_deco_train_passenger_portraits`, `art_deco_faction_enemy_portraits`, `game_inventory_icon_set`, `art_deco_artifact_icon_set_2`

---

## Current State & Known Limitations
- **What Works Well:** Unobstructed 16:9 Art Deco stage (~68% clear center canvas), deep 12-hour faction/survival loop with Instant Checkpoint Rewind, 6-track context-aware Web Audio engine, and real-time 22-language localization + BCP-47 Web Speech binding.
- **Incomplete / Polish Opportunities:**
  - Secondary nodes in the 19 non-EN/VI/FR languages use compact localized template structures to keep bundle size lean.
  - No visual node-tree flowchart yet for locked vs. visited branches across the 12-hour timeline.
- **Known Limitations:**
  - Web Speech API voice quality depends on host OS/browser (Microsoft Edge Natural voices give optimal results; other browsers fall back to local system voices).
  - On ultra-compact mobile landscape screens (`<640px` width), the 2×2 choice grid inside the bottom widescreen dock can truncate preview badges if a choice has more than 3 resource modifier tags.

### Recommended Next Polish Prompt (Pre-Submission Push to 90+)
> *"Add an interactive 16:9 'Trans-Siberian Route & Branching Timeline Map' modal in the top HUD that visually charts the 12-hour railway journey from 20:00 Krasnoyarsk to 08:00 Lake Baikal as an Art Deco metro/railway diagram, highlighting visited carriages, discovered faction branches, and allowing players to jump directly to any previously unlocked hour checkpoint."*

---

## Channel & Recording Brief
- **Elevator Pitch:** Step aboard a snowbound 1920s Trans-Siberian sleeper train for a 12-hour survival-noir struggle where Frost-Wraiths stalk the blizzard and rival factions battle for control of a Tunguska anomaly. Balance boiler coal, passenger trust, and 8 hidden artifacts across 12 Art Deco carriages to unlock 28 endings and 65 brass medals across 22 languages.
- **Top 3 Gameplay Moments to Record:**
  1. **16:9 Boarding & Cast Showcase (`0:00–0:15`):** Title Screen Pop-Up with 8-character faction strip & 8 golden artifacts, switching EN/VI/FR live, clicking *Board the Midnight Express* as the steam whistle blows.
  2. **Frost-Wraith Ambush at Tunguska Trestle (`0:15–0:40`):** `[LETHAL HAZARD]` encounter with The Pale Harbinger as BGM crossfades into *Horror Ambush*, toggling `👁 Hide UI` for 2s full-screen snowstorm art, then using `[Satchel Clue: Tunguska Meteorite Shard]`.
  3. **Death Postcard -> Rewind -> Dawn True Ending (`0:40–0:60`):** Triggering a Death Ending postcard + Gold Medal toast, clicking `⏪ Instant Checkpoint Rewind`, and reaching the golden `08:00` Lake Baikal Dawn True Ending.
