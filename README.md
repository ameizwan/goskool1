# GoSkool — School Kids Tracking (PWA)

Track a child across the full school day: **home → bus → school → religious school (KAFA) → bus → home**.
Static PWA — plain HTML/CSS/JS, no build step, no dependencies.

## Deploy: GitHub → Cloudflare Pages (auto-deploy on push)

1. Push these files to a GitHub repo **at the repo root** (index.html must be at the top level).
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
3. Pick the repo, then set:

   | Setting                  | Value            |
   |--------------------------|------------------|
   | Framework preset         | **None**         |
   | Build command            | *(leave empty)*  |
   | Build output directory   | **/**            |
   | Root directory           | **/** (default)  |

4. **Save and Deploy.** Live at `https://<project>.pages.dev`.
5. Every `git push` to the production branch now redeploys automatically.

Custom domain later: project → **Custom domains** → e.g. `goskool.ctwoe.com`.

## Files
- `index.html` — the full app (parent + driver views).
- `manifest.webmanifest` + `icons/` — installable to home screen (Add to Home Screen / Install).
- `sw.js` — service worker; caches the shell so the app opens **offline**.
- `_headers` — security headers + icon caching (Cloudflare reads this automatically).
- `_redirects` — serves `index.html` for any path.
- `robots.txt`.

> If you instead nest the app inside a subfolder of the repo, set **Build output directory** to that folder name (e.g. `goskool-cf`) instead of `/`.

## Notes
- The map is a stylised placeholder (no API key needed). For live GPS, drop a Google Maps embed into the `#trackMap` element and feed it the Bluetooth-token / driver location.
- State is per-browser via `localStorage`. A shared backend (e.g. Firebase) is needed for real parent↔driver sync.
