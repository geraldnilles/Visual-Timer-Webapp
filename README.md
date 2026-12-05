# Visual Timer Webapp

A simple, child-friendly **visual countdown timer** that runs in the browser on
iOS Safari, Android Chrome, and tablets. Perfect for "five more minutes" moments.

## Features

- **Digits (MM:SS)** plus a large **donut ring** that visibly drains as time passes.
- Ring colour shifts from **green → red** so a child can see at a glance how much
  time is left.
- **Presets** (1 / 5 / 10 / 20 / 40 min) and a **custom** minutes+seconds entry.
- **Alarm** on completion: a two-tone chime (synthesised with the Web Audio API, so
  no audio files are needed) plus device vibration.
- **Screen Wake Lock**: the screen is kept awake *only while the timer is running or
  the alarm is sounding*. When idle or after the alarm is dismissed, the lock is
  released so the device can sleep normally.
- **Installable PWA**: full offline support via a service worker, plus PNG icons
  (192/512 + maskable + Apple touch icon) so it installs on both iOS and Android
  and launches full-screen from the home screen.

## Usage

| Button | Action |
| ------ | ------ |
| **Start** | Begin the countdown. |
| **Pause** | Freeze the remaining time (wake lock released). |
| **Resume** | Continue from where you paused. |
| **Reset** | Return to the full selected duration. |
| **Time's up — Stop** | Dismiss the alarm and return to idle. |

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository.
2. **Settings → Pages → Build and deployment** → set *Source* to
   **Deploy from a branch** and pick your branch / `/ (root)`.
3. Open the published `https://<user>.github.io/<repo>/` URL.

> **HTTPS is required** for the Screen Wake Lock API and Service Worker/PWA
> install. GitHub Pages serves everything over HTTPS automatically.

## Adding to a home screen (recommended on tablets)

- **iOS Safari**: Share → *Add to Home Screen*.
- **Android Chrome**: Menu → *Add to Home screen / Install app*.

Launching from the home screen gives a full-screen, chrome-free experience.

## Notes on the Wake Lock

The Screen Wake Lock API is requested when the timer starts and released the
moment it is no longer needed (pause, reset, or alarm dismissed). Browsers
automatically drop the lock when the tab is hidden; the app re-requests it when
the page becomes visible again if the timer is still active.

## Project structure

```
index.html              # Single-file app (HTML + CSS + JS)
sw.js                   # Service worker (offline caching + install enablement)
manifest.webmanifest    # PWA manifest
icons/icon.svg          # Source icon (SVG)
icons/icon-192.png      # PWA icon 192x192
icons/icon-512.png      # PWA icon 512x512
icons/icon-maskable-512.png  # Maskable icon (Android adaptive)
icons/icon-maskable.svg      # Source for the maskable icon
icons/apple-touch-icon.png   # iOS home-screen icon (180x180)
.nojekyll               # Tell GitHub Pages to serve files as-is
```

## License

MIT
