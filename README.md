# Ashraf Talukder — portfolio site

A single-page static site (plain HTML/CSS/JS, no build step).

## Edit
All content lives in `index.html`:
- Hero, key figures, credentials, contact: plain HTML near the top.
- Services, selected work, experience, toolkit: the `services`, `cases`, `jobs` and `skills` arrays in the `<script>` at the bottom.

Preview locally: open `index.html` in a browser, or run `python3 -m http.server` in this folder.

## Deploy
- **GitHub Pages:** push to a repo, then Settings → Pages → Deploy from branch `main` / root. The included `.github/workflows/pages.yml` also deploys on every push to `main` if you choose "GitHub Actions" as the Pages source.
- **Netlify / Vercel / Cloudflare Pages:** import the repo; no build command, publish directory is the repo root.
