---
layout: post
title: "Rebuilding FGO Waltz Offline: Multi-Agent Architecture, 513 Commits, and an 878 MiB Game on Cloudflare Workers"
date: 2026-12-08 08:00:00 +0000
slug: "FGO-Waltz-Offline-Multi-Track-and-Worker"
tags: [Game Preservation, Reverse Engineering, Cloudflare Workers, PWA, Multi-Agent, Three.js]
---

*Fate/Grand Order Waltz in the MOONLIGHT/LOSTROOM* was a 3D rhythm-and-dance spin-off featuring Mash Kyrielight, released on **August 11, 2020** by DELiGHTWORKS and Aniplex as a free 5th-anniversary gift for *Fate/Grand Order* players. It had no gacha and no microtransactions—every song, stage, and outfit was unlocked by playing. Originally capped at 550,000 downloads before expanding across its *Prelude*, *Interlude*, and *Finale* chapters, it was always designed as a limited-time anniversary celebration rather than a monetized live-service game. On **July 26, 2021**—just ahead of FGO's 6th anniversary—its store listings and servers were shut down.

An official offline mode existed, but only for devices that had already downloaded all the data before cutoff. Fresh installs could never fetch the 142 remote Unity Addressables bundles from the now-NXDOMAIN CDN, and on modern Android (Android 14/16) even the untouched `1.2.2` APK aborts 90 ms after launch.

Over roughly a month (**513 commits** on `main` across **30 integration rounds**, following an earlier week of native APK experiments), I rebuilt the entire game—23 songs, 45 quests, 46 charts, 28 voiced story scenes, 22 Mash and Saber outfits, 8 dance stages, Exhibition (44 alternate mixes), AR, and a new Dressing Room—in vanilla JavaScript and Three.js using the game's recovered assets. It now runs both as an offline Android WebView APK and as a zero-server Cloudflare Worker page at [game.fgowaltz.workers.dev](https://game.fgowaltz.workers.dev) (with a standalone 3D/VRM model viewer at [model.fgowaltz.workers.dev](https://model.fgowaltz.workers.dev)). The source lives in [byronwai/fgo-waltz-offline](https://github.com/byronwai/fgo-waltz-offline) (kept private because it tracks the recovered game assets).

| Title Screen (iPhone 16) | Ready Screen (iPhone 16) | In-Dance Gameplay (iPhone 16) |
|---|---|---|
| ![Title screen on game.fgowaltz.workers.dev emulated on iPhone 16]({{ site.baseurl }}/assets/images/fgo-waltz/screen-title-iphone16.png) | ![Ready screen with 3D Mash and mission HUD on iPhone 16]({{ site.baseurl }}/assets/images/fgo-waltz/screen-ready-iphone16.png) | ![In-dance gameplay with NanoToon shading, DOF ballroom, and concentric note ring on iPhone 16]({{ site.baseurl }}/assets/images/fgo-waltz/screen-dance-iphone16.png) |

*Live captures from `https://game.fgowaltz.workers.dev/` at iPhone 16 viewport (`393×852`).*

## TL;DR

- **The pivot:** Patching the original Unity 2018.4 APK hit a wall—ARM-on-x86 emulators all crashed with `SIGSEGV`, and a real Pixel 6a aborted with `ErrorCode = 2` even on the unpatched APK. Once all 142 Addressables bundles were recovered, rebuilding the client in vanilla JS + Three.js (`67` ES modules, `13,583` lines) became the cleaner path.
- **Multi-agent, multi-track design (`L0`–`L8`):** **Claude Opus** acted as the orchestrator and QA brain (`L0`, Rounds 1–29, `114` signed commits), dispatching parallel work across isolated git worktrees to **GPT (`Sol`, `Astra`, `Codex`)** for core systems, Android/iOS, UI/UX polish, AR/VFX, and final sprint acceptance, and to **GLM (`5.3` / `Flash`)** for reverse engineering (IL2CPP), 3D export, bulk sweeps, prefab parity, Dressing Room, and i18n.
- **Worker page:** `game.fgowaltz.workers.dev` is an assets-only Cloudflare Worker (`2,510` files, `877.7 MiB`, largest file `23.12 MiB` under the `25 MiB` cap). CI minifies JS with pinned `esbuild@0.28.2` (`-39.61%` raw), verifies ES module contracts, and lets a network-first Service Worker (`sw.js`) cache assets on demand per quest while synthesizing `206 Partial Content` byte ranges locally for audio seeking.

---

## 1. Overall System Architecture & How the Game Works Now

The repository is structured around one principle: **`web/` is the product**, with **zero build step** required to develop or play locally (`node src/serve_web.cjs`). Everything else—offline Python/Unity/Blender exporters, the Android WebView wrapper, the Cloudflare Worker distributor, and the 115 Playwright verifier scripts—either produces assets for `web/` or packages and tests `web/`.

![Overall system architecture from recovered Unity bundles to vanilla JS runtime and 3 shipping targets]({{ site.baseurl }}/assets/images/fgo-waltz/arch-overview.svg)

### Inside `web/`: 67 ES modules, 13.6k lines, no bundler

`web/index.html` loads Three.js through a native browser `<script type="importmap">` (which sets the minimum iOS requirement to **iOS 16.4**), then boots `shell.js` and `app.js`. The runtime breaks cleanly into five layers:

| Layer | Key Modules (LOC) | What It Does |
|---|---|---|
| **Boot, Shell & i18n** | `app.js` (`1,707`), `shell.js` (`432`), `i18n.js` (`232`), `android-shell.js` (`48`), `update-notice.js` (`86`) | State machine across Title, First Run, Home, Promenade, Exhibition, Story, Dance, Results, and Ending; 9:16 letterboxing, fullscreen/wake-lock, in-app `history.back`, and live language switching (`ja`, `en`, `zh-Hant`). |
| **3D Renderer & Physics** | `dancer.js` (`1,170`), `character-toon.js` (`316`), `stage-outdoor.js` (`312`), `stage-particles.js` (`289`), `skill-effects.js` (`287`), `mesh-cloth.js` (`271`), `stage-postprocess.js` (`215`), `stage-materials.js` (`180`), `trick-effects.js` (`151`), `bone-cloth.js` (`136`) | Loads recovered FBX character/stage rigs and 30 fps baked motion JSONs; restores original NanoToon shaders, outlines, and Saber's face stencil; runs cloth/spring-bone physics, lightmaps, resolution-independent DOF blur, and prefab-driven Unison/Trick particle bursts. |
| **Rhythm & Audio Engine** | `engine.js` (`259`), `timing-calibration.js` (`221`), `note-hits.js` (`175`), `note-judgement.js` (`137`), `dance-audio.js` (`98`), `media-source.js` (`16`) | Drives all 23 songs and 46 charts against the audio clock; applies original judgement windows, Unison points, Trick flicks, and free-tapping (`連打`) Master Skill; projects hit bursts through a contained 1080×1920 camera; synthesizes an in-memory PCM WAV for tap-timing calibration; picks `.ogg`/`.webm` vs. `.m4a`/`.mp4` via `canPlayType`. |
| **Modes, AR & Original UI** | `wardrobe.js` (`976`), `story.js` (`309`), `exhibition-ui.js` (`298`), `home.js` (`268`), `loading-screen.js` (`244`), `ar-marker.js` (`224`), `ar.js` (`211`), `home-settings.js` (`208`), `promenade.js` (`192`), `ar-ui.js` (`126`) | Reconstructs original Unity UI prefabs using recovered `FOT-Skip Std B/M` and `TsukuMin Pro H` WOFF2 font subsets (`web/original-ui.css`); implements 28 voiced story scenes (167 lines), Exhibition (44 mixes + Watch), WebXR floor + MindAR marker AR, Free Play, and the Dressing Room (`衣装室`). |
| **Saves & Offline Storage** | `save-store.js` (`440`), `save-editor.js` (`415`), `sw.js` (`149`) | Schema v2 JSON saves with `savedAt` newest-wins sync between `localStorage` and Android's `window.WaltzSaveStore` (`SharedPreferences`); sprite-skinned Save Data editor (export/import/validate/clamp/backup); PWA on-demand asset cache and local `206` range slicer. |

### Three shipping targets from one codebase

1. **Browser PWA (`https://game.fgowaltz.workers.dev`):** All 2,510 files (`877.7 MiB`), including both Ogg Opus / WebM VP9 and the 406 iOS AAC / H.264 fallbacks, minified per-file with `esbuild@0.28.2`.
2. **Offline Android WebView APK (`build/fgow-webview.apk`):** Wraps `web/` inside a thin 4-file Java shell (`639` lines total: `MainActivity.java`, `WebAssets.java`, `SaveStore.java`, plus manifest) with **zero internet permission**. `src/build_webview.py` strips out the 406 iOS `.m4a`/`.mp4` fallbacks so the APK stays around **646 MB**, maps the hardware Back key to in-game pause/back, handles immersive mode and audio focus, and wires save import/export through Android's Storage Access Framework (SAF).
3. **3D Asset Export Kit (`https://model.fgowaltz.workers.dev`):** Headless Blender/Unity exports of all 22 outfits as `.glb` and `.vrm` (with MToon materials, blend shapes, and VRM spring bones), 125 `.vrma` motions, and 8 stages (`444` files, `~718 MiB`) with a standalone Three.js viewer.

| Dance Settings Modal (iPhone 16) | 3D Dress Gallery (`model.fgowaltz.workers.dev`) |
|---|---|
| ![Dance Settings modal with BGM/SE/Voice/Graphics/Timing controls on iPhone 16]({{ site.baseurl }}/assets/images/fgo-waltz/screen-settings-iphone16.png) | ![22-outfit dress gallery on model.fgowaltz.workers.dev]({{ site.baseurl }}/assets/images/fgo-waltz/screen-model-gallery-iphone16.png) |

![Standalone 3D model kit viewer rendering Ch001_0001 with motion 045_idling01]({{ site.baseurl }}/assets/images/fgo-waltz/screen-model-viewer.png)

---

## 2. Why the Multi-Track Design—and What Opus, GPT, and GLM Actually Did

Looking at the branch list (`lane/L1-saves`, `lane/L2-android`, `lane/L3-web`, `lane/L4-model-kit`, `lane/L5d-ready`, `lane/L6-wardrobe`, `lane/L7-i18n`, `lane/L8-il2cpp`, etc.), the repository looks like a small studio rather than a solo repo. That structure grew out of running **multiple AI coding agents in parallel** against one shared asset tree.

![Multi-agent and multi-track workflow showing Claude Opus as L0 brain and GPT and GLM workers]({{ site.baseurl }}/assets/images/fgo-waltz/multi-track-agents.svg)

### Why strict lane isolation was non-negotiable

Early in Phase 0, running agents in a single checkout broke immediately: one agent ran `git switch` in the shared folder and silently dragged another agent's uncommitted edits onto the wrong branch (`b10b6d2`), and an early GLM session lost an entire run because its sandbox lacked permission to invoke `node` and `python`.

`docs/LLM-DEVELOPMENT-GUIDE.md` locked down six rules so parallel agents could work without stepping on each other:

1. **One git worktree per lane:** Every lane lived in `D:\FGO-Waltz\lanes\<lane>` on its own `lane/<id>-<slug>` branch. Heavy git-ignored inputs (`inputs/`, `work/recovered-assets/`, `tools/`) stayed read-only in the root folder.
2. **Strict file ownership:** Each lane owned its own modules and verifiers. On shared hot files (`web/app.js`, `web/home.js`, `web/index.html`), lanes could only add minimal hook lines.
3. **Five explicit cross-lane contracts:** The only allowed coupling between lanes was versioned in docs:
   - **C1 (`L1 → L2, L6`):** `docs/save-format.md` (schema v2 + `window.WaltzSaveStore` + reserved `wardrobe` field).
   - **C2 (`L3 → L2, all`):** `window.WaltzShell` (`enterFullscreen`, `exitFullscreen`, `isEmbedded`).
   - **C3 (`L4 → L6`):** `skeleton-map.json` (shared humanoid core bones vs. hair/cloth/face bones).
   - **C4 (`L6 → L1`):** shape of the `wardrobe` save object.
   - **C5 (`L7 → all`):** `web/i18n.js` (`LANGUAGES`, `getLanguage`, `t()`, `storyScene()`).
4. **Dedicated ports & exclusive device lock:** Each lane ran its local server on its own port (`8769`–`8787`) via `WALTZ_TEST_ORIGIN`. The physical Pixel 6a was guarded by `work/DEVICE.lock` and tested with a separate `.qa` package so real saves were never wiped.
5. **Single integrator (`L0`):** Only `L0` merged to `main` and pushed to `origin`. Every lane wrote a status file (`Done / Evidence / Next / Blocked / Ready to merge`), and every passing claim had to point to `evidence/runs/`.
6. **Original UI first:** No invented HTML chrome. Even brand-new screens (Save Editor, Dressing Room, Update Notice, iOS 16.4 warning) had to reuse recovered sprites, window frames, and game fonts.

### What the git log and lane records show each model family actually did

Cross-referencing the 513 commits (including `114` explicit `Co-Authored-By: Claude Opus 5.5` trailers) with `docs/lanes/L0.md` and `docs/lanes/*.md` shows a very clear division of labor—**Opus as the brain and QA gatekeeper**, with **GPT (`Sol`, `Astra`, `Codex`)** and **GLM (`5.3`, `Flash`)** doing the heavy implementation in parallel:

| Model Family | Primary Role | Verified Scope from Git Log & `docs/lanes/` |
|---|---|---|
| **Claude Opus (`Opus 5.5`)** | **Brain, L0 Orchestrator & QA Gate** (`114` signed commits: `94` on `L0`, `12` on `L5`, `4` on `L4`) | Owned `L0` across **Rounds 1–29**: wrote `KICKOFF-PROMPTS.md`, set up worktrees and `run_verifiers.cjs`, reviewed every lane's diff and `evidence/runs/`, held back regressions (`L3-back` in r24, `L3-lang` in r19, `L5a-r20` in r20), resolved hot-file conflicts, ran `git bisect` on the async `openHome()` AR bug, wrote the `sw.js` mixed-build hotfix, fixed `L4` exporter bone/UV/X-mirror bugs, wired story autoplay, and built the GitHub Actions Worker CI. |
| **GPT (`Sol`, `Astra`, `Codex`)** | **Core Systems, Android/iOS, UI/UX Polish, AR/VFX & Final Sprint** | **Sol:** Owned `L1` Save System (`36` commits: `save-store.js`, schema v2, Android force-stop fix, sprite-skinned Save Editor), `L2` Android WebView APK (`29` commits: `MainActivity`, `SaveStore.java`, notch inset, SAF), `L5-audio` (406 iOS `.m4a`/`.mp4` fallbacks at `0.00 ms` offset), UI/UX polish (`L3-title`, `L3-qa`, `L3-lang2`, `L5d-r19`, `L3-iphone` Parts A–D), `L5f` free-tap Master Skill, and `L6-skin` (Saber `Ch002_0004` skinning fix).<br>**Astra:** Owned `L5e` AR screen recovery (`DanceARUI` WebXR + MindAR), `L5c` prefab-driven Trick particles, `L4-render` (wide-window resolution, DOF blur, Trick actor preload), `L3-menu` Settings UI, `?debug=gl`, and `L2-r24` API 34 emulator durability.<br>**Codex:** Took over `L0` for the final sprint (Nov 30 – Dec 3, `32` `L0` commits): fixed parallel verifier shard scheduling, integrated `L5-perf` (cloth `-30.6%`), `L5-qa30` (200 JA + 8 zh-Hant fixes + a11y), and `L3-clean30` (pinned `esbuild@0.28.2` CI), archived the original 1.2.2 APK, and closed out `110/110` desktop + `30/30` Android durability checks. |
| **GLM (`5.3` & `Flash` via ZCode)** | **Reverse Engineering, 3D Export, Bulk Sweeps, Prefab UI, Web Shell & i18n** | **`L8` IL2CPP Recovery:** Cracked the anti-dump `+5`-byte offset shift in `global-metadata.dat` (`55` assemblies, `7,617` types, `47,614` methods, `100%` MonoScript match).<br>**`L4` 3D Model Kit:** Exported 22 `.glb`/`.vrm` outfits, 125 `.vrma` motions, 8 stages, `skeleton-map.json`, and standalone viewer.<br>**`L5a` / `L5d` Coverage & Prefabs:** 45-quest / 89-chart sweep, 22-outfit sweep, `verify_no_old_ui` (211 transitions), live deploy checker, save fuzzing, footage index, and prefab screen rebuilds (`LoadingWithLyrics`, `LoadingBlack`, Ready, Results, Exhibition, `L5d-qa`).<br>**`L3` / `L6` / `L7`:** Initial `shell.js` + PWA + `sw.js` + `build_web_dist.cjs`, `L3-fit`, `L3-back` in-app browser Back, `L6` Dressing Room (`wardrobe.js`, 976 lines), and `L7` three-language i18n (`ja`/`en`/`zh-Hant` across UI + all 28 story scenes). |

---

## 3. Stage-to-Stage Progress (Nov 3 – Dec 3, 2026)

### Stage 0 (Nov 3–7): The Native Unity APK Dead End

The project began by trying to revive the pristine `com.aniplex.fgowaltz` 1.2.2 APK: parsing `global-metadata.dat`, patching its two host string literals (`dress-status.fate-go.jp` and `dress-asset.fate-go.jp`) and Addressables JSONs to hit a local Python stub server, zipaligning, and resigning.

It hit two walls:
- Every ARM-on-x86 emulator tested (Android 11/12/14 SDK emulators, BlueStacks 5) crashed deterministically with `SIGSEGV` inside `libunity.so` before making a single network request.
- On a real Pixel 6a (Android 14, later Android 16), even the **unpatched, originally signed APK** aborted ~90 ms after the Unity banner with `E error : ErrorCode = 2` inside its protected native layer. Ten hypotheses were ruled out one by one (root, signature, locale, clock rollback, network, graphics driver, permissions).

Meanwhile, all **142 remote Addressables bundles** had been recovered and passed offline CRC checks. Instead of fighting an opaque NDK r16b anti-tamper check forever, the project pivoted to extracting every mesh, motion, camera track, chart, audio clip, story script, and UI prefab into a browser engine (`web/`) plus an offline Android WebView APK.

### Stage 1 (Nov 8): Phase 0 Baseline & Verification Harness

`L0` initialized git (`f7fe96c`), enforced LF line endings, updated all 52 Playwright verifiers to honor `WALTZ_TEST_ORIGIN`, and built `src/run_verifiers.cjs`. Day 1 baseline: **56/62 passing** (5 pre-existing deterministic failures + 1 timeout), giving every lane a clean regression baseline.

### Stage 2 (Nov 8–12): Web Shell, 3D Kit, Footage-Driven UI Parity & Full Quest Sweep

- **L3:** Shipped `shell.js`, PWA manifest, `sw.js`, and `build_web_dist.cjs`; deployed the first public Cloudflare Workers (`game.fgowaltz.workers.dev` and `model.fgowaltz.workers.dev`) on Nov 10.
- **L4:** Exported 22 `.glb`/`.vrm` outfits, 125 `.vrma` motions, 8 stages, and the standalone viewer.
- **L5-d:** Indexed a 1 h 50 min Android playthrough video into `docs/footage-index.md` and `docs/ui-parity.md` (27 screens), then rebuilt screens from Unity prefabs + footage (original fonts, `LoadingWithLyrics`, `LoadingBlack`, Ready HUD, Results staging, Exhibition windows).
- **L5-a:** Cleared the 5 baseline verifier failures and swept all **45 quests / 89 chart modes** and **22 outfits** with zero page errors.

| Original Footage (Left) vs. Rebuild (Right) — Ready Screen | Original Footage (Left) vs. Rebuild (Right) — Results Screen |
|---|---|
| ![Original footage vs rebuild: Ready screen]({{ site.baseurl }}/assets/images/fgo-waltz/compare-ready.png) | ![Original footage vs rebuild: Results screen]({{ site.baseurl }}/assets/images/fgo-waltz/compare-result.png) |

*Side-by-side parity checks against 2024 Android gameplay footage (`docs/images/compare-ready.png` and `compare-result.png`).*

### Stage 3 (Nov 13–18): Durable Saves, Offline Android, Dressing Room & iOS Media

- **L1 & L2:** Shipped `save-store.js` (schema v2, newest-wins migration, sprite-skinned Save Editor) and the offline Android WebView APK (`MainActivity`, `SaveStore.java`, edge-to-edge notch inset, Back key, audio focus, SAF export/import).
- **L6:** Shipped the Dressing Room (`wardrobe.js`) reusing `dancer.js` directly—24 outfits, 9 stages, 125 motions, orbit camera.
- **L5-audio:** Generated **406 AAC-LC `.m4a` and H.264 `.mp4` fallback files** (`+173.4 MiB`) for iOS 16.4+ Safari (which lacked Ogg Opus until iOS 18.4 and standalone VP9 WebM until iOS 17.4). Using a 48 kHz movie timescale and AAC priming edit lists kept chart alignment at **0.00 ms** offset (verified by 48 kHz waveform correlation). `build_webview.py` filters these out of the Android APK.

### Stage 4 (Nov 19–25): IL2CPP Recovery, Trick/AR/Master Skill, i18n & iPhone Fixes

- **L8:** Parsed all 29 IL2CPP v24.1 metadata tables (`55` assemblies, `7,617` types, `47,614` methods, `100%` MonoScript match) to verify native gameplay mechanics (`AddTension`, scene transitions) before parking the R&D lane.
- **L5c / L5e / L5f:** Rebuilt prefab-driven Trick fingertip particles (`Ef1011`–`Ef1013`), `DanceARUI` (WebXR floor + MindAR marker), and free-tapping (`連打`) Master Skill bursts.
- **L7:** Localized UI and all **28 story scenes (167 lines)** into Japanese, English, and Traditional Chinese with automated 3-language × 3-viewport clipping audits.
- **L3-iphone:** Fixed hit-burst aspect stretching (from 0.80–3.16× to exact `1.000` via a contained 1080×1920 camera), replaced `100dvh` with JS-driven `--app-height`, and added 28 px status-bar clearance for iOS standalone PWA mode.

### Stage 5 (Nov 30–Dec 3): Performance, Minified CI & Final Acceptance

- **L5-perf & L4-render:** Cut cloth bone matrix work by **30.6%** with identical output, cut DOF from two scene-matrix traversals to one, fixed wide-window desktop render resolution (previously capped on width instead of short side, rendering 918×430 in a 1885×885 window), and preloaded Trick actors.
- **L3-clean30 & L0 Final Gate:** Enabled pinned `esbuild@0.28.2` production minification in CI (**-39.61% raw / -31.04% gzip / -27.80% Brotli** JS), reached **110/110** passing desktop checks and **30/30** immediate force-stop Android durability trials across three APK upgrades, and archived the untouched 1.2.2 base APK in a private GitHub release.

---

## 4. The Hiccups (What Actually Broke)

1. **730,023 `FBXLoader` warnings causing 13-second Android ANRs.** Entering a dance on the Pixel 6a froze the WebView main thread for >13 seconds and triggered Android input timeouts. `web/vendor/three/examples/jsm/loaders/FBXLoader.js` logged a warning *per vertex* whenever it saw `NoMappingInformation`—**730,023 warnings** across eight stage meshes. Treating `NoMappingInformation` as an unmapped layer silenced all 730,023 warnings with identical geometry hashes and dropped cold-start long tasks from >13 s to **~2.2 s**.
2. **Unity linear color space vs. browser sRGB.** Recreated UI prefabs looked washed out in HTML/CSS—the loading screen watermark has sprite alpha ≤ 25/255, nearly invisible in sRGB yet crisp in device footage. Unity renders in linear color space (`m_ActiveColorSpace = 1`), so static UI layers had to be pre-composited in linear space during export.
3. **The swallowed Android save failure.** Spending 750 DP survived an 8-second backgrounding, but an immediate `am force-stop` reverted the balance to 8,000 DP. In the old `app.js`, when `WaltzSaveStore.write()` returned `false`, it threw—and the `catch` block silently swallowed it *and skipped the `localStorage` mirror*, leaving acknowledged writes memory-only. Extracting `save-store.js`, mirroring unconditionally, surfacing errors, and using `savedAt` newest-wins fixed it (`30/30` force-stop passes).
4. **An async fade-in that broke AR (`git bisect`).** Making `openHome()` `async` for `LoadingBlack` caused unawaited callers (`openExhibitionList`) to get overwritten 167 ms later, breaking `verify_ar_flow` and `verify_marker_ar`.
5. **The Service Worker mixed-build bug.** Desktop Chrome suddenly flashed the *iOS 16.4 unsupported browser* popup over an empty title screen. `sw.js` served `index.html` network-first, but served CSS/JS stale-while-revalidate with `ignoreSearch: true`—pairing a new `index.html` with an older cached `exhibition.css` that lacked the rule hiding `#unsupported-ios`. Switching shell/code to **network-first** with one unversioned copy per path killed mixed builds permanently.
6. **IL2CPP's anti-dump `+5`-byte shift.** Standard `Il2CppDumper` crashed on `global-metadata.dat` with `duplicate key -256`. Lane `L8` discovered the header offsets were shifted **5 bytes early** from the `events` table onward; shifting by 5 bytes parsed all 29 tables cleanly.
7. **Cloudflare edge lag & HTTP `200` on `Range` requests.** After green GitHub Actions deploys, the Singapore (`SIN`) PoP occasionally lagged **40–53 minutes** serving updated assets, and Cloudflare Workers static assets returned `200 OK` instead of `206 Partial Content` on `Range` requests for audio/video.

---

## 5. How It Works as a Cloudflare Worker Page

[game.fgowaltz.workers.dev](https://game.fgowaltz.workers.dev) runs **zero server-side JavaScript**. It is an assets-only Cloudflare Worker (`deploy/cloudflare-worker/wrangler.jsonc`):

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

Cloudflare Workers Static Assets allows **20,000 files** and **25 MiB per file** on the free tier. The full game fits right inside those bounds: **2,510 files**, **877.7 MiB** total, with the largest file (`Bnd023.fbx`) at **23.12 MiB** (`Bnd022.fbx` at `21.42 MiB` and `Bnd021.fbx` at `21.34 MiB`).

![Cloudflare Workers CI build pipeline and Service Worker caching plus local 206 range slicing]({{ site.baseurl }}/assets/images/fgo-waltz/worker-sw-flow.svg)

### Build, verify, and deploy in CI

On every push to `main` touching `web/` or the build/deploy scripts, `.github/workflows/deploy-worker.yml` runs four gates:

1. **Build (`node src/build_web_dist.cjs --target worker --optimize`):**
   - Aborts immediately if any file exceeds `25 MiB`.
   - Omits `.br`/`.gz` sidecars (Cloudflare compresses at the edge, and sidecars would count against the file limit).
   - Computes a 12-char SHA-256 hash over every file's path, content, and optimizer version (`esbuild@0.28.2`), stamping `VERSION = "waltz-shell-<hash>"` into `sw.js` and `?v=<hash>` onto `index.html`'s script/CSS/manifest tags.
   - Minifies each `.js` file in place with `esbuild.transformSync` (`target: "es2022"`, `minify: true`, `keepNames: true`, `legalComments: "inline"`)—shrinking JS by **39.61% raw / 31.04% gzip** without bundling or altering ES module paths.
2. **Verify (`node src/verify_web_dist.cjs --target worker`):**
   - Asserts `≤ 20,000` files, every file `≤ 25 MiB`, and exact 1:1 path parity with `web/`.
   - Compares esbuild metafiles between `web/` and `dist/web/` to prove every ES module's `imports` and `exports` are identical.
   - Checks byte-for-byte SHA-256 identity on all `2,433` non-code files, retained `@license` comments, and that only `?v=<hash>` changed in `index.html`.
3. **Deploy (`npx wrangler@4 deploy`):** Wrangler content-hashes every asset and only uploads changed files after the initial push.
4. **Live SHA-1 check:** Curls `app.js`, `shell.js`, `sw.js`, `media-source.js`, `i18n.js`, `update-notice.js`, `style.css`, and `manifest.webmanifest` from `game.fgowaltz.workers.dev` with cache-busting query params and fails the workflow if the live SHA-1 does not match `dist/web/`.

### On-demand PWA caching & client-side `206 Partial Content` slicing

Because you cannot precache 878 MiB on first visit, `web/sw.js` splits caching into two versioned buckets tied to the deployment hash:

- **`waltz-shell-<hash>-shell` (network-first):** Precaches the 8-file shell on install, then serves navigations, JS, and CSS network-first—storing one unversioned copy per path so offline fallback works without ever mixing two builds.
- **`waltz-shell-<hash>-assets` (cache-first, on demand):** Everything under `/assets/**` is cached per quest as you play. Once you play a song, its stage, outfit, motion, chart, and audio are cached locally for offline play. When a new deployment activates, `activate()` deletes old `waltz-shell-<oldhash>-*` caches.

To work around Cloudflare static assets returning `200` instead of `206` on `Range` requests—and to keep offline media seeking smooth—`sw.js` intercepts ranged requests under `/assets/`:

1. Strips `Range` / `If-Range` headers, fetches the full media file once (deduplicating concurrent fetches via an `assetWrites` map), and stores the `200` response in `-assets`.
2. Evicts the alternate codec (`.ogg` ↔ `.m4a`, `.webm` ↔ `.mp4`) so a device never caches both formats.
3. Slices the cached `Blob` with `blob.slice(start, end + 1)` and returns a synthetic **`206 Partial Content`** response with `Accept-Ranges: bytes`, `Content-Range`, and `Content-Length`.

That 30-line helper in `sw.js` gives the game both online seeking on Cloudflare Workers and offline seeking in the installed PWA, with zero server-side code.

---

## What Remains Open

The game is playable from start to finish in desktop browsers, mobile browsers, and the offline Android APK (`110/110` desktop checks, `45/45` quests, `22/22` outfits, `30/30` emulator force-stop trials). What remains unverified is physical-device hardware QA: real-device iPhone Safari and standalone PWA testing, physical Pixel touch/audio latency and thermal/battery behavior, and a few minor Home/Ready/Results visual differences tracked in `docs/fidelity.md`.
