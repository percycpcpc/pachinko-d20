# Pachinko D20 — Design v2: The Hoard Below

Status: implementation contract for a prototype, not a playtest certification. This pass changes this document only. Sources read: `index.html` (current expanded v1), `SPEC.md`, `docs/REVIEW.md`, and `research/visual-research.md`. Owner's dungeon selection and pacing targets supersede the older neon direction and review's 45–90 second Fever target. All coordinates below are in the existing 620 × 800 board space; times are active gameplay seconds unless expressly identified as presentation time.

Player promise: roll ivory dice through a torchlit dungeon, pry open treasure mechanisms, and finally breach the boss gate in a short, spectacular raid. The next decision is whether to improve each die or save for automation; the five-minute reward is a changed pocket; the fifteen-minute hook is the next dungeon depth. Scarcity comes from slower access and costly choices, while individual rolls retain meaningful variance. No new enemies, combat, inventory, windmills, rooms, or collision surfaces are implied by the dungeon dressing.

Keep the guided launch, asymmetric 124-pin field, swept catches, four queued spin credits, fixed-step simulation, Canvas/HTML split, and bounded effects. The old review describes an earlier file: guided launch, aspect-preserving scale, queue handling, and several Fever lifecycle fixes now exist. Revalidate them; do not implement their old replacements again.

## 1. Dungeon art contract

### Procedural materials and depth

Use Canvas 2D paths, clipped gradients, cached material marks, and CSS only. No generated bitmap assets, external fonts, downloaded textures, or asset pipeline are needed for this explicitly procedural-only implementation. This document generates no art assets. Procedural does not mean uniformly filled polygons with glowing outlines: depth, occlusion, restrained texture, and directional light are the acceptance criteria.

Keep `traceDomePath()` and its physical inner polygon. The domed cabinet becomes a masonry vault cut open toward the player. Its silhouette preserves the recognizable pachinko launch route and avoids invalidating the collision dome. Keep the existing path through (28,770), (28,210), (310,24), (592,210), (592,770). Place individual wedge-shaped arch stones along the top, behind the collision rim. The left guided channel is an iron chute embedded in the wall, not a new tunnel with different physics.

Material construction, in board pixels:

- Stone field: clipped staggered courses, nominal bricks 56 × 28 with 3px mortar gaps; alternate row offset 28px. Vary width ±8px and fill brightness ±6% using a fixed seed, once when rebuilding the cache. Use at most 300 blocks, 600 short grain marks, and 80 chipped corners. Most marks have alpha .05–.12. Cut 2–4px corner chips from occasional blocks; never outline every block with bright strokes.
- Each block: mortar recess first, dark lower/right extrusion 3px, face gradient from stone-light at upper left to stone at lower right, 1px top/left bevel at alpha .35, 2px bottom/right shadow at alpha .45. Crack segments are 1px, 4–12px long, never shaped like pins or reward symbols.
- Cabinet depth: 14px masonry rim along the existing dome; 5px iron inner band; 1px intermittent worn edge. Clip an inward shadow using nested dome strokes, 24/14/6px at black alpha .08/.14/.22. Outer contact shadow offset (+6,+9), alpha .45, sits behind the arch. Do not brighten the complete perimeter.
- Wooden support beams: 14px-wide uprights at x=42 and 578, between y=220 and 725, behind hardware; 12px beam along the bottom. Fill wood-dark, add 3px lower/right extrusion, 1px upper-left wear, and 3–5 irregular longitudinal grain strokes per beam. They are scenery, not blockers.
- Torch brackets at (72,245) and (552,445), outside major mouths: iron cup 10 × 8, three tapered flame paths 6/10/14px high. Ambient light is upper left, normalized (-.6,-.8). Local torch light adds two clipped radial gradients, radius 135px, ember alpha .16 at core to zero. Animate intensity ±8% at .7Hz and 1.3Hz; no random frame-to-frame flicker. A torch is not a collider or target.
- All raised hardware receives a contact shadow offset (+3,+4), dark alpha .5, followed by a lower/right extrusion, main face, top/left bevel, then small specular wear. Cavities invert this: dark opening, top inner shadow 5px, dim lower reflected edge 1px. Pocket glow originates inside a cavity and spills onto its lip, never an equal-width luminous outline.

Render order is mandatory: shell → recessed masonry background → torch light/Fever light on masonry → cached beams and structural hardware shadows → structural hardware/pins → moving pocket mechanisms and rune reels → die contact shadows/trails/dice → short-lived hit effects → labels/banners. Pocket foreground lips may overdraw only the bottom 4px of catching dice; never hide a free-falling numeral. Split the existing static cache into background and foreground caches only as needed for this order.

Parallax is restrained, noninteractive depth: use the existing shake displacement as input. Background masonry receives .25× displacement; wall light .4×; hardware, dice, mouths, and attached labels all receive 1× together. At rest all are stationary. Maximum displacement is 3px. Never move colliders separately from their visible hardware. Reduced motion removes displacement, leaving lighting cues intact. No pointer-follow camera is required.

### Single palette replacing neon

Use these semantic tokens in CSS and a corresponding JS palette object; eliminate hard-coded cyan/magenta/HSL rainbow colors from rendering paths, not merely `:root`.

| Token | Hex | Usage |
| --- | --- | --- |
| `--bg-shell` | `#100D0B` | Page and cabinet exterior |
| `--bg-board` | `#292521` | Stone field base |
| `--stone-light` | `#62594B` | Lit stone planes, sparse bevels |
| `--mortar` | `#191715` | Mortar and cavity backs |
| `--bg-panel` | `#292019` | HUD wood panels |
| `--panel-line` | `#70563B` | Worn panel edges |
| `--wood` | `#70472B` | Mimic lids, supports |
| `--wood-dark` | `#352218` | Wood shadow/extrusion |
| `--iron` | `#434746` | Gate bars, brackets, pin bodies |
| `--iron-light` | `#929184` | Iron bevels, rivet glints |
| `--brass-mid` | `#B38A48` | Worn fittings, coin body |
| `--gold` | `#E5B85A` | Hoard light, rewards, Fever |
| `--ember` | `#CF6A32` | Torch spill, charge meter; replaces cyan role |
| `--tension-red` | `#A83D32` | Reach, curse fractures; replaces magenta emphasis |
| `--bg-fever` | `#412419` | Warm masonry blend during raid |
| `--parchment` | `#D8C49A` | Character-sheet faces, readable labels |
| `--ink` | `#241B15` | Parchment text and die edges |
| `--cream` | `#F0DFC0` | Ivory die face and active speculars |
| `--bone-shadow` | `#AD8D66` | Die shadow facets, mimic teeth |
| `--muted` | `#B3A58C` | Secondary text on dark panels |
| `--ui-buy` | `#91A66F` | Affordable button; ink text |
| `--ui-locked` | `#51433A` | Unaffordable button; parchment text |

Black with alpha supplies shadows; transparent endpoints inherit their source color. No white full-board flash. Reserve cream highlights for moving dice and very small hardware glints. Labels always have a solid contrasting backing; color alone never distinguishes open/closed, affordable/locked, or critical/cursed.

### Actual mechanisms, identities, and geometry

| Existing system | Dungeon identity and concrete drawing contract |
| --- | --- |
| `MOUTHS.heso` | **Dragon's Hoard**, x=279–341 at y=430, cup bottom 477. Retain the cup and funnel rails. Draw a carved stone arch around the recess, dark cavity first; 12 fixed coin ellipses of radius 2–4px at its bottom, gold radial glow clipped inside, then thick chipped stone lip. A shallow dragon-head relief sits on the existing bezel lower trim, not across the mouth. Gold spill max radius 45px/alpha .18. Label `HOARD ×1.5 · SPIN`. Guide pins remain at their actual positions. |
| `MOUTHS.tulipL/R` | **Mimic chests**, mouths x=95–190 and 430–525 at y=570. Existing housings become 95 × 36px wooden bodies, iron corner bands 4px, dark interiors. Closed lid spans the mouth; alternate cream/bone-shadow triangular teeth 5px deep along the seam. Closed means no intake, as in v1. Animate the existing `tulipOpen` into a foreshortened lid: back hinge at y=570, lid projection retracts upward 30px and tilts visually 65°. Keep existing 180ms opening/260ms settling and 180ms closing; teeth travel with lid. Open cavity occupies the full catch segment. Draw hinges, lid shadow, gold reflected lower lip, then lid face. Label `MIMIC ×3` and OPEN/SEALED. No biting, damage, or added loot roll. |
| `MOUTHS.attacker` | **Boss portcullis**, x=220–400, y=665–720. Recess is a 180 × 55px soot-black doorway; stone jambs outside its catch span, warm rear glow. Bars 5px wide at 18px spacing with two 5px crossbars. Render dark right edges, iron fronts, thin upper-left highlights. Slide upward 55px, clipped within the housing; entry staging controls motion. Mechanical chain links are 3 × 6px repeated strokes along the two jambs. Label `BOSS GATE ×10` and SEALED/OPEN. Existing closed-shutter collider remains until the sustained phase begins. No boss actor or health bar. |
| Bottom side slots | **Left gutter ×0.5** and **right treasure gutter ×2**, visible cups x=45–150 and 470–575, y=735–775; intake classification still crosses y=755 at splits 150/470. Iron grates, dark channels, left worn iron lip/right brass lip. Grate bars are visual only and do not obstruct intake. Extend dark recessed floor shading to the true side classification extents, so no unmarked catches occur near walls. |
| Bottom center out | **DRAIN ×0.25**, classification x=150–470 at y=755. Shade the complete central trough, retain the existing centered drain sign and divider posts. Increase current ×.15 to ×.25 explicitly in both ordinary and safety-fallback payout paths. |
| Three-reel bay | **Rune slots** in the existing chamfered 210 × 125 bezel, x=205–415/y=275–400; keep the physical peaked deflector roof. Face is stone, extrusion (+8,+8) is wood-dark, window recesses have 4px top shadows. Three 48 × 60 strips remain clipped and scroll exactly as today. Draw a simple rune above a clearly readable `3`, `7`, `12`, or `20`; these are the same four symbols, not new outcomes. Numerals use parchment on mortar. Keep four queue indicators at (280/300/320/340,389), radius 6: empty engraved ring, occupied gold seal. Reach pulls the existing brackets inward 8px; a red wax seal and `REACH` label replace neon beams. |
| Pins / return bumper | **Iron rivets with brass wear**, all 124 positions and PIN_R=6 unchanged. Shadow radius 7 at (+2,+3), black alpha .35; radius-6 dark iron rim, radius-4.5 iron gradient, radius-1 upper-left muted glint. No permanent aura. On hit, cream glint for 70ms and one brass dust ring 6→18px over 220ms. Existing bumper at (540,105), radius 22 becomes a round iron shield with a raised brass boss, preserving its silhouette/collider. |
| Guided launch rails | **Iron loading chute** using `guideOuterRail`/`guideInnerRail`; retain the 40px guide width. Dark recess between rails, 3px iron edge, 1px worn inner edge, occasional rivets on the scenery side. Remove `neonPath` glow. Small amber lane markers illuminate with rate upgrades; they are not extra mouths or colliders. |

Maintain readable circular pin silhouettes and at least the existing playable clearances. Teeth, stone chips, chains, and reliefs cannot imply new collision geometry. Closed mimics need the explicit SEALED cue because their closed body is currently not a newly specified chest obstacle; preserve v1 collision behavior.

### D20 and HUD

Keep the coherent nine-vertex mesh and independent damped numeral. Starter material is carved ivory: center cream, upper facets parchment/cream, side facets bone-shadow, deepest facet wood; ink edges .8–1px with a .5px upper-left cream bevel. Shade each face using the existing mesh orientation and fixed light, with brightness range .65–1.05. A flattened shadow at (+3,+5), radii (12,5), alpha .22 anchors the die to the board. Preserve physical radius 15; visual radius starts at 17. Numeral remains 13px bold Consolas, ink, ±22° maximum in flight and upright at catch. No edges cross its safe area.

Nat 20: gold-inlaid ivory, 8-spike gold/cream local halo 24→40px for 350ms, `NAT 20 ×25` catch label. Remove prismatic cycling. Nat 1: two ink cracks with tension-red inner strokes, six soot motes for 300ms, 140ms local shudder of at most 2px, `CURSE · PITY +20`; no global shake at launch. Golden Fever dice use gold/brass/bone-shadow facets and dark numerals; critical Fever adds a double cream rim and `CRITICAL FEVER ×50`. Show the actual caught payout, not an illustrative number. Keep the 120ms catch pop; snapshot payout eligibility at catch, described below.

Preserve the 64px header and 220px / flexible board / 340px desktop rails, minimum width 1280px, board height minimum 640px. Header is a wood beam with iron corner plates; coin value 32px, income 13px, charge 13px, cap 13px. The charge bar is an inset stone groove filled ember→gold, labeled `BOSS SEAL`, then `GATE OPEN · 20.0s` during Fever. Left rail keeps multiplier, pity, last five rolls, and AUTO toggle; use carved plaques and parchment log slips, with no new permanent telemetry column.

Right rail is **CHARACTER SHEET**: parchment cards on dark wood, thin ink rules, existing 44px icon / flexible description / 88px buy layout. Rename the four tracks Might (Base), Dexterity (Auto Rate), Fortune (Multiplier), and Party Size (Cap); include the mechanical name in the stat delta so fantasy naming cannot hide function. Use ink text on parchment, 12px titles, 12px level badges, 11px descriptions, 44px-high buttons. Each level fills an ink notch, with exact next stat and full bundle cost. Affordable says BUY, locked says cost or requirement, capped says MAX. Keep ×1/×10/MAX and their current all-or-nothing semantics.

System-only fonts: display `Georgia, "Times New Roman", serif` bold; labels `"Segoe UI", Arial, sans-serif`; numbers `Consolas, "Courier New", monospace` with tabular numerals. No faux medieval small body text. DROP becomes a brass lever plate with ink lettering and a 3px pressed travel. Add the pass-2 quest strip below the character-sheet title, one current quest and a progress count; it replaces the existing placeholder note. Next-depth teaser replaces the rail footer, not the playfield. Reuse DOM nodes and update their text/classes in place.

## 2. Fever becomes a staged raid

Use explicit `normal → feverEntry → fever → feverExit → normal`. The 20-second reward window begins after entry, not at the trigger. One event lasts 22.3 seconds: 1.5 entry + 20 sustained + .8 exit. Trigger is triple or full seal. Repeated triggers never extend the timer, restart entry, or reset the win total.

| Event time | Exact presentation and gameplay |
| --- | --- |
| 0–.30s | Freeze physics, launch accumulation, catches, and reel advancement for the complete 1.5s entry. Queue one manual press, never a backlog. Advance a separate presentation clock. Darken masonry to .45 black, but keep dice and mouth labels readable. `THE SEAL BREAKS` replaces ordinary banners. Reset event win/combo once. |
| .30–.95s | Portcullis cranks from 0→100% open using ease-in-out, with three small stepped chain movements. Two stone seals beside the reel bezel separate by 12px in the old wing attachment region. These are decoration, not moving blockers. Torch light grows to gold alpha .28. |
| .95–1.20s | A 36-coin fountain erupts upward from (310,665), speed 100–220px/s, gravity 300, lifetime .8–1.2s. Coins are cosmetic, never currency grants. |
| 1.20–1.50s | `JACKPOT` slams at (310,220): scale 1.35→1 over 180ms, 3px shake decays over 200ms, local gold backing flash alpha .25 over 120ms. No full-screen flash or extra hit-stop. At 1.50 resume physics and open attacker intake; start the exact 20s reward clock and release the single queued press if capacity allows. |
| Sustained 0–15s | Global payout ×2; AUTO rate ×2, only if purchased and ON. Manual drops remain available. Both mimics open. Gold coins rain behind hardware at 12/s with lifetime ≤1.5s. Every attacker catch increments `GATE COMBO n`, including a zero-pay Nat 1, and punches the win counter 1→1.12→1 over 180ms. Combo is spectacle, not another payout multiplier. At 5/10/20 catches add a seal stamp and use 16/20/24 rain coins per second respectively. |
| Sustained 15–19s | Countdown 5/4/3/2, one .25s gold gate-lip pulse per second. Keep the exact remaining time in HUD. Rain remains within its budget; no frame-wide strobe. |
| Sustained 19–20s | `LAST CHANCE` for exactly 1s; 12 upward sparks at the gate and gold rim intensity +20%. This surge changes no rate, odds, multiplier, or deadline. Dice already in flight have no hidden grace period. |
| Exit 0–.25s | At expiry, disable attacker intake and restore ordinary rewards before physics. Gate closes over .25s. A caught die retains its snapshot even if its 120ms catch finishes now. Expiry sting is a short closing gate impact, dust ring, and `GATE SEALED` stamp; audio remains outside pass 1. |
| Exit .25–.80s | Win total holds while color fades back over .55s; resume normal launches/physics throughout exit. Clear combo after the hold. Reels can resume after exit. Show the next seal charge; do not immediately chain into another event. |

Existing reel spins and four queued credits pause during entry and exit, retain order, and run during sustained Fever. Pair/triple results during sustained grant their normal listed reel coins but only small next-seal charge (see balance). A trigger pending at entry cannot duplicate the event. Snapshot `B`, `G`, pocket multiplier, Fever eligibility, and critical factor in `beginCatch`; increment combo at catch acceptance and award coins once in `resolveCaughtDie`. This eliminates expiry/upgrade purchases changing a die already being celebrated. Fever total includes every award whose snapshot belongs to that event, including late catch resolution during exit.

Replace `drawFeverWings()` with the separating carved seals, and replace the 40-bulb LED chase with static frame rivets and four small ember insets that breathe together at .5Hz. Replace rotating radial rays with broad torch spill from the open gate. Leave y=275–477 clear for reels and heso; the total remains anchored near (310,220), with combo as a second compact line. Priority is JACKPOT / LAST CHANCE / GATE SEALED, then Critical Fever, then ordinary roll banners; a Nat 1 cannot overwrite entry staging.

### Effect ceilings and clocks

The existing pools remain exactly 160 particles and 30 popups. Divide particle admission into 40 fountain/rain, 48 critical/catch, 32 pin sparks/dust, 16 ambient torch embers, and 24 emergency event accents. Sum = 160. During entry use only 36 of the rain reservation. At 24 rain/s and 1.5s lifetime, occupancy ≤36. Maximum 16 ambient particles. During sustained play pin hits emit at most one particle and only 16 emissions/s globally; use the existing non-particle ripple for the rest. Critical catch admits at most 12 particles. Drop optional effects when their category is full; never recycle an active critical effect using the current unconditional `pool[0]` fallback.

Popup budget: 18 ordinary, 8 critical, 4 lifecycle. Coalesce same-pocket ordinary rewards within 100ms; preserve critical face/amount labels separately. HUD/banner text uses fixed DOM/Canvas labels, not extra pool slots. Life remains .65s, drift 42px. Saturation must never suppress awards, counters, or state changes. Cap ripples to 24 live entries as well.

Entry presentation timing uses clamped visible-frame elapsed time; no catch-up on hidden tabs. Sustained rewards use `simTime`. Suppress launch-time Nat 20 hit-stop; one 80ms catch hit-stop is allowed at most once per second outside entry/exit. Low-motion presentation uses fades, no camera motion or slam scaling, and retains all timing and text. Implement a small inline checkbox by existing controls if no settings surface exists; a settings menu is unnecessary.

## 3. Balance sheet v2

### Economy definitions and payout variance

One currency: coins. Start at **0**, replacing 25. Drops cost nothing. Keep fractional coin balances internally; round only display. Spending never reduces `totalCoinsEarned`. Milestone eligibility uses total gameplay coin awards (pocket and reel), excludes starting grants and quest rewards, and counts each award once. No offline earnings, premium currency, paid randomness, or reset is introduced.

For level counts Blev and Glev, `B = 1 + .15*Blev`, `G = 1 + .20*Glev`. Normal `pay = B * G * faceValue * pocketMultiplier`; sustained Fever adds ×2. Face is uniformly chosen 1–20 once at launch. Never change outcomes for animation.

| Face | Face value before pocket/B/G | Feedback / extra rule |
| --- | --- | --- |
| 1 | 0 | +20 pity at catch, ordinary seal charge still applies |
| 2–9 | `.2 * face` = .4–1.8 | Small copper trickle |
| 10–14 | `.2 * face` = 2–2.8 | Brass glint |
| 15–19 | `.2 * face` = 3–3.8 | Engraved high-roll seal |
| 20, normal | `(.2*20)*25 = 100` | Nat 20 ×25; no bonus seal charge and no forced triple |
| 20, sustained Fever | `(.2*20)*50 = 200` | Critical Fever ×50, replacing ×25 rather than multiplying it |

Pocket multipliers: hoard 1.5, open mimic 3, open boss gate 10, left gutter .5, right gutter 2, center drain .25. No pocket multiplier upgrades in pass 1. At B=G=1, ordinary face 10 in a mimic pays 6; normal Nat 20 in hoard pays 150; Fever face 10 in attacker pays 40; Critical Fever in attacker pays **4,000**. The last is a chase moment from an actual catch, not merely rolling a 20 anywhere.

Five Nat 1 catches fill pity (20 each), reset to zero, and open both mimics for 10s. Each individual Nat 1 opens them for 2s, replacing the current 8s; full pity is materially better. Pair opens for 6s. Remove the current tulip-catch 2.5s extension to prevent self-sustaining bloom. All timed extensions use max(existing, requested); sustained Fever always keeps both open. Expected full-pity interval is 100 settled dice. Pity changes access, never secretly rerolls a face.

### Rune weights and seal charge

Replace independent reel picks + `pairBias` + `tripleOverride` with one mutually exclusive outcome draw. The old review's ~23.11% triple used earlier values; current .30/.10 values yield `.10+.90*(.30/4+.70/16)=20.6875%` for ordinary credits, and the Nat-20 heso `rainbow` override raises the uniform-face mixture to about24.65%. The current source comment's approximate odds are not the arithmetic authority. Remove that override. Tier changes queue decoration only.

| Outcome class | Exact probability / spin | Target generation | Result |
| --- | --- | --- | --- |
| Triple | 1% | Pick one of 3/7/12/20 uniformly, repeat three times | 20*B*G coins and trigger Fever in normal mode |
| Reach, pair only | 9% | Pick A uniformly, B uniformly from other three; A,A,B | 4*B*G coins, +2 seal points, 6s mimic bloom |
| Pair without Reach | 9% | A,B,A or B,A,A equiprobably, A≠B | Same pair reward |
| All different | 81% | Uniform choice of the 24 ordered distinct triples | No reel coins/bonus charge |

Probabilities sum to 100%. Pair-only =18%; pair-or-triple =19%; Reach =10% (the 9% losing Reach plus 1% triple); success conditional on Reach =10%. Ordinary locks .7/1.1/1.5s; Reach extends third to 2.9s. Reveal Reach only after the first two matching locks. Do not add artificial near misses. Four queued credits plus one active remain; overflow converts to **+1 seal point**, explicitly labeled, replacing +8%.

Seal uses 0–100 points (convert to current 0–1 storage if desired): every settled die +.25, heso an additional +1, pair +2. No other pocket charge, no Nat-20 launch charge, no attacker-specific bump. A full seal triggers entry. Heso always grants one spin credit even for a Nat 1. Triggering triple consumes current seal rather than carrying it into the next event.

During Fever, settlement/heso/pair charge earns into `nextCharge` at one-quarter these rates, capped at 20 points total. A Fever triple adds 5 next points plus its reel coins; never extends Fever. During exit, ordinary charge is banked with next charge; apply the same 20-point carry ceiling at completion. Reset eligible-drop protection at event start. A documented bad-luck ceiling triggers after 300 normal-mode settlements since the last event, independent of heso rate; show `SEAL GUARANTEE n/300` in the existing charge tooltip, not a hidden guarantee.

Frequency calculation at **one settled die per second**, with heso share h=.10 and negligible queue overflow:

`charge/drop = .25 + h*(1 + .18*2) = .386 points`.

Charge reaches 100 near 259 dice. Triple hazard per die is `.10*.01=.001`. Approximate expected first trigger is `E[min(geometric(.001),259)] = (1-.999^259)/.001 ≈228 seconds`, plus travel and reel completion latency. About 16.5% trigger before 180 dice; most remaining runs trigger around 259. This is a target distribution, not a promise every player waits 3 minutes. At h=.05/.15, charge thresholds are 315/220 drops, with the first clamped to 300; mean first trigger is approximately 279/188 seconds. Thus 5–15% heso share gives a useful 3–5 minute first-event band in expectation.

If the player continues manual 1/s after buying .25/s AUTO at 60s, 259 settlements arrive near 219s, and the same approximation gives roughly 195s to first trigger. If AUTO replaces manual play, .25/s is intentionally much slower; the 3–5 minute target is active play. Repeated events at 1 settled die/s take approximately 3–4.2 minutes including staging, depending on carry charge, heso share, and luck. Neither rate nor cap is assumed to increase actual throughput without measuring rejected launches and travel time.

### Upgrade curves and visible purchases

Price of next level L (zero-based) is `ceil(baseCost * growth^L)`. Preserve summed per-level rounding in bulk quotes. Levels cap as below; no infinity/MAX loops. Stats are additive in levels; costs are geometric. This prevents exponential payout growth from chasing cheap purchases.

| Existing track / sheet name | Base / growth / cap | Mechanical effect | Visible change on every purchase |
| --- | --- | --- | --- |
| Base / Might | 90 / 2.8 / 8 | B=1+.15L; initial three costs 90,252,706 | Add one inlaid notch to die trim; visual radius `17+.125L` (max18), collider stays15. Levels4/8 replace trim with brass/gold. Sheet shows exact payout factor. |
| Rate / Dexterity | 180 / 3.0 / 6 | AUTO=.25L/s; first costs180,540,1620; unlock gate below | Add one amber chute marker and one tooth on the decorative launcher ratchet. More frequent launches visibly express the stat. AUTO stays OFF until selected. |
| Multiplier / Fortune | 420 / 3.2 / 6 | G=1+.20L; first costs420,1344,4301 | Add one gold seal to hoard housing and iron/brass corner plates to rune bay in six defined positions; mouth sizes/odds unchanged. |
| Cap / Party Size | 700 / 2.8 / 8 | 8+2L active dice, maximum24 | Add two filled roster studs on the footer/cap plaque; more simultaneous dice only when demand exists. Never pretend cap raises rate. |

Rate level1 becomes purchasable at 400 lifetime gameplay coins. Pass 1 implements this one onboarding gate in the existing card; pass 2 folds it into the milestone table. Subsequent rate levels require no additional threshold until level4, which requires the second-stream milestone. Explain this lock in the delta text. No automatic purchases. Preserve input focus and exact ×10/MAX cap behavior.

Suggested early choice path for the model below: Might1 at about15s; Dexterity1 at60s; Fortune1 at120s; Might2 at180s; Party Size1 at300s only if cap blocks launches; Dexterity2 at360s; Might3 at480s. These are affordable example decisions, not forced timers. Skipping a cap purchase frees 700 coins. Higher tiers cost minutes of income; they cannot all be bought after a single ordinary pocket.

### Income math and target validation

These are analytical design assumptions, **not measured v1 route shares**. Required ordinary pocket mix: heso .10, mimics combined .10, left .30, right .10, drain .40 (sum1). This includes closed/open mimic uptime across normal play. Face and route are assumed independent. Existing physics, especially gate state, may violate that assumption; collect face-conditioned shares before calling the economy balanced.

Normal expected face value is `(.2*sum(2..19)+100)/20 = 6.89`. Mean pocket multiplier is `.10*1.5+.10*3+.30*.5+.10*2+.40*.25=.90`. Expected pocket yield is6.201 per die at B=G=1. Reel contribution per die is `.10*(.18*4+.01*20)=.092`. Total is **6.293*B*G** per settled die.

Only 5% of faces are critical, but they contribute 5/6.89≈72.6% of face-value expectation. Median runs will trail the mean early. Probability of seeing no Nat20 in15 dice is `.95^15≈46.3%`; therefore first upgrade near15s is an **expected-income target**, not a median guarantee. Before the first critical, income is about1.88/die under these shares, so some players need roughly48 ordinary settlements for90 coins. Accept a first-upgrade median of15–30s and p90≤55s; if testing misses this, use a disclosed one-time starter contract reward rather than secretly changing die odds. Do not claim 15s for every seed.

First90 coins takes90/6.293≈14.3 settlement seconds before travel latency; Might1 raises ordinary yield to7.237/die. At60s the example path has earned about420, passes the400 lifetime gate, and has330 spendable before the180 Auto purchase. The first automation target therefore holds near60s on the mean-income path even after buying Might1.

For a transparent Fever estimate assume heso .10, mimics .18, attacker .12, left .24, right .08, drain .28 (sum1). Mean pocket multiplier is2.24. Critical Fever expected face value is11.89. Including global×2 and reel coins, expected Fever yield is `11.89*2*2.24 + .092*2 =53.4512` per die before B*G. Rate is `manual1 + 2*auto`, versus `1+auto` normally. No combo factor is included.

| Active time | Example levels B/R/G/C | Ordinary gross coins/s | Cumulative gross without Fever | Illustrative cumulative with Fever |
| --- | --- | --- | --- | --- |
| 1 min | 1/1/0/0 | 9.05 after purchase | 420 | 420 |
| 3 min | 2/1/1/0 | 12.27 after purchase | 1,614 | 1,614 |
| 5 min | 2/1/1/1 | 12.27 | 3,087 | 5,343 |
| 10 min | 3/2/1/1 | 16.42 | 7,561 | 13,209 |
| 15 min | 3/2/1/1 | 16.42 | 12,489 | 21,528 |

Ordinary cumulative values integrate the suggested purchase schedule, including the120s Fortune purchase and360s rate purchase. Fever column is a **conditional scenario**, using reward windows at240–260,510–530,780–800s; it is not the unconditional expectation of the stochastic process. First event adds `20*1.3*1.2*(53.4512*1.5 - 6.293*1.25)≈2,256` above ordinary income; each later event adds about3,392. Entry pauses and travel latency are omitted in this approximation, a roughly1–3% timing correction. Do not present the conditional column as simulation output. No quests, second-stream bonus, or pocket upgrades are included, so it is a conservative progression baseline after unlocks.

Cumulative spending on the example path is270/942/1642/2888 at1/3/5/10min; corresponding ordinary-only wallet balances are150/672/1445/4673. Fever is surplus the player can choose how to spend. The5000 major milestone falls near5min with the first raid, and the20000 teaser near15min with three raids. Without lucky raids they arrive later: the table intentionally exposes that dependency. A first raid with no Critical Fever attacker catch earns much less than its mean. At roughly30 Fever settlements, probability of at least one critical attacker is `1-(1-.05*.12)^30≈16.5%`; most raids do not contain the chase moment. Keep the label honest and the pity route visible.

Acceptance is a measured distribution: first upgrade median15–30s/p90≤55s, Auto median50–80s, first Fever mean180–300s at active1/s, first major milestone median4–7min, next-depth teaser typically12–20min. Record p10/p50/p90, actual settled rate, heso and attacker shares, and wealth with/without critical catches across at least1000 seeded economy runs using measured route distributions. Then verify real browser sessions; a synthetic route model cannot certify physical routing. If heso is outside5–15%, tune charge per heso first; do not move pins just to force the spreadsheet. If early scarcity is excessive, adjust starter cost/reward, not hidden odds.

### Milestones, starter contracts, and depth 2 (pass 2)

Lifetime thresholds unlock capabilities; coins remain available to spend. Early400 threshold is onboarding, while5000 is the first **major dungeon milestone**. No threshold grants a reset or a free spending spree.

| Total gameplay coins | Unlock / player-visible consequence |
| --- | --- |
| 400 | Supply lever: allow Dexterity1 purchase for180; retain AUTO toggle opt-in. |
| 5,000 | Hoard secured: unlock pocket reinforcement purchase for1,200. One purchase raises heso×1.5→×2 and mimic×3→×3.5; adds a gold hoard lip and iron mimic corners. No width/odds change. |
| 12,000 | Second stream: unlock purchase for2,500. Adds .25/s to enabled AUTO and allows rate levels4–6. Both streams use the same physical guide, staggered halfway through their intervals; no second launch lane. Fever doubles their combined rate. Max ordinary AUTO=1.75/s. |
| 20,000 | Depth-2 teaser: reveal a locked stair seal in the sheet footer and current run-rate comparison. Text: `NEXT DEPTH — PRESTIGE PREVIEW`. No functional reset button. |
| 40,000 | Depth-2 preview becomes readable: proposed future reset would trade run upgrades for permanent+10% B and a new stone treatment. Label as preview/unimplemented; no reset or currency deduction ships in this pass. |

The second-stream purchase can saturate the24-die budget; cap rejected automatic launches without catch-up bursts, show the cap warning, and measure flight time. A second stream is scheduling through the existing launcher, not a fictitious board feature. These bonuses should accelerate the baseline only after their thresholds and actual purchases.

Starter quest strip: one visible contract, all counters accumulate from session start, in the following claim order. Claim each once; rewards go to wallet but not milestone total. Use a small bitmask and counters in state. No daily rotation, expiry, quest engine, extra currency, or external service.

| Contract | Completion counter | Reward |
| --- | --- | --- |
| Into the Vault | 20 dice settled | 20 coins |
| Dragon's Due | 5 heso catches | 30 coins |
| Mark of Might | Buy Might1 | One optional etched-die cosmetic, no payout change |
| Wake the Mimics | 3 mimic catches | 40 coins |
| Turn the Winch | 15 automatic launches accepted | 40 coins |
| Break the Curse | Fill pity once | 60 coins |
| Breach the Gate | Complete first Fever, including exit | 100 coins |
| Hoard Raider | 10 attacker catches across events | 150 coins and brass nameplate cosmetic |

Total coin rewards are440, small relative to the first5000 milestone. First claim requires20 settlements and cannot make the first upgrade immediate; later claims may modestly accelerate Auto. Show current requirement and next reward together, with a visible CLAIM button. Do not force a heso quest to complete before its later counters can accumulate. Prototype counters are session-only; label that clearly. Persistence and actual prestige need their own later implementation contract, not a silent save system in this pass.

## 4. Implementation phasing and review gates

### Pass 1 — one complete dungeon raid

1. Establish the palette and cached material layers. Reskin dome, launch rails, pins, actual pocket housings, rune bay, dice, and existing HUD. Preserve geometry and uniform scaling. First visual proof: baseline at1280×800 and1440×900 shows stone recesses, solid pin silhouettes, wood and iron, readable dice, and no cyan/magenta outlines.
2. Add explicit entry/sustained/exit handling around existing `enterFever`, `updateSim`, `updateMechanisms`, `isFever`, `isTulip`, and overlay positioning. Keep reward state separate from visual blend. Implement snapshot semantics, banner priorities, category budgets, and low-motion alternative. Test the full heso→reels→gate sequence, not only `forceFeverClean`.
3. Replace reel generation, payouts, charge, pity, costs, caps, and rate formulas as one coherent balance table. Add lifetime total solely for the400 Auto gate and future integration. Keep mode transition processing before physics. No milestones beyond the onboarding gate or quest strip ship yet.
4. Verify exact pair/triple probabilities, queue overflow, Nat1/20 in each pocket, threshold crossings, AUTO OFF, cap saturation, and an attacker catch just before/at/after expiry. Force overlapping critical/reel/entry banners. Compare baseline/Fever images at actual desktop scale and in low-motion presentation. Profile60s at8 and24 dice; report median/p95 frame times on the named browser/device. Targets:60fps on the reference desktop, no pool growth, no console errors, no hidden payouts or timer extension. These are future acceptance tests, not claims made by this document.

Pass1 is complete only when one staged raid and the revised earning path work together. Do not expand dungeon content before that proof. The small rarity change alone cannot fix geometry, flat materials, or presentation.

### Pass 2 — session structure

Add the milestone table, two explicit unlock purchases, second-stream scheduler, eight contracts, and depth-2 preview. Reuse the right rail instead of adding new tabs or screens. Minimal new data: `totalCoinsEarned`, milestone/claim bitmasks, accepted-auto/settled/pocket/event counters, reinforcement/stream booleans, and one stream accumulator. Existing helpers remain in the single IIFE; no classes, ECS, router, quest scripting language, external dependencies, or multi-file architecture required.

Recompute the income distribution with milestone purchases and quest claims enabled; compare it to pass1. Prove claims are idempotent, total coins never decrease on spending, bulk buying respects unlocks/caps, and a threshold crossed by one large critical award unlocks every eligible milestone once. Preview is informational; actual depth-2 reset, persistence, new board layout, and audio remain deferred. Session-only reset behavior must be visible in the footer.

### Current code that fights this direction

- `preRenderStatic`, `drawMechanics`, `drawD20`, `STAR_COLS`, `neonPath`, `drawReelBayAndOrbs`, `render`, and CSS contain literal neon colors. Updating root variables alone leaves the old look. Replace full-board wash/rays, wing polygons, and frame chase calls, not just their colors.
- `staticLayer` currently mixes pin hardware and decorative base surfaces. Lighting behind pins and foreground occlusion need the layer split above. Rebuild cached progression decoration on purchase as well as resize, with stable grain seeds.
- `attackerOpen` currently follows a180ms Boolean blend. It must follow entry/exit phases; the collider/intake gate must use reward eligibility rather than a fractional draw pose. `isFever` must mean the20s reward phase, not “any raid animation.”
- `launch` currently gives Nat20+25% charge, starts special-roll impacts, and blooms every Nat1 for8s. `startReelSpin` forces `rainbow` triples; `finishReels` gives pair+50%; overflow gives+8%. Remove all of these old economy paths or the new table is false.
- `resolveCaughtDie` evaluates live upgrades/mode after the120ms catch delay. Store payout factors at catch and event identity for consistent expiry accounting. Bottom payout multiplier appears in both crossing and safety fallback; update both.
- Existing `nextCharge` can lead straight back into Fever. New carry cap and explicit exit must prevent instant chaining. `forceFeverClean`/QA helpers also need phase-aware reset semantics when implementation occurs.
- `autoRate`, `globalMult`, `baseValue`, upgrade descriptions, header labels, and footer copy encode old values (including AUTO×4). Update display and calculation together. `describeUpgrade` currently uses a cap-specific MAX message for any capped track; generalize its text when all tracks receive caps.
- `takePool` replaces slot0 when full, and `ripples` is not the160-particle pool. Enforce category admission and a separate ripple ceiling. Coalescing must not erase the critical face label.
- `state.qa.pockets` already provides a useful measurement base, but counts alone do not establish rate or face/route independence. Add elapsed-time and face-conditioned totals in local QA state when implementing; no network telemetry is needed.

Readiness: rules and ownership PASS for a doc-only prototype handoff; economy calibration, visual quality, runtime behavior, and performance UNVERIFIED until implementation and measurement. The largest risks are unmeasured route shares, critical-heavy early variance, and decorative geometry obscuring colliders. The smallest next proof is a baseline dungeon frame plus one real heso-triggered staged raid with the new numbers. No code, other documentation, or handoff files were edited in this pass, per the owner's explicit file-only scope.
