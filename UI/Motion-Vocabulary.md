# UI Motion Vocabulary — cross-project reference
**Purpose:** give designers, animation specialists, and coding agents unambiguous names, intended UX functions, timing guidance, and acceptance criteria. **Studied source:** [Emil Kowalski — Animation Vocabulary](https://www.ui-skills.com/skills/emilkowalski/animation-vocabulary), accessed 2027-01-01. Terminology below paraphrases selected glossary definitions and adds original game-specific integration examples. It is not a downloaded or installed skill, and listed timings are design starting points, not tested facts.

## Design principle
**Purposeful animation** should indicate cause/effect, spatial relationships, current selection and success/failure; never exist solely to embellish a screen. Repeated interactions must be shorter and less prominent than rare celebratory events. Build a restrained **motion design system** with tokens, not one-off spring values in every widget. Motion never controls authoritative game state.

## Vocabulary and usage
| Term | Meaning in our workflow | Good game UI use | Avoid |
|---|---|---|---|
| **Fade in / fade out** | change opacity to introduce or dismiss content | skill tooltip and results detail | fading important combat warnings too slowly |
| **Scale in** | grow a panel or badge from a smaller scale | selected-hero detail or upgrade label | every interaction bouncing |
| **Pop in** | subtle overshoot before settling | rare 3-star confirmation | normal tooltips and repeated counters |
| **Slide in** | move a surface in from edge | deliberate results drawer | shifting board canvas permanently |
| **Reveal** | uncover content in bounded area | secondary item/trait description | hiding core affordability/status |
| **Shared element transition** | same UI identity appears to travel between views/locations | shop hero portrait -> purchased bench portrait | spawning duplicate portrait with no clear source |
| **Continuity transition** | visually links before/after state without losing identity | 1-star to 2-star unit upgrading in place | hard-cutting the selected target |
| **Layout animation** | reposition existing UI smoothly after layout changes | bench slots closing a gap | reordering authoritative game cells while tweening |
| **Origin-aware animation** | opening surface seems attached to trigger | hero inspection panel unfolding from unit card | unrelated modal from screen center |
| **Direction-aware transition** | navigation movement communicates forward/back | inspect nested detail and return | elaborate slides between frequently used traits |
| **Crossfade** | two states exchange opacity in place | trait status/information tab | translating everything across arena |
| **Morph** | transform a shape into another recognizable shape | cost token -> upgrade badge if same semantic entity | morphing unrelated heroes together |
| **Orchestration** | deliberate ordering of multiple effects as one event | merge three copies -> star badge -> brief confirmation | separate widgets starting unrelated fireworks |
| **Stagger** | slight sequential delay for a set of peers | match results ranking rows | cascading all five shop cards on every reroll |
| **Tween / interpolation** | continuous in-between updates between states | card travel or panel resize | using animation frames for gameplay calculations |
| **Keyframes** | named points for animation timing | result entrance, projectiles / UI badge | hard-coding magic time into game logic |
| **Ease-out** | rapid start, gentle settle | purchases, tooltips, user-triggered actions | very slow response to click |
| **Ease-in-out** | smooth accelerate and decelerate during travel | bench reorder/scout pan | immediate tap feedback |
| **Linear** | constant speed | loading spinner only | most menu animations |
| **Cubic-bezier** | controllable non-symmetric curve | fine-tuning interactions that feel too mechanical | different arbitrary curves per widget |
| **Spring / damping / stiffness** | physically approximated settle with controllable bounce | one emphasized star-level upgrade | continual wobbling |
| **Perceptual duration** | apparent time before a spring looks finished | enforce upper limit for upgrade event | waiting for unseen tiny oscillations |
| **Interruptible animation** | new input smoothly redirects current motion | rapid shop selection/hover changes | serial animations that block commands |
| **Momentum / velocity** | continuity of moving input | drag handoff, gentle inertial movement if useful | overscroll/drag that feels slippery on a board |
| **Press / tap feedback** | immediate short-scale or contrast response | buy, refresh, confirm, settings | implying a rejected purchase succeeded |
| **Drag / drag to reorder** | move a grabbed object with destination preview | board/bench placement and reordering | drag-only controls without keyboard/click fallback |
| **Shake / wiggle** | short rejection cue | unaffordable buy, illegal placement | repeated alarming motion on routine failure |
| **Pulse** | short periodic emphasis | optional ready state when player can act | ambient endless pulsing HUD |
| **Idle animation** | ambient stillness with minimal movement | menu scene miniatures | moving tooltip elements while reading |
| **Number ticker / tabular numbers** | animate digits while keeping fixed digit widths | gold payout, round timer and player HP | lateral shifts caused by changing numbers |
| **Anticipation** | brief preparation before action | fighter skill cast tell and skill icon wind-up | delaying a button click response |
| **Follow-through** | small secondary settle after action | combat hit/merge landing, cursor card drop | prolonged flailing that hides turn state |
| **Reduced motion** | alternate presentation suppressing motion | remove translate/scale/spring, preserve status and timing cues | changing gameplay speed or hiding warnings |
| **Spatial consistency** | object stays easy to track across states | shop->bench->board, inspect->close | arbitrary reposition of shop/traits |
| **Frame rate / jank / dropped frames** | delivery smoothness and missed frames | measure worst 9v9 HUD + mass upgrade scenario | claiming smoothness without profiling |

## Distinguish similar terms
- **Morph vs crossfade vs shared element:** morph reshapes the *same* concept; crossfade swaps opacity in-place; shared element transports a recognizable object through space. Use shared-element for purchased hero travel, **not** morph.
- **Layout animation vs shared element:** layout moves existing siblings when a slot disappears; shared element moves an identity between distinct views. A bench merge may involve **both**.
- **Pop in vs bounce:** pop-in is a specific short entrance with mild overshoot; bounce is a spring behavior. Use pop-in once on upgrade, avoid bounce for routine tooltip.
- **Clip-path vs mask:** hard shape crop vs graded alpha disclosure. For gameplay, prefer simple clip/reveal only where necessary; do not obscure critical information.

## Recommended motion tokens (not measured)
```text
instant      = 0ms     # authoritative snapshot/result/reduced motion
feedback     = 70–110ms
tooltip      = 90–140ms
panel        = 140–200ms
relocation   = 160–220ms
celebration  = 260–420ms, rare
easing.tap   = ease-out
easing.move  = ease-in-out
easing.rare  = critically/strongly damped spring
stagger.step = 30–55ms, at most 4 peers for a purposeful reveal
```
Prefer transform/opacity animation and stable layout; cap queued events and interrupt unimportant transitions. Use state-driven animation; when a player mashes reroll, cards should update honestly and motion must collapse, not queue seconds of past states. No screen shake for normal UI. Reduce motion removes travel/scale and accelerates cosmetic transitions without changing rule outcomes.

## Integration contract for game engineers
1. Decide UI semantic state and expected command result. Use clear `pending/accepted/rejected` lifecycle. A press acknowledges input immediately, but the *purchased* representation is only committed after authority accepts.
2. Expose one motion controller with unified easing/duration/spring tokens, no ad hoc per-widget timings. Select animations by *semantic transitions* rather than by arbitrary widget mount.
3. Use stable unit/item IDs to move shared identities; layout reflows from current state snapshot, not inferred stale drag ghosts. Preserve focused selection and tab order while things move.
4. Use composited transforms/opacity where backend supports it; no repeated style/layout recomputation in render loop. If Godot, use Tweens/AnimationPlayer deliberately; if UE, use UMG/Common UI animation layer and MVVM-bound state.
5. Provide reduced-motion, pause/suspend and interrupt behavior. Combat visual tells must remain available as static shapes/icons in accessibility mode.
6. Animation state never advances a match round, spends gold, triggers damage, resolves skill, or delays authoritative event journal.

## QA and evidence
- Record video at normal and slowed playback for buy, reroll, merge, equip, invalid input, inspect, phase change, opponent scout and result.
- Confirm user can always identify origin and destination; animation remains legible when command rejected or interrupted.
- Test repeated actions, frame drops, input during transitions, display scale, ultrawide, reduced-motion and graphics-quality changes.
- Benchmark UI frame time under worst-case battle/bench collapse. Mark authored, integrated, visually accepted, performance-verified separately.

## Sources and rights
Emil Kowalski, [Animation Vocabulary](https://www.ui-skills.com/skills/emilkowalski/animation-vocabulary), UI Skills (visited 2027-01-01). This is a selective terminology reference with project-authored examples, NOT a verbatim copy or redistributed skill package. Related internal notes: [UI Technical](TECHNICAL.md), [Animation Technical](../Animation/TECHNICAL.md), [Game feel and impact](../Gameplay/TECHNICAL.md). For project-specific thresholds/motion, keep the locked implementation in the owning game repository.

## Additional motion and performance terminology (2027-01-01)
- **Mask reveal / line draw:** use a moving clipping boundary or expose a stroke along its path. Reserve for secondary disclosures or a meaningful map route.
- **Overshoot:** travel past a target before settling. A small amount can clarify rare confirmation; it is not required for a spring or a fast UI.
- **Count-up:** display a sequence of intermediate values before the final total. Distinct from the underlying resource update and from fixed-width digit alignment.
- **Light sweep:** moving highlight for restricted high-value feedback, not an ambient effect on every card.
- **Layout / paint / compositing:** respectively compute geometry, rasterize elements, and assemble rendered layers. A visual transform may avoid layout/paint in a suitable backend; confirm by profiling.
- **Compositor-friendly animation:** animate properties that can reuse rendered layers. Prefer translations and opacity when appropriate; acceleration is backend-dependent, not guaranteed.
- **Main-thread contention:** rendering or scripting work delays animation updates. Profile CPU (Central Processing Unit) and GPU (Graphics Processing Unit) time, not just the visible effect.
- **Retargeting (UI motion):** redirect a running transition to the newest target using its currently displayed values; preserve velocity when supported. This differs from skeletal animation retargeting.
- **Interruption test:** change or reverse the requested state before a transition ends, then verify continuity, final state, focus, hit testing and immediate command acceptance. Test rapid repeat/reversals and destruction/unmount; clear stale completion callbacks.
- **Layer promotion:** selectively isolate a rendered layer where a backend allows it; unnecessary layers consume memory. Measure before adding them.

For web UI, avoid animating unrelated properties through blanket transitions and diagnose layout, paint, main-thread work and layer memory separately. For native game widgets, use equivalent engine profiling (do not assume browser compositor rules apply to UMG or Godot). For cinematic and stylized effects, use [Motion graphics and animated scenes](../Video/Motion-Graphics.md).

Additional sources: [Skills Dojo collection](https://skillsdojo.com/collections/ai-motion-vfx-3d-skills), [Motion Prompt](https://github.com/showheyohtaki/motion-prompt) and [Animation Performance](https://www.ui-skills.com/skills/emilkowalski/animation-performance) reviewed 2027-01-01. Interrupt UI was reviewed via the collection summary only. No skill installed or runtime benchmark performed.
