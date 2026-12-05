# AGENTS.md — Guidance for AI Coding Agents

This document gives an AI software-developer agent the technical context needed to
safely modify this project. For the end-user/contributor experience, see `README.md`.

---

## 1. What this project is

A **client-only, buildless, framework-free** visual countdown timer delivered as a
**Progressive Web App (PWA)**. It is designed for touch devices (iOS Safari, Android
Chrome, tablets) and runs entirely in the browser — there is **no backend, no server
logic, no database, and no network API**.

Everything the app needs ships as static files. The intended host is **GitHub Pages**
(any static file host works) over **HTTPS** (required for the Service Worker and the
Screen Wake Lock API).

> There is **no `package.json`, no bundler, no transpiler, and no test suite**. Do not
> introduce a build step or Node-based toolchain unless the user explicitly asks for it.

---

## 2. Repository layout

```
index.html              # THE ENTIRE APP: all HTML + CSS + JS in one file
sw.js                   # Service worker (offline cache + PWA install enablement)
manifest.webmanifest    # PWA metadata (name, icons, display mode, theme colors)
.nojekyll               # Tells GitHub Pages not to run Jekyll on the output
icons/                  # Static PNG + SVG icons referenced by manifest & <head>
  icon.svg                    # Source SVG icon
  icon-192.png                # PWA icon 192x192 (any)
  icon-512.png                # PWA icon 512x512 (any)
  icon-maskable-512.png       # Android adaptive/maskable icon
  icon-maskable.svg           # SVG source for the maskable icon
  apple-touch-icon.png        # iOS home-screen icon (180x180)
README.md               # User-facing introduction (keep it simple)
AGENTS.md               # This file
```

There is intentionally **no `src/` directory**. `index.html` is the single source of
truth for application logic and styling. Keep it that way — splitting the app into
multiple JS/CSS files is a significant architectural change and should be agreed with
the user first. If files are ever added/split, update `PRECACHE` in `sw.js` and the
"Project structure" section of `README.md`, and add/adjust this file accordingly.

---

## 3. `index.html` architecture

The file is organized top-to-bottom as: `<head>` metadata → `<style>` (all CSS) →
`<body>` markup → two `<script>` blocks.

### 3.1 CSS

- All theming is driven by **CSS custom properties on `:root`** (`--bg`, `--card`,
  `--fg`, `--muted`, `--ring`, `--track`, `--accent`, `--danger`, `--good`).
- The **ring colour** is updated at runtime by JS setting `--ring` on
  `document.documentElement` (see `paint()`), not by CSS classes.
- State-dependent styling is applied via a **class on `<body>`**: `state-idle`,
  `state-running`, `state-paused`, `state-alarming`. E.g.
  `body.state-alarming .digits { color: var(--danger) }` and the pulse animation.
- Layout uses safe-area insets (`env(safe-area-inset-*)`) and `100dvh` for mobile.
- **All CSS is inline** in `<style>`; there are no external fonts or stylesheets
  (offline-first, no CDNs).

### 3.2 DOM structure (key IDs)

| Element id      | Purpose                                                         |
| --------------- | --------------------------------------------------------------- |
| `ring`          | The SVG ring that drains; its dash offset is animated          |
| `digits`        | MM:SS countdown text                                           |
| `status`        | Small status label ("Ready"/"Running"/"Paused"/"Time's up!")   |
| `presets`       | Container for `.chip` preset buttons (1/5/10/20/40 min)        |
| `minInput`      | Custom minutes `<input type=number>`                           |
| `secInput`      | Custom seconds `<input type=number>`                           |
| `primaryBtn`    | The single context-sensitive button (Start/Pause/Resume/Stop)  |
| `resetBtn`      | Reset button (hidden except while running/paused)              |
| `wakeBadge`     | "Screen kept on" badge shown when the wake lock is active      |

The ring is an SVG `<circle>` with `R = 90`, so circumference `C = 2πR`. JS sets
`strokeDasharray = C` once and drives `strokeDashoffset = C * (1 - frac)` each frame.

### 3.3 State machine (script block #1, an IIFE)

The timer is a finite state machine with exactly four states:

```
idle  --Start-->  running  --Pause-->  paused  --Resume--> running
                    |                                        ^
                    | (remaining reaches 0)                   |
                    v                                        |
                 alarming  --"Time's up — Stop"-->  idle <--Reset-- (from any)
```

- State variable: `let state = 'idle'`.
- **Timekeeping is timestamp-based, not tick-based**: on start/resume it stores
  `endTimestamp = performance.now() + remainingMs`. The rAF `loop()` computes
  `remainingMs = endTimestamp - performance.now()` each frame. This keeps timing
  accurate even if frames are dropped or throttled.
- `requestAnimationFrame` drives smooth painting; a **5-second `setInterval` safety
  net** also calls `finish()` if the deadline passed while rAF was throttled/backgrounded.
- `visibilitychange` handler re-acquires the wake lock and "catches up" the finish
  when the tab was hidden.
- `render()` performs **structural** updates on state change (button labels, disabled
  inputs, body class, status text). `paint()` performs **cheap per-frame** visual
  updates (dash offset, hue, digits). Keep that split: call `render()` for state
  transitions, `paint()` inside the animation loop.
- Digits formatting uses `Math.ceil(ms/1000)` (`formatMs`), so the display shows
  `00:00` exactly when time is up.

### 3.4 Duration & presets

- `totalMs` is the selected duration; `remainingMs` is what's left.
- Preset `.chip` buttons have `data-min` attributes; clicking sets `totalMs` (only
  allowed while `idle`).
- The custom minutes/seconds inputs call `readInputs()` on `input`/`blur`, clamped to
  0–999 min and 0–59 sec.
- Only `idle` allows editing; inputs and chips are disabled otherwise (`render()`).

### 3.5 Screen Wake Lock

- API: `navigator.wakeLock.request('screen')`; feature-detected via `'wakeLock' in navigator`.
- **The lock is held only while `running` or `alarming`** (`syncWakeLock()`), and always
  released on pause/reset/dismiss. This is a deliberate product decision — do not hold
  the lock while idle.
- Browsers auto-drop the lock when the page is hidden; `visibilitychange` re-requests
  it on return.
- Wake lock requires **HTTPS** and a **visible** document; acquisition can throw and
  is caught silently (non-fatal — the timer still works without it).
- The `wakeBadge` element reflects lock state purely via `render()` (based on `state`),
  not by observing the actual sentinel.

### 3.6 Audio alarm & vibration

- Two-tone chime synthesised with the **Web Audio API** (`AudioContext`), no audio
  files: `beepAt(988Hz)` then `beepAt(1319Hz)` via a sine oscillator + gain envelope.
- Repeated every 1200 ms while alarming (`alarmTimer`).
- **iOS/Safari autoplay policy**: the `AudioContext` must be created/resumed from a user
  gesture. `ensureAudio()` is called on start/resume and once on the first `pointerdown`.
  Preserve this if you touch the audio path.
- Optional device vibration via `navigator.vibrate([200,120,200])` (Android; ignored
  where unsupported).

### 3.7 Script block #2

A tiny block that registers the service worker on `window.load` if supported. Keep SW
registration relative (`'sw.js'`) so the app works from a GitHub Pages sub-path.

---

## 4. Service worker (`sw.js`)

- Cache name: **`visual-timer-v1`**. **Bump this string whenever you change any
  precached asset** (especially `index.html`) so clients pick up new versions — the
  `activate` handler deletes all caches whose key !== the current name.
- `PRECACHE` array lists the app shell. **Any new static file the app needs offline
  must be added here**, and any removed/renamed file must be removed here.
- Fetch strategy:
  - **Navigation requests**: network-first → cache the response → offline fallback to
    cached `index.html`.
  - **Other same-origin GETs**: cache-first → network → cache the fresh 200 response.
  - **Cross-origin requests are ignored** (SW does not intercept them).
- `install` calls `skipWaiting()`; `activate` calls `clients.claim()` (immediate takeover).

> Because the app is a single inlined HTML file, most "asset" caching is really just
> caching `index.html`. Icons and the manifest are also precached for install/offline.

---

## 5. PWA / manifest

- `manifest.webmanifest`: `display: standalone`, `orientation: portrait`,
  `theme_color` / `background_color` `#0f1720`, `start_url`/`scope` **relative** (`./`)
  so it works under a sub-path.
- Icons are declared at 192, 512, a 512 **maskable**, and an SVG. Removing or renaming
  an icon file requires updating **both** the manifest and `PRECACHE` in `sw.js`.
- Icons are **pre-generated static binaries**; there is no icon-generation script in the
  repo. Regenerate out-of-band (e.g. ImageMagick/rsvg) if you add new sizes, and keep the
  maskable icon's safe zone in mind.

---

## 6. Conventions & constraints

- **Vanilla JS only** (ES2017-ish), no frameworks, no bundler, no npm dependencies.
  Keep it dependency-free so the app stays offline-first and buildless.
- Strict mode is on inside the IIFE; keep the IIFE wrapper so globals don't leak.
- Prefer editing with targeted changes; the file is large but single-purpose.
- Keep everything **relative-path** and **same-origin**; no CDNs/external requests.
- Do **not** commit secrets or large binaries; keep the payload small (offline cache).
- Test manually by serving locally over **HTTP on localhost** (localhost is treated as a
  secure context, so SW + wake lock work): e.g. `python3 -m http.server` then open the
  URL. To force-update the SW during development, use DevTools → Application →
  Service Workers → "Update"/"Unregister", or bump `CACHE`.
- There is no automated test harness; verify changes in a real/mobile browser when the
  change touches timing, wake lock, audio, or PWA behaviour.

---

## 7. Quick checklist for common changes

- **Changed any HTML/CSS/JS or an icon?** → bump the `CACHE` version in `sw.js`.
- **Added/removed a top-level static file?** → edit `PRECACHE` in `sw.js`.
- **Changed app name/colours/icons?** → update `manifest.webmanifest` and the relevant
  `<meta>`/`<link>` tags in `index.html` `<head>`.
- **Touched timing logic?** → preserve timestamp-based timing + rAF paint + 5s safety net.
- **Touched wake lock?** → keep it held only while `running`/`alarming`.
- **Updated user-facing behaviour?** → reflect it in `README.md`.
