# Sparkling Bouquet

A crystal rose bouquet that assembles itself in real time in the browser: burgundy and
champagne roses beaded with rhinestones, gold filigree leaves, baby's breath, a pleated
wine-red wrap, a champagne-gold ribbon bow, and a light trail that curls up into a heart.

**Live demo:** https://moazelshazly23.github.io/sparkling-bouquet/

## Controls

| Action | Desktop | Phone |
| --- | --- | --- |
| Turn the bouquet | drag | drag |
| Zoom | scroll | pinch |
| Replay the assembly | double-click, `R`, or the Replay button | double-tap or the Replay button |

## What is in here

```
index.html          page shell, styles, canvas
js/scene.js         geometry: roses, buds, wrap, bow, leaves, sprigs, trail, sparkles
js/engine.js        WebGL2 renderer: shaders, bloom, camera, touch input
original/miraa.py   the original Python + PyOpenGL script this port was built from
```

No build step, no dependencies, no network calls. Open `index.html` from any static host.

## How it renders

It is a point-splat renderer, the same technique as the original script: tens of
thousands of additive glowing points form every surface, and a dark "velvet" mesh under
them writes depth so the petals occlude what is behind them. Every rose, leaf and sprig
uses the original coordinates and palette, so this is the same bouquet, not a lookalike.

About 84,000 points and 92,000 triangles are generated at load (roughly a second on a
laptop, less on a phone) and then drawn in two passes plus bloom.

## What changed from the desktop version

- **Runs in a browser.** WebGL2 instead of PyOpenGL/GLFW, no install, works on a phone.
- **Responsive framing.** The camera distance is solved from the viewport so the whole
  piece fits in portrait, landscape and ultrawide, instead of a fixed 9:16 window.
- **Touch.** Drag to turn, pinch to zoom, double-tap to replay, with inertia after a drag.
- **Bloom.** A bright-pass plus two blur passes give the rhinestones and glints a real
  halo; the original was additive only.
- **Smoother.** Time-based animation on `requestAnimationFrame` at device pixel ratio,
  with an automatic resolution step-down if a device cannot hold frame rate.
- **Filigree leaves.** Rebuilt as openwork gold (outline, midrib, curved veins) so they
  read as gold filigree instead of dark plates.
- **Never freezes.** The original stopped moving after its 15-second recording; here the
  camera keeps drifting and the sparkles keep breathing.

## Credit

`original/miraa.py` is the original Python + OpenGL renderer this project was ported from,
kept unmodified for reference (sha256 `01bbba49a433dbaa58d0e82141f4455dc6428adf8b2430f08916158e681f31ee`).
The browser version reimplements its geometry and shading; the palette, scene layout and
sprite maths come from it.
