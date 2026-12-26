# NEON ALARM — Studio

A responsive, installable PWA for a personal countdown timer and customizable sound presets.

## Deploy
1. Keep `index.html`, `manifest.json`, `service-worker.js`, and `icon.svg` in the repository root.
2. In GitHub: Settings → Pages → Deploy from a branch → `main` → `/(root)`.
3. Open the HTTPS Pages URL. Use the browser install prompt or menu to add the app to the home screen.

## Features
- Hours, minutes, and seconds input; 10-second adjustments; start, pause, resume, and reset.
- Six generated sound presets, custom audio preview, volume, repeat count, and fade-in.
- Save, load, and delete local presets.
- Responsive layout, keyboard focus states, reduced-motion support, accessible notification feedback.
- PWA manifest, versioned service-worker cache, offline app shell.
- Timer end-time persistence and remaining-time recalculation when the page becomes active again.

## Important platform limitation
This is still a browser-based PWA. A service worker is event-driven and cannot run a continuous timer or guarantee arbitrary-time audio playback. If the browser or OS suspends or terminates the page, a sound alarm at the exact deadline is not guaranteed. Notifications are best-effort and require permission. For dependable lock-screen alarms, implement a native Android app using Android's alarm scheduling APIs and a foreground/notification strategy appropriate to current Android versions.

## Audio storage
User-selected audio is currently held as an in-memory object URL for the active page session; it is not embedded in exported presets or guaranteed to survive a reload. Preset settings are stored locally in browser storage and are not synced between devices.

## Typography
Uses Google Fonts (Space Grotesk, Manrope, IBM Plex Mono, Pretendard) with system fallbacks. After first load, font availability depends on network/cache.