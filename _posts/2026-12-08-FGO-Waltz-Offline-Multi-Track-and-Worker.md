---
layout: post
title: "Rebuilding FGO Waltz Offline: Multi-Track Design, Hiccups, and Deploying an 878 MiB Game on Cloudflare Workers"
date: 2026-12-08 08:00:00 +0000
slug: "FGO-Waltz-Offline-Multi-Track-and-Worker"
tags: [Game Preservation, Reverse Engineering, Cloudflare Workers, PWA, Multi-Agent, Three.js]
---

*Fate/Grand Order Waltz in the MOONLIGHT/LOSTROOM* shut down in July 2021. Even if you still have the last Android APK (`1.2.2`), it will not start on modern Android, and all three official servers are gone at DNS level.

Over roughly a month (513 commits on `main`, plus an earlier week of native APK experiments), I rebuilt the full game—23 songs, 45 quests, 46 charts, 28 voiced story scenes, 22 outfits, 8 dance stages, Exhibition, AR, and a new Dressing Room—in vanilla JavaScript and Three.js, backed by the recovered game assets. It now runs both as an offline Android WebView APK and as a static browser game on Cloudflare Workers at [game.fgowaltz.workers.dev](https://game.fgowaltz.workers.dev) (with a standalone 3D model viewer at [model.fgowaltz.workers.dev](https://model.fgowaltz.workers.dev)). The source lives in [byronwai/fgo-waltz-offline](https://github.com/byronwai/fgo-waltz-offline) (kept private because it tracks the recovered game assets).

This post covers three things:

1. Why the repository is split into multiple parallel tracks ("lanes") instead of one linear branch.
2. The stage-by-stage progress and the real hiccups that forced course corrections along the way.
3. How an ~878 MiB rhythm game with 2,510 files runs as an assets-only Cloudflare Worker page with offline PWA support.

## TL;DR

- **The pivot:** Patching the original Unity 2018.4 APK hit a wall—ARM-on-x86 emulators all crashed with `SIGSEGV`, and a real Pixel 6a aborted 90 ms after launch with `ErrorCode = 2` even on the unpatched APK. Once all 142 Addressables bundles were recovered, rebuilding the client in JS + WebGL became the cleaner path.
- **Multi-track design (`L0`–`L8`):** Multiple deliverables (Web, Android, 3D Model Kit, Save System, Dressing Room, i18n, Fidelity QA) were built concurrently by multiple AI coding agents. To keep them from clobbering each other, each lane got its own git worktree, localhost port, file-ownership list, and explicit cross-lane contracts, with a single integrator (`L0`) merging into `main`.
- **Worker page:** `game.fgowaltz.workers.dev` is a zero-code Cloudflare Workers Static Assets deployment (`2,510` files, largest file `23.12 MiB`—just under the `25 MiB` cap). A custom build script hashes every file, minifies JS with pinned `esbuild@0.28.2`, verifies module contracts, and lets a network-first Service Worker cache game assets on demand per quest—and even synthesize `206 Partial Content` byte ranges locally for audio seeking.

---

## 1. Why the Multi-Track ("Lane") Design?

If you open the repository's branch list or `docs/lanes/`, you will see branches named `lane/L1-saves`, `lane/L2-android`, `lane/L3-web`, `lane/L4-model-kit`, `lane/L5d-ready`, `lane/L6-wardrobe`, `lane/L7-i18n`, `lane/L8-il2cpp`, and an integrator log in `docs/lanes/L0.md`.

That layout was not accidental. It solved two problems at once: **divergent product goals sharing one asset tree**, and **multiple AI coding agents working in parallel**.

### One asset tree, eight tracks

Once the game's assets were recovered into `web/assets/`, the project actually had five separate user goals plus three supporting engineering tracks:

| Track | Role | Scope |
|---|---|---|
| **L0** | Integrator & QA | Baseline, merge gate, full Playwright verifier suite, release checklist, CI deploys |
| **L1** | Save System | Schema v2, `save-store.js`, Android `SaveStore.java`, in-game save editor & migration |
| **L2** | Android Offline App | Offline WebView APK (`build_webview.py`), immersive mode, Back key, audio focus, SAF |
| **L3** | Web Online & Worker | `shell.js`, fullscreen, PWA manifest, `sw.js`, `build_web_dist.cjs`, Cloudflare Workers |
| **L4** | 3D Asset Export Kit | Headless Blender/Unity pipeline exporting 22 `.glb`/`.vrm` outfits, 125 `.vrma` motions, stages |
| **L5** | Gameplay Fidelity | Split into `L5a` (coverage), `L5b` (timing), `L5c` (Trick VFX), `L5d` (original UI), `L5e` (AR), `L5f` (Master Skill) |
| **L6** | Dressing Room | Turntable viewer for 24 outfits (Mash, Saber, Masters), 9 stages, and 125 motions |
| **L7** | Localization (i18n) | Japanese (original), English, and Traditional Chinese across UI and all 28 story scenes |
| **L8** | IL2CPP Recovery (R&D) | Metadata table parser for `global-metadata.dat` to verify original game rules (later parked) |

### Why strict isolation was required

Running multiple LLM sessions (Codex / GPT-6.1 Sol, GLM instances, etc.) against one repository fails fast if everyone edits `web/app.js` on `main`. Early on, two things went wrong immediately: an agent ran `git switch` in the shared working directory and moved another agent's uncommitted files onto the wrong branch, and another session lost an entire run because its sandbox lacked permission to run `node` and `python`.

To make parallel work safe, `docs/LLM-DEVELOPMENT-GUIDE.md` locked down six rules:

1. **One git worktree per lane:** Every lane runs in its own folder under `D:\FGO-Waltz\lanes\<lane>` on its own `lane/<id>-<slug>` branch. Heavy git-ignored local data (`inputs/`, `work/recovered-assets/`, `tools/`) stays in the root directory and is read-only.
2. **Strict file ownership:** Each lane owns its own modules and tests. For shared hot files (`web/app.js`, `web/home.js`, `web/index.html`), lanes may only add minimal hook lines; all real logic lives in files they own.
3. **Explicit cross-lane contracts:** Lanes only depend on four versioned interfaces:
   - **C1 (`L1 → L2, L6`):** `docs/save-format.md` (schema v2, `window.WaltzSaveStore`, reserved `wardrobe` field).
   - **C2 (`L3 → L2, all`):** `window.WaltzShell` (`enterFullscreen`, `exitFullscreen`, `isEmbedded`).
   - **C3 (`L4 → L6`):** `skeleton-map.json` mapping shared humanoid core bones vs. hair/cloth/face bones.
   - **C4 (`L6 → L1`):** shape of the `wardrobe` save object.
4. **Per-lane ports & exclusive device lock:** Each lane gets a dedicated local server port (`L0` on `8769`/`8779`, `L1` `8771`, `L2` `8772`, `L3` `8773`, `L4` `8774`, `L5` `8775`–`8780`, `L6` `8776`) via `WALTZ_TEST_ORIGIN`. The physical Pixel 6a is guarded by a `work/DEVICE.lock` file and tested with a separate `.qa` package so the real install's saves are never wiped.
5. **Single integrator (`L0`):** Only `L0` merges to `main` and pushes to `origin`. Every lane writes a status file (`Done / Evidence / Next / Blocked / Ready to merge`), and every claim must point to a run directory under `evidence/runs/`.
6. **Original UI first:** No invented HTML styling. Even brand-new features (save editor, dressing room, update notice, iOS 16.4 warning) must reuse the recovered game window frames, sprites, and fonts.

```text
Phase 0 (serial)    L0 baseline: git worktrees, WALTZ_TEST_ORIGIN, 56/62 verifier baseline
                                        │
Phase 1 (parallel)  ┌───────────────────┼───────────────────┬───────────────────┐
                    L1 Save System      L4 3D Model Kit     L3 Web / Worker     L2a Android Shell
                    (Contract C1)       (Contract C3)       (Contract C2)       (immersive, Back)
                          │                   │
Phase 2 (parallel)  L2b Android Saves   L6 Dressing Room    L5a–f Fidelity/UI   L7 i18n / L8 IL2CPP
                                        │
Phase 3 (serial)    L0 integration: 110/110 suite, Android durability, esbuild CI deploy
```

Assigning lanes by agent capability also mattered: `L0`, `L1`, and `L2` needed local execution, ADB, and careful edits to hot code, while `L3`, `L4`, `L6`, and `L5-d` were mostly new modules with low merge conflict risk.

---

## 2. Stage-to-Stage Progress

The repository history breaks down cleanly into six stages from early November to early December 2026.

### Stage 0 (Nov 3–7): The Native Unity APK Dead End

The project originally tried to revive the pristine `com.aniplex.fgowaltz` 1.2.2 APK by patching its `global-metadata.dat` string literals (`dress-status.fate-go.jp` and `dress-asset.fate-go.jp`) and Addressables JSONs to point at a local Python stub server.

That hit two walls:
- Every ARM-on-x86 emulator tested (Android 11/12/14 SDK emulators, BlueStacks 5) crashed deterministically with `SIGSEGV` inside `libunity.so` before making a single network request.
- On real ARM hardware (a Pixel 6a on Android 14, and later Android 16), even the **completely unpatched, originally signed APK** aborted ~90 ms after the Unity banner with `E error : ErrorCode = 2` inside its protected native layer. Ten hypotheses were systematically eliminated (root, signature, locale, date, network, graphics driver, permissions).

Meanwhile, all **142 remote Addressables bundles** had been recovered and passed offline CRC checks. Rather than fighting an opaque NDK r16b anti-tamper check on modern Android forever, the project pivoted: extract the meshes, animations, camera tracks, charts, audio, story scripts, and UI prefabs, and rebuild the entire game in browser JavaScript + Three.js (`web/`), then wrap `web/` in a thin offline Android WebView APK.

### Stage 1 (Nov 8): Baseline & Test Harness

With the initial prototype already able to render stages, outfits, and basic menus, `L0` initialized the git repository (`f7fe96c`), enforced LF line endings to stop Windows CRLF churn, updated all 52 Playwright verifiers to read `WALTZ_TEST_ORIGIN`, and built `src/run_verifiers.cjs`.

The Day 1 baseline ran **56/62 passing**—establishing 5 deterministic pre-existing failures and 1 timeout as known baseline debt rather than regressions.

### Stage 2 (Nov 8–12): Web Shell, 3D Model Kit, Footage Parity & Quest Sweep

- **L3 (Web & Workers):** Merged `shell.js` (fullscreen, wake lock, 9:16 letterboxing), PWA manifest, `sw.js`, and `build_web_dist.cjs`. Deployed the first public Cloudflare Workers (`game.fgowaltz.workers.dev` and `model.fgowaltz.workers.dev`) on Nov 10.
- **L4 (3D Model Kit):** Exported all 22 outfits to `.glb` and `.vrm` (with MToon materials, blend shapes, and spring bones), 125 motions to `.vrma`, and stages to `.glb`, plus a browser viewer.
- **L5-d (Original UI):** Indexed a 1 h 50 min Android playthrough video frame-by-frame into `docs/footage-index.md` and `docs/ui-parity.md` (27 screens). Rebuilt the UI using recovered fonts (`FOT-Skip Std B/M`, `TsukuMin Pro H` subsets), `LoadingWithLyrics`, `LoadingBlack`, the Ready screen HUD, Results staging, and Exhibition windows.
- **L5-a (Coverage):** Fixed the 5 baseline verifier failures and ran `verify_quest_sweep.cjs` across all **45 quests / 89 chart modes** plus all **22 outfits**, asserting stage load, audio binding, note spawn, judged Unison tap, and clean quit with zero page errors.

### Stage 3 (Nov 13–18): Durable Saves, Offline Android, Dressing Room & iOS Media

- **L1 (Saves):** Extracted `web/save-store.js`, added schema v2 with timestamp-based newest-wins migration, surfaced storage failures instead of swallowing them, and built a sprite-skinned in-game Save Data editor (export/import/edit/backup).
- **L2 (Android):** Built the offline WebView shell (`MainActivity.java`, `WebAssets.java`, `SaveStore.java`) with immersive fullscreen, hardware Back mapping, audio focus, background pause, WebView 105+ gating, and Storage Access Framework (SAF) save import/export.
- **L6 (Dressing Room):** Added the `衣装室` viewer reusing `dancer.js` directly—all 24 outfits (including both Masters), 9 stages, and 125 motions with camera orbit.
- **L5-audio (iOS Compatibility):** iOS 16.4 Safari does not support Ogg Opus (added in iOS 18.4) or standalone VP9 WebM (added in iOS 17.4). Generated **406 AAC-LC `.m4a` and H.264 `.mp4` fallback files** (+173.4 MiB) with 48 kHz movie timescales and edit lists so chart timing stays locked to **0.00 ms** offset against the original Ogg files. `build_webview.py` strips these fallbacks out of the Android APK so Android stays at ~646 MB.

### Stage 4 (Nov 19–25): IL2CPP Recovery, Trick/AR/Master Skill, i18n & iPhone Fixes

- **L8 (IL2CPP):** Reconstructed all 29 IL2CPP v24.1 metadata tables (55 assemblies, 7,617 types, 47,614 methods, 100% MonoScript match) to verify native gameplay mechanics like `AddTension` and scene flow before parking the R&D lane.
- **L5-c / L5-e / L5-f:** Rebuilt Trick fingertip particle effects (`Ef1011`–`Ef1013`), `DanceARUI` (WebXR floor detection + MindAR printed marker), and free-tapping (`連打`) Master Skill bursts.
- **L7 (i18n):** Translated UI and all **28 story scenes (167 lines)** into English and Traditional Chinese alongside the original Japanese, with a settled Fate/FGO glossary and automated layout/clipping audits across three languages × three viewport sizes.
- **L3-iphone:** Fixed hit-burst projection aspect ratio (previously stretched 0.80–3.16×, now exact 1.000 via a contained 1080×1920 camera), replaced `100dvh` with JS-driven `--app-height`, and added 28 px status-bar clearance for iOS standalone PWA mode.

### Stage 5 (Nov 30–Dec 3): Performance, Minified CI & Final Acceptance

- **L5-perf:** Cut cloth bone matrix work by **30.6%** with identical output, reduced depth-of-field from two scene-matrix traversals to one, and fixed desktop render resolution scaling (previously capped on window width instead of the short side, rendering 918×430 in a 1885×885 window).
- **L3-clean30:** Enabled pinned `esbuild@0.28.2` production minification in CI, shrinking shipped JS by **39.61% raw / 31.04% gzip / 27.80% Brotli** while verifying every module export/import contract and keeping all 2,433 non-code files byte-identical.
- **L0 Final Gate:** The broad desktop Playwright suite reached **110/110 passing**; the offline API 34 Android emulator passed **30/30 immediate force-stop save trials** across three APK upgrades; and the original untouched 1.2.2 APK was archived in a private GitHub release.

---

## 3. The Hiccups (What Actually Broke)

Most of the interesting engineering happened when something broke in an unexpected way:

1. **730,023 `FBXLoader` warnings causing 13-second Android ANRs.** Entering a dance on the Pixel 6a froze the WebView main thread for over 13 seconds and triggered Android input timeouts. The culprit was `web/vendor/three/examples/jsm/loaders/FBXLoader.js`: the recovered stage FBX files carried a `NoMappingInformation` marker, and `FBXLoader` logged a console warning *for every single vertex*—730,023 warnings across eight stages. Treating `NoMappingInformation` as an unmapped layer silenced all 730,023 warnings while keeping geometry hashes identical, dropping the longest cold-start task from >13 s to **~2.2 s**.
2. **Unity linear color space vs. browser sRGB.** When recreating the loading screen from the original Unity prefabs, semi-transparent UI layers looked completely washed out in the browser (the loading watermark has sprite alpha ≤ 25/255, yet is clearly visible in device footage). Unity renders in **linear color space** (`m_ActiveColorSpace = 1`), whereas HTML/CSS blends in sRGB. Pre-compositing static layers in linear space during export fixed the mismatch.
3. **The swallowed Android save failure.** Early Pixel tests showed a weird bug: spending 750 DP survived an 8-second backgrounding, but an *immediate* `am force-stop` reverted the balance to 8,000 DP. In the old `app.js`, when `WaltzSaveStore.write()` returned `false`, it threw an exception—and the `catch` block silently swallowed it *and skipped the `localStorage` mirror*, leaving acknowledged UI changes memory-only. Extracting `save-store.js`, mirroring unconditionally, surfacing write failures, and switching migration to `savedAt` newest-wins fixed it (30/30 force-stop passes).
4. **An async fade-in that broke AR.** `git bisect` traced a sudden failure in `verify_ar_flow` and `verify_marker_ar` to the `LoadingBlack` merge: `openHome()` had become `async`, but `openExhibitionList()` did not `await` it, so `openHome()` finished 167 ms later and overwrote the Exhibition screen.
5. **The Service Worker mixed-build bug.** After a deploy, desktop Chrome suddenly displayed the *iOS 16.4 unsupported browser* popup over an empty title screen. Why? `web/sw.js` fetched `index.html` network-first, but served CSS and JS stale-while-revalidate with `ignoreSearch: true`. That paired the new `index.html` (which contained the `#unsupported-ios` markup) with an *old cached* `exhibition.css` that lacked the rule hiding it. Switching shell/code to **network-first** and storing only one unversioned copy per path killed mixed-build states permanently.
6. **IL2CPP's anti-dump +5-byte shift.** Standard `Il2CppDumper` crashed on `global-metadata.dat` with `duplicate key -256`. Lane `L8` found why: the game's metadata header had an anti-dump **+5-byte offset shift** from the `events` table onward. Accounting for those 5 bytes parsed all 29 tables with zero errors.
7. **Cloudflare edge lag & HTTP `200` on `Range` requests.** Two quirks showed up on live Workers deploys:
   - After a green GitHub Actions deploy, the Singapore (`SIN`) edge PoP sometimes took **40–53 minutes** to stop serving old files and 404s for newly added AR files.
   - Cloudflare Workers static assets returned `200 OK` (the entire file) instead of `206 Partial Content` for `Range` requests on `.ogg`/`.m4a` audio—which breaks smooth seeking unless handled client-side.

---

## 4. How It Works as a Cloudflare Worker Page

The browser version at [game.fgowaltz.workers.dev](https://game.fgowaltz.workers.dev) is **not** a traditional server-side Worker. There is no server-side JavaScript at all.

### Assets-only Worker config

`deploy/cloudflare-worker/wrangler.jsonc` is just 17 lines:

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

Cloudflare Workers Static Assets gives each free Worker version **20,000 files** and a **25 MiB per-file limit**. The full game tree in `web/` currently sits at:

- **2,510 files** (well under 20,000)
- **877.7 MiB** total (including both Ogg/WebM and the 406 iOS AAC/H.264 fallbacks)
- **Largest file:** `Bnd023.fbx` at **23.12 MiB** (with `Bnd022.fbx` at `21.42 MiB` and `Bnd021.fbx` at `21.34 MiB`—all safely under 25 MiB)

The companion 3D model gallery at [model.fgowaltz.workers.dev](https://model.fgowaltz.workers.dev) uses the exact same assets-only pattern (`444` files, `~718 MiB`, assembled by `src/build_model_site.cjs`).

### Build, minify, and verify before upload

Because `web/` has no bundler (it runs directly with `node src/serve_web.cjs` locally using native ES modules and an import map for Three.js), `src/build_web_dist.cjs --target worker --optimize` turns `web/` into `dist/web/` in one pass:

1. **Hard 25 MiB guard:** Refuses to build if any file exceeds 25 MiB.
2. **No `.br`/`.gz` sidecars:** For generic static hosts (`--target static`), the script generates Brotli-11 and Gzip-9 sidecars. For `--target worker`, it skips them because Cloudflare compresses at the edge and sidecars would double the file count.
3. **Deterministic deployment hash:** Computes a 12-character SHA-256 hash over every file's relative path, contents, and optimizer version (`esbuild@0.28.2`). It stamps that hash into `sw.js` (`const VERSION = "waltz-shell-<hash>"`) and appends `?v=<hash>` to `index.html`'s script, stylesheet, and manifest links.
4. **Per-file ES module minification:** Runs `esbuild.transformSync` on each `.js` file with `target: "es2022"`, `minify: true`, `keepNames: true` (so Three.js and diagnostics keep constructor names), and `legalComments: "inline"`, without bundling—preserving exact module URLs and dynamic imports.

Before Wrangler is allowed to deploy, `src/verify_web_dist.cjs --target worker` enforces five invariants:
- Output file count ≤ 20,000 and every file ≤ 25 MiB.
- Exact 1:1 path parity with `web/` (rejecting stray sidecars or extra files).
- Identical ES module `imports` and `exports` between `web/` and `dist/web/` (checked via esbuild's metafile).
- Byte-for-byte SHA-256 identity on all 2,433 non-code assets, plus retained `@license` headers.
- Only `?v=<hash>` query strings changed in `index.html`.

On every push to `main` touching `web/` or the build/deploy scripts, `.github/workflows/deploy-worker.yml` installs pinned `esbuild@0.28.2`, builds and verifies `dist/web`, runs `wrangler@4 deploy` (which content-hashes every asset and only uploads diffs after the initial deploy), and then curls the live Worker URLs to confirm their SHA-1 digests match `dist/web/`.

### How `web/sw.js` handles an 878 MiB PWA (and local `206` seeking)

You cannot precache 878 MiB on first visit. Instead, `web/sw.js` splits caching into two buckets tied to the deployment hash:

- **Shell & code (`waltz-shell-<hash>-shell`):** Pre-caches the tiny 8-file shell on install, then serves all page navigations, JS, and CSS **network-first** (falling back to cache only when offline, and keeping one unversioned copy per path so old and new builds never mix).
- **Game assets (`waltz-shell-<hash>-assets`):** Everything under `/assets/**` is **cache-first, filled on demand per quest**. Play a song once and its stage, outfit, motion, chart, and audio are cached locally for offline play. When a new deployment activates, `activate` deletes old `waltz-shell-<oldhash>-*` caches.

To work around Cloudflare static assets returning `200` instead of `206` on `Range` requests—and to keep offline media seeking working—`sw.js` intercepts ranged requests under `/assets/`:

1. It strips the `Range` header, fetches the full media file once (deduplicating concurrent requests via an `assetWrites` map), and caches the `200` response.
2. If the browser switches formats (or requests `.m4a` vs `.ogg`), it evicts the alternate codec from the cache so a device never stores both.
3. It slices the cached `Blob` (`blob.slice(start, end + 1)`) and returns a synthetic **`206 Partial Content`** response with `Accept-Ranges: bytes`, `Content-Range`, and `Content-Length`.

That one 30-line helper in `sw.js` solves both online seeking on Cloudflare Workers and offline seeking in the installed PWA—with zero server-side code.

---

## What Is Still Open

The game is playable start-to-finish in desktop browsers, mobile browsers, and the offline Android APK, with 110/110 automated desktop checks and 30/30 emulator force-stop durability trials passing. What remains unverified is mostly physical-device hardware QA: real-device iPhone Safari playback and standalone PWA testing, physical Pixel touch/audio latency and thermal/battery behavior, and a handful of minor Home/Ready/Results visual differences tracked in `docs/fidelity.md`.
