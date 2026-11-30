# Subham Thakur — Portfolio (v5)

Merged four-phase portfolio site, live at https://subham-thakur.vercel.app

## What's inside

- **Phase 1 — Spider Noir hero:** scroll-driven portrait; hovering the face reveals the black web mask + round clear glasses.
- **Phase 2 — Project wheel:** 17 real projects on a spinning card wheel; click a card (or its "Live ↗" label) to open the live site or GitHub repo.
- **Phase 3 — GitHub contributions graph:** real contribution data (1,610 total) morphing from flat squares to towers to a 3D city.
- **Phase 4 — Pendulum:** "let's connect" closer with a swinging pendulum wiping through contact wording.

## v5 changes (2026-11-30)

- Hero mask fully decoupled from scroll position: the old frame-32 arming gate is gone — the mask appears on hover wherever the face is visible and front-facing (pupil anchors measured for frames 27–71; nothing before frame 27, where the eyes are still closed/bowed).
- Whole wheel card navigates: cards are picked geometrically, so the "Live ↗" label and the title both navigate; the 800 ms press-duration cap that silently killed slow, careful clicks is removed. Drags still never navigate.
- Verified live in a real browser: mask at the natural stopping point, half scroll and hero bottom; wheel title + "Live" label clicks navigate; drag spins without navigating.

## Tech

Single self-contained `index.html` + `assets/` (hero frames, wheel posters/videos, three.js). No build step.
