# Cube Timer

A speedcubing timer that runs entirely in the browser. The whole site is **one file**: `index.html`. No build step, no dependencies.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `cube-timer`).
2. Click **Add file, Upload files** and drag **`index.html`** into the page (not a folder and not a zip). Commit it.
3. Go to **Settings, Pages**. Under **Build and deployment** choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/cube-timer/`.

`index.html` must sit in the root of the repository, not inside a folder.

## Features

- Hold **Space** (or touch and hold) until the time turns green, release to start, press any key to stop
- Random 20-move scramble, best, ao5, ao12, mean
- Solves panel on the right; click a solve to see its scramble and set +2, DNF or delete
- Algorithms tab: all 57 OLL and 21 PLL cases with diagrams, algorithms, search and filters
- Solves are saved in your browser (`localStorage`)
