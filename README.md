<div align="center">

# ✦ CREATIVE LAB

**Interactive tech-art — code as a medium.**

Algorithmic & fractal visuals · generative systems · pixel art
Built in the browser, running on math, open to read.

[![Live Gallery](https://img.shields.io/badge/▶_LIVE_GALLERY-FF1E1E?style=for-the-badge)](https://seven7949.github.io/creative-lab/)
[![License: MIT](https://img.shields.io/badge/License-MIT-0D1117?style=for-the-badge)](LICENSE)

<br/><br/>

<a href="https://seven7949.github.io/creative-lab/fractal-forge/">
<img src="fractal-forge/demo.gif" width="90%" alt="Fractal Forge — live zoom into the Mandelbrot set" />
</a>

<sub>↑ Fractal Forge, live. <a href="fractal-forge/demo.mp4">full-quality MP4</a> · <a href="https://seven7949.github.io/creative-lab/fractal-forge/">try it yourself</a></sub>

</div>

---

## Pieces

| | Piece | What it is | Stack | Status |
|---|---|---|---|---|
| 🌀 | **[Fractal Forge](https://seven7949.github.io/creative-lab/fractal-forge/)** | WebGL escape-time explorer — infinite zoom into the Mandelbrot & Julia sets, smooth continuous coloring, six cosine palettes, live seed-sculpting, shareable coordinates | WebGL · GLSL | **Live** |
| 🏜️ | **[Pixel Dunes](https://seven7949.github.io/creative-lab/pixel-dunes/)** | Generative sunset rendered as a living dot matrix — parallax dunes, a glowing sun, a rover with a pulsing beacon, and the code that paints it | Canvas · Halftone | **Live** |
| ⣿ | Generative Fields | Flow fields & particle systems — noise-driven agents, seed-based so every reload differs | Canvas · Noise | In progress |

## Fractal Forge

<p>
<img src="fractal-forge/preview.png" width="48%" />
<img src="fractal-forge/preview-julia.png" width="48%" />
</p>

A single self-contained HTML file — no build step, no dependencies. The fractal is computed per-pixel on the GPU in a GLSL fragment shader:

- **Smooth (continuous) iteration coloring** so bands don't posterize
- **IQ cosine palettes** — six themes, with an optional animated "flow"
- **Zoom-to-cursor** with iteration count that scales as you descend
- **Julia mode** — press `J`, then move the mouse to sculpt the seed `c` live
- **Shareable views** — the full location lives in the URL hash

### Controls

| Input | Action |
|---|---|
| Scroll | Zoom toward the cursor |
| Drag | Pan |
| `J` | Toggle Julia / Mandelbrot (then move mouse to sculpt the seed, click to lock) |
| `1`–`6` | Switch palette |
| `Space` | Toggle palette flow |
| `S` | Save a PNG |
| `R` | Reset view |

> Deep zoom is bounded by 32-bit float precision in the shader (~1e-6). Perturbation-based deep zoom is a planned upgrade.

## Pixel Dunes

<p align="center">
<a href="https://seven7949.github.io/creative-lab/pixel-dunes/"><img src="pixel-dunes/demo.gif" width="90%" alt="Pixel Dunes — generative dot-matrix sunset" /></a>
</p>

A generative scene painted entirely through a **halftone dot matrix**. The sky, sun, parallax dunes and a little rover are drawn to an offscreen buffer each frame, then resampled onto a grid of dots whose size tracks local brightness — the signature "it's made of dots" look. The on-screen code panel shows the kind of routine that paints it, with a live HUD. No assets, no dependencies; it's all math on a canvas.

## Run locally

Every piece is a static page — no build needed.

```bash
# from the repo root
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Served via **GitHub Pages** from the repo root (`main` branch, `/`). The gallery is `index.html`; each piece lives in its own folder and is linked from the gallery.

## License

[MIT](LICENSE) — use the code, learn from it, build on it.
