# Cube Timer

A simple speedcubing timer that runs entirely in the browser. No build step and no dependencies.

## Features

- Hold **Space** (or touch and hold) until the time turns green, release to start, press any key to stop
- Random 20-move 3x3 scramble for every solve
- Best, ao5, ao12, mean and solve count
- Solve history with +2, DNF and delete
- OLL (57) and PLL (21) case reference with diagrams and algorithms, plus search
- Solves are saved in your browser (`localStorage`)

## Files

| File | Purpose |
|---|---|
| `index.html` | Page layout |
| `style.css` | Dark theme and layout |
| `script.js` | Timer, stats, scrambles, and the OLL/PLL case data |

## Run locally

Open `index.html` in a browser.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `cube-timer`).
2. Upload these files to the repository root, or from this folder run:
   ```
   git init
   git add .
   git commit -m "Add cube timer"
   git branch -M main
   git remote add origin https://github.com/<your-username>/cube-timer.git
   git push -u origin main
   ```
3. In the repository go to **Settings, Pages**, set **Source** to *Deploy from a branch*, pick `main` and `/ (root)`, and save.
4. After a minute your site is live at `https://<your-username>.github.io/cube-timer/`.

## Notation

`R L U D F B` are face turns, `'` is counter-clockwise, `2` is a half turn. Lowercase `r l u d f b` are wide turns, `M` is the middle slice, and `x y z` are whole-cube rotations.
