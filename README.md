# CarouselForge

Make editorial Instagram carousels (4:5, 1080×1350) in your browser.
Free, open source, **100% local** — no account, no server, no uploads,
no API keys, no tracking. Your text and images never leave your machine.

Born from [@thewillledger](https://www.instagram.com/thewillledger/):
every carousel on that page is forged here.

## Use
Open `index.html`. That's it. Works offline.

1. Pick a template (Ledger, Noir, Paper).
2. Type your slides — one block per slide, separated by a line with `---`.
   First line of a slide = headline, rest = body.
3. Set your handle + pillar label.
4. Export PNGs, post them in order.

## Security by design
- Zero dependencies, zero network calls, zero eval.
- Strict Content-Security-Policy (`default-src 'self'`).
- All rendering on `<canvas>`; user text is drawn, never injected as HTML.
- Nothing to breach: there is no backend.

## License
MIT. Star it if it saved you an hour. ⭐
