# DEVLOG_POSTMORTEM — 001: Midnight Express (Trans-Siberian)

* **[ERR-01] Multi-Pose Character Expression Sheet Outfit Drift**
  * **Visual Symptom / What Broke:** Several 2×2 character expression sheets (`ep09_enemy`, `ep10_ally`, `ep12_ally`, `ep13_enemy`, `ep15_ally`, `ep16_ally`, and initial `ep20_ally`) rendered the same character wearing two different outfits across poses (e.g., navy coat in top row vs. tan coat in bottom row, white fur lapels in 1 quadrant vs. brown shearling + shoulder patch in 3 quadrants, or 6 uneven poses with mixed greatcoats).
  * **Why It Happened:** Generating 2×2 sprite sheets from text alone or without strict garment-lock phrasing allowed the diffusion model to reinterpret collars, coats, and accessories per cell.
  * **Human Architectural Fix:** Paired every generation in `flow-image-sprite-bridge.mjs` with the character's canonical portrait (`assets/images/portraits/epXX_*.png`) as `ref`, locked exact garment details in every quadrant prompt, visually inspected every sheet before acceptance, and rejected/regenerated `ep20_ally`, `ep18_ally` (which had framed room backgrounds), and all 6 drifted sheets.
  * **Devlog Video Hook / B-Roll Note:** Show side-by-side before/after of `ep10_ally` (two-coat drift) and `ep20_ally` (6-pose mixed greatcoat rejection) vs. the final portrait-locked 2×2 sheets.

* **[ERR-02] Flow AI Watermark & 16:9 Quadrant Packing Clip**
  * **Visual Symptom / What Broke:** Flow AI Pro outputs `1376×768` (`16:9`) images with a bottom-right watermark (`AI` badge or diamond), and naive fixed-margin cropping clipped Admiral Vane's right shoulder (`ep16_enemy`) and Marshal Thornton's shoulder (`ep19_ally`) when a pose sat off-center.
  * **Why It Happened:** `wm_x0 = 0.875 * W` and a fixed `0.5 * W` horizontal midpoint assumed symmetric quadrant centering and zero character overlap near the right edge.
  * **Human Architectural Fix:** Visual inspection of the packed `1024×1024` inspection grid caught both clips immediately; tightened the `ep16_enemy` watermark mask to `x >= 0.935*W, y >= 0.86*H`, split `ep19_ally` along the actual empty gap (`0.48*W` top / `0.56*W` bottom), and surgically neutralized only the grey diamond pixels on `ep19_ally` before packing each quadrant into `512×512`.
  * **Devlog Video Hook / B-Roll Note:** Show the clipped `ep16_enemy` / `ep19_ally` inspection frame next to the clean gap-aware `1024×1024` final sprites.

* **[ERR-03] Opaque Black Packing & Chest-Up Cropping in Portrait HUD**
  * **Visual Symptom / What Broke:** Packed `1024×1024` sheets had opaque `#000000` backgrounds instead of transparent PNGs, `ep08_ally`/`ep08_enemy` did not match their official portraits, and `ep09_enemy`, `ep10_ally`, `ep18_enemy`, `ep19_ally`, `ep19_enemy`, `ep20_ally`, `ep20_enemy` were cropped too tightly at chest-up instead of full waist-up upper-body HUD portraits.
  * **Why It Happened:** Generating on `#000000` black prevented safe flood-fill transparency around dark coats, and prompts lacked explicit waist-up/hip-up full upper-body framing constraints.
  * **Human Architectural Fix:** Regenerated `ep08_ally`, `ep08_enemy`, and all 7 red-marked sheets on a flat `#DCE3EA` background with explicit waist-up/hip-up framing matched to `assets/images/portraits/epXX_*.png`, extracted true transparent PNGs via `ndimage.label` border flood-fill, and converted the remaining `ep12`–`ep18` sheets so all 47 character sheets have `64%–79%` transparent alpha.
  * **Devlog Video Hook / B-Roll Note:** Show the before/after 20-episode grid on a slate-blue HUD background proving true transparency and consistent waist-up framing.

* **[ERR-04] Choppy Cutout Fringe, Interior Collar Erosion, & Watermark Clip**
  * **Visual Symptom / What Broke:** Hard binary alpha extraction left a jagged light-grey fringe along bottom coat hems (`ep09_enemy`, `ep19_ally`, `ep19_enemy`); an interior `cool_pocket` check eroded `ep18_enemy`'s white shirt collar; `ep18_ally` on `#000000` lost dark coat pixels; and `ep16_ally` had stray adjacent-pose slivers plus a bottom-right notch.
  * **Why It Happened:** Binary `1px` edge thresholding without color decontamination leaves background-tinted edge pixels, interior color checks match white/grey shirts, and tight 1×4 strips overlap adjacent poses.
  * **Human Architectural Fix:** Regenerated `ep16_ally`, `ep16_enemy`, `ep17_ally`, `ep17_enemy`, and `ep18_ally` in strict wide-margin `2×2` grids on `#DCE3EA` with full waist-up framing; replaced binary extraction with exterior-only flood-fill (`ndimage.label`) + `2.5px` EDT soft alpha feathering and RGB background-color decontamination across all 14 `#DCE3EA` sheets (`ep08`, `ep09_enemy`, `ep10_ally`, `ep16`–`ep20`).
  * **Devlog Video Hook / B-Roll Note:** Show zoomed-in before/after of `ep09_enemy` hem fringe, `ep18_enemy` collar/thighs, and `ep16_ally` clean 2×2 cutouts on the slate-blue HUD backdrop.

* **[ERR-05] Enclosed Arm-Torso Background Pockets & 1×4 Watermark Overlap**
  * **Visual Symptom / What Broke:** Enclosed `#DCE3EA` triangles between arms and torso remained opaque on `ep18_enemy` and `ep08`–`ep20` poses when using exterior-only flood-fill, and the 4th pose of the `1×4` `ep18_enemy` strip overlapped the Flow AI diamond watermark on the bottom-right trouser leg.
  * **Why It Happened:** Exterior border flood-fill cannot reach closed interior loops bounded by arms and torso, and `1×4` strips place the 4th figure directly in the bottom-right watermark zone.
  * **Human Architectural Fix:** Added cool-tint-verified (`B - R >= 4`, `dist < 16.5`, `y > 0.38*H`) interior pocket detection so enclosed arm-torso `#DCE3EA` loops become transparent while white shirt collars (`#F4F4F4`) remain 100% opaque; regenerated `ep18_enemy` as a strict `2×2` grid and verified all 14 sheets on a dark checkerboard.
  * **Devlog Video Hook / B-Roll Note:** Show `ep18_enemy` before (trapped white arm triangles + bottom-right trouser watermark) vs. after (`2×2` clean checkerboard transparency).

* **[ERR-06] 1–2px White/Light-Grey Outer Halo on Dark-Coated Cutouts**
  * **Visual Symptom / What Broke:** `ep16_enemy`, `ep17_ally`, `ep17_enemy`, `ep18_ally`, `ep19_enemy`, `ep20_ally`, and `ep20_enemy` showed a `1–2px` bright light-grey halo outline when composited on dark `#262626` HUD backgrounds (plus wispy bottom brush strokes on `ep19_enemy`).
  * **Why It Happened:** Anti-aliased transition pixels between dark navy coats and `#DCE3EA` (`dist = 26..140`) were left at `alpha = 255` and blurred outward.
  * **Human Architectural Fix:** Eroded `1.6px` inward from the `#DCE3EA` boundary, replaced rim RGB (`1.6 < edt <= 3.8`) with nearest deep-interior character RGB via `ndimage.distance_transform_edt(..., return_indices=True)`, applied a smooth `2px` alpha ramp, and added an `18px` soft bottom-hem fade on `ep19_enemy`.
  * **Devlog Video Hook / B-Roll Note:** Show `ep17_ally` / `ep18_ally` / `ep19_enemy` side-by-side before (white halo outline) vs. after (zero-halo inward RGB extension on dark `#262626`).

* **[DEV-00] Implemented `[P]` Developer Sandbox & All-Endings Inspector (560 Endings)**
  * **Visual Symptom / What Broke:** Inspecting all 560 endings across 20 episodes in `index.html` previously required playing through each episode or unlocking the Ledger sequentially.
  * **Why It Happened:** `game.js` lacked a Studio Constitution `[P]` `DEV-00` QA sandbox hooked into `EndingCutsceneModal`'s non-persistent `activeTheaterEnding` mode.
  * **Human Architectural Fix:** Added `DevSandboxModal` (`ALL_DEV_ENDINGS` deduplicated across `ENDINGS` and `EP2_ENDINGS`), `[P]` keyboard toggle + Title Screen footer button, save-isolated `activeTheaterEnding` playback with `← Prev` / `Next →` / `Return to DEV-00` controls, Episode Warp (`EP. 01`–`FINALE 20`), God-Mode stat override, and VO/SFX audition.
  * **Devlog Video Hook / B-Roll Note:** Show pressing `[P]` on the Title Screen to open all 560 endings at once, filtering to Finale 20, and stepping through `EndingVnStage` cutscenes without touching player saves.

* **[ERR-07] Outward-Facing Character Poses & Fragmented 1-Line Subtitles with Dashes**
  * **Visual Symptom / What Broke:** In `EndingVnStage`, `Operator Nadia` (`triumphant`) on the left faced left away from center and `The Pale Harbinger` (`wounded_defeated`) on the right faced right away from center; `CinemaSubtitleBar` rendered tiny 3–5 word fragments (e.g., `"as a legend"`) with `-`/`—`/`–` characters.
  * **Why It Happened:** `shouldMirrorForFacing` used a single actor-level boolean ignoring per-expression pose direction, and `buildSubtitleWindows` used a 3–5 word single-line chunker without punctuation sanitization.
  * **Human Architectural Fix:** Added per-pose `POSE_FACING_MAP` (`shouldMirrorForFacing(actor, expr)`) so every left-side pose faces right and every right-side pose faces left; upgraded `buildSubtitleWindows` + `splitBalancedTwoLines` + `sanitizeSubtitleWord` to group 8–12 word context phrases into 2 balanced lines with commas and zero `-`/`—`/`–`.
  * **Devlog Video Hook / B-Roll Note:** Show `ending_17` side-by-side before (characters facing away, `"as a legend"` orphan sub) vs. after (both facing inward toward the relic, 2 balanced subtitle lines).

* **[ERR-08] Microscopic Low-Contrast Modal/HUD Text & Mixed Button Sizing**
  * **Visual Symptom / What Broke:** The Title Screen Right Command Dock mixed tiny and oversized buttons around an empty `NARRATOR PERSONA` box, the Gameplay Top HUD squeezed `24px` (`h-6 text-[11px]`) buttons, and the Medals & Ledger modals used `10px` episode pills and dim `mutedParchment` serif body text that was hard to read.
  * **Why It Happened:** Early rapid feature additions stacked buttons inline with `h-6`, `px-1.5 py-0.5 text-[10px]`, and low-contrast `#C8BFA8` serif copy instead of enforcing a uniform HUD sizing and sans-serif readability scale.
  * **Human Architectural Fix:** Standardized the Title Screen into a single `h-10` language selector, a symmetrical `2×3` `h-11` grid, and a compact Narrator status bar; bumped Top HUD buttons to `h-8 text-xs`, Bottom Dock tabs to `h-7 text-xs`, and Medals/Ledger modals to `h-8`/`h-9` controls with high-contrast `#F4EFE6` sans-serif (`12px–14px`) text; verified in Chrome with `0` JS errors.
  * **Devlog Video Hook / B-Roll Note:** Show the before/after Title Screen and Medals modal side-by-side to highlight the contrast jump and symmetrical button grid.
