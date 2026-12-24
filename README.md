# CarouselForge

**Live demo:** https://iuga-tech.github.io/carouselforge/

Make editorial Instagram carousels (4:5, 1080×1350) in your browser.
Free, open source, **100% local** — no account, no server, no uploads,
no API keys, no tracking. Your text never leaves your machine.

Born from [@thewillledger](https://www.instagram.com/thewillledger/):
every carousel on that page is forged here.

## Templates
1. Ledger (cream/gold) — editorial
2. Noir (black/white) — premium
3. Paper (white/ink) — clean
4. Tweet card — screenshot style
5. Big Type — huge headline
6. Big Number — stat hook
7. Quote — centered serif
8. Listicle — numbered steps
9. Contrast — red/black alert
10. Gradient — purple/orange

## Use
Open `index.html`. That's it. Works offline.

1. Pick a template.
2. Type your slides — one block per slide, separated by a line with `---`.
   First line of a slide = headline, rest = body.
3. Set your handle + pillar label.
4. Export all PNGs — downloads a ZIP of 1080×1350 slides.

Drafts (text, template, handle, pillar) stay in this browser via localStorage.

## Security by design
- Zero dependencies, zero network calls, zero eval.
- Strict Content-Security-Policy (`default-src 'self'`).
- All rendering on `<canvas>`; user text is drawn, never injected as HTML.
- Nothing to breach: there is no backend.

## License
MIT. Star it if it saved you an hour. ⭐
