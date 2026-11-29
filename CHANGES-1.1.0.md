# Thathamma 1.1.0 – desktop-freeze fix

## Root causes found in 1.0.0
1. `src/main/windows.ts`: the overlay was ONE transparent, always-on-top window covering the whole work
   area, kept click-through only by the renderer's `mouseenter`/`mouseleave` events plus
   `setIgnoreMouseEvents(true, { forward: true })`. When the bubble was removed under the cursor (button
   click) `mouseleave` never fired → the window stayed in "capture clicks" mode over the entire desktop.
   Same after abort / renderer reload (renderer state reset, window state did not).
   `forward: true` additionally installs a global low-level mouse hook on Windows, which turns any stall of
   the main process into a system-wide mouse stall.
2. GPU-composited frameless transparent window on Windows 11 (DWM) + always-on-top + occlusion tracking.
3. `speechSynthesis` voice enumeration / `cancel()` / `speak()` ran without a start timeout; the first
   `getVoices()` call enumerates SAPI voices in the browser process.
4. No way to have the overlay hidden between reminders; single-instance lock was there but registered late.

## Changed files
| File | What |
|---|---|
| `src/main/index.ts` | single-instance lock first; `disableHardwareAcceleration()` (opt-in via `THATHAMMA_ENABLE_GPU=1` / `--enable-gpu`); `CalculateNativeWinOcclusion` off; visit lifecycle (`beginVisit` / `endVisit` / `abortVisit`); overlay-only IPC guard |
| `src/main/windows.ts` | new `MascotOverlay`: rest / fly / talk window modes, main-process cursor hit-test, no `forward:true`, watchdogs, `hide()` handling, `thickFrame:false`, `backgroundColor:'#00000000'` |
| `src/main/geometry.ts` | NEW – pure geometry helpers (unit-tested) |
| `src/main/settingsSchema.ts`, `src/shared/types.ts`, `src/shared/ipc.ts` | new setting `hideBetweenVisits`, `Layout.view/mode`, new IPC channels (old `setIgnoreMouse` / `parrotMoved` removed) |
| `src/preload/index.ts` | new API: `setVisitView`, `onViewPrepare`, `viewPrepared` |
| `src/renderer/mascot/App.tsx`, `mascot.css` | "world" shifted into the small window; talk/fly reporting; no hover-based click-through |
| `src/renderer/shared/tts.ts` | non-blocking TTS: 2 s timeouts, try/catch everywhere, safe cancel, `speakSafe()` |
| `src/renderer/settings/App.tsx` | async voice list, `hideBetweenVisits` toggle, `try/finally` in "Test voice" |
| `src/main/__tests__/core.test.ts` | +6 tests (17 total) |
| `README.md`, `package.json` | 1.1.0 notes |
