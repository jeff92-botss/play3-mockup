# play3-mockup

A demo one-page mockup of a local trade-services site. The page lists air-conditioning service, wiring, plumbing, and renovation, and it can switch between English and Chinese. It is a mockup for illustration only.

This site is not affiliated with, endorsed by, or published by the business it depicts. It is a demo only.

The page is marked `noindex, nofollow`. `robots.txt` disallows all crawlers.

## What it looks like

These previews were rendered headless in Chromium at desktop and mobile width. They show the header and the services block. The call button, street address, and contact block sit outside the frame.

<img src="docs/header-desktop.png" alt="Desktop header of the demo page, with the illustration banner, name, service summary, and language toggle" width="960">

<img src="docs/header-mobile.png" alt="The same header at mobile width" width="390">

<img src="docs/services-desktop.png" alt="Services block at desktop width: aircond service and repair, wiring, plumbing, and renovation" width="960">

<img src="docs/services-mobile.png" alt="The services block at mobile width" width="390">

## View it locally

Open `index.html` in a browser.

Or serve this folder:

```bash
python3 -m http.server
```

Then open `http://127.0.0.1:8000`. The header buttons switch language. `?lang=zh` opens the Chinese copy directly.

## Structure

- `index.html` — the page: markup, styles, and the English / 中文 toggle.
- `robots.txt` — tells every crawler to stay out.
- `.nojekyll` — empty marker so GitHub Pages serves the files without Jekyll.
- `docs/` — the preview images embedded above.

## Built with Grok Build

This mockup was built with Grok Build agents.

## License

MIT. See [LICENSE](LICENSE).
