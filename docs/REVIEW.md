# Pachinko D20 — prototype art and gameplay review

Review scope: documentation only. Evidence: `index.html`, `SPEC.md`, `research/visual-research.md`, and the supplied real-browser `captures/verify-baseline.png` and `captures/verify-fever.png`. Code citations below refer to the reviewed file's line numbers. No implementation, generated art, or other project files were changed. Handoff files are deliberately outside this pass.

**Verdict: the prototype does not yet prove its central fantasy.** The owner-confirmed launch failure makes the crown decorative. The art copies palette tokens and component names but misses the research's geometry, material hierarchy, mechanical staging, and readable dice. The Fever capture demonstrates a state change, not a successful end-to-end heso-to-jackpot acceptance run.

This is a source and capture review, not a fresh runtime or performance certification. The captures are 764 × 429 and omit the right rail and lower left controls; absence from these images is not evidence those components do not exist. Numerical estimates below are analytical, not measured playtest outcomes. Priorities are P0 blocker, P1 major, and P2 polish. All proposed coordinates use the existing 620 × 800 board space unless explicitly marked CSS pixels.

## 1. Bug register

1. **P0 blocker — launch cannot reach the crown; the painted channel has no physics.**

   **Symptom:** Dice climb into the left shoulder and return down that side. The upper board cannot perform the promised launch/crown/scatter sequence. The Fever capture's cluster on the left and repeated left-slot log entries are consistent with this, though a still image cannot establish a distribution.

   **Root cause:** `launch()` starts at `(54,690)` with `(vx,vy)=(110,-1120)` (`index.html:64`). Ignoring collisions, gravity 1400 gives a rise of `1120²/(2×1400)=448`, apex `y=242` at 0.8s and `x≈142`. Semi-implicit integration makes the rise slightly smaller. Crown pins occupy approximately y=47–140 (`:56`). The decorative Bézier ends at `(245,52)` (`:86`), but physics contains only rectangular walls, ceiling, and pin circles (`:71–73`): no channel constraint or return bumper. Earlier pin collisions further spoil the intended ascent. The vector speed cap of 1250 (`:71`) means even an arbitrarily large replacement `vy` is clipped; a purely vertical 1250 launch rises only about 558px, to y≈132, before discrete-step loss.

   **Prescribed fix:** Treat launch as a distinct guided phase. Use an initial speed of 1450px/s and raise the launch-phase speed ceiling to 1600; retain gravity 1400 and the field ceiling of 1250 after release. The unguided lower bound to reach y=60 is `sqrt(2×1400×630)≈1328px/s`, so 1450 provides useful margin. Build a 40px-wide collision guide around a centerline from `(54,690)` through the left rim to `(245,52)`, then across the crown to a release point near `(350,65)`. Integrate tangential motion with gravity projected onto the guide; suppress field-pin/pocket contact until release. At release, use the guide tangent pointing right/down, then normal gravity and pin collisions. Place a physical return bumper near `(540,105)`, radius 22, restitution 0.55, and keep crown pins below the travel corridor so they are struck on descent. The rendered rails must share this geometry. Validate 100 launches: every die exits above y=90; first field contacts include crown pins; both shoulders and the center receive dice. Do not accept a speed-only patch.

2. **P1 major — board and dice are nonuniformly stretched; desktop controls can be clipped.**

   **Symptom:** In both captures the cabinet is a wide, flattened tray, pins are horizontal gold beads, tulips are slits, and Fever dice resemble tiny flat chips. The right upgrade rail is off-image. The visual failure is structural before it is decorative.

   **Root cause:** `resize()` independently assigns `sx=W/620` and `sy=H/800` (`:85`), and all board geometry uses those scales (`:98`). A roughly 540 × 336 stage gives sx≈0.87 and sy≈0.42: a 30px die becomes roughly 26 × 13px. CSS uses a 1100px app minimum, a 540px stage minimum plus side rails, and hidden page overflow (`:9–14`); SPEC calls for a 1280px desktop minimum. The canvas receives the stage's border-inclusive bounding rectangle as an explicit CSS size (`:85`), also producing a small clipping/measurement discrepancy.

   **Prescribed fix:** Use one scale `min(contentWidth/620,contentHeight/800)` and center the board with explicit offsets; apply those offsets to board-attached HTML overlays too. Use content-box dimensions and a ResizeObserver, rebuilding the static cache only when size/DPR changes. Set the desktop design minimum to 1280px, allow scrolling below it, and establish a minimum board viewport height of 640 CSS px instead of flattening the board. Verify 1280×800, 1440×900, and a short desktop window; preserve circular pins, hexagonal dice, reachable controls, and no reinitialization of active dice on resize. Mobile layout remains cut.

3. **P1 major — hit-stop does not stop dice and prolongs the flash.**

   **Symptom:** Nat 20 and Fever lack the intended decisive frozen impact; their flash can linger while dice continue moving.

   **Root cause:** The loop runs both `physics(FIX/2)` calls before `update()` checks `state.hitStop` (`:80`, `:106`). The early return freezes effect decay and auto-launch accumulation, not physics. `state.flash` also does not decay during that return (`:83`); Fever initializes it to .16, with up to .85 full-screen white (`:68`, `:99`).

   **Prescribed fix:** Gate physics and gameplay simulation before stepping, using an 80ms real-time freeze deadline. Continue rendering and decay the presentation flash independently over 60ms from alpha .85 to zero; shake 6px decaying to zero over 200ms. Do not accumulate a physics catch-up burst during the freeze. Confirm die coordinates remain constant throughout the 80ms and normal pin hits never stop the simulation.

4. **P1 major — pocket contact does not match visible mouths or entry direction.**

   **Symptom:** A die can vanish before visibly entering heso, be caught while rising through a tulip/attacker, or pass through the reel cabinet. The open attacker becomes a thinner line rather than a generous opening. Side-slot payouts occur in largely unmarked space.

   **Root cause:** Heso checks center position inside y=410–470, although its drawn cup is around y=430–477 (`:75`, `:89`). Tulip and attacker checks use broad rectangular volumes with no downward-velocity or crossing requirement (`:76–77`); their drawings do not share collision geometry (`:90`, `:94–95`). The attacker visual shrinks from height 35 to 15 when open, while its trigger is 65px tall. Bottom payout classification uses x<150 or x>470 at y>755, while only labels mark side slots (`:78`, `:90`). The reel bezel and closed shutter have no collision surfaces. Closed tulips never catch, despite research §1 describing a narrow closed aperture; SPEC does not resolve this distinction.

   **Prescribed fix:** Define each mouth once for both drawing and collision. Use downward swept crossing of a mouth segment, followed by a 120ms catch state, and exclude guided launch dice. Set heso lip y=430, x=279–341; open tulips y=570, x=95–190 and 430–525; attacker y=665, x=220–400; bottom segments y=755, split at x=150 and 470. Expand endpoint tests by die radius only where a funnel physically guides the die. Add collision surfaces around the reel bezel and sealed shutter, and aligned guide pins. For this v0 prescribe sealed tulips with no intake until bloom; explicitly distinguish that simplification from research's narrow closed catch. Verify approach from above, below, and the side, and exactly one payout per die.

5. **P1 major — heso hits during a spin silently lose their reel reward.**

   **Symptom:** Several successful heso catches can pay coins but produce only one spin, making increased throughput less rewarding.

   **Root cause:** `resolveDie()` always calls `spinReels()`, which immediately returns if already spinning (`:66`, `:70`). There is no queue, even though research §1 specifies four horyū queue orbs. A Reach spin lasts 2.9s instead of the ordinary 1.5s (`:82`), enlarging the loss window.

   **Prescribed fix:** Add four queued spin credits in addition to the active spin; consume one on completion. Show four orbs below the reels. When full, explicitly convert further heso spin credits into +8 percentage points of charge in addition to the normal heso payout charge, with a `QUEUE FULL +8%` message. Preserve the normal 0.7/1.1/1.5s lock sequence and documented 1.4s Reach extension. Reach should become visible only once two matching reels have actually locked, not from preselected targets at spin start (`:66`, `:97`).

6. **P1 major — Fever lifecycle has order-dependent resets, ineffective recharge, and shrinking gate timers.**

   **Symptom:** A payout at Fever expiry can accidentally start another Fever; attacker “mini gauge bumps” cannot visibly matter; a new triple extends the timer and resets the win total; a pair can close tulips before Fever ends.

   **Root cause:** `startFever()` sets charge to 1, extends `max(oldEnd,now)+20s`, and clears `feverWin` (`:68`). Charge stays saturated during Fever. Physics resolves payouts before `update()` clears an expired Fever (`:70`, `:83`, `:106`). Thus the first post-expiry payout can see charge≥1 and restart before cleanup. `finishReels()` assigns `tulipUntil=now+8000` without taking the maximum (`:67`), potentially shortening a 10s pity bloom or 20s Fever bloom. The ordinary +3% attacker charge is clipped at 1 (`:70`, `:77`).

   **Prescribed fix:** Process state transitions before payouts. Use an explicit normal/Fever state and a separate next-Fever charge. Enter Fever for exactly 20s, reset next-charge to zero, and accumulate attacker +3% there. During active Fever, triples grant their reel bonus and +50% next-charge without extending the timer or erasing the win total. At expiry, restore normal state, then evaluate earned next-charge once. Tulips stay open whenever Fever is active; all temporary bloom updates use `max(existing,requested)`. Test expiry with a same-step landing, a triple during Fever, a pair during pity bloom, and expiry with/without full next-charge. These are prescribed resolutions of behavior the contract leaves ambiguous.

7. **P1 major — Fever automation contradicts its toggle and can get slower after an upgrade.**

   **Symptom:** Fever launches dice with AUTO OFF at rate level zero; buying the first auto level removes that behavior. With AUTO ON, first-level Fever rate is only .8/s, slower than the free 1.5/s before buying it.

   **Root cause:** `update()` has a special `isFever() && autoRate()===0` branch launching at 1.5/s regardless of `state.auto`; bought automation uses `.2×level×4` and respects the toggle (`:80`). Neither the fallback nor its reversal is in SPEC.

   **Prescribed fix:** Follow the contract: automatic rate is `0.2×level×(Fever?4:1)` only when AUTO is ON. Keep manual launches available during Fever. At level zero, the toggle reads `LOCKED — BUY AUTO`; after purchase, expose the current rate beside it. Do not silently activate the toggle. If a guaranteed early cascade is desired later, make it an explicit bonus mechanic with its own rule, rather than a hidden zero-level exception.

8. **P1 major — landing resolution and special-roll spectacle are incomplete.**

   **Symptom:** Dice disappear instantly on catch; payout labels do not show the rolled face; Nat 20 has a banner/flash but no local prismatic starburst. Nat 1 has a launch-time shake but no dedicated catch treatment.

   **Root cause:** `resolveDie()` immediately marks the die dead and `physics()` removes it (`:70`, `:79`). `award()` only includes the pocket label and payout (`:69`); the roll log carries the face separately. `drawD20()` supplies a gradient for crits but no starburst, uses a 500ms Nat 1 glitch deadline (`:64`, `:93`), and does not render a coherent rotating facet mesh. The inner triangle stays fixed while only outer vertices rotate; spokes cross the central number face. The numeral remains within ±22°, but its rotation is the clamped negative mesh angle rather than a damped upright transform.

   **Prescribed fix:** On catch, disable collisions and store a presentation snapshot for 120ms; snap numeral to 0°, scale 1→1.25→1, then remove it and show `D20 18 · HESO +27` (actual computed payout). Keep exactly one award event. Add the local Nat 20 starburst and Nat 1 treatment specified in art corrections 4 and 8. Do not reroll the assigned outcome when adding cosmetic tumbling.

9. **P2 polish — cap upgrades exceed the simulation budget; bulk descriptions misstate the purchase.**

   **Symptom:** Dice Cap can grow without bound; ×10/MAX buttons quote a bundle while the descriptive delta still describes one level.

   **Root cause:** `diceCap()` is `8+2×level` without a maximum (`:52`), whereas SPEC budgets approximately 25 active dice. Costs correctly use ceil-rounded per-level geometric growth and sum each level (`:100–101`); ×10 is all-or-nothing and MAX is limited to 999 levels per quote. Descriptions ignore quoted quantity (`:47–50`, `:102`). Global Multiplier is additive +0.10 per level, a reasonable interpretation of SPEC's +10%, not a demonstrated arithmetic defect.

   **Prescribed fix:** Cap at 24 (eight +2 purchases), show `MAX LEVEL`, and clamp bulk quotes to remaining levels. Use quote quantity in every resulting-stat description. Keep all-or-nothing ×10 behavior and label it as such. Verify exact affordability, zero-affordability MAX, intermediate ceil rounding, and the last cap level. Do not report geometric cost math as broken: it is implemented correctly for these ordinary cases.

10. **P2 polish — displayed income conceals low growth, while early economy choices are poorly separated.**

    **Symptom:** A useful fractional income can appear as `+0 / sec`; the first auto upgrade is visibly slow, the multiplier is dominated by Base early, and reel bonuses can dwarf normal play.

    **Root cause:** The rolling five-second sum is correct, but `fmt()` floors every value below 1000 (`:53`, `:104`). Starting coins are 25; Base costs 12 then 20, Auto 45, Multiplier 80, Cap 120 (`:45–50`). Base's first purchase doubles payouts for 12; multiplier's first purchase adds 10% for 80. A reel pair awards a fixed 250×global multiplier independent of Base (`:67`).

    **Prescribed fix:** Display income to one decimal below 100/s. Keep the first Base purchase immediate, label Auto as “one die every 5s” at level one, and teach that it must be switched on. After fixing board flow, measure first Auto purchase and first Fever rather than balancing against the left-slot defect. Initial playtest targets: first earned purchase within 15s, first Auto within 30s of active dropping, and first Fever in 45–90s of active play. Scale the reel bonus to `25×baseValue×globalMult` rather than flat 250, then retest. Make no stronger pacing claim until pocket frequencies are measured.

    **Analytical baseline:** Uniform faces with Nat 1=0 and Nat 20×5 yield expected face value `(2+…+19+100)/20=14.45`. A left-slot-only level-zero die therefore averages 7.225 coins; after first Base, 14.45. Spending 12 from 25 leaves 13, so the remaining 32 toward Auto is roughly 2.2 mean left-slot payouts at Base 2, with large roll variance. At Base 2 and Auto .2/s, left-slot-only expected gross income is 2.89/s, and the next rate level costs 81 (~28s at that income, ignoring manual drops/Fever). Cap has little value at that rate unless dice linger unusually long. These are explanatory estimates, not expected completion times.

11. **P2 polish — Fever and pity frequency lack a stable pacing contract.**

    **Symptom:** Reward frequency depends heavily on heso access and hidden reel weighting; long idle gaps and jackpot chains can alternate without a designed rhythm.

    **Root cause:** Nat 20 alone contributes an average 1.25 percentage points per launch. Out adds another 1 point per resolved die (`:64`, `:78`), giving a rough 44-launch charge budget before overshoot and other pockets. That is approximately 222s at .2 drops/s, but 44s at one manual drop/s. Reel generation (`:66`) is heavily weighted: before the forced triple, pair probability is `.34 + .66×.625 = .7525`; after the 12% override it is 78.22%. Triple probability is `.12 + .88×(.34×.25 + .66/16) = 23.11%` per spin. Seven Nat 1s fill pity (105 points, then reset), averaging 140 launches; every Nat 1 already opens tulips for 8s (`:64`), so full pity offers only two extra seconds of duration.

    **Prescribed fix:** Expose the four reel symbols and weights as one documented tuning table; log heso hits, queued spins, Fever entries, and pocket shares during a ten-minute local review. Keep seven Nat 1s and reset-to-zero to honor SPEC; distinguish full pity with a 10s labeled bloom and protect it from shorter timers. Tune reel weights only after launch/pocket fixes, against the targets above. Specify whether zero-coin Nat 1 catches still add ordinary pocket charge; current code does, and that is a defensible consolation rule rather than a proven bug.

12. **P2 polish — collision safeguards are incomplete, but broad tunneling claims are not supported.**

    **Symptom:** Rare grazing pin misses or degenerate overlaps remain possible; long frame stalls slow simulation relative to wall-clock Fever timers.

    **Root cause:** Pin collision is endpoint overlap only and ignores `ds<=.01` (`:73`). At the current 1250 cap and 240Hz collision substeps (`:106`), motion is at most 5.21px per step versus a 42px expanded pin diameter. That is strong protection against direct pin tunneling and the 60–75px pocket bands; it is not a swept-collision proof for a shallow grazing chord. Collision response can also increase speed until the next step's cap. Frame delta is truncated to .05s while Fever/reels/bloom use `performance.now()` (`:52`, `:82`, `:106`).

    **Prescribed fix:** Use swept circle-versus-pin time of impact where motion can cross a pin, and a deterministic separation normal for coincident centers. At minimum test tangent, head-on, coincident, and high-speed launch contacts. Use one gameplay clock for physics, Fever, reels, and bloom; pause that clock on hidden-tab suspension because offline progress is cut. Keep the fixed step. Do not label 60fps as passed without recording frame times.

13. **P2 polish — periodic HUD reconstruction is avoidable churn and disrupts interaction.**

    **Symptom:** Upgrade buttons are replaced during interaction, and repeated allocation competes with effects at higher throughput. Keyboard focus on an upgrade can be lost.

    **Root cause:** `updateUi()` calls `renderCards()` about every 150ms, replacing `innerHTML` and handlers (`:102`, `:104`, `:106`). Die trails allocate objects and shift arrays per physics substep; dice drawing allocates points and gradients per frame (`:71`, `:93`). Particle/popup pools are bounded correctly, but the research's “zero per-frame GC spikes” is not established by that alone.

    **Prescribed fix:** Create cards once and update text, disabled state, and classes in place; preserve focus and pointer targets. Use fixed-size trail buffers if profiling identifies allocation pressure. Measure a 60s Fever run at 8 and 24 active dice, reporting median/p95 frame time and console errors. Defer broader optimization until that evidence exists.

### SPEC acceptance reconciliation

| Acceptance check | Evidence and verdict | Required closure |
| --- | --- | --- |
| Zero console errors; drop, bounce, land, pay | **Partial.** Captures show earned currency/logs; source implements input, restitution .52, and single removal/payout paths (`:64`, `:70–79`, `:105`). No fresh console trace; required crown launch fails. | Fix bugs 1/4; exercise manual and auto launches while recording console output. |
| Heso → animated reels → match → Fever; visible transformation; attacker ×10 | **Partial.** Code connects these events, pair and triple logic exist; Fever capture shows tint/rays/LEDs/counter. Reel animation is digit substitution, not scrolling. Busy spins are dropped. Attacker formula uses ×10 on top of Fever's global ×2 and Nat 20's optional ×5 (`:70`, `:77`). | Deterministic cases for heso, pair, triple, queued hit, and attacker. A face-10 attacker at Base 1, normal multiplier 1, during Fever must pay 200; Nat 20 must pay 2000. Verify lifecycle and geometry fixes. |
| Four purchasable upgrades; scaled costs; bulk pills; /sec | **Source-supported, runtime unverified.** All cards, growth factors 1.6/1.8/2.2/2.5, bulk logic, and rolling five-second income exist. Right rail cannot be judged from these cropped captures. | Exercise each purchase and bulk boundary; fix cap/bulk deltas, fractional rate, and HUD replacement. |
| Distinct Nat 20 and Nat 1 feedback | **Partial/fails full recipe.** Labels, crit gradient, cracks, pity, payout multipliers and launch-time gauge effects exist; actual hit-stop, local starburst, and landing pop do not. | Force both outcomes and verify amounts, charge, bloom duration, frozen coordinates, mesh, and catch animation. |
| 60fps with 8+ dice and Fever | **Unverified.** 120Hz fixed updates with two collision substeps, rAF, cached board, 160 particles, and 30 popups are implemented (`:59`, `:85–91`, `:106`). A screenshot cannot establish fps. | Profile at 8 and 24 dice after fixes, on a named desktop/browser, with frame-time and error evidence. |

Other contract details: there are **119 pins** (20+15+15+15+13+13+14 arc pins plus 14 explicit pins), just below the approximate 120–180 target, and curved rather than triangular-grid placement, although the arcs are formula-generated rather than individually flow-tuned (`:55–57`). The five-pin increase prescribed below is less important than correcting routes. Pin hit lifetime is .07s and ripple .22s; popups last .72s with ease-out/punch (`:62`, `:73`, `:81`, `:99`). A single global bulk selector can control all four cards; four duplicated selectors are unnecessary. The 1.5s ordinary spin and 2.9s Reach are a research-approved extension, not inherently a timing defect. Starting coins, heso ×1.5, tulip ×3, center out ×.15, and flat reel bonus are implementation choices not fully specified in the contract and need explicit tuning ownership. Material tiers, windmills, prestige, saves, offline earnings, audio, settings, and mobile are not release blockers for this throwaway v0. Settings/accessibility toggles remain TODO per SPEC; this review does not expand the implementation scope to add them.

## 2. Art direction corrections

Ranked by visual impact. **The current art is below the research target.** Baseline reads as sparse bright beads and thin outlined widgets inside a flattened rectangle. Fever adds a burgundy wash and spokes but leaves the same weak mechanism silhouettes. The issue is not a missing texture pack: the specified procedural style could work if geometry, contrast, and motion were executed coherently. No raster assets are requested or produced in this pass.

1. **Restore cabinet proportions and a readable playfield first.**

   Research §1 asks for an arched parlor silhouette and §4 for a full-height center stage. Implement bug 2 before polishing details. Replace the 55-radius rounded rectangle (`index.html:86`) with a domed path: start `(28,770)`, rise to `(28,210)`, cubic to `(310,24)` via `(28,70),(130,24)`, cubic to `(592,210)` via `(490,24),(592,70)`, descend to `(592,770)`, close along the base. Use outer 14px `#5C3B0B`, middle 5px `#A8782F`, inner 1.5px `#E5B44B` strokes. Put the left-to-crown launch guide inside this frame as two rails separated by 40px. Keep all functional geometry inside the silhouette. Research did not specify viewport minima, aspect preservation, or physical screen size; those omissions allowed the most damaging visual regression.

2. **Make the board a routed machine rather than several decorative dotted loops.**

   The baseline shows conspicuous repeated ellipses with empty gaps around a small rectangular reel box. Research §1 asked for dense crown, asymmetric shoulder streams, funnels, and a dominant center mechanism. Use a revised 124-pin budget: author 28 crown pins, 32 left-shoulder pins, 28 right-shoulder pins, 16 center/heso guide pins, and 20 lower/tulip pins. Crown occupies x=140–545/y=105–205 below the guided launch exit; left shoulder x=85–220/y=230–530; right shoulder x=410–550/y=210–520. Reserve x=205–415/y=275–400 for the bezel. Route the remaining center pins around its edges into the heso lip; stagger lower pins toward the two tulip mouths. Maintain at least 44px center spacing along intended passable corridors for a 30px die and 12px pin collider; use closer pairs only as explicit deflectors. Break repeated arc spacing with authored offsets of 6–12px, not per-frame random layout. Review a trajectory heatmap before locking locations. Research supplied anatomy and reference images but no playable coordinate plan, aperture clearance, or expected route shares.

3. **Restore material hierarchy and stop spending brightness on every static pin.**

   Research §5 reserves high luminance for active events; the captures instead make every pin a bright cream dash while the mechanisms lack depth. Keep shell `#080B16`, panel `#0E152B`, board radial center `#141C38` to rim `#0B0F1E`. Draw each pin at circular radius 6 after uniform scaling: outer `#5C3B0B`, body `#B98B37`, one 1.25px `#FFF4C2` glint offset (-1.5,-1.5); use `#E5B44B` for active brass highlights. Hit overlay white decays over 70ms; ripple radius 6→22 over 220ms. Use neon only for channel, active mouth, and current event: 10px/.15 alpha, 5px/.35, 2px/.9 with a white-tinted core. Heso uses `#22E5FF`; tulips `#FF2E93`; jackpot `#FFD026`. Do not outline the entire machine with equal-strength glow. Existing `neonPath()` is useful but is applied only to the launch stroke (`:84–86`); the other important features are plain strokes. Research's “below 45% luminance” has no measurement definition and conflicts with large bright pin glints; the explicit sizes above resolve that ambiguity.

4. **Rebuild the D20 mesh as a coherent polyhedron, not a spoked token.**

   The Fever capture's dice are small, flattened cream webs; there is no legible central face. Research §3 explicitly requires an inverted central triangle, 6–9 peripheral facets, and 24–32px readability. Use radius 17 in board space; target a 24px minimum rendered diameter at the supported desktop minimum. Set outer vertices at angles -90°+60°i, and inner inverted triangle vertices `(-.52r,-.30r),(.52r,-.30r),(0,.60r)`. Triangulate the ring between them without edges crossing the center face; rotate all nine vertices together. Use flat facet colors `#FFF1D6`, `#F5E6C8`, `#DDC59D`, `#B88C58`, lit from normalized (-.6,-.8), edges `#1A1412` at 1.25px. Draw only the center numeral, 13px bold Consolas in `#8B0E24`, with a damped angle capped at ±22° independent of mesh rotation. At catch snap it upright. Replace seven equally tinted trail dots with a seven-position tapered ribbon alpha .45→0 and width 7→0. Research did not provide facet topology, numeral safe bounds, or a tested screen-scale example; define and validate those before material tiers. Keep metal/gem progression out of v0.

5. **Give heso, reels, tulips, and attacker distinct physical depth.**

   Research §1's octagonal bezel, hinges, cup, and vault are currently a rounded rectangle, thin cyan arc, pink polygons, and labeled line (`:87–95`). Chamfer the 210×125 reel bezel by 16px, add 8px dark-brass extrusion below/right, and preserve three 48×60 reel windows. Add the four 6px-radius queue orbs at x=280/300/320/340, y=389. Put a dark cyan fill inside the heso cup and brass guide pins at `(278,405)` and `(342,405)` sharing the intake definition. Give tulips visible 5px hinge discs and open them by 40° over 180ms with a 10% overshoot settling by 260ms; do not snap booleans directly to poses. Keep attacker opening bounds x=220–400, y=665–720: sealed door with alternating 8px dark/gold chevrons, then slide door upward 45px over 180ms to expose the gold cavity and downward arrow. Draw side cups x=45–150 and 470–575 at y=735–775, with cyan/gold trim and 14px labels. Move DROP below the cabinet rather than covering the left slot. Research omitted shared collision/render shapes and numeric spring parameters; these durations and dimensions close that gap.

6. **Stage Fever as a transformation, with its total clear of the reels and heso.**

   The Fever capture puts `FEVER WIN +1.13K` over the reel bay/heso while subdued rays span the board. The attacker looks narrower when open. Research §2 calls for anticipation, impact, and cascade; the code mostly adds a wash. Render in this order: board background, Fever rays, static hardware/pins, animated mechanisms, dice/trails, local hit effects, payout labels, banners. Current tint/rays cover cached pins as well (`:98`), reducing hardware contrast. Interpolate board background to `#2A0810` over 180ms; put twelve alternating gold/white rays at alpha .14/.06 behind hardware, rotating one turn per 12s. Deploy 55×22 gold wings from both bezel sides over 180ms and open both tulips plus attacker. Place the win total on a dedicated dark backing at x=310/y=220, 38px gold, with a 14px `FEVER · GLOBAL ×2` label; reserve y=275–477 for reels/heso. Show `ATTACKER ×10` at its own mouth, rather than borrowing research's illustrative ×20 badge without explaining the multipliers. Retrigger 1→1.18→1 counter punch over 200ms on every attacker intake; `.bigwin.show` currently animates only on state entry (`:14`, `:104`). Attach 40 LED bulbs to the actual frame path, one chase step per 62.5ms, with no repeated full-board strobe. Ordinary Fever dice get warm gold facets; Nat 20 alone gets prismatic facets. Research gave a strong emotional target but did not reserve overlay space or define how cumulative totals coexist with the active target.

7. **Make Reach and reel animation visibly mechanical.**

   Digit substitution every 55ms (`:97`) looks like debug text, not spinning reels. Clip a vertical symbol strip inside each 48×60 window and move it at 1200px/s, decelerating into the existing 0.7/1.1/1.5s locks with 140ms overshoot. Once the first two matching symbols lock, extend only the third by 1.4s, apply the research's 65% outer vignette while keeping the reel bay undimmed, move crimson/amber beams inward, and move bezel brackets inward 8px. Display `CHANCE` at y=250, 24px, and keep already locked symbols readable. The research specified most of this adequately; it was omitted rather than under-specified. Do not add the optional high-roll-proximity Reach trigger until the basic lock-driven sequence works.

8. **Tie special-roll and payout effects to the die, not just the screen.**

   For Nat 20 draw eight 24→42px spikes behind the die for 350ms, alternating `#FF2E93/#FFD026/#22E5FF`, with a 2px white rim; retain the 900ms `CRIT 20!` banner and corrected 80ms hit-stop. For Nat 1, limit ±3px horizontal glitch to 140ms, retain crimson fractures, and emit six violet/crimson motes (`#672C75/#FF2A4B`) over 300ms. Use the 120ms catch pop from bug 8. Standard payouts: white; heso/tulip: `#22C55E`; side-slot bonus: cyan; crit/attacker: gold. Drift 42px over 650ms with .7→1.15→1 scale. Coalesce simultaneous same-pocket labels within 100ms during Fever. The current amount>100 threshold (`:69`) colors large ordinary payouts gold and weakens event meaning. Research largely specified these timings; implementation fell short.

9. **Polish HUD hierarchy at a supported desktop viewport and remove dead visual weight.**

   The captures show a readable logo and currency but cramped fine print; the right rail is not available for visual judgment. From CSS, card descriptions are only 10px and level badges 9px (`:15`), below research's 11px secondary text. Use a 64px header, 32px currency, 13px income, 12px labels, 11px stat deltas, and 12px level badges; keep tabular numerals. Use a desktop grid with left 220px, center flexible (minimum 496px), right 340px and 12px gutters, then apply the aspect-preserving board viewport inside it. Keep DICE as the active category; replace three disabled pseudo-tabs with one muted `More systems after prototype` line. Cards use 44px icon, flexible text, 88px price; cost buttons 44px high, emerald `#10B981` with `#031C15` ink, locked `#3B1E2A` with `#A66D80`. Put level badges inside the icon column to avoid title wrapping. Show current auto rate and locked state at its existing control; do not add another telemetry panel. Research's 22/44/34 percentages leave no gutter budget and conflict with SPEC's 20/center/30; explicit minimums and overflow behavior are the missing layout contract.

## 3. What to keep

- The indigo/brass/cyan palette and localized magenta tulips are a usable foundation; retain the tokens and correct their hierarchy.
- The 119-pin curved field is a better starting point than a uniform Plinko grid. Preserve its asymmetric intent while making the routes physical.
- The single-file Canvas/HTML split, static board cache, fixed-step loop, and bounded particle/popup pools suit a throwaway prototype.
- Five-roll history, explicit pity progress, coin formatting, affordability colors, and the existing upgrade cost summation support readable incremental play.
- Nat 1 offers progress instead of only loss; Nat 20 combines payout and charge. Preserve those roles while fixing their timing and feedback.
- Fever already has a recognizable burgundy/gold state, visible cumulative win, and distinct attacker multiplier. Rebuild its staging around that foundation after launch and geometry are correct.
