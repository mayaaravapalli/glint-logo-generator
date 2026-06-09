# Glint — Glossy App Icon Generator

Type an app name, get a glossy, App-Store-ready icon. The icon is generated **purely from the name in code — no AI, no network**. Same name always produces the same icon.

![Glint](https://img.shields.io/badge/build-static-blue) ![No AI](https://img.shields.io/badge/AI-none-success)

## How it works

The icon is a pure function of `(name, seed, options)`:

- An **FNV-1a hash** of the name seeds a small PRNG that picks the gradient palette, gradient angle, and fallback glyph.
- The **glyph is chosen semantically** from a library of 32 hand-built SVG icons (cloud, bolt, flame, pulse, rocket, atom, …). e.g. `Nimbus → cloud`, `Forge → flame`, `Voltage → bolt`. No keyword match still yields a real, deterministic icon (never letters-only).
- The icon is composed as **inline SVG**: a superellipse "squircle" clip, a depth gradient, a glossy top sheen + corner highlight, a soft edge light, and the glyph with a subtle drop shadow.

## Features

- **Shapes** — squircle (true superellipse), rounded, circle
- **Symbol** — semantic icon, monogram, or two letters
- **Finish** — glossy or matte
- **12 curated palettes**, or let the name auto-pick one
- **Shuffle** — nudges the seed for fresh icon + palette variations
- **Download PNG** — exports a crisp 1024×1024 file
- Live size previews (96 / 60 / 40 / 24 px)

## Running locally

It's a single static file — no build step, no dependencies.

```bash
# any static server works, e.g.
python3 -m http.server 8755
# then open http://localhost:8755
```

Or just open `index.html` directly in a browser.

## Deploying

Zero-config static site. `index.html` lives at the repo root, so it works as-is on:

- **GitHub Pages** — Settings → Pages → deploy from `main` / root
- **Vercel** — import the repo, framework preset "Other", no build command
- **Netlify** — drag-and-drop or connect repo, publish directory `.`

## License

MIT
