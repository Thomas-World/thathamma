# Thathamma · തത്തമ്മ

A small emerald-green Kerala parrot that lives on your Windows desktop, flies over every 15–60 minutes
and says a short, affectionate **Malayalam** reminder (water, eyes, stretching, chai, call home, sleep …) –
as text in a speech bubble and, if a Malayalam voice is installed, aloud.

Electron · React · TypeScript · electron-builder · GitHub Actions. Everything runs locally; there is no
network code, no analytics and no cloud voice.

---

## 1. Get the installer (Windows 11)

The installer is built in the cloud on a real Windows runner.

1. Create an empty GitHub repository and push this folder to the `main` branch.
2. Open **Actions → "Build Windows installer"**. When the run is green, download the artifact
   **Thathamma-Windows-Installer** (contains `Thathamma-Setup-1.1.0.exe`).
   *Or* tag a release (`git tag v1.0.0 && git push --tags`) – the `.exe` is then attached to the GitHub Release.
3. Run the `.exe`, choose the install folder, finish. Thathamma starts and appears in the bottom-right corner.

**SmartScreen:** an unsigned installer shows "Windows protected your PC" → *More info → Run anyway*.
To remove the warning, add the repository secrets `WIN_CSC_LINK` (base64 / URL of your code-signing
certificate) and `WIN_CSC_KEY_PASSWORD`; the workflow passes them to electron-builder. No certificate is
stored in the code.

### Build locally instead
```bash
npm install
npm run typecheck && npm test
npm run dist          # → release/Thathamma-Setup-1.1.0.exe   (run on Windows)
npm start             # run from source without installing
```

## 2. Using Thathamma

| What | How |
|---|---|
| Move the parrot | Drag it anywhere (also to another monitor). The position is remembered. |
| Answer a visit | **ശരി തത്തമ്മേ** → hearts, she flies home, next visit after the normal interval. **5 minute കൂടി** → she flies home and returns with the *same* reminder exactly 5 minutes later. |
| Quick menu | Right-click the parrot, or use the tray icon (settings, show/hide, interval, today's visits, pause, mute, quit). |
| Settings | Tray icon click / "Open Thathamma settings". Closing the window does **not** quit the app. |
| Quit | Tray menu → *Quit Thathamma*. |

Settings: interval 15/30/45/60 min (default 30; changing it restarts the countdown from that moment),
pause/resume, *Visit now*, voice + volume + mute, reduced motion, sound effects, start with Windows,
your name and the names she calls you (default: തോമച്ചാ, ചേട്ടാ, പൊന്നേ, തങ്കപ്പാ – edit them in *Personal*).
Data lives in `%APPDATA%\Thathamma\` (`settings.json`, `visits.json`).

## 3. Malayalam voice

Thathamma only uses **local, Malayalam (`ml-*`) voices** installed in Windows. If none is found, the settings
window says so; the full Malayalam text is still shown and she never falls back to an English voice.
Install one via *Settings → Time & language → Speech → Manage voices / Add voices* (look for Malayalam),
then restart Thathamma. Availability depends on your Windows edition/language packs.

## 4. Performance & "desktop freezes" notes (v1.1.0)

Version 1.1.0 fixes a bug where the whole Windows desktop stopped accepting mouse clicks for 1–2 minutes
while Thathamma / a reminder was active.

* **No full-screen overlay any more.** While she sits on your desktop the overlay window is only ≈172×228 px.
  During a visit it is work-area-sized *only while she flies* (and then 100 % click-through), and while she
  talks it shrinks to a box around the parrot and the speech bubble. Click-through is decided by the main
  process (it checks the cursor against the parrot/bubble rectangles ~20×/s), not by `mouseenter`/`mouseleave`
  events that could get lost. `setIgnoreMouseEvents(..., { forward: true })` is no longer used (on Windows it
  installs a global mouse hook).
* **Hardware acceleration is off by default on Windows** (`app.disableHardwareAcceleration()`), which avoids
  Desktop Window Manager stalls with transparent frameless windows. To re-enable it for testing:
  start with `THATHAMMA_ENABLE_GPU=1` or the `--enable-gpu` argument.
* **Speech never blocks.** The OS voice list and every utterance are behind a 2-second timeout
  (`TTS_TIMEOUT_MS` in `src/renderer/shared/tts.ts`); speech is cancelled when a reminder is dismissed.
* **Optional:** *Settings → Companion → Only show the parrot during visits* hides the overlay window completely
  between reminders.
* Only one instance can run (`requestSingleInstanceLock`); a second launch just opens the settings window.

## 5. Troubleshooting

* **No parrot visible** – check the tray (click `^` for hidden icons) → *Show parrot* / *Restore default position*.
* **Parrot is on a monitor that's gone** – it is moved to the nearest visible spot automatically; or use *Restore default position*.
* **Visits don't appear while gaming / presenting** – by design: with a fullscreen app, presentation mode, locked
  screen or screensaver the visit is postponed and retried every 2 minutes.
* **No sound** – check *Mute*, volume, the Windows volume mixer and the voice status in settings.
* **Antivirus warns** – the installer is unsigned; sign it (see above) or allow it.
* **Reset everything** – quit, delete `%APPDATA%\Thathamma\`, start again.

## 6. Architecture

```
src/main      Electron main process
  scheduler.ts      the single 1 s tick; wall-clock due time; sleep/clock-change safe (unit-tested)
  visits.ts         daily counter, local-midnight rollover (unit-tested)
  messagePicker.ts  no repeats, balanced categories, rotating greetings (unit-tested)
  windows.ts        tiny transparent overlay window (rest / fly / talk modes), main-process click-through
                    hit-test, watchdogs, drag across monitors, settings window
  geometry.ts       pure window-geometry helpers (unit-tested)
  tray.ts           tray icon + menu          fullscreen.ts  Windows "do not disturb" check
  store.ts          atomic JSON persistence   index.ts       orchestration + IPC
src/preload   contextBridge API (sandboxed, contextIsolation on)
src/renderer  mascot/ (flight, bubble, drag)  settings/ (React UI)  shared/ (SVG parrot, TTS, chirps)
src/shared    types, IPC channel names, the Malayalam message collection (edit messages here)
```
Idle cost: no JS animation loop – idle movement is CSS only; `requestAnimationFrame` runs only during a flight.

## 7. Verification status

v1.0.0 was verified automatically in the Linux dev container (Xvfb): typecheck, 11 unit tests, production build,
packaged-app start from `app.asar`, a full visit (flight → Malayalam bubble → counter +1 → snooze scheduled for
exactly 300 s → return), interval change/pause/resume/hide, persistence of the visit count across restarts.

**Must be checked once on Windows 11 after installing** (cannot be proven in a Linux container):
transparent window and always-on-top over other windows; dragging, multi-monitor/DPI behaviour; tray icon and menu;
Malayalam voice + beak sync; launch-at-startup; fullscreen detection; sleep/wake and clock-change behaviour in real life;
installer + uninstaller. The CI job additionally starts the unpacked `.exe` on a Windows runner and checks it stays alive.

**v1.1.0 (freeze fix):** typecheck, 17 unit tests (incl. geometry / hit-test) and the production build pass. The
click-through and flight behaviour itself could not be exercised on a real Windows 11 desktop – please check:
the parrot at rest (≈172×228 px box only), a full visit (flight → bubble → both buttons → flight home) while
clicking on other apps around the bubble, dragging (also across monitors with different scaling), and the new
*Only show the parrot during visits* option.
