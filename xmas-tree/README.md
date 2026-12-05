# XMAS TREE

A real-time 3D Christmas tree that morphs into a QR code when you tap it.

- `index.html` — the whole site, self-contained (three.js r158 and
  qrcode-generator are inlined at build time; the page makes no network request).
- **3D scene**: a six-tier fir built from scalloped cone skirts plus ~1,600
  needle sprigs, a wide wine-bordeaux ribbon spiralling around the tree with a
  bow, four silver mallows tucked under the ribbon, a large pointed gold star,
  and ~55 hanging ornaments (baubles, Santa, reindeer, gingerbread man, bells,
  gifts, mittens, boots, wreath, candy cane) plus LED lights and presents.
  Everything is lit by real lights (key / rim / fill / hemisphere / star point)
  with a PMREM environment, so the shading, highlights and depth come from
  normals and light rather than from painted gradients.
- **Interaction**: the tree turns slowly on its own; drag (mouse or touch) to
  rotate it 360° and to tilt the camera, then it eases back into the idle spin.
- **Tap → QR**: the tree dissolves into ~2,700 coloured particles that fly and
  settle into the QR module grid. There is **no white card** — the QR is drawn
  as bright tiles in the tree's own colours (mint, silver, gold, rose, cyan,
  pink) on the black night sky, which doubles as the quiet zone. Tap again to
  rebuild the tree.
- **QR target**: `https://maps.app.goo.gl/uaoZJqQ4v68icHpUA?g_st=ic`
  (33×33 modules, ECC M, 4-module quiet zone). Verified by decoding the rendered
  canvas with zxing-cpp (inverted) and OpenCV.
- Background: falling six-armed snow crystals on a 2D canvas; they are kept out
  of the QR area so the quiet zone stays clean.

Build: `python3 build.py` (inlines `vendor/three.min.js` and
`vendor/qrcode-generator.js` into `index.html`).

Libraries: [three.js](https://threejs.org) (MIT) and
[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by
Kazuhiko Arase (MIT).
