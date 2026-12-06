You are doing VISUAL RESEARCH ONLY (no game code yet) for a new web game prototype:
**"Pachinko D20"** — an incremental/idle game where the player throws a 20-sided die
(D20) down a Japanese pachinko machine instead of marbles. When the D20 lands in a
special hole, it triggers bonuses, multipliers, or fever/bonus animation sequences
like real Japanese pachinko machines.

Produce two deliverables in the `research/` folder of the current workspace:

## 1. `research/visual-research.md`
A concise art-direction document covering:

- **Pachinko machine anatomy** — pin/peg field layout, guide rails, side bumpers,
  tulip gates, center bonus hole / jackpot pocket, ball out lanes. What makes it
  instantly readable as pachinko (vs Plinko/peg solitaire): the dense brass-pin
  grid, the vertical-lane ball channel, the center prize mechanism.
- **The pachinko fever/bonus language** — what happens visually on a jackpot in
  modern Japanese machines: screen flash, gold/red palette shift, rapid ball
  cascades, shutter gates opening on the jackpot pocket, number-reel/slot
  iconography, "chance" tension states, win counters exploding. How we can steal
  this language for a browser game.
- **D20 visual identity** — how to make a thrown D20 readable mid-bounce:
  material options (translucent gem, metal, classic opaque), which face number
  should read on landing, nat-20 / nat-1 treatment, trail/glow effects.
- **Incremental/idle game UI conventions** — currency counter hierarchy, upgrade
  button patterns, floating multiplier text, prestige/rebirth screen language,
  offline-earnings presentation. Reference real idle games (Cookie Clicker,
  Idle Miner, pachinko-ball idle games) at the level of layout patterns, not copying.
- **Recommended palette + typography + animation principles** for a
  code-generated (canvas, procedural — NO external art assets) web prototype.

Keep it under ~400 lines. Bullet-dense, no filler.

## 2. Reference images (use your image generation)
Generate 4–6 reference images into `research/` as PNG files, e.g.:
- `ref-machine-front.png` — a neon-lit Japanese pachinko machine front view,
  stylized, readable as a game board (this is the layout reference)
- `ref-fever-moment.png` — the jackpot/fever moment: gold flood, gate open,
  cascading balls, big win counter
- `ref-d20-styles.png` — 2–3 D20 material/style variants side by side
- `ref-hud.png` — incremental-game HUD concept: currency top bar, upgrade rail,
  the pachinko board center
- (optional) `ref-tension-state.png` — the "chance" anticipation moment before
  a jackpot resolves
- (optional) one more style variant you think fits

## Rules
- All output files go in `research/` under the current working directory.
- Do NOT write any game code, HTML, or JS in this run — research + images only.
- End your final report with: a list of every file you created (absolute paths),
  and a 10-bullet summary of the key visual decisions you're recommending.
