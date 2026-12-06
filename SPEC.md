# Pachinko D20 — Prototype Spec (v0)

PROTOTYPE — throwaway. Question: does throwing D20s into a pachinko field with
pocket bonuses + Fever feel exciting enough to anchor an incremental loop?

## Deliverable
ONE self-contained `index.html` (inline CSS + JS, no external assets, no
build step). HTML5 Canvas 2D for the board, HTML/CSS for the HUD.
Visual target: `research/visual-research.md` — follow its palette tokens,
D20 rendering recipe, HUD 3-zone layout, and juice timings.

## Core loop
1. Player clicks DROP (or auto-drop when unlocked) → a D20 launches up the
   left launch channel, arcs over the top crown, and falls through the pin field.
2. Dice bounce off brass pins (circle-vs-circle collision, restitution ~0.5,
   light random jitter so paths vary). Gravity ~1400 px/s². Max ~25 active dice.
3. Each die settles into ONE of the pockets at the bottom/center → payout,
   popup, die despawns. Payout = `baseValue × dieFace × globalMultiplier`.

## Board anatomy (top→bottom, per research doc)
- Left curved launch channel + top crown of pins.
- Asymmetric brass pin arcs (NOT a uniform grid) — hand-tuned arrays of
  {x,y} in board-space, ~120–180 pins.
- Center: 3-reel slot bay above the **heso** pocket (cyan cup between two
  gatekeeper pins).
- Mid-lower left/right **tulip gates** (start closed, bloom open for 8s
  after any reel hit or Nat 1).
- Lower center **attacker shutter** (sealed normally; springs open during
  Fever with gold glow).
- Bottom out lane with two lit side slots: left `×0.5`, right `×2` consolation.

## Dice
- Rolled value 1–20 assigned at launch (Math.random), displayed on the die's
  center triangle; numeral damped upright (±22°) in flight; on pocket landing
  snap upright + scale pop 1.25× then payout popup showing the face value.
- **Nat 20**: 80ms hit-stop, prismatic starburst, `CRIT 20!` banner, payout
  ×5, +25% Fever gauge.
- **Nat 1**: crimson glitch shudder, `NAT 1` label, payout ×0 but +15% to a
  **Pity meter**; full Pity meter auto-blooms both tulips for 10s and resets.

## Reels & Fever
- Landing in the **heso** spins the 3 reels (fast scroll, sequential lock
  L→C→R, ~1.5s total). Any matching pair = +50% gauge bump & small bonus;
  triple (e.g. 7-7-7) = **FEVER for 20s**.
- **Fever**: board tint → crimson/gold, perimeter LED chase, attacker shutter
  opens (dice falling into it pay ×10 and re-trigger a mini gauge bump),
  auto-drop rate ×4, global multiplier ×2, big win counter center-screen.
  Gauge also fills slowly from every pocket payout (heso +8%, tulip +5%,
  out +1%); at 100% gauge → Fever.

## Incremental layer
- Currency: coins, `tabular-nums`, K/M/B suffixes. `/sec` readout (rolling
  5s average).
- Right rail upgrade cards (DICE tab only for v0), each with `×1/×10/MAX`
  bulk pills:
  1. **Base Value** — +1 base (cost ×1.6 growth)
  2. **Auto-Drop Rate** — +0.2 drops/s (cost ×1.8, starts at 0 = manual only)
  3. **Global Multiplier** — +10% (cost ×2.2)
  4. **Dice Cap** — +2 active dice (cost ×2.5, start cap 8)
- Affordable = emerald button; unaffordable = muted crimson. Left rail:
  multiplier chip, live roll log (last 5), AUTO-DROP toggle.

## HUD layout (per research doc §4)
Top header: game emblem · big coin counter + green `/sec` · Fever gauge bar
(magenta→gold) · dice cap pill. Left ~20%: telemetry rail. Center: canvas.
Right ~30%: upgrade rail. Desktop-first, min 1280px.

## Juice (cheap, pooled)
- Pin hit: white flash 70ms + expanding ripple ring.
- Floating payout popups: pooled ≤30, ease-out drift, scale punch.
- Particles: pooled ≤160, diamond sparks on pocket intake.
- Layered-stroke fake neon bloom (no per-object shadowBlur).
- Static board layer pre-rendered to offscreen canvas, blitted per frame.
- 60fps: fixed-timestep physics (120Hz sub-steps), rAF render.

## Explicit cuts (v0)
No prestige/ascend, no offline earnings, no save/load, no audio, no mobile
layout, no settings menu, no accessibility toggles (note them as TODO).

## Acceptance checks
- Page loads with zero console errors; dice drop, bounce, land, pay out.
- Heso spin → reel animation → match → Fever triggers and visibly transforms
  the board; attacker intake pays ×10.
- All 4 upgrades purchasable, costs scale, bulk pills work, /sec updates.
- Nat 20 and Nat 1 produce their distinct feedback.
- 60fps with 8+ active dice and Fever running.
