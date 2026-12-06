Build the Pachinko D20 web prototype described in SPEC.md (read it first) in
this repository, as a single self-contained `index.html` in the repo root.

Also read `research/visual-research.md` and follow its art direction:
palette tokens, hexagonal faceted D20 rendering with upright-damped numeral,
brass pin sprites, asymmetric pin arcs, neon layered-stroke bloom, 3-zone
idle HUD, and the juice timings (pin ripple, pocket pop, hit-stop, Fever
transformation).

Hard requirements:
- ONE file: `index.html`, all CSS+JS inline, zero external requests (no CDN
  fonts/scripts — use system font stacks).
- Physics: fixed-timestep with sub-steps; circle-vs-pin collision with
  restitution and slight angle jitter; dice must not tunnel through pins at
  max speed.
- Deterministic board: define pins as data arrays in board-space coordinates,
  scaled to canvas size on resize.
- Object pools for particles (<=160) and popups (<=30). Static board
  pre-rendered to an offscreen canvas.
- Every mechanic in SPEC.md must work: drop (click + spacebar), auto-drop
  upgrade, heso reel spin with sequential lock, Fever mode (20s, palette
  shift, LED chase, open attacker paying x10, x4 auto rate, x2 multiplier,
  big win counter), tulip bloom (8s) on reel hit, Pity meter from Nat 1
  auto-blooming tulips, Nat 20 crit x5, 4 upgrades with cost growth and
  x1/x10/MAX bulk pills, /sec rolling average, K/M/B number formatting,
  roll log, dice cap pill, AUTO-DROP toggle.
- 60fps with 8+ dice during Fever.

When done, report: the file you wrote, any deviations from SPEC.md (list
explicitly, "none" if none), and how to run it. Do not create other files.
