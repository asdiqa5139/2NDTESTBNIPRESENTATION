# Medic Alchemy — Scroll-Film Presentation

A cinematic, scroll-scrubbed presentation of the Medic Alchemy BNI referral pitch. The whole
hero is one continuous film — raw botanical matter falling, dissolving into amber, and settling
into a single bottle — that scrubs frame-by-frame as you scroll, then resolves into the pitch
content below (the three referral situations, the central-purchasing hub, partners, the ask,
and the closing line).

## Running it

**This page must be served over HTTP — it will not work from `file://`.** The film is 361
pre-extracted JPEG frames drawn on a `<canvas>`, fetched by JavaScript; browsers block those
fetches from the local filesystem.

- **Hosted (recommended):** enable GitHub Pages — Settings → Pages → deploy from the default
  branch, root folder. The Pages URL then serves `index.html`.
- **Locally:**
  ```bash
  python -m http.server 8000
  # then open http://localhost:8000
  ```

## How it works

- **Canvas frame scrubber.** 361 frames (`frames/f_0001.jpg` … `f_0361.jpg`) drawn on a canvas
  via an `ImageBitmap` sliding window, so decode stays off the main thread and scrubbing is
  smooth. The playhead is lerped and tied to scroll progress.
- **Lenis smooth scroll** eases the whole document, so the film, the beats and the content
  sections all ride on smoothed input.
- Respects `prefers-reduced-motion`; the loader gates the first paint until frames are ready.

## What's in here

```
index.html      the whole page (markup + styles + the scrubber engine)
frames/         361 JPEG frames of the film (~14 MB)
assets/         logo, favicon, partner wall, and badge icons (WebP)
```

Lenis and the fonts (Fraunces, Inter) load from CDNs, so the intended look needs an internet
connection; without it the page still runs with system fonts and native scroll.

## Notes

- The film is an abstract brand piece — no factory, machinery, or people, and the bottle glass
  is intentionally blank. Medic Alchemy's business is healthcare **supply and distribution**,
  which is what the pitch content positions.
