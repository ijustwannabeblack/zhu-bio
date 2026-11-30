# zhu bio

A static personal bio page with Discord presence (Lanyard) and Spotify integration.

## Files

- `index.html` — the page
- `style.css` — all styling
- `script.js` — presence, Spotify, badges, effects
- `assets/` — profile picture, cursor, TikTok icon
- `discord/` — status icons
- `badges/` — badge images + `badges.json` manifest

## Run locally

```bash
node server.js
# or: python3 -m http.server 3000
```

Then open <http://localhost:3000>.

## Customize

- **Profile / bio** — edit the text in `index.html` and the bio string in `script.js`.
- **Avatar** — replace `assets/PFP.jpg`.
- **Cursor** — replace `assets/cursor.png`.
- **Socials** — edit the links in the `profile-footer` section of `index.html`.
- **Badges** — drop images into `badges/` and list their filenames in `badges/badges.json`.
- **Background video** — add `assets/background.mp4` (optional; the page works without it).

## Deploy

It is a plain static site, so any static host works (Cloudflare Pages, GitHub Pages, Netlify, Vercel).
No server, database, or authentication is required.

The live site is deployed on Cloudflare Workers (`wrangler.jsonc`):

```bash
npx wrangler deploy
```

Live at <https://larpifyy.asia> and <https://www.larpifyy.asia>.
