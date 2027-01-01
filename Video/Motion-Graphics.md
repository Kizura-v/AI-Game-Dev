# Motion graphics, cinematic transitions and animated scenes

Cross-project reference for Animation, UI (User Interface), Art, VFX (Visual Effects) and Video specialists. Use the names to specify an intended visual result, not as a checklist of effects. The [Motion Prompt gallery](https://showheyohtaki.github.io/motion-prompt/) gives animated references; the numbered examples below identify demonstrations, not mandatory implementation recipes.

## Motion graphics and visual effects

| Term | Definition | Game-development application |
|---|---|---|
| Burst | Short outward expansion of visual elements from a source | Confirm a rare reward or emphasize an impact; limit density |
| Line draw / stroke reveal | Progressively disclose a drawn path | Map route, skill trajectory preview, crafting progress diagram |
| Mask reveal / text mask | Uncover an element behind an animated clipping or alpha boundary | Title entrance or hero dossier; keep actionable text readable |
| Kinetic typography | Use the movement and timing of lettering to convey emphasis or meaning | Trailer title or scripted chapter introduction |
| Typewriter / text scramble | Sequential character disclosure / temporary substitution before final text | Optional terminal fiction, never mandatory reading delays |
| Count-up | Display intermediate numeric values on the way to a target | End-of-round totals; actual balance remains authoritative |
| Overshoot | Briefly pass a destination before returning to it | Rare upgrade feedback; see spring in UI glossary |
| Squash and stretch | Deform proportions to communicate force, weight or elasticity | Stylized landing or attack impact without changing collision |
| Motion trail | Leave a fading visual trace along an object's motion | Sword arc, fast projectile; ensure it does not imply a larger hitbox |
| Motion path | Authored curve along which an element travels | A card's cosmetic travel or a scripted camera route |
| Ping-pong loop | Play a motion forward and backward cyclically | Gentle decorative preview, not a continually moving HUD |
| Light sweep | Move a narrow highlight across a surface | Brief rarity or reward highlight |
| Glitch / pixelate | Simulate digital corruption / increasingly coarse pixel blocks | Themed disruption or stylized scene transition; no rapid flashing |
| Shatter | Visually break an object or image into separating fragments | Barrier collapse or title transition; distinguish rendered fragments from physics debris |
| Liquid motion | Flowing, deforming visual forms resembling fluid | Stylized spell or wipe, not a substitute for physical fluid simulation |
| Repeater | Duplicate an element with patterned offsets | Abstract magical motifs or trailer graphics; cap instance count |
| Line boil | Small frame-to-frame variations in drawn outlines | Deliberate hand-drawn aesthetic, not rendering instability |
| Stop-motion style / on-twos | Deliberately stepped pose sampling / hold each authored pose for two output frames | Stylized cinematic treatment; simulation still runs at its own frequency |
| Exploded view | Separate assemblies spatially to expose relationships and construction | Mech inspection or crafting assembly diagram |
| Split screen | Present separate views in distinct regions at the same time | Comparison or multiplayer presentation, with separate readability budgets |

Source examples: [motion, #001–024](https://github.com/showheyohtaki/motion-prompt/blob/main/packs/motion/README.md) and [motion2, #121–144](https://github.com/showheyohtaki/motion-prompt/blob/main/packs/motion2/README.md). For routine interactions, defer to [UI Motion Vocabulary](../UI/Motion-Vocabulary.md); for skeletal motion, rigging and contacts see [Animation](../Animation/README.md).

## Cinematic editing and camera extensions

Existing [Camera vocabulary](Camera.md) owns pan, tilt, dolly, orbit, zoom, rack focus, shot sizes, angles and basic edits. Additional terminology:

| Term | Definition | Application |
|---|---|---|
| Whip pan | Very fast camera rotation, often with directional blur | Motivate a cut between subjects; not the normal tactical camera |
| Locked-off shot | Camera position and orientation remain fixed | Compare combat animation or show a miniature scene |
| Fly-through | Camera travels through a spatial opening or environment | Arena or location introduction |
| Long take | One uninterrupted shot | Demonstrate coherent action or player workflow |
| Speed ramp | Gradually or abruptly vary playback speed within a shot | Trailer impact accent; not a gameplay timing change |
| Freeze frame / bullet time | Hold an image / dramatically slow or suspend the depicted moment while viewpoint may move | Replay or cinematic highlight; keep authoritative simulation separate |
| Hyperlapse | Time-compressed footage with a moving viewpoint | Construction or world progression montage |
| Smash cut | Abrupt cut between deliberately contrasting images or moods | Dramatic punctuation |
| Wipe / iris out | Move a boundary across an image / close a circular aperture | Chapter or stylized scene transition |
| Push transition | One image displaces another spatially | Rare deliberate screen or chapter change |
| Morph cut | Interpolate between related shots to disguise a discontinuity | Editorial repair; inspect for warped subjects |
| Match on action | Cut during a continuing movement while retaining its direction and timing | Connect a hero wind-up and impact across camera angles |
| Shot handoff | Design the exit of one shot and entry of the next as a related visual event | Transfer attention between gameplay capture and a title shot |
| Kinetic transition | Transition motivated by movement or visual momentum rather than a static cut | Short cinematic sequences with coherent direction |

Source examples: [camera, #025–048](https://github.com/showheyohtaki/motion-prompt/blob/main/packs/camera/README.md), [camera2, #169–192](https://github.com/showheyohtaki/motion-prompt/blob/main/packs/camera2/README.md), and [Motionmaxxing](https://skillsdojo.com/skills/Tejashmakwana/motionmaxxing/motionmaxxing). These are options; a cut or stillness is valid whenever it better communicates intent.

## Production, preview and scene animation

| Term | Definition | Application |
|---|---|---|
| Timeline / track / time offset | Coordinate animated channels against a shared clock; offset changes when a segment begins | Sequencer, cutscenes, staged feedback and UI motion orchestration |
| Scrubbing / seeking | Move directly to an arbitrary timestamp or frame | Inspect and test an effect independently of playback history |
| Frame-accurate render | Sample the authored sequence at known output-frame times | Export a repeatable cinematic, then compare selected frames |
| Absolute-time evaluation | Compute a cosmetic pose from authored time rather than accumulated rendered frames | Preview, deterministic loops and seekable trailers; not a replacement for gameplay simulation |
| Loop seam | Join between final and first loop states | Check positions, velocities, frame continuity and visible lighting |
| Diorama / animated vignette | Self-contained composed miniature scene, often with a fixed or orthographic view | Menu background, map overview, hero display or miniature reference scene |
| Contact anchor | Named attachment or endpoint where interacting parts should meet | Hand-to-weapon or foot-to-ground validation in an animation |
| Ordered dithering | Spatial threshold pattern approximating colors or tonal values | Pixel-art miniature finish; check at native display scale |

For passive previews evaluate animation from time, reuse geometry/materials, and avoid allocations per frame. Validate actual contacts, camera bounds, loop seams, pause/resume, deterministic seeking and offscreen suspension. Do not apply miniature/web limitations to a full game.

## Brief and QA contract

Specify subject and intent, trigger, origin/destination, duration or frames, easing, coordinate space, layers, semantic result, interruption and reduced-motion fallback. If using a gallery reference, record its URL/example number and which attributes were intentionally adapted. Example: “Rare unit upgrade: a brief light sweep over the existing card, stop on the updated rank; no camera shake, no input lock, no duplicate reward; collapse overlapping cues.”

For offline clips, inspect a frame/contact sheet, first/last frames, edits and motion speed at the target output rate. For interactive scenes, profile actual target hardware under representative load. Presentation effects never own combat, currency or match progression. Document authored, integrated, visually reviewed and performance-verified states separately.

## Source and adoption status

Reviewed 2027-01-01: [Skills Dojo collection](https://skillsdojo.com/collections/ai-motion-vfx-3d-skills), Motion Prompt's public README and motion/camera name lists, Motionmaxxing and [Diorama Worlds](https://skillsdojo.com/skills/educlopez/diorama/diorama-worlds) skill pages. Definitions and examples here are project-authored selections, not copied skill implementations.

- Motion Prompt is a visual lookup reference (upstream MIT license); retain required notices if importing actual code.
- Motionmaxxing, Motion2Code and Diorama are optional references for motion direction, editable graphics and miniature scenes. No code imported.
- GSAP (GreenSock Animation Platform), Remotion and HyperFrames are optional web/video implementation tools, not requirements for Unreal Engine, Godot or the shared game architecture. Collection entries were reviewed at overview level; tool-specific behavior and licensing must be checked before adoption.
- No skills installed, gallery demos executed, runtime integration performed or performance benchmarked in this documentation pass.
