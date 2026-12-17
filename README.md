# MLSI-Health 2027 — IEEE CEC 2027 Workshop

Single-page static website for the **IEEE CEC 2027** workshop:

> **Machine Learning and Swarm Intelligence for Healthcare Scheduling and Resource Allocation**  
> **July 25–28, 2027 · Edinburgh, Scotland, UK**

Everything is bundled in a **single `index.html` file** (no build step, ready for direct GitHub Pages deployment).

## Files

- `index.html` — Complete single-page website (HTML + inline CSS + lightweight hero swarm animation)
- `assets/ieee-cec-2027-logo.png` — Official IEEE CEC 2027 logo (downloaded from `https://ieeecec.org/2027`)
- `assets/favicon.svg` — Browser tab icon

## Preview Locally

Double-click `index.html`, or run:

```bash
python3 -m http.server 8765
```

and open `http://127.0.0.1:8765`.

## Deploy to GitHub Pages (3 Steps)

1. Create a public GitHub repository (e.g., `cec2027-mlsi-health`).
2. Upload `index.html` and `assets/` to the `main` branch.
3. Go to **Settings → Pages → Build and deployment**, pick **Deploy from a branch** → `main` / `/ (root)` → **Save**.
