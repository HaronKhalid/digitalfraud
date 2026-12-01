# Digital Fraud Aware

Bilingual (Urdu / English) digital-fraud awareness website for the Digital Fraud Aware campaign.

## Run locally

This is a static website. Open `index.html` in a browser, or serve this folder with any static web server. No build step or backend is required.

## Deploy to GitHub Pages

1. Push this repository to GitHub on the `main` branch.
2. Open **Settings → Pages** in the repository.
3. Set **Build and deployment → Source** to **GitHub Actions**.
4. The included `.github/workflows/pages.yml` workflow deploys the site on every push to `main`.
5. After the workflow succeeds, open the Pages URL shown in the workflow deployment summary.

All website assets use relative paths, so the site works both at a domain root and under a GitHub project path.

## Project structure

- `index.html` — page content and metadata
- `css/style.css` — responsive layout and visual styling
- `js/main.js` — Urdu / English toggle and interactive controls
- `assets/` — campaign logo, post image, and Urdu fonts
- `posts/` — original campaign posts and video source assets
