# MOHRIX — personal portfolio (`mohrix.is-a.dev`)

Static site (HTML, CSS, vanilla JS). No build step, no dependencies, no tracking.
Served at **https://mohrix.is-a.dev/** from this repository (`mohrix/portfolio`) via GitHub Pages
(branch `main`, folder `/`, custom domain in `CNAME`, HTTPS enforced).

> The `mohrix/mohrix.github.io` repository is only a redirect to this domain.
> Project sites (e.g. `hadeel-special-gift`) stay at `https://mohrix.github.io/<repo>/`.

## Edit content
Everything personal lives in `assets/js/config.js`:
- `socials` — GitHub, Telegram, Discord, YouTube, LinkedIn (`""` = hidden)
- `email` — shown in Contact only when set
- `projects` — title, description, tags, repo, demo, image
- `i18n` — all English and Arabic text

## Deploy
Push to `main`. GitHub Pages rebuilds automatically (no Actions workflow needed).

## Domain
- `CNAME`: `mohrix.is-a.dev` → A records `185.199.108-111.153` (registered in `is-a-dev/register`, file `domains/mohrix.json`)
- Do **not** attach this domain to `mohrix/mohrix.github.io`: a custom domain on the user site exposes
  every project site under it (`/hadeel-special-gift/`, …), which is why the portfolio was moved to this repo.
