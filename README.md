# Before I Meditate

A home-screen meditation companion. Static files only: no build step.

## Deploy (GitHub Pages)
1. Create a new repo on GitHub and upload everything in this folder (keep the `icons` folder).
2. Repo → Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save.
3. After a minute it's live at `https://<username>.github.io/<repo>/`.

Any static host works (Netlify, Vercel, Cloudflare Pages); it needs HTTPS for offline support.

## Install on iPhone
1. Open the URL in **Safari**.
2. Share → **Add to Home Screen** → Add.
3. Open it once while online; after that it works offline.

## Updating
Edit `index.html`, then bump `V` in `sw.js` (e.g. `bim-v2`) so phones pick up the new version.
The app refreshes its cache in the background, so a change shows up on the second launch.
