# Pose Mannequin

A free, poseable 3D mannequin for figure-drawing reference. It runs entirely in the browser (`index.html` plus the `models/` folder, using three.js from a CDN), so any static host works.

## Features
- Three models: a classic wooden artist's mannequin, and realistic male and female bodies
- Click any body part and drag the rotation rings, or use the Bend / Twist / Side sliders
- Finger curl (open hand → fist) on the realistic models
- Optional T-shirt, pants and shoes with adjustable colours
- Realistic joint-limits toggle
- Move or lift the whole body (select Hips → Move body)
- 12 preset poses, mirror left/right, flip pose, snap to floor, undo/redo
- Save poses in the browser, export/import them as a `.json` file
- Camera presets (front, side, ¾, top, worm's-eye, bird's-eye), adjustable lens for perspective
- Movable key light with shadows, adjustable colours, PNG screenshot, hide-UI mode

## Host it free on GitHub Pages
1. Create a new **public** repository on github.com (for example `pose-mannequin`).
2. Upload `index.html`, the `models` folder and this README to it: **Add file → Upload files → Commit**.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
4. After a minute your site is live at `https://<your-username>.github.io/pose-mannequin/`.

Other free options: drag the folder onto [Netlify Drop](https://app.netlify.com/drop), or use Cloudflare Pages.

## Credits
Realistic models: "Universal Base Characters" by [Quaternius](https://quaternius.com), CC0 (public domain). See `models/LICENSE-Quaternius.txt`. Textures were stripped and the body normal maps converted to JPG to keep the site small.

## Run locally
Open a terminal in this folder and run `python -m http.server`, then visit http://localhost:8000.
