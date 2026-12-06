Fix pass on the Pachinko D20 prototype in this repo. Read `docs/REVIEW.md`
FIRST — it is the binding contract for this pass. Then read `index.html`,
`SPEC.md`, and `research/visual-research.md` as needed.

Implement, in `index.html` only (still one self-contained file, zero external
requests):

MANDATORY — every P0 and P1 from the review's bug register:
1. Bug 1 (P0): guided launch phase — speed 1450, launch-phase ceiling 1600,
   physical guide channel (40px wide) from (54,690) to (245,52) to release
   ~(350,65), field-pin/pocket contact suppressed until release, physical
   return bumper at ~(540,105) r=22 restitution .55. Rendered rails must
   share the collision geometry. Dice MUST reach and scatter off the crown.
2. Bug 2: uniform scale (min of the two), centered board, ResizeObserver,
   no board flattening, no reinit of active dice on resize.
3. Bug 3: real 80ms hit-stop (freeze physics, not just effects), flash decays
   independently.
4. Bug 4: pocket mouths defined once for draw+collision, downward swept
   crossing + 120ms catch state, collision surfaces on reel bezel and sealed
   shutter, sealed tulips don't intake.
5. Bug 5: 4-deep heso spin queue with horyū orbs; queue-full → +8% charge.
6. Bug 6: explicit normal/Fever state machine per the review's prescribed
   lifecycle (transitions before payouts, no timer stacking, no win-total
   resets, tulip max-timer discipline).
7. Bug 7: auto rate strictly 0.2×level×(fever?4:1), only when AUTO on;
   level 0 shows LOCKED — BUY AUTO; delete the hidden 1.5/s fallback.
8. Bug 8: 120ms catch presentation (snap upright, 1→1.25→1 scale pop), payout
   popup includes the rolled face, Nat 20 starburst, Nat 1 catch treatment.

MANDATORY — art corrections 1–8 from the review (domed cabinet silhouette,
revised 124-pin routed field, material hierarchy + pin redraw, coherent
9-vertex D20 mesh with proper facets/numeral/trail, mechanical depth for
heso/reels/tulips/attacker, Fever staging with reserved win-total space +
wings + LED chase on the frame path, scrolling reel strips + Reach staging,
die-attached Nat 20/Nat 1 effects). Follow the review's exact coordinates,
colors, and timings.

ALSO: P2 bugs 9 (cap at 24, MAX LEVEL, bulk-aware descriptions), 10
(fractional /sec below 100, reel bonus scales to 25×base×mult, Auto card
labels "one die every 5s" at L1), and 13 (build upgrade cards once, update
in place — no innerHTML replacement every 150ms).

Skip: bug 11 tuning-table work, bug 12 swept-pin proof (the launch guide +
existing substep cap is enough for v0), mobile, accessibility toggles.

Verification you must run before reporting: open the page (headless Chrome
or your own method), confirm zero console errors, launch 20 dice and confirm
every one exits the channel above y=90 and crown pins get struck, force a
Fever and screenshot it, and measure fps with 8+ dice. Report: deviations
from REVIEW.md (explicit list or "none"), your verification results, and
screenshot paths.
