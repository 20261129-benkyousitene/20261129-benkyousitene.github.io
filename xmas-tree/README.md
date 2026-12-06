# XMAS TREE

A real-time 3D Christmas tree made of ASCII dots that turns into a QR code when you tap it.

- `index.html` — the whole site, self-contained (no network requests at all).
- **Scene**: one wide cone of foliage in a deep Christmas green drawn as ~51,000 depth-sorted
  ASCII dots, an inner shell for the dive, three silver-white tinsel strands that cross the
  tree from the left edge to the right with a slight downward slope, four wine-red velvet
  swags (two rounded arches across the front per row, hanging in a catenary), 14 gold bells,
  33 vivid round baubles hung in front of the drapes, Santa / reindeer / mitten motifs, gift
  boxes, light strings, one lap of thick silver fur around the floor (tree → fur → presents),
  vivid ribboned presents standing in front of it, and a neon-yellow star pinned to the apex.
- **Camera**: a true 3D camera (eye / forward / right / up plus a focal length). Drag with a
  mouse or a finger to spin the tree through 360°, and it eases back into a slow idle turn.
  Touch drag and mouse drag are handled on separate event paths so iOS Safari cannot swallow
  the gesture.
- **Magic air**: slow-drifting motes with breathing envelopes, faint ribbons of light that
  circle the tree and fade in and out, and a softly breathing aura behind the tree.
- **Tap → QR**: the camera rises to a top-down view that keeps the whole tree top and its star
  in frame, then dives through the apex into the dark inside of the tree, where the QR code
  (mint modules on black, gold finder patterns, no white card) is drawn on a horizontal plane.
  Tap again to fly back out. The code points to https://maps.app.goo.gl/uaoZJqQ4v68icHpUA?g_st=ic
- Source of truth and design notes live with the author; this repository only hosts the build.
