# TIPO2 Deploy-Ready Package

This package is ready to deploy to GitHub Pages.

## Files
- `index.html` — main page. GitHub Pages will open this automatically.
- `case-tipo.html` — same page, kept for direct case URL access.
- `404.html` — fallback page for GitHub Pages.
- `assets/tipo/` — all visual assets used by the page.

## How to deploy to GitHub Pages

1. Unzip this package.
2. Upload **all files inside `tipo2_deploy_ready/`** to the root of your GitHub repository.
3. Make sure the repository contains:
   - `index.html`
   - `assets/tipo/...`
4. Go to GitHub repository Settings → Pages.
5. Select:
   - Branch: `main`
   - Folder: `/root`
6. Wait for GitHub Pages to rebuild.
7. Open your deployed URL.

## Important
Do not upload the parent folder as a nested folder unless your GitHub Pages URL points to that folder.
The common deployment issue is uploading:
`tipo2_deploy_ready/index.html`
inside another folder, causing GitHub Pages to miss `index.html` at root.
