# Midnight Express: Trans-Siberian

**Genre:** Branching Survival-Noir Visual Novel & Resource Strategy Adventure  
**Play on Cloudflare Pages:** https://midnight-express-trans-siberian.pages.dev/  
**Play on GitHub Pages:** https://mrluke1618.github.io/midnight-express-trans-siberian/  
**Interactive Portfolio:** https://mrluke1618-portfolio-v2.vercel.app/  
**Play on Google Playground:** https://playground.google/g/4HZ9ex

## Elevator Pitch
Step aboard a snowbound 1920s Trans-Siberian sleeper train for a 12-hour survival-noir struggle (`20:00` Krasnoyarsk to `08:00` Lake Baikal) where Frost-Wraiths stalk the blizzard and rival factions battle for control of a Tunguska anomaly. Balance Boiler Coal, Passenger Trust, and Conductor Composure alongside 8 hidden Satchel Artifacts across 12 Art Deco carriages to unlock 28 categorized endings and 65 tiered brass medals across 22 languages.

## Controls
| Action | Desktop | Mobile |
| --- | --- | --- |
| Select Choice | Click Choice Card or Keys `1`–`4` | Tap Choice Card or `[1]`–`[4]` Quick-Action Bar |
| Complete Typewriter Text | `Space` / `Enter` / Click Narrative Box | Tap Skip Text |
| Instant Checkpoint Rewind | `R` Key or Top HUD Rewind (`⏪`) | Tap Rewind Button (`⏪`) |
| Hide UI / View Full Art | `H` Key or Eye Button (`👁`) | Tap Eye Button |
| Toggle Audio / Voice | `M` (Music/SFX) · `V` (Narrator) | Tap Audio/Voice Popover |

## Technical Architecture & Engineering Highlights
- **Data-Driven Narrative State Graph (`STORY_NODES` & `ENDINGS`):** Decouples 30+ branching nodes, 28 categorized endings (7 Death, 7 Bad, 7 Good, 7 True), 65 tiered achievements, and resource deltas from the React rendering layer.
- **60 FPS Canvas Particle & Lighting Renderer:** Pooled `requestAnimationFrame` snow particles, firebox embers, vacuum-tube flicker, and carriage sway over 12 illustrated 16:9 Art Deco backdrops.
- **CSS Quadrant Sprite Slicing (`200% × 200%`):** Zero-overhead slicing of two 2×2 character sheets (8 characters) and two 2×2 artifact sheets (8 satchel items).
- **6-Track Adaptive Procedural Web Audio & 8-Rule Voice Engine:** Dynamic soundtrack crossfading paired with clause-chunked Web Speech API narration and automatic music ducking.
- **22-Language Reactive Localization & `localStorage` Persistence:** Instant language switching with zero English bleed and persistent progress/checkpoints.

## Local Run Instructions
1. Clone or download this repository.
2. Serve the folder with any static HTTP server (e.g., `npx serve .` or `python -m http.server 8080`) or open `index.html` in a modern browser once exported from Playground.

---
@2026-current year. Developed by MrLuke1618.YouTube: https://www.youtube.com/@luke1618gamer/ | TikTok: https://www.tiktok.com/@hoangcao2704 | GitHub: https://github.com/MrLuke1618/
