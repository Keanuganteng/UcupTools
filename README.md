# UcupTools

**Boost Your Gaming Experience.**

UcupTools is a free, browser-only suite of gaming utilities — a Roblox Optimizer, a Valorant Optimizer, an FPS Calculator, a Meme Maker, and a Sensitivity Finder — built with plain HTML, CSS, and vanilla JavaScript. No backend, no build step, no frameworks.

## ✨ Features

- 🧱 **Roblox Optimizer** — graphics recommendations, FPS tips, and a full Windows/AMD/NVIDIA/memory/CPU checklist with a live performance score
- 🎯 **Valorant Optimizer** — competitive settings checklist, graphics recommendation, Windows/mouse/network tweaks
- 📊 **FPS Calculator** — estimates average FPS, 1% low, and 0.1% low from your CPU/GPU/RAM/resolution/quality
- 🖼️ **Meme Maker** — upload an image, add draggable top/bottom text, and download as PNG
- 🖱️ **Sensitivity Finder** — eDPI & cm/360 calculator with conversions across Valorant, CS2, Roblox, Apex Legends, and Rainbow Six Siege
- 🔎 Instant, no-reload search across every tool
- ⭐ Favorites saved locally (LocalStorage)
- 🌗 Dark/light mode toggle with persisted preference
- 📱 Fully responsive, installable as a PWA, and works offline (aside from optional web fonts)

## 📁 Folder Structure

```
UcupTools/
├── index.html
├── about.html
├── 404.html
├── roblox.html
├── valorant.html
├── fps-calculator.html
├── meme-maker.html
├── sensitivity-finder.html
├── manifest.json
├── robots.txt
├── sitemap.xml
├── favicon.ico
├── README.md
└── assets/
    ├── css/
    │   ├── style.css
    │   ├── responsive.css
    │   └── animation.css
    ├── js/
    │   ├── app.js
    │   ├── theme.js
    │   ├── search.js
    │   ├── favorites.js
    │   └── tools/
    │       ├── roblox.js
    │       ├── valorant.js
    │       ├── fps.js
    │       ├── meme.js
    │       └── sensitivity.js
    └── img/
        ├── og-cover.png
        └── icons/
```

## 🚀 Installation (local)

1. Download or clone this repository.
2. Open `index.html` directly in your browser — **no build tools or server required.**

Optional (for a local dev server, e.g. to test PWA installability):

```bash
# Python 3
python3 -m http.server 8000

# then visit http://localhost:8000
```

## ☁️ Deploying to GitHub Pages

1. Create a new GitHub repository (e.g. `UcupTools`).
2. Push the contents of this folder to the repository's root:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: UcupTools"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In your repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. After a minute or two, your site will be live at:
   `https://<your-username>.github.io/<your-repo>/`

> If you deploy at a custom domain or a subpath, update the `canonical`, Open Graph `og:url`, `sitemap.xml`, and `robots.txt` URLs to match.

## 🎨 Customization

- **Colors** — all design tokens live at the top of `assets/css/style.css` under `:root` (e.g. `--color-primary`, `--color-bg`, `--color-card`).
- **Tool catalog** — the list of tools shown on the homepage/search/favorites is defined once in `assets/js/app.js` (`CATALOG` array). Add a new tool there and it will automatically appear in search, the homepage grids, and favorites.
- **Navigation** — sidebar and top navigation links are plain HTML in each page; update them in one page and mirror the change across the others (or use find-and-replace across all `.html` files).
- **Benchmark data** — FPS Calculator tables live in `assets/js/tools/fps.js`; sensitivity yaw constants live in `assets/js/tools/sensitivity.js`.

## ♿ Accessibility

- Semantic HTML5 landmarks (`header`, `main`, `footer`, `aside`)
- ARIA labels on icon-only buttons and live regions for toasts
- Visible keyboard focus states throughout
- `prefers-reduced-motion` respected for all animations
- Skip-to-content link on every page

## 🧰 Tech Stack

HTML5, CSS3 (custom properties, Grid, Flexbox), and vanilla JavaScript (ES6+). No React, Vue, Bootstrap, Tailwind, or backend of any kind.

## 📄 License

This project is released under the MIT License. You are free to use, modify, and distribute it for personal or commercial projects.

```
MIT License

Copyright (c) 2026 UcupTools

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
