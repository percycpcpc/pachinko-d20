You are the art director + gameplay reviewer for the Pachinko D20 prototype.
DOC-ONLY pass: write `docs/REVIEW.md`. Do NOT edit any code or other files.

## Inputs (all in this repo)
- `captures/verify-baseline.png` — live gameplay, normal state (real browser capture)
- `captures/verify-fever.png` — live gameplay, Fever state
- `index.html` — the entire game (single file)
- `SPEC.md` — the mechanics contract it was built against
- `research/visual-research.md` — the art direction it was supposed to follow

## Owner verdict (treat as confirmed, prioritize these)
1. "The dice cannot even go to top of the board." — CONFIRMED physics bug:
   launch velocity `vy=-1120` vs gravity 1400 gives apex ~448px above spawn
   (y=690 → ~242), so dice never reach the top crown/launch arc and the whole
   upper board is dead space. Diagnose precisely from the code and prescribe
   the fix (launch speed, channel guide, crown interaction).
2. "The art is really bad." — Judge the two captures harshly against
   `research/visual-research.md`: board readability, pin field quality, D20
   silhouette/facets, neon treatment, HUD polish, Fever transformation
   impact. Identify exactly where the implementation fell short of the
   research doc and where the research doc itself under-specified.

## Also review
- Everything in SPEC.md's acceptance checks vs what the code actually does.
- Incremental-loop feel: pacing of first upgrades, /sec growth, Fever frequency.
- Any other functional bugs you find reading the code (collision tunneling,
  pocket detection, reel logic, pity meter, upgrade math, resize handling).

## Output format for docs/REVIEW.md
1. **Bug register** — numbered, severity-ranked (P0 blocker / P1 major / P2
   polish), each with: symptom, root cause (cite code), prescribed fix.
2. **Art direction corrections** — numbered, ranked by visual impact, each
   concrete enough to implement without taste decisions (exact palette,
   geometry, layer, timing changes).
3. **What to keep** — short list of what already works.
End your chat reply with the file path written and a 5-line TL;DR.
