# EcoLight – Homepage Mock‑Up

This is a single‑page mock‑up for the EcoLight NGO website. It uses your provided images (`logo.png`, `billl.png`, `flyer.png`) and is designed as a clean, professional landing page.

## What's included
- `index.html` – homepage with navbar, hero, intro, services, get involved, and contact sections
- `styles.scss` – source SCSS with nesting and breakpoints
- `styles.css` – compiled CSS (do not edit directly)
- Images – referenced from the same folder: `logo.png`, `billl.png`, `flyer.png`
- `package.json` – scripts to build/watch SCSS

## How to open
On Windows:
1. Open this folder in VS Code.
2. Double‑click `index.html` to open it in your default browser.
   - Optional: Install the "Live Server" extension in VS Code and click "Go Live" for auto‑reload.

## Customize
- Replace text in `index.html` with your own copy as needed.
- Swap images by keeping the same filenames or updating the `src` paths in the HTML and the hero background in `styles.scss` (search for `billl.png`).
- Colors are defined as CSS variables at the top of `styles.css`.

## Use SCSS

Option A – npm scripts (recommended):

1. Open a terminal in this folder.
2. One-time install (already run here, but safe to run again):

```powershell
npm install --no-audit --no-fund
```

3. Build once:

```powershell
npm run build
```

4. Or watch for changes during editing:

```powershell
npm run watch
```

Option B – VS Code Live Sass Compiler extension:

- Install the extension and click “Watch Sass” to auto-compile `styles.scss` to `styles.css`.

## Notes
- All buttons/links for Donate, Volunteer, and Contact are mock links for presentation only.
- The page is responsive and includes a simple mobile menu.

## Deploy to GitHub Pages

1) Create an empty repo on GitHub (no files).

2) In PowerShell, push your local folder (replace YOUR-USER/YOUR-REPO):

```powershell
Set-Location "c:\Users\Azer Khadhraoui\Desktop\siteAnglais"; 
git init; git add .; git commit -m "Initial site + Pages workflow"; 
git branch -M main; 
git remote add origin https://github.com/YOUR-USER/YOUR-REPO.git; 
git push -u origin main
```

3) The included workflow `.github/workflows/deploy.yml` will:
- Build `styles.scss` → `styles.css`
- Package the site into `dist/`
- Deploy to GitHub Pages automatically

4) After the first run finishes, your site URL will be shown in the Actions log and under Settings → Pages.

Custom domain? Add a `CNAME` file at the repo root with your domain name and configure DNS to GitHub Pages.
