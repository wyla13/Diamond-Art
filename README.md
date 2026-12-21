# Diamond Art Studio — installable web app (PWA)

Diamond Art Studio as a home-screen app for iPhone/iPad and Android that works offline.

**Live site (GitHub Pages):** https://wyla13.github.io/Diamond-Art/

## Install on a phone

- **iPhone / iPad:** open the URL above in **Safari** → **Share → Add to Home Screen** → Add. Launch from the icon: full-screen, works offline after the first load.
- **Android:** open the URL in **Chrome** → **⋮ → Install app** (or *Add to Home screen*).

Progress is saved on the device (localStorage) and auto-resumes. The installed iPhone app keeps its own storage — continue from the home-screen icon. Deleting the icon / clearing website data removes saved progress.

## Files

| File | What it is |
|---|---|
| `index.html` | The installable app (built from `diamond-art-studio.html` by `build-pwa.js` — don't edit by hand). |
| `diamond-art-studio.html` | The original single-file app (works offline from disk too). Source for the build. |
| `manifest.webmanifest` | App name, colors, icons (192/512 + maskable). |
| `sw.js` | Offline service worker (caches the app shell). Generated — cache version = hash of `index.html`. |
| `icons/` | `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`. |
| `build-pwa.js` | Rebuilds `index.html` + `sw.js` from `diamond-art-studio.html`. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |

## GitHub Pages

1. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save.
2. The site appears at `https://<user>.github.io/Diamond-Art/` after a minute or two.

## Updating the app

1. Edit `diamond-art-studio.html`.
2. Run `node build-pwa.js` (regenerates `index.html` + `sw.js`; the cache version bumps automatically).
3. Commit + push. Installed phones pick up the new version the next time they open the app online (reopen once if needed).

## Hosting elsewhere

The folder is plain static files — drag it onto Netlify Drop, Cloudflare Pages, Vercel, etc. No build step needed on the host.
