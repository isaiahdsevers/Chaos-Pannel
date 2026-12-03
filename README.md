# PC Chaos Panel

A giant neon control center packed with ridiculous (and genuinely working) controls for Windows 10/11.

## Quick start

Requirements: Windows 10/11 x64 and Node.js 18+ (tested with Node 26). No Visual Studio or .NET SDK is
needed: the native helper is compiled with the C# compiler that ships with Windows.

```powershell
npm install
npm start
```

`npm install` also compiles the native helper (`native/bin/ChaosHelper.exe`) and renders the app icon.

### Build a standalone .exe

```powershell
npm run package
```

This produces `dist\PC Chaos Panel\PC Chaos Panel.exe`, a self-contained folder you can copy anywhere and
run with a double-click. Nothing needs to be installed. Close the app first (including its tray icon), because a
running copy locks its own files. The packager detects that and stops without changing anything.

To run a second, isolated instance (for example while testing), set `PCCHAOS_PROFILE` to a spare folder.

### Install troubleshooting (npm 11 / Node 26)

npm 11 blocks dependency install scripts by default, and `package.json` already approves Electron's.
If `npm start` says *"Electron failed to install correctly"*, unpack the Electron runtime yourself:

```powershell
npm install-scripts approve electron
Expand-Archive "$env:LOCALAPPDATA\electron\Cache\*\electron-v33.2.1-win32-x64.zip" node_modules\electron\dist -Force
Set-Content node_modules\electron\path.txt electron.exe -NoNewline
```

If the zip isn't cached yet, download `electron-v33.2.1-win32-x64.zip` from the Electron GitHub
releases page first.

## What's inside

| Section | Highlights | Kind |
|---|---|---|
| **Dashboard** | Live active-effects chips (click ✕ to stop any one), quick mischief buttons, vitals, activity log | – |
| **Time Machine** | Simulated clock at 1x/2x/5x/10x/50x/100x/1000x, reverse, freeze, date picker, history jumps, desktop HUD, reset | Simulated (app only) |
| | Change the *actual* Windows date/time to any date Windows can store (years 1601–9999), with confirmation, an admin (UAC) prompt and one-click restore | Real · admin |
| **Turbo Boost** | Speed check with a score and one-click fixes; **One-click Turbo** (High performance power plan + animations off + Game Mode) with **Undo Turbo**; power plans (incl. creating High / Ultimate Performance); temp-file cleaner (only `%TEMP%` files older than 24 h, links never followed); Storage Sense / Disk Cleanup; startup-app on/off switches (same mechanism as Task Manager); per-animation switches; resource-hog list with End task | Real |
| **Desktop Controls** | Display rotation (0/90/180/270, auto-reverts after 15 s unless kept) | Real |
| | Full-screen invert, 13 color filters, strength, hue spinner (Windows Magnification API) | Real |
| | Earthquake shake, dramatic zoom, seasick sway | Real |
| | 15 click-through screen effects: confetti, snow, code rain, fireworks, googly eyes, bugs, cracked screen… | Overlay |
| **Funny Controls** | 18-sound synth soundboard + Windows sound roulette, fake errors (incl. custom), real toast notifications, fake loading screens, status machine, fake temperature gauge, % generator, absurd stats, theme roulette, Windows light/dark & transparency flips | Fake / Real |
| **System Controls** | Master volume + mute, brightness (when the display supports it), launchers (Settings, Task Manager, Explorer…), live CPU/RAM, system information | Real |
| **Chaos Mode** | Intensity 1–10, pick-your-ingredients, auto-stop timer, live feed | Mixed |
| **Safety Center** | Every current change with its own Restore button, plus "Restore everything" | – |

## Safety design

- **Emergency stop** in three places: the red header button, the tray icon menu, and the global
  hotkey **Ctrl+Shift+F12**, which works even when the panel isn't focused.
- Nothing starts automatically at launch.
- Admin rights are only requested when changing the real Windows clock or an all-users startup entry.
- Turbo Boost tweaks are meant to stick, so Emergency Stop and closing the app leave them alone. The
  original settings are saved, and **Undo Turbo** (or the Safety Center) restores them at any time.
- Temp cleaning permanently deletes files, so it always shows the size and asks first. End task refuses
  critical Windows processes and warns about unsaved work.
- Display rotation is applied dynamically and never saved to the registry, so a reboot resets it.
  It also reverts after 15 s unless you confirm.
- Closing the panel undoes rotation, colors, motion, overlays and theme changes. If the Windows
  clock is still shifted, it asks whether to restore it.
- If the panel crashes, the helper process notices its connection close, undoes its changes and exits.
  The original values are also saved to `%APPDATA%\PC Chaos Panel\safety.json`, and any leftovers show
  up in the Safety Center on the next launch.
- Never touches personal files, never disables security features, never hides itself, and closes
  like any normal window.

## Project layout

```
src/           Electron main process (windows, IPC, safety record, elevation, helper bridge)
renderer/      Main UI (plain HTML/CSS/JS, no build step) - js/sections/* holds one file per screen
overlay/       Transparent click-through effects layer
popups/        Fake error dialog, fake loading screen, neon notification
native/        ChaosHelper.cs - Magnification API, display rotation, Core Audio, WMI brightness, theme
scripts/       Native build, icon generator, packager
```
