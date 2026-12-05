# XMAS TREE

A game-style ASCII Christmas tree that turns into a QR code when you tap it.

- `index.html` — the whole site, self-contained (no external requests).
- Tree: 5-point ASCII star, five-tier fir, four silver garlands, wine-bordeaux
  ribbons with bows, and vivid ASCII ornaments (Santa, reindeer, gingerbread,
  bells, gifts, mittens, boots, wreath, baubles, LED bulbs).
- Palette: green / yellow / orange / pink / light blue switches the tree body.
- Background: falling six-armed snow crystals drawn on canvas.
- Tap the tree (or the top pill) to show the QR code, tap again to return.

QR encoding uses [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)
by Kazuhiko Arase (MIT), inlined at build time.

Build: `python3 build.py` (inlines the vendored library into `index.html`).
