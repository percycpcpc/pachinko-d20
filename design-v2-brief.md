You are the game designer + art director for the Pachinko D20 prototype.
DOC-ONLY pass: write `docs/DESIGN_V2.md`. Do NOT edit code or other files.

## Context
Read first: `index.html` (current v1 build), `SPEC.md`, `docs/REVIEW.md`,
`research/visual-research.md`. The owner verdicts driving v2:
1. "The board is still full of vector graphics" — flat neon look reads cheap.
2. Owner picked the DUNGEON theme (option A): the board is a dungeon
   cross-section, every pocket gets a D&D identity.
3. Fever must become a staged EVENT, not a state.
4. Progression is too fast and flat — needs scarcity, milestones, variance.

## What DESIGN_V2.md must contain

### 1. Dungeon theme art contract (implementation-ready, procedural-only)
Map onto the REAL systems in index.html — actual pockets (heso, tulips,
attacker, side slots), actual pins, actual reel bay, actual HUD. No fantasy
features the code doesn't have. For each element give concrete canvas-
renderable specs (shapes, palette hex, layer order, lighting):
- Board = dungeon cross-section: stone/brick field, torch-lit walls, wooden
  beams. Define the 2.5D depth recipe that kills the flat-vector look:
  contact shadows, bevels, inner shadow on the cabinet, parallax layers,
  palette shift from neon-indigo to torchlit stone/ember. Keep the domed
  silhouette or replace it — your call, justify it.
- Pocket identities + visuals: heso = dragon's hoard (gold glow), tulips =
  mimic chests (teeth when closed, bloom = lid opening), attacker = boss
  gate / portcullis, side slots = gutters. Reels = rune slots.
- D20 in-theme: material, facet shading, Nat 20 / Nat 1 treatments.
- Pins re-skinned (rivets? runestones? torch studs?) — must stay readable
  as colliders.
- HUD re-skin: parchment/wood/iron, font stack (system fonts only), how the
  upgrade rail reads as a "character sheet".
- One palette table (token → hex → usage) replacing the neon tokens.

### 2. Fever staging spec (entry / sustained / exit)
Timed sequence with exact durations: entry cinematic (~1.5s, board dims,
portcullis cranks open, coin fountain, JACKPOT slam), sustained state (coin
rain, escalating combo counter per attacker intake, golden dice), exit
drama (last-5s countdown pulse, LAST CHANCE surge, expiry sting). Specify
particle budgets (existing pools: 160 particles / 30 popups) and what
replaces the current wings/LED chase.

### 3. Balance sheet v2 (numbers, not vibes)
Current defects to fix (from astra review + owner): ~23% triple per heso
spin (Fever nearly guaranteed), cheap shallow upgrade curves, Nat 20 only
×5, steady-small payouts = no variance. Design:
- Target timeline: first upgrade ~15s, auto-drop ~60s, first Fever 3–5 min
  active play, first milestone ~5 min, session hook at 15 min.
- Reel weight table: exact probabilities for triple/pair/reach per spin;
  heso charge economy; expected Fever frequency at 1 drop/s.
- Upgrade curves: base cost + growth per track, what each purchase VISIBLY
  changes (die size, lane lights, pocket upgrades), cap levels.
- Payout table: face value curve, Nat 20 = ×25–50, Nat 1 pity, pocket
  multipliers, "Critical Fever" (Nat 20 during Fever) as chase moment.
- Milestone ladder: unlocks at total-coins thresholds (auto-drop, 2nd
  stream, pocket upgrades, depth-2 prestige teaser).
- Quest strip: 6-10 starter quests with rewards.
Show the math: expected income curve at 1/3/5/10 min and why each target
holds. Keep it implementable in the existing single-file architecture.

### 4. Implementation phasing
Order the work: what ships in pass 1 (theme reskin + fever staging +
balance numbers) vs pass 2 (milestones/quests/depth-2). Flag anything in
the current code that fights the reskin.

End your chat reply with the file path and a 5-line TL;DR.
