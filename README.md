# Satya Ranjan Jena — Portfolio

Static single-page portfolio ready to host on **GitHub** and deploy on **Vercel** with zero build step.

## What's inside

```
satya-portfolio/
├── index.html                 # Main portfolio page (optimized, ~78 KB)
├── assets/
│   ├── satya-portrait.jpg     # Extracted & compressed portrait (800×1060, metadata stripped)
│   └── favicon.svg            # Crisp SJ monochrome favicon
├── vercel.json                # Security headers & long-term asset caching
├── robots.txt                 # Search engine crawler config
├── sitemap.xml                # Sitemap template (update domain after deploy)
├── .gitignore
└── README.md
```

## Deploy to GitHub + Vercel

### Option A — Upload via Browser (easiest, no Git required)
1. Create a new public repository on [github.com/new](https://github.com/new) (e.g. `satya-portfolio`).
2. Click **uploading an existing file** and drag all files and the `assets/` folder into the repository, then commit.
3. Go to [vercel.com/new](https://vercel.com/new), import your GitHub repository, leave **Framework Preset** as **Other** (no build command or output directory needed), and click **Deploy**.

### Option B — Push via Git CLI
```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/satya-portfolio.git
git push -u origin main
```
Then import the repo in [vercel.com/new](https://vercel.com/new) and deploy.

## Post-deploy checklist (2 minutes)

1. **Update live URL for SEO & social previews** — replace `./` / `YOUR-DOMAIN` with your deployed Vercel URL (e.g. `https://satya-portfolio.vercel.app`) in:
   - `index.html`: `canonical`, `og:url`, `og:image`, `twitter:image`, and JSON-LD `"image"` (social link previews require full `https://` URLs)
   - `sitemap.xml`: `<loc>`
   - `robots.txt`: uncomment and update the `Sitemap:` line
2. **Add your GitHub, LinkedIn & Resume** — uncomment the links block inside `.actions` in `index.html` and drop your CV at `assets/resume.pdf`.
3. **Verify your contact email** — double-check `sat.ya.ranajann@gmail.com` appears as intended across hero, contact section, JSON-LD, and JS copy button.

## Improvements included

- Extracted 5× duplicated base64 portrait (`~1.17 MB` inline bloat with C2PA metadata) into one clean `assets/satya-portrait.jpg` (`~100 KB`).
- Fixed scroll-reveal flash so sections fade in smoothly when JS is active and stay visible if JS is disabled.
- Added missing `.skyline .win.dim` window depth rule and `Libre Franklin` font weight `700`.
- Added light/dark theme toggle (persisted in `localStorage`, defaults to system preference).
- Added scroll progress hairline and active section highlight in the sticky nav.
- Added explicit image dimensions (`width`/`height`) and `fetchpriority="high"` to prevent layout shift.
- Added dark-mode-safe print stylesheet, `Escape` key flip-back, `vercel.json`, `robots.txt`, and `sitemap.xml`.
