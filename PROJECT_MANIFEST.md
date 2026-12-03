# PROJECT_MANIFEST — 001: Midnight Express (Trans-Siberian)

**Last Updated:** 2026-12-03  
**Creator Watermark:** `@2026 Developed by MrLuke1618.`

## 1. Live Root File Tree & Line Counts

| File / Folder | Lines / Files | Responsibility |
| --- | ---: | --- |
| `ending_demo.js` | 83,588 lines | Bundled 20-episode VN ending stage, cast, & saga graphs |
| `game.js` | 112,837 lines | Core game runtime, reworked Title/HUD/Modals, & `[P]` `DEV-00` Developer Sandbox |
| `index.html` | 48 lines | Main game HTML entry |
| `ending_demo.html` | 39 lines | Ending showcase HTML entry |
| `manifest.json` | 109 lines | Web/app manifest |
| `SAGA_20_PRODUCTION_BIBLE.md` | 55 lines | Canonical 20-episode route, cast, relic, & ending matrix |
| `GAME_KNOWLEDGE.md` | 65 lines | Game architecture & design notes |
| `README.md` | 24 lines | Project overview |
| `playtest.bat` | 8 lines | Local playtest launcher |
| `BUG_RECEIPTS/` | folder | Before/after devlog bug receipts |

## 2. Asset vs. Procedural Rendering Matrix

| Asset Category | Path | Count | Status |
| --- | --- | ---: | --- |
| Character Expression Sheets (`2×2` `1024×1024` RGBA) | `assets/images/characters/` | 47 files | Complete across Ep. 01–20 (all allies & enemies); watermarks removed & outfit-verified |
| Character Portraits | `assets/images/portraits/` | 40 files | Complete across Ep. 01–20 |
| Episode Ending Icons (`4×4` / `4×5` grids) | `assets/images/endings/` | 20 files | Complete (`ep01_ending_icons.png`–`ep20_ending_icons.png`) |
| Episode Cover Art | `assets/images/episodes/` | 20 files | Complete |
| Scene Backgrounds | `assets/images/scenes/` | 221 files | Complete |
| UI Assets | `assets/images/ui/` | 3 files | Complete |

## 3. Open Bugs & Softlock Tracker
- **None open** on Ep. 01–20 character expression sheets (`ep02_ally`..`ep20_enemy` verified on disk: 0 missing).

## 4. Build History
- **2026-12-03 (Title Screen, HUD, & Medals/Ledger UI Rework + GitHub Pages):** Replaced cramped multi-button Title Screen language bar and mismatched Right Command Dock buttons with a uniform `h-10`/`h-11`/`h-12` hierarchy; upgraded Gameplay Top HUD buttons (`h-8`), Bottom Choice Dock tabs (`h-7`), and Medals/Ledger modals to high-contrast `#F4EFE6` sans-serif (`12px–14px`) typography and uniform button sizing. Verified via `node --check` and live Chrome inspection (`0` JS errors). Published to GitHub (`MrLuke1618/midnight-express-trans-siberian`) & GitHub Pages.
- **2026-11-27 (Facing Orientation, 2-Line Balanced Subtitles & Clean Punctuation):** Added per-pose `POSE_FACING_MAP` in `EndingVnStage.tsx` so left-side characters always face right into the center and right-side enemies always face left into the center; updated `buildSubtitleWindows` & `CinemaSubtitleBar` to display full context phrases split into 2 balanced lines with commas and zero `-`/`—`/`–` characters.
- **2026-11-27 (`[P]` `DEV-00` Developer Sandbox & All-Endings Inspector):** Added `DevSandboxModal` + `[P]` / `[P] DEV-00` trigger in `game.js` showing all **560 endings across Episodes 01–20** in one filterable visual grid (with Ally & Enemy `2×2` expression thumbnails, 1-click `EndingCutsceneModal` preview, `← Prev` / `Next →` / `Return to DEV-00` controls, Episode Warp, God-Mode unlock-all, and VO/SFX audition) with strict `localStorage` save isolation; verified via `node --check` and Playwright headless Chrome (`0` page errors).
- **2026-11-26 (Halo-Free Inward RGB Edge Extension):** Eliminated the `1–2px` bright grey/white outer halo on `ep16_enemy`, `ep17_ally`, `ep17_enemy`, `ep18_ally`, `ep19_enemy`, `ep20_ally`, and `ep20_enemy` using `1.6px` inward erosion, nearest-interior RGB extension (`distance_transform_edt`), and a `2px` smooth alpha ramp (plus `18px` soft bottom-hem fade on `ep19_enemy`).
- **2026-11-26 (`character-sprite-sheet-standard.md` Alignment):** Audited all 47 character sheets and rescaled all 17 updated sheets (`ep08`, `ep09_enemy`, `ep10_ally`, `ep12_ally`, `ep13_enemy`, `ep15_ally`, `ep16`–`ep20`) to the exact `481–482px` flush-bottom quadrant height standard with `0.8px` rim feathering (`32k–53k` soft edge pixels, `~44%–59%` transparent background).
- **2026-11-26 (Enclosed Pocket Removal & `ep18_enemy` 2×2 Regen):** Added cool-tint-verified enclosed arm-torso pocket removal (strictly below collar level so white shirt collars stay 100% opaque) across all 14 `#DCE3EA` sheets, and regenerated `ep18_enemy_expressions.png` in a strict `2×2` grid so the bottom-right pose sits completely clear of the Flow AI watermark; verified all 14 sheets on a dark checkerboard.
- **2026-11-26 (Smooth Feathered Alpha & Ep. 16–18 Waist-Up Regen):** Regenerated `ep16_ally`, `ep16_enemy`, `ep17_ally`, `ep17_enemy`, and `ep18_ally` in wide-margin `2×2` waist-up HUD grids on `#DCE3EA`; re-extracted all 14 `#DCE3EA` sheets (`ep08`, `ep09_enemy`, `ep10_ally`, `ep16`–`ep20`) with exterior-only flood-fill, `2.5px` EDT soft alpha feathering, and RGB color decontamination (fixing choppy hems, `ep18_enemy` collar/thighs, and `ep16_ally` stray slivers/notch).
- **2026-11-26 (HUD & Transparency Pass):** Regenerated `ep08_ally`, `ep08_enemy` (matching official portraits), plus all 7 red-marked sheets (`ep09_enemy`, `ep10_ally`, `ep18_enemy`, `ep19_ally`, `ep19_enemy`, `ep20_ally`, `ep20_enemy`) with full waist-up/hip-up HUD framing on flat `#DCE3EA` and flood-fill extracted to true transparent `1024×1024` RGBA PNGs (`0` opaque sheets remaining across all 47 files in `assets/images/characters/`).
- **2026-11-26:** Audited all 20 episodes; generated 9 missing Ep. 16–20 expression sheets (`ep16_enemy`, `ep17_ally`, `ep17_enemy`, `ep18_ally`, `ep18_enemy`, `ep19_ally`, `ep19_enemy`, `ep20_ally`, `ep20_enemy`) and regenerated 6 outfit-mismatched/panel-framed sheets (`ep09_enemy`, `ep10_ally`, `ep12_ally`, `ep13_enemy`, `ep15_ally`, `ep16_ally`) via Flow AI Pro (`CDP 9331`) using official portraits as canonical references; cropped Flow AI watermarks and packed all sheets to uniform `1024×1024` `2×2` RGBA sprites.
- **2026-11-26:** Cleaned up finished promo `.mp4` videos and `work*` draft folders across `001`–`003` (`328.74 MB` freed).
