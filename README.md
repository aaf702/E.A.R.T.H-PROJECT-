# E.A.R.T.H. — Wiki Poetics edition

## Files
- `earth_crt_smooth.html` — the website.

## What it does
- Displays captioned images from the public Are.na channel **Wiki Poetics**.
- Loads one small page from the Are.na API at a time (24 blocks per page); it does not mass-download the entire channel.
- Preloads up to 8 images with at most 3 simultaneous image requests, then crossfades between ready images.
- Each image links back to its Are.na block. When an original source URL is available, an additional source link is shown.

## Run
1. Keep `earth_crt_smooth.html` and your music file in the same folder.
2. The audio filename referenced by the HTML is `Coloured Candles.mb3.mp3`.
3. Open the HTML in a modern browser while connected to the internet.
4. Press **Space** or click the start button. Use **Right Arrow** or double-click the image to skip.

## Notes
- The channel is loaded live from Are.na; images are not bundled locally.
- The Are.na API and image hosts must be reachable from the browser.
- The referenced music file is not included in this repository yet.
- Image source licenses may vary. Use the Are.na block/original source links to inspect attribution and license before republishing.
