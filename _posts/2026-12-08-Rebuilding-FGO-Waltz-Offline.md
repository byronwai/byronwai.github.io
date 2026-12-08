---
layout: post
title: "Rebuilding FGO Waltz Offline"
date: 2026-12-08 08:00:00 +0000
slug: "Rebuilding-FGO-Waltz-Offline"
tags: [Game Preservation, Reverse Engineering, Cloudflare Workers, PWA, Multi-Agent, Three.js]
---

*Fate/Grand Order Waltz in the MOONLIGHT/LOSTROOM* was a 3D rhythm game starring Mash Kyrielight. DELiGHTWORKS and Aniplex released it on August 11, 2020 as a free 5th-anniversary gift for *Fate/Grand Order* players. There was no gacha and no in-app purchases. You unlocked every song, stage, and dress just by playing. It launched with a 550,000-download cap, later opened up across three chapters (*Prelude*, *Interlude*, and *Finale*), and shut down on July 26, 2021, right before FGO's 6th anniversary. Because it was built as a limited-time anniversary project rather than an ongoing service, it was pulled from app stores once the year was up.

An official offline mode existed, but only if you already had the game and its downloaded data on your phone before cutoff. Fresh installs could not pull the 142 remote Unity Addressables bundles from the dead CDN. Worse, on modern Android (14 and 16), even the untouched `1.2.2` APK aborts 90 ms after launch.

Over about a month (513 commits on `main` across 30 integration rounds, plus a week of native APK attempts before that), I rebuilt the whole game in vanilla JavaScript and Three.js using its recovered assets. Everything is in there: 23 songs, 45 quests, 46 charts, 28 voiced story scenes, 22 Mash and Saber outfits, 8 dance stages, Exhibition with 44 alternate mixes, AR, and a Dressing Room. It runs as an offline Android WebView APK and as a static Cloudflare Worker page at [game.fgowaltz.workers.dev](https://game.fgowaltz.workers.dev), alongside a standalone 3D model viewer at [model.fgowaltz.workers.dev](https://model.fgowaltz.workers.dev). The repo is [byronwai/fgo-waltz-offline](https://github.com/byronwai/fgo-waltz-offline) (private, since it tracks the recovered game assets).

<div style="display:grid; grid-template-columns:repeat(3, minmax(0, 1fr)); gap:12px; align-items:start; margin:1.25rem 0;">
  <figure style="margin:0;">
    <img src="{{ site.baseurl }}/assets/images/fgo-waltz/screen-title.png" alt="Title screen on game.fgowaltz.workers.dev" style="width:100%; height:auto; aspect-ratio:865/993; object-fit:cover; display:block; border-radius:8px;">
    <figcaption style="text-align:center; font-size:0.85em; margin-top:6px; opacity:0.8;">Title Screen</figcaption>
  </figure>
  <figure style="margin:0;">
    <img src="{{ site.baseurl }}/assets/images/fgo-waltz/screen-ready.png" alt="Ready screen with 3D Mash and mission HUD" style="width:100%; height:auto; aspect-ratio:865/993; object-fit:cover; display:block; border-radius:8px;">
    <figcaption style="text-align:center; font-size:0.85em; margin-top:6px; opacity:0.8;">Ready Screen</figcaption>
  </figure>
  <figure style="margin:0;">
    <img src="{{ site.baseurl }}/assets/images/fgo-waltz/screen-dance.png" alt="In-dance gameplay with NanoToon shading, blurred ballroom, and concentric note ring" style="width:100%; height:auto; aspect-ratio:865/993; object-fit:cover; display:block; border-radius:8px;">
    <figcaption style="text-align:center; font-size:0.85em; margin-top:6px; opacity:0.8;">In-Dance Gameplay</figcaption>
  </figure>
</div>

*Live captures from `https://game.fgowaltz.workers.dev/`.*

## The short version

- Patching the original Unity 2018.4 APK went nowhere. Every ARM-on-x86 emulator crashed with `SIGSEGV`, and a real Pixel 6a aborted with `ErrorCode = 2` even on the unpatched APK. Once all 142 Addressables bundles were recovered, rewriting the client in JS and Three.js (`67` ES modules, `13,583` lines) was simpler than fighting an opaque native binary.
- The repo is split into parallel tracks (`L0` through `L8`). **Claude Opus** ran `L0` as the orchestrator and QA gate for Rounds 1–29 (`114` signed commits), dispatching parallel work across isolated git worktrees to **GPT (`Sol`, `Astra`, `Codex`)** for core systems, Android/iOS, UI/UX polish, AR/VFX, and final acceptance, and to **GLM (`5.3` / `Flash`)** for reverse engineering, 3D export, bulk sweeps, prefab UI, the Dressing Room, and i18n.
- `game.fgowaltz.workers.dev` is an assets-only Cloudflare Worker (`2,510` files, `877.7 MiB`, largest file `23.12 MiB` under the `25 MiB` cap). CI minifies JS with pinned `esbuild@0.28.2` (`-39.61%` raw), verifies ES module contracts, and ships a network-first Service Worker (`sw.js`) that caches quest assets on demand and slices `206 Partial Content` byte ranges locally for audio seeking.

---

## 1. Overall architecture and how the game works now

`web/` is the product. There is no build step to run it locally: `node src/serve_web.cjs` serves the directory straight to the browser. Everything else in the repo (Python/Unity/Blender exporters, the Android WebView wrapper, the Worker build script, and 115 Playwright verifiers) either generates assets for `web/` or packages and tests it.

![Overall system architecture from recovered Unity bundles to vanilla JS runtime and 3 shipping targets]({{ site.baseurl }}/assets/images/fgo-waltz/arch-overview.png)

### Inside `web/`: 67 ES modules, 13.6k lines, no bundler

`web/index.html` maps Three.js through a native `<script type="importmap">` (which sets the floor for Safari to iOS 16.4), then boots `shell.js` and `app.js`. The runtime splits into five parts:

| Layer | Key Modules (LOC) | What it handles |
|---|---|---|
| Boot, Shell & i18n | `app.js` (`1,707`), `shell.js` (`432`), `i18n.js` (`232`), `android-shell.js` (`48`), `update-notice.js` (`86`) | Screen state machine (Title, First Run, Home, Promenade, Exhibition, Story, Dance, Results, Ending), 9:16 letterboxing, fullscreen/wake-lock, in-app `history.back`, and live switching between `ja`, `en`, and `zh-Hant`. |
| 3D Renderer & Physics | `dancer.js` (`1,170`), `character-toon.js` (`316`), `stage-outdoor.js` (`312`), `stage-particles.js` (`289`), `skill-effects.js` (`287`), `mesh-cloth.js` (`271`), `stage-postprocess.js` (`215`), `stage-materials.js` (`180`), `trick-effects.js` (`151`), `bone-cloth.js` (`136`) | Loads recovered FBX character/stage rigs and 30 fps baked motion JSONs; restores NanoToon shaders, outlines, and Saber's face stencil; runs cloth/spring-bone physics, lightmaps, resolution-independent DOF blur, and prefab-driven Unison/Trick particles. |
| Rhythm & Audio | `engine.js` (`259`), `timing-calibration.js` (`221`), `note-hits.js` (`175`), `note-judgement.js` (`137`), `dance-audio.js` (`98`), `media-source.js` (`16`) | Runs 23 songs and 46 charts against the audio clock; applies original judgement windows, Unison points, Trick flicks, and free-tapping (`連打`) Master Skill; projects hit bursts through a 1080×1920 camera; builds a PCM WAV in memory for tap calibration; picks `.ogg`/`.webm` vs. `.m4a`/`.mp4` via `canPlayType`. |
| Modes, AR & Original UI | `wardrobe.js` (`976`), `story.js` (`309`), `exhibition-ui.js` (`298`), `home.js` (`268`), `loading-screen.js` (`244`), `ar-marker.js` (`224`), `ar.js` (`211`), `home-settings.js` (`208`), `promenade.js` (`192`), `ar-ui.js` (`126`) | Rebuilds Unity UI prefabs with recovered `FOT-Skip Std B/M` and `TsukuMin Pro H` WOFF2 font subsets (`web/original-ui.css`); runs 28 voiced story scenes (167 lines), Exhibition (44 mixes + Watch), WebXR floor + MindAR marker AR, Free Play, and the Dressing Room (`衣装室`). |
| Saves & Offline Cache | `save-store.js` (`440`), `save-editor.js` (`415`), `sw.js` (`149`) | Schema v2 JSON saves with `savedAt` newest-wins sync between `localStorage` and Android's `window.WaltzSaveStore` (`SharedPreferences`); sprite-skinned Save Data editor (export/import/validate/clamp/backup); PWA on-demand cache and local `206` range slicer. |

### How a single dance runs: render, rhythm, modes, and saves together

A module table shows what exists, not how the pieces actually stay in sync while you play. Here is what happens from the moment you tap **Tap to Start** until your rank is saved:

![Detailed inter-relationship of modes, master clock, rhythm engine, 3D render pass, and durable saves]({{ site.baseurl }}/assets/images/fgo-waltz/game-loop-flow.png)

1. **One master clock (`audio.currentTime`).** Every frame in `app.js`'s `requestAnimationFrame(draw)` loop reads `const now = audio.currentTime`. The 3D dancer animation, camera track, cloth physics, note approach rings, Unison cut-ins, and voice cues all sample that same timestamp. If a phone drops frames, visuals skip ahead to match the music instead of drifting out of sync with the chart. The only exception is Master Skill: triggering it pauses the song, runs a dedicated `masterClock` for the free-tapping (`連打`) cut-in, captures the last frame via `stage3d.crossfade.capture()`, and crossfades back when the song resumes.
2. **Pure rhythm engine (`engine.js`) separated from rendering.** `Dance` holds all gameplay rules: beat/frame judgement offsets, combo, Perfect/Great/Good/Miss counts, Unison gauge (`10,000` points per level), active `mode(time)` (`dance`, `unison`, `return`, `bonus`, or `master`), and active `outfit(time)` (default or Trick dress `1`/`2`/`3` until `trickEnd`). Before calling `dance.update()`, `app.js` holds the judgement clock back by up to `0.22 s` while an active touch is being classified as a tap or directional Trick flick, then subtracts the player's calibrated `inputOffset()`. Because `Dance` has zero DOM or Three.js dependencies, the automated progression verifier can simulate all 89 quest/chart combinations in Node using the exact same code the browser runs.
3. **3D rendering (`dancer.js`) follows `Dance` state.** On each presented frame, `app.js` passes `(now, dance.outfit(now), dance.mode(now))` into `stage3d.draw()`. That single call steps the 30 fps humanoid motion, swaps in the active Trick dress if needed, runs cloth/spring bones, renders NanoToon shading and DOF post-processing, and draws hit bursts through a contained 1080×1920 camera (`stage3d.noteHits.draw(noteTime)`).
4. **Modes reuse the same loop.** Promenade, Free Play, and Exhibition all run `new Dance(song, chart, skills)` with different `song` configs (custom dancer, dresses, stage, or alternate mix). Watch mode (`song.watch`) simply skips `dance.update()` and HUD judgement, calling `stage3d.draw(now, 0, "dance")` directly. AR mode (`song.ar`) hands the same Three.js dancer rig to WebXR or MindAR. The Dressing Room (`wardrobe.js`) reuses `dancer.js`'s loader on a turntable without creating a `Dance` instance at all.
5. **End-of-dance save handoff (`save-store.js`).** When the audio finishes, `app.js` flushes one final `dance.update()`, plays the `FINISH` overlay while `stage3d` loops the result idle pose, and calls `showResults()`. Progression checks rank gates (`≥ B` to advance Promenade or unlock Exhibition/ending), awards DP, updates best ranks, and calls `saveStory(true)`. `save-store.js` stamps `savedAt` on the schema-v2 JSON, writes synchronously to Android's `WaltzSaveStore.write()` when inside the APK, and always mirrors to `localStorage` so a failed bridge write never leaves acknowledged progress memory-only.

### What's new beyond the original 1.2.2 game

While the main goal was preserving the original release faithfully, rebuilding the client made it easy to add quality-of-life features and preservation add-ons that never existed in the 2020 app:

- **Free Play mode:** After first-run setup and the opening tutorial, the title screen offers **Story** or **Free Play**, letting you jump directly into any of the 45 quests, 46 charts, or 28 story scenes without grinding unlocks.
- **Dressing Room (`衣装室`):** Found under Home → Settings. Pick Mash, Saber, or either Master, any of 24 outfits, any of 9 stages, and any of the 125 baked motions, then orbit and zoom the camera freely.
- **Standalone 3D Model Kit (`model.fgowaltz.workers.dev`):** Exports all 22 outfits to `.glb` and `.vrm` (with MToon materials, blend shapes, and VRM spring bones), 125 `.vrma` motions, and 8 `.glb` stages so they can be imported into Blender, Unity, Unreal, or VRM tools—plus a standalone dress gallery and 3D browser viewer.
- **Three languages (`ja`, `en`, `zh-Hant`):** The original game was Japanese-only. The rebuild adds full English and Traditional Chinese localization across menus, HUD, and all 28 story scenes (167 lines), switchable live from Title or Game Options.
- **In-game Save Data Editor:** Export, import, validate, clamp, and back up your progress as JSON between browser and Android (via SAF), or edit DP, quest ranks, chapter unlocks, and Exhibition purchases directly.
- **Desktop & extra hardware support:** Full keyboard controls (`Space`, Arrow keys, `M`, `Esc`), an in-memory WAV tap-timing calibration tool (`profile.inputOffset`), and printed-marker AR via MindAR so AR works even on devices without ARCore/WebXR.

### Three outputs from one codebase

1. **Browser PWA (`https://game.fgowaltz.workers.dev`):** All 2,510 files (`877.7 MiB`), including Ogg Opus, WebM VP9, and the 406 iOS AAC/H.264 fallbacks, with JS minified per-file via `esbuild@0.28.2`.
2. **Offline Android WebView APK (`build/fgow-webview.apk`):** Wraps `web/` in four Java files (`639` lines: `MainActivity.java`, `WebAssets.java`, `SaveStore.java`, and manifest) with no internet permission. `src/build_webview.py` strips out the 406 iOS media fallbacks so the APK stays at about 646 MB, maps the hardware Back key to in-game pause/back, handles immersive mode and audio focus, and wires save export/import through Android's Storage Access Framework (SAF).
3. **3D Model Kit (`https://model.fgowaltz.workers.dev`):** Headless Blender/Unity exports of all 22 outfits as `.glb` and `.vrm` (MToon materials, blend shapes, VRM spring bones), 125 `.vrma` motions, and 8 stages (`444` files, `~718 MiB`) with a standalone Three.js viewer.

<div style="display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:12px; align-items:start; margin:1.25rem 0;">
  <figure style="margin:0;">
    <img src="{{ site.baseurl }}/assets/images/fgo-waltz/screen-settings.png" alt="Dance Settings modal with BGM, SE, Voice, Graphics, and Timing controls" style="width:100%; height:auto; aspect-ratio:865/993; object-fit:cover; display:block; border-radius:8px;">
    <figcaption style="text-align:center; font-size:0.85em; margin-top:6px; opacity:0.8;">Dance Settings Modal</figcaption>
  </figure>
  <figure style="margin:0;">
    <img src="{{ site.baseurl }}/assets/images/fgo-waltz/screen-model-gallery.png" alt="22-outfit dress gallery on model.fgowaltz.workers.dev" style="width:100%; height:auto; aspect-ratio:865/993; object-fit:cover; display:block; border-radius:8px;">
    <figcaption style="text-align:center; font-size:0.85em; margin-top:6px; opacity:0.8;">3D Dress Gallery (<code>model.fgowaltz.workers.dev</code>)</figcaption>
  </figure>
</div>

![Standalone 3D model kit viewer rendering Ch001_0001 with motion 045_idling01]({{ site.baseurl }}/assets/images/fgo-waltz/screen-model-viewer.png)

---

## 2. Why the multi-track design, and who actually did what

If you list the branches (`lane/L1-saves`, `lane/L2-android`, `lane/L3-web`, `lane/L4-model-kit`, `lane/L5d-ready`, `lane/L6-wardrobe`, `lane/L7-i18n`, `lane/L8-il2cpp`), it looks heavy for a fan project. We ended up there because multiple AI coding agents were working on the repo at the same time.

![Multi-agent and multi-track workflow showing Claude Opus as L0 brain and GPT and GLM workers]({{ site.baseurl }}/assets/images/fgo-waltz/multi-track-agents.png)

### Why the lanes had to be isolated

Running several agents in one checkout broke on day one. One agent ran `git switch` in the shared folder and silently dragged another agent's uncommitted changes onto the wrong branch (`b10b6d2`). Another early GLM session lost an entire run because its sandbox didn't have permission to run `node` or `python`.

So `docs/LLM-DEVELOPMENT-GUIDE.md` set six ground rules:

1. **One git worktree per lane.** Each lane lived in `D:\FGO-Waltz\lanes\<lane>` on its own `lane/<id>-<slug>` branch. Heavy git-ignored files (`inputs/`, `work/recovered-assets/`, `tools/`) stayed read-only in the root folder.
2. **Strict file ownership.** Each lane owned its own modules and verifiers. On shared hot files (`web/app.js`, `web/home.js`, `web/index.html`), lanes could only add a few hook lines.
3. **Five explicit cross-lane contracts.** Lanes only depended on documented interfaces:
   - `C1` (`L1 → L2, L6`): `docs/save-format.md` (schema v2, `window.WaltzSaveStore`, reserved `wardrobe` field).
   - `C2` (`L3 → L2, all`): `window.WaltzShell` (`enterFullscreen`, `exitFullscreen`, `isEmbedded`).
   - `C3` (`L4 → L6`): `skeleton-map.json` (shared humanoid core bones vs. hair/cloth/face bones).
   - `C4` (`L6 → L1`): shape of the `wardrobe` save object.
   - `C5` (`L7 → all`): `web/i18n.js` (`LANGUAGES`, `getLanguage`, `t()`, `storyScene()`).
4. **Dedicated ports and a device lock.** Each lane served on its own localhost port (`8769`–`8787`) via `WALTZ_TEST_ORIGIN`. The physical Pixel 6a had a `work/DEVICE.lock` file and used a separate `.qa` package so real saves wouldn't get wiped.
5. **Single integrator (`L0`).** Only `L0` merged to `main` and pushed to `origin`. Every lane wrote a status file (`Done / Evidence / Next / Blocked / Ready to merge`), and any claim that something passed had to point to `evidence/runs/`.
6. **Original UI first.** No generic HTML widgets. Even new screens (Save Editor, Dressing Room, Update Notice, iOS 16.4 warning) had to reuse recovered sprites, window frames, and game fonts.

### How Opus orchestrated GPT and GLM

Opus did not call GPT or GLM over a live RPC API. Instead, orchestration ran asynchronously through git and markdown files in the repo, with me acting as the relay between sessions. Each round followed the same closed loop:

![How Claude Opus orchestrated GPT and GLM via KICKOFF-PROMPTS.md, isolated git worktrees, and the L0 review gate]({{ site.baseurl }}/assets/images/fgo-waltz/opus-orchestration.png)

That setup gave us the benefits of a multi-agent team without letting models step on each other: Opus stayed focused on architecture, contracts, diffs, and regressions (even holding back branches like `L3-back` in round 24 or `L3-lang` in round 19 when the full suite caught a failure), while GPT and GLM worked in parallel on separate worktrees and ports.

### What the git log and lane files show each model family did

Checking the 513 commits (including `114` signed `Co-Authored-By: Claude Opus 5.5` trailers) against `docs/lanes/L0.md` and the per-lane logs shows how the work actually split up. **Claude Opus** acted as the brain and QA gate, while **GPT (`Sol`, `Astra`, `Codex`)** and **GLM (`5.3`, `Flash`)** executed in parallel:

| Model Family | Primary Role | Verified work from git log & `docs/lanes/` |
|---|---|---|
| **Claude Opus (`Opus 5.5`)** | **Brain, L0 Orchestrator & QA Gate** (`114` signed commits: `94` on `L0`, `12` on `L5`, `4` on `L4`) | Ran `L0` across **Rounds 1–29**: wrote `KICKOFF-PROMPTS.md`, set up worktrees and `run_verifiers.cjs`, reviewed every lane's diff and `evidence/runs/`, held back broken branches (`L3-back` in r24, `L3-lang` in r19, `L5a-r20` in r20), resolved hot-file conflicts, ran `git bisect` on the async `openHome()` AR regression, shipped the `sw.js` mixed-build hotfix, fixed `L4` exporter bone/UV/X-mirror bugs, wired story autoplay, and set up GitHub Actions CI. |
| **GPT (`Sol`, `Astra`, `Codex`)** | **Core Systems, Android/iOS, UI/UX Polish, AR/VFX & Final Sprint** | **Sol:** `L1` Save System (`36` commits: `save-store.js`, schema v2, Android force-stop fix, sprite-skinned Save Editor), `L2` Android WebView APK (`29` commits: `MainActivity`, `SaveStore.java`, notch inset, SAF), `L5-audio` (406 iOS `.m4a`/`.mp4` fallbacks at `0.00 ms` offset), UI/UX polish (`L3-title`, `L3-qa`, `L3-lang2`, `L5d-r19`, `L3-iphone` Parts A–D), `L5f` free-tap Master Skill, and `L6-skin` (Saber `Ch002_0004` skinning fix).<br>**Astra:** `L5e` AR screen recovery (`DanceARUI` WebXR + MindAR), `L5c` prefab-driven Trick particles, `L4-render` (wide-window resolution, DOF blur, Trick actor preload), `L3-menu` Settings UI, `?debug=gl`, and `L2-r24` API 34 emulator durability.<br>**Codex:** Took over `L0` for the final sprint (Nov 30 – Dec 3, `32` `L0` commits): fixed parallel verifier shard scheduling, integrated `L5-perf` (cloth `-30.6%`), `L5-qa30` (200 JA + 8 zh-Hant fixes + a11y), and `L3-clean30` (pinned `esbuild@0.28.2` CI), archived the original 1.2.2 APK, and closed out `110/110` desktop + `30/30` Android durability checks. |
| **GLM (`5.3` & `Flash` via ZCode)** | **Reverse Engineering, 3D Export, Bulk Sweeps, Prefab UI, Web Shell & i18n** | **`L8` IL2CPP Recovery:** Cracked the anti-dump `+5`-byte offset shift in `global-metadata.dat` (`55` assemblies, `7,617` types, `47,614` methods, `100%` MonoScript match).<br>**`L4` 3D Model Kit:** Exported 22 `.glb`/`.vrm` outfits, 125 `.vrma` motions, 8 stages, `skeleton-map.json`, and standalone viewer.<br>**`L5a` / `L5d` Coverage & Prefabs:** 45-quest / 89-chart sweep, 22-outfit sweep, `verify_no_old_ui` (211 transitions), live deploy checker, save fuzzing, footage index, and prefab screen rebuilds (`LoadingWithLyrics`, `LoadingBlack`, Ready, Results, Exhibition, `L5d-qa`).<br>**`L3` / `L6` / `L7`:** Initial `shell.js` + PWA + `sw.js` + `build_web_dist.cjs`, `L3-fit`, `L3-back` in-app browser Back, `L6` Dressing Room (`wardrobe.js`, 976 lines), and `L7` three-language i18n (`ja`/`en`/`zh-Hant` across UI + all 28 story scenes). |

---

## 3. Stage-to-stage progress (Nov 3 – Dec 3, 2026)

### Stage 0 (Nov 3–7): The native Unity APK dead end

At first, I tried to revive the pristine `com.aniplex.fgowaltz` 1.2.2 APK: parse `global-metadata.dat`, repoint its two host literals (`dress-status.fate-go.jp` and `dress-asset.fate-go.jp`) and Addressables JSONs to a local Python stub server, zipalign, and resign.

Two things killed that approach:
- Every ARM-on-x86 emulator I tried (Android 11/12/14 SDK emulators, BlueStacks 5) died with `SIGSEGV` in `libunity.so` before sending a single network request.
- On a real Pixel 6a (Android 14, later 16), even the **unpatched, originally signed APK** aborted about 90 ms after the Unity banner with `E error : ErrorCode = 2` inside its protected native layer. We tested and ruled out ten causes in a row (root, signature, locale, clock rollback, network, graphics driver, permissions).

By then, all **142 remote Addressables bundles** had been recovered and passed offline CRC checks. Rather than spending weeks reverse-engineering an NDK r16b anti-tamper check on Android 16, we switched gears: extract the meshes, motions, camera tracks, charts, audio, story scripts, and UI prefabs into a browser client (`web/`) and wrap it in an offline Android WebView APK.

### Stage 1 (Nov 8): Baseline and test harness

`L0` initialized git (`f7fe96c`), locked LF line endings, updated all 52 Playwright verifiers to read `WALTZ_TEST_ORIGIN`, and added `src/run_verifiers.cjs`. Day 1 baseline was **56/62 passing** (5 pre-existing deterministic failures and 1 timeout), which gave every lane a clear baseline.

### Stage 2 (Nov 8–12): Web shell, 3D kit, footage parity, and quest sweep

- `L3` merged `shell.js`, the PWA manifest, `sw.js`, and `build_web_dist.cjs`. On Nov 10 we deployed the first public Cloudflare Workers (`game.fgowaltz.workers.dev` and `model.fgowaltz.workers.dev`).
- `L4` exported 22 `.glb`/`.vrm` outfits, 125 `.vrma` motions, 8 stages, and the standalone viewer.
- `L5-d` indexed a [1 h 50 min Android playthrough on YouTube](https://www.youtube.com/watch?v=-_Xro0S7S7w) into `docs/footage-index.md` and `docs/ui-parity.md` (27 screens), then rebuilt screens from Unity prefabs and footage (original fonts, `LoadingWithLyrics`, `LoadingBlack`, Ready HUD, Results staging, Exhibition windows).
- `L5-a` fixed the 5 baseline verifier failures and swept all **45 quests / 89 chart modes** and **22 outfits** with zero page errors.

<div style="display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:12px; align-items:start; margin:1.25rem 0;">
  <figure style="margin:0;">
    <img src="{{ site.baseurl }}/assets/images/fgo-waltz/compare-ready.png" alt="Original footage vs rebuild: Ready screen" style="width:100%; height:auto; aspect-ratio:827/754; object-fit:cover; display:block; border-radius:8px;">
    <figcaption style="text-align:center; font-size:0.85em; margin-top:6px; opacity:0.8;">Original Footage (Left) vs. Rebuild (Right) — Ready</figcaption>
  </figure>
  <figure style="margin:0;">
    <img src="{{ site.baseurl }}/assets/images/fgo-waltz/compare-result.png" alt="Original footage vs rebuild: Results screen" style="width:100%; height:auto; aspect-ratio:827/754; object-fit:cover; display:block; border-radius:8px;">
    <figcaption style="text-align:center; font-size:0.85em; margin-top:6px; opacity:0.8;">Original Footage (Left) vs. Rebuild (Right) — Results</figcaption>
  </figure>
</div>

*Side-by-side checks against the [2024 Android gameplay recording on YouTube](https://www.youtube.com/watch?v=-_Xro0S7S7w) (`docs/images/compare-ready.png` and `compare-result.png`).*

### Stage 3 (Nov 13–18): Durable saves, offline Android, Dressing Room, and iOS media

- `L1` and `L2` shipped `save-store.js` (schema v2, newest-wins migration, sprite-skinned Save Editor) and the offline Android WebView APK (`MainActivity`, `SaveStore.java`, edge-to-edge notch inset, Back key, audio focus, SAF export/import).
- `L6` built the Dressing Room (`wardrobe.js`) on top of `dancer.js`: 24 outfits, 9 stages, 125 motions, and an orbit camera.
- `L5-audio` generated **406 AAC-LC `.m4a` and H.264 `.mp4` fallback files** (`+173.4 MiB`) for iOS 16.4+ Safari, which lacked Ogg Opus until iOS 18.4 and standalone VP9 WebM until iOS 17.4. Setting a 48 kHz movie timescale and AAC priming edit lists kept chart alignment at **0.00 ms** offset (checked by 48 kHz waveform correlation). `build_webview.py` strips these fallbacks out of the Android APK.

### Stage 4 (Nov 19–25): IL2CPP recovery, Trick/AR/Master Skill, i18n, and mobile fixes

- `L8` parsed all 29 IL2CPP v24.1 metadata tables (`55` assemblies, `7,617` types, `47,614` methods, `100%` MonoScript match) to verify native rules like `AddTension` and scene transitions before we parked the lane.
- `L5c`, `L5e`, and `L5f` rebuilt prefab-driven Trick fingertip particles (`Ef1011`–`Ef1013`), `DanceARUI` (WebXR floor + MindAR marker), and free-tapping (`連打`) Master Skill bursts.
- `L7` localized the UI and all **28 story scenes (167 lines)** into Japanese, English, and Traditional Chinese, backed by automated 3-language × 3-viewport clipping checks.
- `L3-iphone` fixed hit-burst aspect stretching (from 0.80–3.16× down to `1.000` via a contained 1080×1920 camera), swapped `100dvh` for JS-driven `--app-height`, and added 28 px status-bar clearance for standalone PWA mode.

### Stage 5 (Nov 30–Dec 3): Performance, minified CI, and final acceptance

- `L5-perf` and `L4-render` cut cloth bone matrix work by **30.6%** with identical output, cut DOF from two scene-matrix traversals to one, fixed wide-window desktop render resolution (previously capped on width instead of the short side, which rendered 918×430 in a 1885×885 window), and preloaded Trick actors.
- `L3-clean30` and `L0` turned on pinned `esbuild@0.28.2` minification in CI (**-39.61% raw / -31.04% gzip / -27.80% Brotli** JS), brought the desktop suite to **110/110**, passed **30/30** immediate force-stop Android durability trials across three APK upgrades, and archived the untouched 1.2.2 base APK in a private GitHub release.

![Stage 4 and 5 before-and-after visual fixes: hit-burst aspect ratio, wide-window desktop resolution cap, iOS AAC 0.00 ms priming alignment, and performance/payload reductions]({{ site.baseurl }}/assets/images/fgo-waltz/mobile-and-perf-fixes.png)

---

## 4. The hiccups (what actually broke)

1. **730,023 `FBXLoader` warnings causing 13-second Android ANRs.** Entering a dance on the Pixel 6a froze the WebView main thread for over 13 seconds and triggered Android input timeouts. `web/vendor/three/examples/jsm/loaders/FBXLoader.js` was logging a warning *for every vertex* whenever it hit `NoMappingInformation`: **730,023 warnings** across eight stage meshes. Treating `NoMappingInformation` as an unmapped layer silenced all of them while keeping geometry hashes identical, dropping cold-start long tasks from >13 s to **~2.2 s**.
2. **Unity linear color space vs. browser sRGB.** Rebuilt UI prefabs looked washed out in HTML/CSS. The loading watermark has sprite alpha ≤ 25/255, which is barely visible in sRGB yet clear in device footage. Unity renders in linear color space (`m_ActiveColorSpace = 1`), so static UI layers had to be pre-composited in linear space during export.
3. **The swallowed Android save failure.** Spending 750 DP survived an 8-second backgrounding, yet an immediate `am force-stop` reset the balance to 8,000 DP. In the old `app.js`, when `WaltzSaveStore.write()` returned `false`, it threw, and the `catch` block silently swallowed it *and skipped the `localStorage` mirror*, leaving acknowledged writes in memory only. Moving save logic into `save-store.js`, mirroring unconditionally, surfacing write failures, and syncing by `savedAt` timestamp fixed it (`30/30` force-stop passes).
4. **An async fade-in that broke AR.** `git bisect` pinned a failure in `verify_ar_flow` and `verify_marker_ar` on the `LoadingBlack` merge: `openHome()` had become `async`, and `openExhibitionList()` did not `await` it, so `openHome()` finished 167 ms later and painted over the Exhibition list.
5. **The Service Worker mixed-build bug.** Desktop Chrome suddenly showed the *iOS 16.4 unsupported browser* popup over an empty title screen. `sw.js` fetched `index.html` network-first, but served CSS and JS stale-while-revalidate with `ignoreSearch: true`. That paired a new `index.html` with an older cached `exhibition.css` that did not have the rule hiding `#unsupported-ios`. Switching shell and code to **network-first** with one unversioned copy per path stopped builds from mixing.
6. **IL2CPP's anti-dump `+5`-byte shift.** Standard `Il2CppDumper` crashed on `global-metadata.dat` with `duplicate key -256`. Lane `L8` found that the header offsets were shifted **5 bytes early** starting from the `events` table; adding 5 bytes parsed all 29 tables with zero errors.
7. **Cloudflare edge lag and HTTP `200` on `Range` requests.** Two live-deploy quirks came up on Workers: the Singapore (`SIN`) PoP occasionally took **40–53 minutes** to serve newly deployed files after a green CI run, and static assets returned `200 OK` instead of `206 Partial Content` on `Range` requests for audio and video.

![Four real bugs visualized before and after: 730k FBXLoader warnings ANR, Unity linear vs browser sRGB watermark washout, Service Worker mixed-build popup, and IL2CPP +5-byte metadata shift]({{ site.baseurl }}/assets/images/fgo-waltz/hiccups-before-after.png)

---

## 5. Why it needed servers before—and how it runs 100% offline on a Worker

The original Android app refused to start on fresh installs because it depended on three official servers that are now gone at DNS level (NXDOMAIN):

- `dress-status.fate-go.jp`: app version, maintenance, and server-time checks.
- `dress-user.fate-go.jp`: user API calls (authenticated with an `x-api-key` header).
- `dress-asset.fate-go.jp`: CDN hosting **142 remote Unity Addressables bundles** (models, dances, stages, songs, and voices). The APK itself only shipped 3 local bundles.

Even though it talked to three hosts, the game itself had **no multiplayer, no leaderboards, no gacha, and no server-side economy**. Every gameplay rule—charts, judgement windows, Unison thresholds, Trick and Master Skill tables, mission targets, DP rewards, story scripts, and unlock order—was static master data packed inside those bundles.

Once all 142 bundles were recovered and unpacked into `web/assets/`, there was nothing left for a backend to compute:
- The asset CDN and version checks become plain static files (served from Cloudflare Workers on the web, or bundled inside the offline Android APK with zero internet permission).
- User state and progression become local JSON (`save-store.js` → `localStorage` and Android `SharedPreferences`).
- Offline browser play is handled by `web/sw.js`, which caches the shell and each quest's assets on demand.

### Assets-only Worker config

[game.fgowaltz.workers.dev](https://game.fgowaltz.workers.dev) has no server-side JavaScript. It is an assets-only Cloudflare Worker (`deploy/cloudflare-worker/wrangler.jsonc`):

```jsonc
{
  "name": "game",
  "account_id": "e31e2c11c6d2420c2b2e0ac381881d2d",
  "compatibility_date": "2026-11-01",
  "assets": {
    "directory": "../../dist/web"
  },
  "workers_dev": true,
  "preview_urls": false
}
```

Cloudflare Workers Static Assets gives the free tier **20,000 files** and **25 MiB per file**. The full game sits at **2,510 files** and **877.7 MiB** total, with the largest file (`Bnd023.fbx`) at **23.12 MiB** (`Bnd022.fbx` is `21.42 MiB` and `Bnd021.fbx` is `21.34 MiB`).

![Cloudflare Workers CI build pipeline and Service Worker caching plus local 206 range slicing]({{ site.baseurl }}/assets/images/fgo-waltz/worker-sw-flow.png)

### Build, verify, and deploy in CI

Whenever a push to `main` touches `web/` or the build/deploy scripts, `.github/workflows/deploy-worker.yml` runs four steps:

1. **Build (`node src/build_web_dist.cjs --target worker --optimize`):**
   - Fails immediately if any file is over `25 MiB`.
   - Skips `.br`/`.gz` sidecars (Cloudflare compresses at the edge, and sidecars would count as extra files).
   - Hashes every file's path, contents, and optimizer version (`esbuild@0.28.2`) into a 12-char SHA-256 string, stamping `VERSION = "waltz-shell-<hash>"` into `sw.js` and `?v=<hash>` onto `index.html`'s script, CSS, and manifest tags.
   - Minifies each `.js` file in place with `esbuild.transformSync` (`target: "es2022"`, `minify: true`, `keepNames: true`, `legalComments: "inline"`). That cuts JS by **39.61% raw / 31.04% gzip** without bundling or changing ES module paths.
2. **Verify (`node src/verify_web_dist.cjs --target worker`):**
   - Checks `≤ 20,000` files, every file `≤ 25 MiB`, and exact 1:1 path parity with `web/`.
   - Compares esbuild metafiles between `web/` and `dist/web/` to confirm every ES module keeps identical `imports` and `exports`.
   - Verifies SHA-256 equality on all `2,433` non-code files, checks that `@license` headers survived, and confirms only `?v=<hash>` changed in `index.html`.
3. **Deploy (`npx wrangler@4 deploy`):** Wrangler hashes every asset and only uploads changed files after the first push.
4. **Live SHA-1 check:** Curls `app.js`, `shell.js`, `sw.js`, `media-source.js`, `i18n.js`, `update-notice.js`, `style.css`, and `manifest.webmanifest` from `game.fgowaltz.workers.dev` with cache-busting query params and fails the job if any live SHA-1 mismatches `dist/web/`.

### On-demand PWA caching and local `206` range slicing

You cannot precache 878 MiB on first load, so `web/sw.js` splits storage into two hash-versioned caches:

- **`waltz-shell-<hash>-shell` (network-first):** Precaches the 8-file shell on install, then serves navigations, JS, and CSS network-first. It stores one unversioned copy per path so offline fallback works without ever mixing two builds.
- **`waltz-shell-<hash>-assets` (cache-first, on demand):** Everything under `/assets/**` is cached per quest as you play. Play a song once and its stage, dress, motion, chart, and audio stay available offline. On activation of a new deploy, `activate()` deletes older `waltz-shell-<oldhash>-*` caches.

Because Cloudflare's static assets returned `200` instead of `206` on `Range` requests, `sw.js` handles ranged media requests under `/assets/` on the client:

1. It strips `Range` / `If-Range`, fetches the full media file once (deduplicating concurrent fetches through an `assetWrites` map), and caches the `200` response in `-assets`.
2. It deletes the alternate codec (`.ogg` ↔ `.m4a`, `.webm` ↔ `.mp4`) so a device never caches both formats.
3. It slices the cached `Blob` with `blob.slice(start, end + 1)` and returns a synthetic **`206 Partial Content`** response with `Accept-Ranges: bytes`, `Content-Range`, and `Content-Length`.

That 30-line helper in `sw.js` gives you clean audio seeking both online on Cloudflare Workers and offline in the installed PWA.

---

## 6. Moving the 3D renderer from Unity to WebGL—and why the model viewer looks different

One thing that comes up a lot when looking at the screenshots is how close the browser build looks to the original Unity 2018.4 APK, and why the standalone 3D viewer (`model.fgowaltz.workers.dev`) looks so noticeably flatter and darker by comparison. Both come down to how the rendering pipeline was split up.

### Shifting from Unity to WebGL (`Three.js`)

You cannot just drop recovered Unity bundles into `Three.js` and expect them to look right. The original Android client leaned heavily on custom OpenGL ES shaders (`NanoToon` for characters, `BG/NDSK` and `Dress/Map` for stages), Unity's `RenderQueue` and multi-pass SubShaders, `MagicaCloth` physics, linear-space HDR post-processing, and hundreds of `ParticleSystem` emitters.

Instead of trying to emulate a full Unity engine in JavaScript, we split the work in two: **bake what is static offline** (via Python `UnityPy`, `AssetStudioModCLI`, and headless Unity batch scripts) and **rebuild only the shaders, sorting, cloth, and post-processing that have to run live** in WebGL.

![Unity 2018.4 APK to Three.js WebGL 3D rendering pipeline showing offline baking vs. live WebGL modules]({{ site.baseurl }}/assets/images/fgo-waltz/unity-to-webgl-pipeline.png)

Moving across engines forced a few specific changes:

- **Left-handed vs. right-handed coordinates.** Unity is left-handed; WebGL and `Three.js` are right-handed. Exporting meshes and rigs mirrors the X axis (`(-x, y, z)` positions, `(x, -y, -z, w)` rotations, flipped triangle winding). That mirror leaks into every shader that touches world-space directions: `character-toon.js` flips `worldNormal` back with `vec3(-1, 1, 1)` before evaluating Unity's spherical-harmonics ambient probe, and flips reflection cubemap vectors with `vec3(-1, -1, 1)` to undo both the X mirror and GLES's cubemap Y flip.
- **Color space, vertex masks, and lightmaps.** Unity ran in linear color space (`m_ActiveColorSpace = 1`). `Three.js`'s `FBXLoader` assumes vertex colors are sRGB and linearizes them on load, which mangled NanoToon's vertex-color outline masks until the outline vertex shader explicitly inverted the sRGB curve back to raw channel data. Indoor stages also used Unity's Android dLDR lightmaps; because `Three.js`'s `MeshBasicMaterial` divides `lightMap` by π, `dancer.js` compensates with `lightMapIntensity: Math.PI * 4.59482`.
- **FBX bind poses.** The recovered character FBXs store `RestPose` nodes rather than mesh `BindPose`s, so `FBXLoader` bound skinned meshes before applying node transforms (breaking rigs like Saber's `Ch002_0004`, whose body and skirt carry a 90° prefab rotation). `dancer.js` updates world matrices first and rebinds every `SkinnedMesh` against `mesh.matrixWorld`.
- **Unity render queues, stencil masks, and multi-pass shaders.** `Three.js` has no built-in concept of Unity's `RenderQueue` or multi-pass SubShaders. `dancer.js` overrides `renderer.setTransparentSort` to sort by each material's recovered `renderQueue`, enables a stencil buffer on both the WebGL canvas and post-processing targets so Saber's face (`stencilRef = 20`) masks her front hair fringe and lets her eyes and brows show through, and uses `onBeforeRender` / `onAfterRender` with `renderer.renderBufferDirect` to run NanoToon's depth prepass and back-face extruded outlines.
- **Offline baking for animations and particles.** Rebuilding Unity's `Animator`, `Timeline`, and `ParticleSystem` runtimes in JS would have been a project in itself. Headless Unity batch jobs instead bake skeletal motions at 30 fps (quantized binary tracks inside JSON), camera and head-focus tracks at 60 fps, and ambient/VFX particle systems via `ParticleSystemRenderer.BakeMesh`. Compacting those bakes lets the browser draw 1,255 Act II ballroom emitters in two or three draw calls, or 1,033 outdoor plaza emitters in three.

![Four visual and math transformations from Unity 2018.4 to WebGL: coordinate X-mirroring, sRGB vertex-mask unpacking and dLDR lightmaps, Saber face stencil and outlines, and HDR layer-split DOF and bloom]({{ site.baseurl }}/assets/images/fgo-waltz/unity-to-webgl-transforms.png)

What actually runs live in WebGL today is split across a handful of focused modules:

- **Characters (`dancer.js`, `character-toon.js`):** Patches `THREE.MeshToonMaterial` via `onBeforeCompile` with the recovered **NanoToon** fragment math: `smoothstep` two-tone shadow bands (`toonMain` / `toonShade`), the 4-channel `gradeMap` mask, per-stage directional key light, flat ambient or 7-vector L2 spherical-harmonics sky probes, all three MatCap blend modes, head-relative reflection cubemaps, specular and rim highlights, two-sided lining textures, and vertex-masked outlines.
- **Stages (`stage-materials.js`, `stage-outdoor.js`, `stage-shadow.js`):** Restores indoor lightmaps, secondary texture blends, and reflection cubemaps; outdoor water ripples, scrolling skies, and vertex-weighted wind shaders; plus a 1024×1024 orthographic silhouette pass for projected floor shadows.
- **Cloth physics (`bone-cloth.js`, `bone-spring.js`, `mesh-cloth.js`):** Re-implements the 143 `MagicaBoneCloth` teams, 5 `MagicaBoneSpring` bones, and 11 `MagicaMeshCloth` teams (11,565 triangle-bending constraints) in JS and injects mesh-cloth vertex displacements into the skinning shader.
- **Post-processing (`stage-postprocess.js`):** Uses `HalfFloatType` HDR render targets (`EXT_color_buffer_float`) to render scenery on `layer 1`, blur it through a 3-level resolution-independent depth-of-field pyramid driven by the 60 fps head-focus track, draw characters on `layer 0` on top, run multi-pass bloom, and convert the result to sRGB.

Since the meshes, textures, shader constants, lightmaps, and camera lenses all come straight from the recovered bundles, the WebGL output lands very close to the original Android build.

### Why model shading looks totally different in game vs. viewer mode

Compare the in-dance capture at the top of this post with the standalone viewer capture (`model.fgowaltz.workers.dev`) in Section 1: Mash looks cel-shaded and bright in the game, yet matte and softly shaded in the viewer. Putting both renders of `Ch001_0001` side by side makes the shader difference obvious:

![Side-by-side visual shading breakdown of Ch001_0001 Mash in the standalone PBR viewer vs. in-game NanoToon with N dot L response curve]({{ site.baseurl }}/assets/images/fgo-waltz/shading-visual-compare.png)

![Comparison of model shading pipelines across In-Game Dance, In-Game Dressing Room, and Standalone Model Viewer]({{ site.baseurl }}/assets/images/fgo-waltz/game-vs-viewer-shading.png)

| Aspect | In-Game (`game.fgowaltz.workers.dev`) | Standalone Viewer (`model.fgowaltz.workers.dev`) |
|---|---|---|
| Asset format | Recovered `.fbx` + `toon.json` material catalog | Standard glTF 2.0 `.glb` / `.vrm` |
| Material / shader | Custom **NanoToon** patched into `MeshToonMaterial` (`character-toon.js`) | Plain `THREE.MeshStandardMaterial` (`roughness: 0.9, metalness: 0`) |
| Lighting | Per-stage Unity key light + flat ambient or L2 SH sky probe (ignores Three.js scene lights) | Two hardcoded Three.js lights (`HemisphereLight` + `DirectionalLight`) |
| Extra passes | Extruded outlines, depth prepass, Saber face stencil, eye-light emission, MatCap, reflection cubemaps, HDR bloom + DOF | None (single diffuse PBR pass) |

1. **Standard PBR glTF vs. custom NanoToon.** The 3D Model Kit (`src/export_kit/characters.py`) exports standard `.glb` and `.vrm` files so they import cleanly into Blender, Unity, Unreal, and VRM tools. Each material is written as a plain `pbrMetallicRoughness` approximation (`metallicFactor: 0.0`, `roughnessFactor: 1.0`) with only the base `_MainTex` texture. All of the real NanoToon parameters (`_MainColor`, `_ShadeColor`, grade masks, rim/specular floats, render queue) are stored verbatim as metadata under `extras.unity`, not compiled into the glTF material.
2. **The standalone viewer never runs `character-toon.js`.** `src/export_kit/viewer.html` is a self-contained 365-line GLB viewer. Its `buildMaterial()` constructs a default `MeshStandardMaterial` from the glTF PBR fields, stashes `extras.unity` on `material.userData.gltfExtras`, and stops there. It does not load grade maps, MatCaps, reflection cubemaps, or normal maps, and it skips the back-face outline pass, eye-highlight emission overlays, Saber's face stencil, cloth simulation, and HDR post-processing.
3. **Generic Three.js lights vs. stage lighting profiles.** `viewer.html` drops two fixed lights into the scene: a `HemisphereLight(0xfff4e0, 0x30224a, 1.1)` and a white `DirectionalLight(0xffffff, 1.6)` at `(2, 3, 2)`. That produces smooth, continuous Lambertian shading with dark, un-tinted shadows. Inside the game, whenever a stage is loaded, `characterLighting.setRoom()` switches `roomLighting` on and bypasses Three.js's built-in lighting model altogether, feeding the stage's recovered key-light direction/color and ambient/SH probe into NanoToon's hard shadow step and tinted `toonShade` color.

If you mean the **in-game Dressing Room (`衣装室`, `web/wardrobe.js`)** instead of `model.fgowaltz.workers.dev`, the gap is much smaller: the Dressing Room reuses `dancer.js`'s loader, NanoToon shaders, stage `characterLight` profiles, outlines, stencil masks, and cloth physics. It still looks slightly sharper and less glowy than a live dance, though, because `wardrobe.js` calls `renderer.render(scene, camera)` directly, skipping `stage-postprocess.js` (bloom and depth-of-field) and `stage-shadow.js` (projected floor shadows).

---

## What is still open

The game is playable start to finish in desktop browsers, mobile browsers, and the offline Android APK (`110/110` desktop checks, `45/45` quests, `22/22` outfits, `30/30` emulator force-stop trials). What is left is physical-device QA: real-device iOS Safari and standalone PWA testing, physical Pixel touch/audio latency and battery/thermal behavior, and a few small Home, Ready, and Results visual differences tracked in `docs/fidelity.md`.
