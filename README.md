# Ink Practice

A tattoo practice app that runs in the browser. Everything is in one page with no build step.

- **Library:** 1,080 designs (108 motifs, including Japanese & Chinese, Korean, anime-style and love & meaning collections, × 5 styles × solo or framed). Each one breaks down into step-by-step drawing stages with tips.
- **Practice:** trace any design on a canvas, at any step, with template opacity, brush, eraser, undo and a session timer.
- **Stencil:** turn a drawing or photo into stencil lines (outline or solid), mirror it and set the print size.
- **Log:** track practice sessions, total hours, day streak and the last 14 days.
- **Basics:** line weight, drills, needle groupings, safety and getting an apprenticeship.

Favorites, completed designs and the practice log are saved in your browser (localStorage).

## Publish on GitHub Pages

1. Upload every file in this folder to the root of the repo.
2. Go to **Settings → Pages**, set the source to **Deploy from a branch**, pick `main` and `/ (root)`, then save.
3. The site goes live at `https://<username>.github.io/<repo>/`.

## Changing the app icon

`icon.svg`, `icon-192.png`, `icon-512.png` and `apple-touch-icon.png` all use icon 26 (crossed needles and heart on black). To switch, copy `icons/icon-NN.svg` over `icon.svg` and re-export the PNGs at 192, 512 and 180 px, or ask Claude to swap them.
