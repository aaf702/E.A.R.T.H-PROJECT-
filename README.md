# E.A.R.T.H. — Wiki Poetics Visual Archive

A CRT-inspired visual archive that displays images from the public Are.na channel:

**[chaski-_/wiki-poetics](https://www.are.na/chaski-_/wiki-poetics)**

## Website

https://aaf702.github.io/E.A.R.T.H-PROJECT-/

## How it works

- Reads the channel through the public Are.na API v3.
- Requests 24 channel items per page and keeps image blocks.
- Preloads up to 8 images with a maximum of 3 image downloads at once.
- Shuffles images from each fetched page and transitions between them.
- Links each displayed image to its Are.na block and, when available, its original source.
- Includes saved items, previous/next controls, pause/resume, and Arabic/English interface text.

The page no longer loads the Wikipedia/Wikimedia image sources or the CLIP model.

## Run locally

Open `index.html` in a modern browser with an internet connection. If browser restrictions interfere with local-file requests, serve the folder with a small local HTTP server.

## Assets and dependencies

- `index.html` — the website.
- `.nojekyll` — keeps GitHub Pages from applying Jekyll processing.
- `Earth.gif` and `Coloured Candles.mb3.mp3` are loaded from the original public archive repository.
- The image feed is supplied live by Are.na. Its public channel API and image hosts must be reachable from the browser.

The channel is public and the site reads it without an API token. API availability and channel visibility can affect image loading.
