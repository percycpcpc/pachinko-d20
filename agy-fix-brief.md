You are taking over a fix pass on the Pachinko D20 prototype in this
workspace. Another agent was interrupted mid-task; `index.html` is in a
PARTIALLY FIXED state. Your job: finish the job completely.

READ FIRST, in this order:
1. `docs/REVIEW.md` — the binding contract (bug register + art corrections).
2. `index.html` — current partially-fixed state.
3. `SPEC.md` and `research/visual-research.md` — background context.

Already done by the previous pass (verify, don't redo): guided 1450px/s
launch channel with 1600 ceiling, shared rendered guide rails, physical
return bumper, uniform centered board scaling with ResizeObserver,
physics-gated hit-stop, strict AUTO locking/rate, dice cap 24 with MAX
LEVEL, fractional income display, in-place upgrade card updates, domed
cabinet silhouette, basic Fever staging.

STILL TO DO (the previous pass's own deviation list — all mandatory):
- Pocket catch states: mouths defined once for draw+collision, downward
  swept crossing + 120ms catch presentation (snap upright, 1→1.25→1 scale
  pop, payout popup includes rolled face) — REVIEW bugs 4 + 8.
- Fully shared mouth geometry; collision surfaces on reel bezel and sealed
  shutter; sealed tulips don't intake.
- 4-deep heso spin queue with four horyū orbs below the reels; queue-full
  converts to +8% charge — REVIEW bug 5.
- Explicit normal/Fever state machine per REVIEW bug 6 (transitions before
  payouts, exactly 20s, no win-total resets, tulip max-timer discipline).
- Scrolling reel strips (clipped vertical strips, 1200px/s, decelerating
  into 0.7/1.1/1.5s locks, 140ms overshoot) + Reach staging per REVIEW
  art correction 7.
- Revised 124-pin routed field per REVIEW art correction 2 (28 crown /
  32 left / 28 right / 16 center-heso / 20 lower-tulip, authored offsets).
- Full D20 facet rebuild per REVIEW art correction 4 (9-vertex coherent
  polyhedron, flat facet colors, 13px numeral damped ±22° independent of
  mesh rotation, tapered ribbon trail).
- Remaining art corrections 5, 6, 8 details (tulip hinge animation,
  attacker door slide, Fever wings + LED chase on frame path + win total
  at y=220 clear of reels, die-attached Nat 20 starburst / Nat 1 glitch).
- Nat 20 starburst + Nat 1 catch treatment (bug 8 remainder).

Constraints: still ONE self-contained `index.html`, zero external requests,
no other files created except verification screenshots under `captures/`.

Verify before reporting (use a real headless Chrome run with real time, not
virtual-time): zero console errors; launch 20 dice and confirm every one
exits the channel above y=90 and crown pins are struck; force a Fever and
screenshot it to `captures/agy-fever.png`; measure fps with 8+ active dice.
Report: what you changed, remaining deviations from REVIEW.md (explicit
list or "none"), and verification results with screenshot paths.
