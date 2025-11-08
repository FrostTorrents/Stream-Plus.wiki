# Planned features

This page tracks ideas that are on the roadmap. Nothing phones home; all features are designed to run locally in your browser with optional opt-ins where extra permissions are needed.

---

## Playback intelligence

### Stinger-aware Credits Stop
If “Skip Credits” is on but there’s a burst of audio energy right after credits (possible post-credit scene), show a prompt like “Probably a stinger — stop after scene?”
- **How/Hook:** optional tab audio analysis for ~60–90s around credits; quick energy threshold  
- **Prefs:** `stingerSniffEn`, `stingerWindowSec`

### Intro Density Learning
Automatically learn intro length per series (based on your Skip Intro clicks) and gently pre-fade audio a few seconds before the intro starts.
- **How/Hook:** store timestamps when Skip Intro fires; compute rolling average; pre-fade window  
- **Prefs:** `introLearnEn`

### Credit Behavior Memory
If you consistently watch post-credits for a series, auto-disable Skip Credits just for that series.
- **How/Hook:** detect manual cancel/ignore of Skip Credits; flip rule after a threshold  
- **Prefs:** (uses per-series rules)

### Subtitles-aware Recap Skip
If CC text contains phrases like “Previously on…”, mark that window for skipping even if Plex doesn’t show a recap button.
- **How/Hook:** monitor active text track cues and skip between matched cue ranges  
- **Prefs:** `ccRecapSkipEn`, `ccKeywords`

---

## Night & comfort

### Night Subtitles
Auto-enable subtitles after 10pm (or when volume < X). Optionally bump font size and add a soft shadow for legibility.
- **How:** toggle Plex subtitle track via selectors; inject minimal CSS for the active track  
- **Prefs:** `nightSubsEn`, `nightSubsStart`, `nightSubsSize`

### Warm Tint / Low-Blue Mode
Apply a soft amber tint across the page during the last N minutes or during quiet hours.
- **How:** full-screen fixed overlay with `filter: sepia() hue-rotate() opacity`  
- **Prefs:** `tintEn`, `tintStrength`, `tintQuietHours`

### Auto-Quality Downshift at Night
After 10pm (or on battery), set Plex player quality to Auto/Low to reduce noise and bandwidth, then restore later.
- **How:** open quality menu via DOM and apply selection; remember prior setting  
- **Prefs:** `nightQualityEn`, `nightQualityLevel`

### Per-Scene Soft Limit
If a very bright/loud scene hits at bedtime, temporarily cap volume lower than your usual cap to avoid wake-ups.
- **How:** simple RMS gate using optional `tabCapture` analyser in the final N minutes  
- **Prefs:** `softLimitEn`, `softLimitWindowMin`, `softLimitCap`

### Scene-Calm Intro
When you press Play during quiet hours, fade volume up from 0 to your cap over ~2–3 seconds.
- **How:** tween `video.volume` on `play` if enabled  
- **Prefs:** `calmIntroEn`, `calmIntroDurationMs`

---

## Reliability & recovery

### Network Drop Recovery
If Plex reloads due to a network hiccup, restore the sleep timer, overlay, and any fade state without input.
- **How:** we already persist `endTime`; also persist fade progress and dim/tint flags  
- **Prefs:** (implicit)

---

## Controls & inputs

### MIDI / Studio Controller Shortcuts
Map +10m / −10m / Cancel to a MIDI pad/knob (handy for desk streamers).
- **How:** WebMIDI (opt-in); minimal bindings and learn-mode  
- **Prefs:** `midiEn`, `midiBindings`

### Battery-Aware Mode (laptops)
If battery < X%, switch to low-volume, dim screen, and hide HUD.
- **How:** Battery Status API (where supported) or a manual threshold; graceful fallback  
- **Prefs:** `batteryModeEn`, `batteryThresholdPct`

---

## Parental & profiles

### Parental Bedtime Lock
After a set hour, autoplay is blocked unless the title is in a kids-safe list or a quick PIN is entered.
- **How:** `kidsAllowedSeries[]`, `kidsPin`; intercept autoplay/next-up  
- **Prefs:** `kidsGateEn`, `kidsAllowedSeries`, `kidsPin`, `kidsStartTime`

---

## Integrations & ecosystem

### Chromecast / External Player Bridge
Send the current Plex Web tab’s timing/rules to an external player or cast session (best-effort bridge).
- **How:** minimal local bridge API; optional companion page; state polling

### Stream Plus Companion
A tiny helper (optional) that can receive “sleep” events to dim room lights or show a bedside prompt.
- **How:** local LAN webhook or user-supplied URLs; strictly opt-in  
- **Prefs:** `hookSleepUrl`, `hookResumeUrl`, `hookTimeoutMs`

---

## Utilities

### Export / Import Settings
Export all settings and per-series rules to JSON and import them later.
- **How:** serialize `chrome.storage.local` subset; download/upload JSON  
- **Prefs:** (UI action only)

---

## Additional ideas under consideration
- **Kids Sleep Gate** (variant of Parental Bedtime Lock with per-profile schedules)  
- **Chromecast resume hints** (attempt to restore guard/fade when switching devices)  

---

## Notes on optional permissions
Some features are strictly opt-in because they require extra capabilities:
- **Audio analysis / soft limits / stinger sniff:** `tabCapture` + WebAudio  
- **Companion/webhooks:** user-provided local URLs (no external telemetry)  
- **MIDI shortcuts:** WebMIDI

We’ll gate these behind clear toggles and document the impact in the popup and README.
