# Ink Practice

A tattoo practice app that runs in the browser. Everything is in one page with no build step.

- **Library:** 1,330 designs (133 motifs, including Goth, Japanese & Chinese, Korean, anime-style and love & meaning collections, × 5 styles × solo or framed). Each one breaks down into step-by-step drawing stages with tips.
- **Practice:** trace any design at any step. Two-finger zoom, pan and rotate; two-finger tap to undo, three-finger tap to redo; brush sizes in real pen sizes (0.1 to 5 mm); liner, shader and stipple brushes; Apple Pencil pressure and palm rejection; undo, timer and "Save to My work".
- **Drills:** 26 drills in four groups (lines, curves, shapes, dotwork), each scored on accuracy, coverage and smoothness. Easy, Normal and Hard levels, a random drill button and a 5-drill warm-up with an average score. Best scores are kept for each level.
- **My work:** saved practice pieces, with your first try shown next to your latest. Includes a **flash sheet builder** and **backup/restore**.
- **Try on:** preview any design on 21 body placements (arms, hands, fingers, legs, feet, torso, neck, behind the ear), to scale in inches, with skin tones, a common size and pain level for each spot.
- **Full screen:** draw or do drills edge to edge, with a floating toolbar you can drag anywhere and collapse.
- **Stencil:** turn a drawing or photo into stencil lines (outline or solid), mirror it and set the print size. Practicing over a stencil gives automatic steps: guides, outline, details, shading.
- **Log:** track practice sessions, total hours, day streak and the last 14 days.
- **Basics:** line weight, drills, needle groupings, safety and getting an apprenticeship.

Everything is saved in the browser on that device (localStorage and IndexedDB). Use **My work → Download backup** now and then. Once the site is on GitHub Pages it also works offline after the first visit (`sw.js`).

## Publish on GitHub Pages

1. Upload every file in this folder to the root of the repo.
2. Go to **Settings → Pages**, set the source to **Deploy from a branch**, pick `main` and `/ (root)`, then save.
3. The site goes live at `https://<username>.github.io/<repo>/`.

## Changing the app icon

`icon.svg`, `icon-192.png`, `icon-512.png` and `apple-touch-icon.png` all use icon 26 (crossed needles and heart on black). To switch, copy `icons/icon-NN.svg` over `icon.svg` and re-export the PNGs at 192, 512 and 180 px, or ask Claude to swap them.

## Versions and updates

The version looks like `2026.12.2001`: year, month, day, then the update number for that day (01, 02, …).
It shows next to the app name and under Basics → About this app.

Every update includes a new `version.json`. The open app checks it every few minutes and whenever it is brought back to the screen.
When a newer version is on GitHub, a bar offers **Update now**: the app reloads in place and keeps the current drawing.
If the app is sent to the background with an update waiting, it updates itself quietly.
Always upload `version.json` together with `index.html`.

What changed in each version is listed in `CHANGELOG.md`, and inside the app: tap the version number at the top.
