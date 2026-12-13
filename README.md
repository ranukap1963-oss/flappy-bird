# Power Babe

A touch-friendly, Flappy Bird–inspired web game. Tap to flap a little coral bird through the gaps between tree trunks while the sky slowly turns from day to night.

![Power Babe icon](icons/icon-192.png)

## Features

- **One-tap controls**: tap anywhere on a phone, or click on a computer.
- **Three modes**: Easy, Normal and Hard each change the gap size, speed and gravity.
- **Medals**: Bronze at 10, Silver at 20, Gold at 40 and Platinum at 80.
- **Day-to-night cycle**: sunset, stars and a moon, then dawn.
- **Installable PWA**: add it to your home screen and play offline.

## Project layout

```
index.html              the whole game (HTML, CSS and canvas JS in one file)
manifest.webmanifest    PWA manifest (name, colours, icons)
sw.js                   service worker that caches the game for offline play
vercel.json             headers for the service worker, manifest and icons
icons/                  app icon (SVG source + PNG sizes, maskable, apple-touch, favicon)
```

There's no build step and there are no dependencies.

## Run locally

A service worker needs `http://localhost` (not `file://`), so serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8080
```

Then open http://localhost:8080 (or the address `serve` prints).

## Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/ranukap1963-oss/flappy-bird)

Or, by hand:

1. In Vercel, choose **Add New → Project** and import this repository.
2. Leave **Framework Preset** as **Other**. Leave the build command and output directory empty, because the site is served from the repo root.
3. Click **Deploy**.

With the CLI: `npx vercel` for a preview, then `npx vercel --prod`.

## Installing the app

- **Android / Chrome / Edge**: open the site and tap **Install app** on the menu, or use the browser's *Install* option.
- **iPhone / iPad (Safari)**: tap **Share**, then **Add to Home Screen**.

## Releasing an update

When you change `index.html` or any icon, bump `VERSION` in `sw.js` (e.g. `v1` → `v2`) so installed copies pick up the new files.
