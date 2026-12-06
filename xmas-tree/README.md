# XMAS TREE

A real-time 3D Christmas tree made of ASCII dots that turns into a QR code when you tap it.

- `index.html` — the whole site, self-contained (no network requests at all).
- **Scene**: one wide cone of foliage drawn as ~49,000 depth-sorted ASCII dots, an inner shell
  for the dive, five silver tinsel garlands, four wine-red satin drapes that wind around the
  tree in big soft waves (four deep, heavy sags per turn), 14 gold bells, 33 vivid round
  baubles hung in front of the drapes, Santa / reindeer / mitten motifs, gift boxes, light
  strings, presents on the ground and a star pinned to the apex.
- **Camera**: a true 3D camera (eye / forward / right / up plus a focal length). Drag to spin
  the tree, and it eases back into a slow idle turn.
- **Magic air**: slow-drifting motes with breathing envelopes, faint ribbons of light that
  circle the tree and fade in and out, and a softly breathing aura behind the tree.
- **Tap → QR**: the camera rises to a top-down view that keeps the whole tree top and its star
  in frame, then dives through the apex into the dark inside of the tree, where the QR code
  (mint modules on black, gold finder patterns, no white card) is drawn on a horizontal plane.
  Tap again to fly back out. The code points to https://maps.app.goo.gl/uaoZJqQ4v68icHpUA?g_st=ic
- Source of truth and design notes live with the author; this repository only hosts the build.
