# Pachinko D20 — Visual Research & Art Direction

**Concept:** Incremental/idle web game where faceted 20-sided dice (D20s) launch through a neon Japanese pachinko cabinet instead of steel marbles, triggering slot reels, winged gates, and explosive Fever cascades.
**Target Renderer:** 100% procedural HTML5 Canvas 2D + CSS UI — **zero external bitmap/sprite assets**.
**Visual Pillar:** *Neo-Parlor Brass & Neon* — deep lacquered midnight-indigo playfield, specular antique brass hardware, razor-sharp geometric arcade neon, and high-contrast polyhedral dice.

---

## Reference Image Index

| File | Aspect | Purpose |
| :--- | :--- | :--- |
| [ref-machine-front.png](./ref-machine-front.png) | 3:4 | Full orthographic cabinet anatomy: launch channel, *kugi* arcs, *fusha*, *heso*, *tulips*, closed *attacker*, out lane. |
| [ref-tension-state.png](./ref-tension-state.png) | 3:4 | *Reach / Chance* anticipation state: dimmed board, crimson-amber spotlights, locked `20 \| 20` reels + blurred 3rd reel. |
| [ref-fever-moment.png](./ref-fever-moment.png) | 3:4 | *Ooatari / Fever* climax: gold-crimson flood, strobe LED frame, open *attacker* shutter, multi-D20 cascade, `+12.4M ×20`. |
| [ref-d20-styles.png](./ref-d20-styles.png) | 16:9 | D20 material ladder (`GEM`, `METAL`, `OPAQUE`) plus `NAT 20` (prismatic burst) and `NAT 1` (cracked crimson glitch) states. |
| [ref-hud.png](./ref-hud.png) | 16:9 | Desktop 3-zone idle HUD: top currency/Fever header, left telemetry/Ascend rail, center board, right tabbed upgrade rail. |
| [ref-procedural-style.png](./ref-procedural-style.png) | 16:9 | Pure Canvas 2D vector target: stacked-circle brass pins with hit ripples, bezier neon rails, flat-shaded wireframe D20s. |

---

## 1. Pachinko Machine Anatomy

### Why It Reads as *Pachinko* (Not Plinko or Peg Solitaire)
- **Arched Parlor Silhouette + Left Launch Channel (*Uchi-dashi*):** A rounded-top brass/neon glass frame with a dedicated curved side rail that shoots dice *up* the left rim and across the arch before dropping into the pin crown. Rectangular drop-boards read as Plinko; the curved left-to-top guide channel screams Japanese pachinko.
- **Asymmetric Flowing Pin Arcs (*Kugi*):** Real pachinko pins form dense curved streams, shoulder cascades (*yoroi*), and narrow funnel corridors around mechanisms — **never** a uniform equilateral triangle grid.
- **Center-Stage Prize Mechanism:** Instead of putting all drama at the bottom row of buckets, pachinko anchors the focal hierarchy right in the **center** of the board (LCD reel bay + guarded *heso* + mechanical gimmicks + lower *attacker* shutter).

### Playfield Zones (Top to Bottom — see [ref-machine-front.png](./ref-machine-front.png))
1. **Top Crown (*Tenkugi*) & Bumper Stopper:** Dense staggered brass nails at 11-to-1 o'clock plus a hard top-right rubber/metallic return bumper so launched dice scatter unpredictably left or right around the central screen.
2. **Shoulder Lanes (*Yoroi*) & Windmills (*Fusha*):** Paired diagonal nail cascades on the left and right flanks steering dice past 2–4 small translucent mechanical pinwheel spinners (*fusha*) that visibly rotate on impact and deflect dice either toward the center or out toward side tulips.
3. **Central *Yakumono* & Reel Bay:** Octagonal metallic mechanical bezel framing 3 vertical arcade reels (`7 7 7` or `20 20 20`) with a 4-pip **Horyū (spin-queue)** orb bar seated along its lower lip. The bezel clamps inward during *Reach* and deploys golden wings during *Fever*.
4. **Center Start Pocket (*Heso* — "Navel"):** Glowing cyan cup centered directly beneath the *horyū* bar, guarded by two tight guide pins ("gatekeepers"). Landing a D20 here triggers a reel spin and pays a scaled roll bonus.
5. **Flanking Winged Tulip Gates (*Chūrippu*):** Mid-lower left and right mechanical pockets with brass hinges and neon-magenta petals.
   - *Closed state:* Narrow aperture catching stray shoulder dice.
   - *Bloomed state:* Petals hinge wide outward (`+40°`) into generous bonus funnels after a reel hit, tulip trigger, or Fever start.
6. **Lower Jackpot Shutter (*Attacker*):** Wide horizontal vault trapdoor below the *heso*, marked with subtle gold-and-black hazard chevrons while sealed. During Fever, the shutter hinges/slides wide open with a blinding molten-gold interior and downward intake arrow to swallow massive D20 cascades.
7. **Out Lane (*Auto-ana*) & Side Multiplier Slots:** Recessed dark bottom drain flanked by lit cyan/gold side consolation pockets (`×0.5` / `×2`) so missed dice resolve crisply while preserving clear high-value vs. low-value spatial hierarchy.

---

## 2. The Pachinko Fever / Bonus Visual Language

Modern Japanese pachinko orchestrates emotional spikes through **four escalating theatrical states** — all cheaply reproducible in 2D Canvas.

### The Expectation Color Ladder (*Shinraido* Scale)
Universal in real parlors; reuse across *horyū* queue orbs, tension beams, pin highlights, and D20 roll tiers so players learn one unified visual language:
1. **White** (`#F4F7FF`) — Baseline / normal roll (2–9).
2. **Cyan-Blue** (`#22D3EE`) — Warmup / low chance (10–14).
3. **Emerald Green** (`#22C55E`) — Active *Chance* state (15–17).
4. **Crimson Red** (`#FF2A4B`) — *Geki-Atsu* ("Super Hot") high tension (18–19, 2-of-3 reel lock).
5. **Molten Gold** (`#FFD026`) — Jackpot / Fever trigger.
6. **Prismatic Rainbow** (`#FF2E93 → #FFD026 → #22E5FF`) — Guaranteed *Ooatari* / Natural 20.

### State-by-State Spectacle (Browser-Friendly Recipes)
- **State A — Baseline Flow ([ref-machine-front.png](./ref-machine-front.png)):** Cool midnight-indigo playfield (`#0B0F1E`), warm brass pin glints, cyan launch rail, calm reel idle. Keeps eye strain low during long idle sessions so Fever hits like a thunderbolt.
- **State B — *Reach / Chance* Tension ([ref-tension-state.png](./ref-tension-state.png)):** Triggered when two reels lock matching digits (`20 | 20 | [blur]`) or a high-roll D20 hovers near the *heso*.
  - Dim outer pin field via a `65%` dark radial vignette.
  - Sweep diagonal crimson/amber light beams and chevron arrows inward toward the reels.
  - Clamp *yakumono* reticle brackets inward; pulse *horyū* orbs red/gold; flash `CHANCE!!` banner.
  - Vertically stretch/motion-blur the spinning 3rd reel with spark emitters along its frame; optional `0.35×` slow-mo beat (`350ms`) on a decisive die.
- **State C — *Ooatari* Impact Climax (0–400ms):**
  - `60ms` full-board white additive flash (`alpha 0.85 → 0`), `80ms` hit-stop freeze, crisp `6px` decaying camera shake.
  - *Yakumono* golden wings snap open; *Attacker* shutter springs wide open with glowing downward chevron; Tulips bloom simultaneously.
- **State D — *Kakuhen / Fever* Cascade ([ref-fever-moment.png](./ref-fever-moment.png)):**
  - **Global Palette Shift:** Board tint flips from cool midnight-indigo to deep crimson-burgundy (`#2A0810`) flooded by rotating additive gold/white starburst rays behind the `FEVER / 777` display.
  - **Cabinet Strobe:** Perimeter brass frame runs chasing warm-white/crimson LED marquee bulbs (`16Hz` chase).
  - **Rapid Cascade:** Auto-launcher rate multiplies (`3×–5×`), spawning golden and prismatic D20s with thick tapered comet trails.
  - **Exploding Win Counter:** Centered oversized gold-extruded running total (`+12.4M`) + fiery multiplier badge (`×20`) that punches up in scale (`1.0 → 1.18 → 1.0`) on every *attacker* intake.

---

## 3. D20 Visual Identity

### Making a Bouncing D20 Read Instantly (Not a Marble)
- **Silhouette First:** Never draw a circle with a number inside. Render a sharp **hexagonal outer silhouette** containing an **inverted central equilateral triangle** and 6–9 radiating edge facets (`ref-procedural-style.png`). Even at `24–32px` diameter, angular silhouette edges telegraph "polyhedral die" at 60fps.
- **Mid-Flight Number Readability:**
  - Keep **only the center primary triangular face** numbered (never cram unreadable tiny numbers onto peripheral side facets at gameplay scale).
  - Rotate the polyhedron mesh with physics angular velocity, but **damp/upright-bias the numeral** (`clamp(angle, -22°, +22°)`) during fast bounces so the eye can track faces effortlessly.
  - On high-impulse pin collisions, briefly step/cycle the displayed numeral (`1–20`) with a 1-frame specular flash to sell real physical tumbling.
- **Landing Face Resolution:**
  - Upon entering any pocket (*heso*, *tulip*, *attacker*, or bottom slot), **snap-lock the final rolled value** cleanly upright (`0°`), pop the die scale (`1.25×`) for `120ms`, and emit the value directly into the payout popup (e.g., die shows `18` → `+18K` / `×18`).

### Material Tiers & Progression Ladder ([ref-d20-styles.png](./ref-d20-styles.png))
| Tier | Material | Visual Recipe (Procedural 2D) | Best Role |
| :--- | :--- | :--- | :--- |
| **Tier 1** | **Classic Opaque** | Warm ivory-cream facets (`#F5E6C8`), crisp dark-brown wireframe (`#1A1412`), deep crimson numeral (`#8B0E24`). | Starter die — maximum figure-ground contrast at small sizes. |
| **Tier 2** | **Brushed Metal** | Satin gunmetal facets (`#2E3440`), beveled antique-gold edges (`#E5B44B`), glowing cyan laser-etched numeral (`#22E5FF`). | Mid-game upgrade — matches pachinko cabinet brass hardware. |
| **Tier 3** | **Translucent Gem** | Emerald-to-cyan radial core glow (`#06B6D4 → #10B981`), bright white-mint specular edge facets, gold-inked numeral (`#FBBF24`). | High-tier / elemental multiplier dice. |
| **Special** | **Prismatic Gold** | Animated HSL pearlescent gradient facets + white starburst rim + gold numeral. | Fever cascade & Prestige / Nat-20 state. |

### Nat-20 & Nat-1 Special Treatments
- **Natural 20 (`NAT 20`):** Instant `80ms` hit-stop, rotating golden starburst spikes behind die, prismatic rainbow-gold facet shift, rising `CRIT 20!` banner, maximum Fever gauge boost, and guaranteed *horyū* gold/rainbow orb upgrade.
- **Natural 1 (`NAT 1`):** Jagged dark-crimson fracture lines overlaid on facets, smoky violet-crimson micro-particles, brief horizontal glitch jitter (`±3px` for `140ms`), and bold `NAT 1` label. **Idle-Game Twist:** Have Nat 1 charge a *"Cursed Pity"* / *"Chaos Reroll"* meter or pop open a Tulip gate so rolling a 1 still produces juicy visual feedback and progress rather than dead frustration.

### Motion Trails & Impact Feedback ([ref-procedural-style.png](./ref-procedural-style.png))
- **Velocity Ribbon:** Store the last 6–8 positions per die; stroke a tapered translucent polygon fading from `0.45` to `0` alpha, tinted by die tier (cyan/gold/magenta/rainbow).
- **Pin Strike Echo:** Struck brass pins flash bright cream-white for `70ms` and emit 1–2 thin expanding concentric ring ripples (`radius 6px → 22px`, `220ms`) plus 2–4 tiny diamond sparks.

---

## 4. Incremental / Idle Game UI Conventions

### Desktop 3-Zone Architecture ([ref-hud.png](./ref-hud.png))
Synthesizing layout patterns from *Cookie Clicker* (persistent side store + focal toy), *Idle Miner Tycoon* (top currency dashboard + clear affordability states), and *Pachinkremental* (active ball cap + board-first framing):
- **Top Dashboard Header (`~64px` height, full width):**
  - Left: Compact game emblem (`PACHINKO D20`).
  - Left-Center Focal Anchor: Oversized primary currency counter (`148.6M`) with bright emerald velocity readout directly underneath (`+2.45M / sec`).
  - Right Cluster: Secondary Prestige Gems pill (`320`), **Active Dice Cap** pill (`D20: 18/25` — critical for pachinko idle clarity), and horizontal gradient **FEVER Gauge** bar (`magenta → gold`).
- **Left Narrow Telemetry Column (`~22%` width):**
  - Active global multiplier chip (`×12.5`) + compact *Fever/Chance* status indicator.
  - **Live Roll Log:** 4–5 compact pill badges showing recent landings (highlighting `NAT 20!` in gold-magenta trim, standard rolls in muted slate-cyan).
  - Bottom Controls: Tactile `AUTO-DROP [ON/OFF]` toggle switch + always-visible **Prestige Teaser Card** (`ASCEND · +14 Gems`) so long-term progression is perpetually visible without clutter.
- **Center Stage (`~44%` width):** Full-height pachinko cabinet canvas with generous dark breathing room so Fever rays and screen shake never clip HUD text.
- **Right Persistent Upgrade Rail (`~34%` width):**
  - Top category tabs: `DICE` | `BOARD` | `AUTO` | `PRESTIGE` (keeps card list scannable, 5–6 visible without scroll overload).
  - Bulk-buy selector pills: `×1` | `×10` | `MAX`.
  - **Upgrade Cards:** Consistent 3-column internal grid — `[Geometric Icon + Lv.XX Badge]` | `[Title + Single-Line Stat Delta (e.g., +15% Base)]` | `[Right-Aligned Cost Button]`.
    - *Affordable:* High-saturation emerald green fill (`#10B981`) with crisp dark-ink cost numeral and subtle hover glow.
    - *Unaffordable:* Muted dark slate-crimson (`#3A1F2B`) with dimmed text and optional subtle bottom progress hairline showing `%` to affordability.

### Numbers, Popups, Prestige & Offline Patterns
- **Number Formatting:** Strictly `tabular-nums` (prevents horizontal jitter on every tick). Use short suffixes (`K`, `M`, `B`, `T`, `Qa`, `Qi`, `Sx`) with 1–2 decimal places; offer Scientific (`1.48e8`) as a settings toggle.
- **Floating Multiplier Text:** Pool at most `25–30` active labels on canvas; upward ease-out drift (`42px` over `650ms`) with initial scale punch (`0.7 → 1.15 → 1.0`). Color hierarchy: white (`base payout`) → cyan (`pin/slot bonus`) → emerald (`tulip/heso`) → gold/prismatic (`CRIT 20!` / `×20`). Auto-coalesce small popups during Fever or include a **VFX / Text Density** toggle (`Full / Clean / Minimal`) for late-game framerate protection.
- **Prestige / Ascension Screen:** Triggered from the left-rail teaser card. Overlay contrasts *"Current Run Rate"* vs. *"Permanent Cabinet Bonus after Reset"* (`+X% Base Value / New Die Tier / Extra Tulip`), displays a clean node grid/constellation of permanent cabinet upgrades, and requires one deliberate confirmation click ("RE-FORGE CABINET").
- **Offline Earnings Modal:** On return after `≥ 2 min` away, pause briefly to present a clean dark-glass **Session Summary**: time elapsed (capped at e.g. `12h`), offline efficiency badge (`75% Auto-Drop Rate`), itemized tally (`4,820 Dice Dropped` · `241 Nat 20s` · `+84.2M Coins`), and a single prominent emerald `COLLECT` button (optional fun web-prototype perk: *"Collect + Instant Mini-Fever!"* when away `> 1h`).

---

## 5. Procedural Canvas Palette, Typography & Animation Spec

### Master Color Tokens
| Role | Token | Hex | Procedural Usage |
| :--- | :--- | :--- | :--- |
| **Shell / HUD BG** | `--bg-shell` | `#080B16` | Viewport backdrop behind cabinet & panels |
| **Board Lacquer** | `--bg-board` | `#0B0F1E` | Radial gradient center (`#141C38`) → rim (`#080B16`) |
| **HUD Panel** | `--bg-panel` | `#0E152B` | Semi-opaque card surface with `1px` `#1E2C54` border |
| **Brass Pin Base** | `--brass-mid` | `#E5B44B` | Radial pin fill; rim `#5C3B0B`, specular dot `#FFF4C2` |
| **Primary Neon** | `--neon-cyan` | `#22E5FF` | Launch rail, *heso* pocket, metal die ink, tab indicator |
| **Accent Neon** | `--neon-magenta` | `#FF2E93` | Winged tulip petals, Fever bar start, combo highlights |
| **Tension Crimson** | `--tension-red` | `#FF2A4B` | *Reach* spotlights, `CHANCE!!`, *geki-atsu* orbs, Nat 1 |
| **Fever Gold** | `--fever-gold` | `#FFD026` | Jackpot rays, *attacker* glow, `FEVER`, `NAT 20` |
| **Fever Backdrop** | `--bg-fever` | `#2A0810` | Board tint blend during *Ooatari / Kakuhen* |
| **Affordable Green** | `--ui-buy` | `#10B981` | Buyable upgrade button, `/sec` income velocity |
| **Locked Crimson** | `--ui-locked` | `#3B1E2A` | Unaffordable button fill (text `#A66D80`) |

### Typography (Zero Custom Asset Dependencies)
- **Display / Arcade Banners (`FEVER`, `CHANCE!!`, `CRIT 20!`):** Heavy geometric condensed sans — `'Chakra Petch'`, `'Orbitron'`, or system fallback `'Bahnschrift', 'Impact', sans-serif` (bold `800`, subtle `2px` dark outline + colored outer glow on canvas).
- **Currency & Live Counters:** `'JetBrains Mono'`, `'Space Grotesk'`, or `'Consolas', 'Segoe UI', monospace` with CSS `font-variant-numeric: tabular-nums;` mandatory on every ticking number.
- **UI Labels & Upgrade Cards:** `'Inter'`, `'Segoe UI'`, `system-ui, sans-serif` — bold uppercase `11–13px` titles (`letter-spacing: 0.04em`), `11px` muted `#8B9CC0` stat deltas.

### Procedural Canvas 2D Rendering Recipes (60fps, Zero External Assets)
- **Static Layer Caching:** Pre-render the cabinet outer brass frame, curved launch channel, background concentric arch guide lines, and recessed drain onto an offscreen static `<canvas>` on resize. Blit in 1 `drawImage` call per frame.
- **Brass Pins (*Kugi*):** Pre-stamp one `24×24` offscreen pin sprite (3 stacked circles: `#5C3B0B` outer ring → `#E5B44B` radial body → `#FFF4C2` off-center specular glint at `-25%, -25%`). Only dynamically draw additive white hit flashes and ripple rings for actively struck pins (`< 15` per frame).
- **Neon Splines & Glow Without Frame Drops:** Avoid heavy per-object `ctx.shadowBlur` on dozens of dice/pins. Simulate bloom cheaply using **2–3 layered strokes** with `globalCompositeOperation = 'lighter'` (wide `10px` at `0.15` alpha → mid `5px` at `0.35` alpha → crisp `2px` white-tinted core).
- **Procedural D20 Mesh:** Define 6 outer hexagon vertices + 3 inner equilateral triangle vertices in normalized space (`r = 1.0`). Rotate vertices by `θ`, shade the 6 outer wedge triangles using simple dot-product lighting against a fixed top-left light vector `(-0.6, -0.8)`, stroke clean `1.25px` bevel edges, and draw the clamped upright numeral centered in the core triangle.
- **Mechanical Parts (*Fusha*, *Tulips*, *Attacker*):** Pure vector polygons driven by critically-damped springs (`k`, `damping`) — tulip petals pivot around base pins, *attacker* door scales vertically/hinges with glowing gold trapezoid interior, *fusha* blades spin from angular impulse on die collision.

### Animation, Juice & Readability Principles
- **Contrast Budget:** Reserve pure white (`#FFFFFF`) and high-alpha additive bloom strictly for **active gameplay events** (die specular cores, pin hit flashes, active pockets, *Reach*/*Fever* triggers). Keep static chrome and panels below `45%` luminance.
- **Micro-Timing Curves:**
  - *Pin hit:* `0ms` snap flash → `70ms` decay; `220ms` ripple expansion (`easeOutCubic`).
  - *Pocket catch:* `120ms` overshoot spring (`1.0 → 1.28 → 1.0`), `80ms` hit-stop exclusively for *Heso* / `NAT 20` / *Ooatari* (never stall ordinary pin bounces).
  - *Reels:* Fast vertical strip scroll (`1200px/s`), sequential left → center → right lock with `140ms` overshoot bounce; extend 3rd reel spin `+1.4s` during *Reach* tension.
- **Performance & Accessibility Safeguards:**
  - Hard-cap particle count (`<= 160`) and floating numbers (`<= 30`) via object pools — zero per-frame GC spikes.
  - Expose a **Reduced Motion / Low Flash** toggle that replaces white strobe flashes and screen shake with clean border highlights and smooth gold fades while preserving all gameplay signaling.
  - Pair every color-coded state (*Shinraido* ladder, affordable vs. locked, Nat 20 vs. Nat 1) with a **shape or label cue** (icon, text chip, glow pulse) for color-vision accessibility.
