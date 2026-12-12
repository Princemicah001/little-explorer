# Little Explorers — Website MVP

A responsive, mobile-first preschool activity website for ages 2–5, built with plain HTML, CSS and JavaScript.

## Run locally
Run from a local web server:
```bash
python -m http.server 8000
```
Then open http://localhost:8000

## What's included
- Responsive home, activity library, puzzle world, creative corner, progress and parent pages.
- 50 activity entries using reusable mini-game templates.
- Matching, counting, patterns, odd-one-out, memory, sorting and choice interactions.
- Touch-friendly drawing canvas with color palette and PNG export.
- Local progress storage, stars, activity completion, age preference and sound toggle.
- PWA manifest and service worker.

## Asset note
Animal image files are referenced from `assets/animals/`. The game gracefully falls back to animal emoji if those images are not present. The original website bundle includes selected Kenney CC0 assets and their license texts; those binary image files are not included in this initial GitHub source upload.

## Current MVP limitations
- This is a website MVP, not a native Android APK.
- The 50 activities share reusable game mechanics; several need bespoke gameplay and content before production.
- Progress is stored locally and does not sync between devices.
- Artwork is exported locally and is not uploaded.
- No accounts, analytics, ads, payments or child personal-data collection are included.

## Next steps
1. Add the selected Kenney image assets under `assets/animals/`.
2. Expand activities with bespoke instructions, content and difficulty.
3. Add accessible audio narration.
4. Test on mobile browsers and low-memory Android devices.
5. Configure GitHub Pages for hosting.
