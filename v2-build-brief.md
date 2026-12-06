Implement PASS 1 of `docs/DESIGN_V2.md` ("The Hoard Below") in this
workspace. Read it FIRST — it is the binding contract, including exact
coordinates, palette hexes, timings, and probabilities. Then read
`index.html` (current build) and section "Current code that fights this
direction" near the end of the design doc — those old economy/render paths
MUST be removed, not just recolored.

Scope = Pass 1 exactly as defined in section 4:
1. Dungeon reskin: full palette token replacement (CSS + JS palette
   object), cached masonry/beam/torch material layers with the specified
   depth recipe (bevels, contact shadows, inner vault shadow, restrained
   parallax off shake displacement), pocket identities (Dragon's Hoard,
   Mimic chests with animated lids + teeth, Boss Portcullis with sliding
   bars, rune slots, gutter grates, DRAIN x0.25), iron-rivet pins, ivory
   D20 with the specified facet shading, Nat 20 gold-inlay / Nat 1 curse
   treatments, character-sheet HUD (Might/Dexterity/Fortune/Party Size),
   system font stacks only. Preserve ALL geometry, colliders, uniform
   scaling, and the 124-pin field.
2. Staged raid Fever: explicit normal -> feverEntry -> fever -> feverExit
   state machine with the exact timeline in section 2 (1.5s entry with
   physics freeze + portcullis crank + 36-coin fountain + JACKPOT slam;
   20s sustained with combo counter, coin rain, gold dice; LAST CHANCE;
   0.8s exit). Payout snapshot at catch, banner priority, particle
   category budgets (40/48/32/16/24 = 160), ripple ceiling 24, coalescing
   rules. Replace wings/LED-chase/rays with the specified seals, rivets,
   and torch spill.
3. Balance table: start 0 coins; face value table (Nat 20 = x25, Critical
   Fever = x50 replacing, not stacking); pocket multipliers incl. drain
   x0.25 (update BOTH crossing and safety-fallback paths); mutually
   exclusive reel outcome draw (1% triple / 9% reach / 9% pair / 81%
   nothing — remove pairBias, tripleOverride, and the rainbow Nat-20
   override); seal charge economy (+.25/die, +1 heso, +2 pair, +1 overflow,
   300-drop guarantee, 20-point Fever carry cap); pity 20/Nat1 -> 5 fills,
   Nat-1 bloom 2s, pair bloom 6s, remove tulip-catch extension; upgrade
   curves (Might 90/2.8/8, Dexterity 180/3.0/6 with 400-lifetime gate,
   Fortune 420/3.2/6, Party Size 700/2.8/8) with per-purchase visible
   changes and correct bulk quotes; AUTO = .25 x level, x2 in Fever only
   when ON.
4. QA instrumentation: extend state.qa with elapsed-time and
   face-conditioned pocket totals (local only, no network).

Do NOT build pass 2 (milestones beyond the 400 gate, quests, second
stream, depth-2 preview). Still ONE self-contained index.html, zero
external requests, system fonts only, no bitmap assets.

Verify before reporting (real headless Chrome, real time):
- zero console errors on load and during a 60s auto-drop soak
- screenshot baseline dungeon board at 1440x900 -> captures/v2-baseline.png
- force a full raid via a real heso->reels->triple path if feasible, else
  the QA hook; screenshot entry slam and sustained -> captures/v2-fever.png
- confirm: no cyan/magenta remains (grep the file), triple probability
  table sums to 100%, Nat 20 hoard pays 150 at B=G=1, Critical Fever
  attacker face-20 pays 4000, AUTO locked before 400 lifetime coins
- fps with 8+ dice during sustained Fever; report median/p95
Report: deviations from DESIGN_V2.md (explicit list or "none"),
verification output, screenshot paths.
