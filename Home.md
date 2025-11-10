# Welcome to the Stream-Plus wiki!

Stream Plus is a lightweight browser extension that adds a reliable sleep timer and quality-of-life features to Plex Web. It runs entirely in your browser and never phones home.

Repo: https://github.com/FrostTorrents/Stream-Plus

---

## Contents
- [What is it](#what-is-it)
- [Features](#features)
- [Install](#install)
- [Quick start](#quick-start)
- [Using the overlay](#using-the-overlay)
- [Beta features](#beta-features)
- [Per-show rules](#per-show-rules)
- [Skipper](#skipper)
- [Privacy and permissions](#privacy-and-permissions)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Release notes](#release-notes)
- [Support](#support)

---

## What is it
Stream Plus adds a minimal on-screen timer, fade-to-sleep, per-show rules, and an automatic skipper for intros, recaps, and credits. Designed for Plex Web.

**Supported browsers:**
- **Chromium:** Chrome, Edge, Brave, Opera (Manifest V3, unpacked)
- **Firefox:** **Temporary add-on** (MV2) via `about:debugging` (see Install)

> **Known limitation (Chrome & Firefox):** If the **global auto-skip** toggle is **off**, Plex’s native **“Skip Intro/Outro”** button may not respond.  
> **Workaround:** keep global auto-skip **on** and disable skipping **per show** via the Rules chip. A fix is planned.

---

## Features
- **Sleep timer presets:** 15, 30, 60 minutes + custom
- **On-screen controls:** compact floating timer with −10m, +10m, Cancel
- **End action:** Pause, Mute, or Lower volume to a set level
- **Optional screen dim** when the timer finishes
- **Auto pause/resume:** timer pauses with playback, resumes on play
- **Stackable presets:** click presets multiple times to add time
- **Per-show rules (series-wide):** Skip Intro, Skip Credits, Lower Volume
- **Skipper:** clicks Skip Intro/Recap/Credits, honoring your rules
- **Fade to sleep (beta):** progressive volume ramp down in the final minutes
- **Episode Guard (beta):** stop after N episodes; resets after 10 minutes idle
- **Overlay polish:** resizable (~200×33), Shift + mouse wheel adjusts transparency

---

# Install

Stream Plus runs as a Chromium MV3 extension and a **temporary** Firefox MV2 add-on.

### Option A: Load Unpacked (Chromium browsers)
1. **Clone** the repo or **Download ZIP** and extract it.
2. Open your extensions page:
   - Chrome/Brave/Vivaldi: `chrome://extensions`
   - Edge: `edge://extensions`
   - Opera: `opera://extensions`
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the folder that contains `manifest.json`.

> If you see “Manifest is not valid JSON,” ensure you selected the folder with `manifest.json` at the top level and that the JSON has no trailing commas.

### Option B: Temporary Add-on (Firefox)
1. **Download ZIP** and extract it.
2. Go to `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on** and choose `manifest.json` from the extracted folder.
4. Open Plex Web and use the extension.
   - Firefox unloads temporary add-ons on restart; repeat these steps as needed.

---

## Updating the unpacked/temporary build
- Pull or download the latest release into the same folder.
- Reload the extension (Chromium: **Reload** / Edge/Opera: **Update**; Firefox: re-load via `about:debugging`).
- Refresh your Plex Web tab.

---

## Basic usage check (first run)
1. Open **Plex Web** and start any video.
2. Click the **Stream Plus** toolbar icon.
3. Pick a preset (15/30/60) or set a custom time; choose the end action; click **Start**.
4. Look for the small overlay at the **bottom-right** of the player:
   - **−10m / +10m** adjusts on the fly
   - **×** cancels the timer
5. The **sliders** icon (top-left near Plex back arrow) opens the Rules popover for:
   - Skip Intro
   - Skip Credits
   - Lower Volume (series-wide)

> If playback isn’t running, the timer waits and begins when the video starts.

---

## Permissions (what and why)
- `activeTab` – popup ↔ current Plex tab messaging
- `scripting` – inject overlay and skipper logic on Plex
- `storage` – save settings and per-show rules locally

No telemetry or external requests.

---

## Common issues & fixes
**“Manifest is not valid JSON”**
- Load the folder that directly contains `manifest.json`; remove trailing commas.

**No overlay on the player**
- Ensure a timer is running and **Show countdown** is enabled in the popup.
- If opacity is low, hold **Shift** and scroll **up** to increase.
- Refresh the Plex tab after installing/reloading.

**Timer pauses unexpectedly**
- The timer pauses when playback is paused; press **Play** to resume.

**Skipper clicked the wrong thing**
- Update to the latest version; skipper excludes seek/next controls.
- Set per-show rules to never skip intros/credits for specific series.

**Rules icon not visible**
- It hides during active playback. Pause the video or go to the show (preplay) page.

**Manual “Skip Intro/Outro” not responding** *(Chrome & Firefox)*
- Happens when global auto-skip is **off**.
- **Workaround:** keep global auto-skip **on** and disable per-show via the Rules chip.

---

## Quick start
1. Start playing a video in Plex Web.
2. Open the popup, choose a preset or custom time, and click **Start**.
3. Adjust on the fly with **−10m / +10m** or cancel from the overlay.

---

## Using the overlay
- **−10m / +10m:** adjust while running or paused
- **Cancel:** stop the timer and hide the overlay
- **Resize:** drag the corner handle
- **Opacity:** hold **Shift** + mouse wheel
- **Minimal look:** transparent, compact, stays out of the way

---

## Beta features
**Fade to sleep**
- Gradually lowers volume in the final minutes (small step every ~30s).
- Works with any end action.

**Episode Guard**
- Stops playback after N consecutive episodes.
- Resets after 10 minutes idle.

---

## Per-show rules
Rules apply to the whole series.

- **Sliders** icon (top-left near Plex back arrow) shows a popover with:
  - **Skip Intro**
  - **Skip Credits**
  - **Lower Volume** (cap loud starts around 60%)
- Stored locally and respected by the skipper.

---

## Skipper
Clicks only the intended **Skip Intro**, **Skip Recap**, and **Skip Credits** overlays.  
Ignores seek/next controls to avoid accidental jumps.

- Toggle Skipper and polling delay in the popup.
- Use per-show rules to disable intro/credits skipping for specific series.

---

## Privacy and permissions
- **Permissions:** `activeTab`, `scripting`, `storage`
- **Data:** settings and rules in local browser storage
- **Network:** no telemetry; no external requests

---

## FAQ
**Apps or only Plex Web?** Plex Web in Chromium browsers and Firefox (temporary add-on).  
**Collect any data?** No — all logic/storage stays local.  
**Mute instead of pause?** Yes — choose **Mute** or **Lower volume**.  
**Add time after starting?** Yes — use **−10m / +10m** on the overlay.  
**What if the page reloads?** The timer/overlay restore when playback resumes.

---

## Roadmap
- **Firefox:** AMO listing (beyond temporary add-on)
- Export/import settings
- Local binge suggestion cards in the popup
- Optional tiny countdown integrated near the player controls

Track progress: https://github.com/FrostTorrents/Stream-Plus/issues

---

## Contributing
Issues and PRs welcome. Good first issues:
- UI copy/layout tweaks
- Additional selectors for Plex UI updates
- Accessibility & keyboard support

---

## Release notes
See **CHANGELOG.md** in the repo for dated entries.

---

## Support
If this helps you avoid accidental all-nighters, please star the repo.  
(Any optional donation link can go in the README.)
