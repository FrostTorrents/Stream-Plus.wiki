# Welcome to the Stream-Plus wiki!

Stream Plus is a lightweight browser extension that adds a reliable sleep timer and a few quality-of-life features to Plex Web. It keeps everything local to your browser and does not phone home.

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
Stream Plus adds a minimal on-screen timer, fade to sleep, per-show rules, and an automatic skipper for intros, recaps, and credits. Designed for Plex Web on Chromium-based browsers.

**Supported browsers:** Chrome, Edge, Brave, Opera, and most Chromium-based browsers  
**Firefox:** Add-on is planned next

---

## Features
- **Sleep timer presets:** 15, 30, 60 minutes plus custom input  
- **On-screen controls:** small floating timer with −10m, +10m, and Cancel  
- **End action:** Pause, Mute, or Lower volume to a set level  
- **Optional screen dim** when the timer finishes  
- **Auto pause and resume:** timer pauses when video is paused, resumes on play  
- **Stackable presets:** click preset buttons more than once to add time  
- **Per-show rules (series wide):** toggle Skip Intro, Skip Credits, Lower Volume  
- **Skipper:** auto clicks Skip Intro, Recap, and Credits, honoring your rules  
- **Fade to sleep (beta):** progressive volume ramp down during the final minutes  
- **Episode Guard (beta):** stop after N episodes in a row, resets after 10 minutes idle  
- **Overlay polish:** resizable, ~200x33 default, Shift + mouse wheel adjusts transparency

---

# Install

Stream Plus is a Manifest V3 extension that runs in Chromium-based browsers.

**Tested:** Chrome, Edge, Brave, Opera (and most Chromium-based browsers)  
**Firefox:** Add-on is planned next

---

## Option A: Load Unpacked (recommended for dev builds)

This installs the extension from the source folder so you can update by pulling from GitHub.

### 1) Get the files
- **Clone** the repo or **Download ZIP** and extract it.
- Make sure the folder contains `manifest.json` at the top level (not nested one folder deeper).

### 2) Turn on developer mode

**Chrome / Brave / Vivaldi**
- Go to `chrome://extensions`
- Toggle **Developer mode** (top-right)

**Microsoft Edge**
- Go to `edge://extensions`
- Toggle **Developer mode**

**Opera**
- Go to `opera://extensions`
- Toggle **Developer mode**

### 3) Load the folder
- Click **Load unpacked**
- Select the **Stream Plus** folder (the one with `manifest.json` in it)
- You should now see **Stream Plus** listed and enabled

> If you see “Manifest is not valid JSON”, check that `manifest.json` has no trailing commas and that you selected the correct folder.

---

## Updating the unpacked build

When you pull new changes from GitHub:

- Go to your extensions page  
- Click **Reload** (Chrome/Brave) or **Update** (Edge/Opera) on **Stream Plus**  
- Refresh your Plex Web tab

---

## Basic usage check (first run)

1. Open **Plex Web** (plex.tv) and start playing any video  
2. Click the **Stream Plus** toolbar icon  
3. Pick a preset (15/30/60) or set a custom time, choose the end action, and click **Start**  
4. Look for the small overlay at the **bottom-right** of the player  
   - Use **−10m / +10m** to adjust on the fly  
   - Click **×** to cancel  
5. The **sliders** icon at the **top-left** (near the Plex back arrow) opens a popover for:
   - Skip Intro  
   - Skip Credits  
   - Lower Volume (series-wide)

> If playback isn’t running, the timer waits and starts counting down once the video starts.

---

## Permissions (what and why)

- `activeTab` – allows the popup to talk to the current Plex tab
- `scripting` – injects the overlay and logic into Plex Web
- `storage` – saves your settings and per-show rules locally

No telemetry or external requests.

---

## Common issues & fixes

**“Manifest is not valid JSON”**  
- Ensure you loaded the folder that directly contains `manifest.json`  
- Remove any trailing commas in JSON (especially after the last item in arrays/objects)

**No overlay on the player**  
- Make sure a timer is running and **Show countdown** is enabled in the popup  
- If opacity was lowered, hold **Shift** and scroll **up** to increase opacity  
- Refresh the Plex Web tab after installing or reloading the extension

**Timer starts then pauses**  
- The timer automatically pauses while the video is paused. Hit **Play** to resume the countdown.

**Skipper clicked the wrong thing**  
- Update the extension to the latest (we explicitly exclude seek/next buttons)  
- For a series that should never skip intros or credits, set that in the rules popover

**Rules icon not visible**  
- It hides during active playback. Pause the video, or open the show page (preplay) to see it.

---

## Uninstall

- Open your extensions page  
- Remove or disable **Stream Plus**  
- Local settings and rules stored in `chrome.storage.local` will be removed when the extension is removed

---

## Firefox (planned)

A Firefox add-on is next on the roadmap. If you’re interested in testing, watch or comment on the GitHub issues:
https://github.com/FrostTorrents/Stream-Plus/issues

---

## Quick start
1. Open Plex Web and begin playing a video.  
2. Click the Stream Plus toolbar icon to open the popup.  
3. Set a preset or a custom time, choose the end action, and press **Start**.  
4. Use the on-screen timer to nudge time with **−10m / +10m** or **Cancel**.

Tip: If playback is not running when you press Start, the extension holds the timer and begins counting down as soon as playback starts.

---

## Using the overlay
The overlay appears bottom right by default.

- **−10m / +10m:** adjust while running or paused  
- **Cancel:** stop the timer and hide the overlay  
- **Resize:** drag the small corner handle  
- **Opacity:** hold **Shift** and use the mouse wheel  
- **Minimal look:** the overlay is transparent by default and stays out of the way

---

## Beta features
Enable beta toggles from the popup.

### Fade to sleep
- Gradually lowers volume in the last N minutes  
- Default step is a small reduction every 30 seconds  
- Works with any end action

### Episode Guard
- Stops playback after N episodes in a row  
- Resets if you have been idle for more than 10 minutes

---

## Per-show rules
Rules are applied to the entire series, not a single episode.

- A small **sliders** icon sits **top left** near the Plex back arrow when not playing, or on the show page  
- Click to open a tiny popover with:
  - **Skip intro**  
  - **Skip credits**  
  - **Lower volume** (caps loud starts around 60 percent)

These rules are stored locally and are respected by the Skipper.

---

## Skipper
The skipper clicks only the intended **Skip Intro**, **Skip Recap**, and **Skip Credits** buttons.  
It ignores seek and next episode controls to avoid accidental jumps.

- Toggle Skipper and polling delay in the popup  
- Per-show rules can disable intro or credits skipping for specific series

---

## Privacy and permissions
- **Permissions:** `activeTab`, `scripting`, `storage`  
- **Data:** settings and rules are saved in local browser storage  
- **Network:** no telemetry, no external requests

---

## Troubleshooting
**Overlay not visible**
- Make sure the timer is running and **Show countdown** is enabled in the popup  
- If you resized or changed opacity, hold **Shift** and scroll up to increase opacity

**Timer starts but then pauses**
- The extension pauses countdown when playback is paused or not started yet. Press play to resume the countdown.

**Skipper clicked the wrong thing**
- Update to the latest version. The skipper now excludes seek and next controls.  
- If a series should never skip intros or credits, set that in **Per-show rules**.

**Rules button not visible**
- The top-left icon hides while video is actively playing  
- Pause the video or go to the show page to view it

---

## FAQ
**Does this work on apps or only Plex Web?**  
Plex Web in Chromium-based browsers.

**Does it collect data?**  
No. All logic and storage are local to your browser.

**Can I keep the screen on but mute instead of pausing?**  
Yes. Choose **Mute instead of pause** or **Lower volume** in the popup.

**Can I add time after starting?**  
Yes. Use the on-screen **−10m / +10m** buttons.

**What happens if the page reloads?**  
The extension restores an in-flight timer and the overlay when playback resumes.

---

## Roadmap
- Firefox add-on  
- Export and import of settings and rules  
- Local binge suggestion cards in the popup  
- Optional tiny countdown integrated near the player controls

Track progress here: https://github.com/FrostTorrents/Stream-Plus/issues

---

## Contributing
Issues and PRs are welcome. Good first issues:
- UI copy and layout tweaks  
- Additional selectors for Plex UI updates  
- Accessibility improvements and keyboard support

---

## Release notes
See **CHANGELOG.md** in the repo for dated entries.

---

## Support
If this helps you avoid accidental all-nighters, consider starring the repo.  
Optional donation link is in the README.

