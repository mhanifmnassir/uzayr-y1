# Uzayr Year 1 Tracker (installable web app)

Files: index.html, manifest.json, sw.js, icons/. Upload the whole folder as-is.

## Host free on GitHub Pages
1. github.com -> New repository, e.g. `uzayr-y1` (Pages on a free account needs the repo to be Public).
2. Add file -> Upload files -> drag in everything from this folder (keep the icons folder) -> Commit.
3. Settings -> Pages -> Source: "Deploy from a branch", Branch: main, folder: / (root) -> Save.
4. After about a minute the site is at https://<your-username>.github.io/uzayr-y1/

## Or Cloudflare Pages / Netlify (no repo needed)
- Cloudflare: dash.cloudflare.com -> Workers & Pages -> Create -> Pages -> Upload assets -> drag this folder.
- Netlify: app.netlify.com/drop -> drag this folder.

## Install on iPhone
Open the site in Safari -> Share -> Add to Home Screen. It opens full screen with its own icon and works offline.

## Updating later
Change index.html, bump VERSION in sw.js (v1 -> v2), upload again.
Progress saves on each phone. Use "Share progress" to send your ticks to another phone as a link.
