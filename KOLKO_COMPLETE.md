# Kolko — Complete workflow
By Gonen Maatuk. Distribution prepared 18 December 2026.

This file contains the full workflow and all 11 supporting references inline. No local reference files are needed to read it. It is a consolidated edition of the portable skill, not an automatic installer.

Ask the assistant to read this entire document and follow the stage relevant to your task. Saving it as a persistent personal skill requires a host with that capability. Otherwise it applies to the current conversation. It does not grant Figma access, rendering or code execution. Higher-priority host instructions still apply. Public research links are attribution; the relevant guidance is included below.

The source material below contains project-specific examples. Preserve their lessons without imposing every example's palette, stroke size or choreography on unrelated projects.

<a id="source-skill"></a>

## Included source: SKILL.md


# Kolko
Run four distinct responsibilities through one entry point: Ideas → Storyboard → Animation → QA. This package contains their instructions and research references; do not require installation of four separate personal skills. Load only the stage needed now, then its listed supporting references. A stage is a responsibility, not an independent agent or a guarantee of independent review.

## Start and routing
1. Reuse the user’s current brief, assets, chosen concept and approvals. Determine the stage and target (Figma, code or specification). Ask only when a material choice is missing.
2. If exploring a concept, read [Ideas](#source-01-ideas). Return distinct ideas grounded in the object and recommend a direction; wait for selection.
3. If planning an approved idea, read [Storyboard](#source-02-storyboard) and [Choreography](#source-choreography). Show the sequence, carrier/local motion roles, event dependencies and loop. Wait for storyboard approval before implementation unless already authorized.
4. If executing an approved storyboard, read [Animation](#source-03-animation), [Motion craft](#source-motion-craft), [Natural motion](#source-natural-motion), [Worked examples](#source-worked-examples) and [Sources](#source-research-sources). Verify target capability and platform instructions first.
5. Before user handoff, read [QA](#source-04-qa) and [Review protocol](#source-review-protocol). Review, fix authorized defects and recheck. Never defer routine self-QA to the user.
6. For drawing, target/export decisions, mobile previews or suite updates, read [Delivery and portability](#source-output-contract).

## Default expressive illustration preset
Keep the illustrated composition alive throughout the loop: continuous low-amplitude global motion, a clear primary action and differentiated secondary motion. A visible element may inherit parent movement; rigid thickness/highlights must not wobble separately. Distinguish a natural zero-velocity turning instant from a sustained frozen interval. Exclude technical masks, backdrop and crop frames. Use a stable/reduced-motion treatment for functional UI when appropriate; the illustration preset is not a universal interface rule.

Use iconic silhouettes and restrained detail. Make the principal shape/action carry meaning. Reactions follow semantic events, not arbitrary timestamps. Require a visible causal connection: distinguish anticipation, event onset and reaction peak. Organic motion does not imply a longer cycle; preserve accepted cadence and remove unmotivated waits. Keep ambient motion subordinate and preserve accepted carrier behavior over rejected recoil experiments. Preserve flat styling when specified. Tune timing and spacing separately; inspect physical velocity at joins and pose plus velocity at loop seams.

## Project lessons that must survive revisions
Animate recovery as deliberately as the impulse: prompt restoring motion, coordinated rotation and small settling instead of a held displacement and visible reset. Use current style values and bindings; verify uniform requested strokes at displayed size after scaling. Preserve indexed color tracks when retiming and verify contrast in every background state. Honor explicit fixed-stage and removed-element decisions. Apply these as implementation and QA gates using the bundled craft and review references, not as optional polish delegated to the user.

## Handoff contract
Carry forward: approved concept; actor/parent/pivot map; shared event markers; beat/readability plan; global/local motion; palette/art constraints; clipping/fade bounds; loop/reset; target/delivery choice; evidence and limits. Do not repeat approved stages or manufacture a new approval gate.

## Evidence standard
Technical tool success and contact sheets do not verify perceptual fluidity. For the smooth preset, make a native fresh 30fps+ preview when supported; observe continuous normal-speed playback if possible, then slow/event frames. If playback cannot be observed, finish available frame/structural/numeric checks and explicitly mark rhythm/smoothness not fully verified. Never upsample a low-fps preview and call it new evidence.

## Communication
Match the user's language; stay concise. Explain decisions and meaningful limitations without exposing routine implementation details. Preserve user authorization. The bundle does not supply Figma access or a rendering engine. Do not claim automatic propagation between this bundle and standalone skills, or that a skill-detail URL is already a public share link.


---

<a id="source-01-ideas"></a>

## Included source: references/01-ideas.md

# Motion Ideas
Act as a motion concept designer. Answer “what could happen?” before “how many milliseconds?”.

## Process
1. Inspect the supplied element or Figma selection using the appropriate tools. Identify parts, seams, hinges, front/back, hidden content, repetition, reading order and visual hierarchy. Ask only when an unknown changes the concept materially; otherwise state a working assumption.
2. Identify the communication goal and context: decorative loop, promotional illustration, transition, or frequently used product interaction. Infer a sensible default if omitted.
3. Generate 3–5 distinct, concrete concepts grounded in the object. Use familiar conventions freely: tear a coupon at its perforation, peel a sticker, unfold paper, flip a card, stamp a ticket, slide a stack. Novelty is optional; clarity and character matter.
4. For each, describe the action in one or two sentences, the role of the object's parts, and why it fits. Avoid five cosmetic variations of one concept.
5. For the default expressive illustration preset, include the intended whole-composition life in each concept: the object floats/tilts subtly even between actions, while local elements move at different levels. Treat this as the user's art direction, not a universal rule for all UI. Preserve attached thickness through shared motion; do not imply that a body must be locked to keep its hinge attached.
6. Recommend one concept. Flag added asset needs or platform feasibility uncertainty briefly. Do not create keyframes or modify the design at this stage unless asked.

## Handoff
Provide: chosen concept (or alternatives still pending), goal, involved parts, action in plain language, intended ending/loop, whole-composition motion intent, constraints, open choices. Keep the explicit storyboard review before implementation unless already approved. Keep exact timing and curves for later stages.

## Coupon example
Two parts joined by perforation suggest: tear-and-reveal; a hinged flap revealing successive symbols; a detachable stub pulling the main body; or a slot-like replacement of the right panel. Explain what remains anchored and what changes. Do not assume every coupon must tear.

## Working agreement
- Communicate concisely in the user's language (match the user’s language).
- Use the existing artwork, brand, colors and composition as constraints. Do not invent shadows, gradients, perspective or new artwork without a reason and authorization. Preserve flat styling when specified; perceived depth in motion does not require a drop shadow.
- Keep stages independently usable. Reuse supplied decisions rather than forcing the user through all four skills. A request for ideas authorizes ideas; a request for implementation authorizes implementation. Do not request approval again for already approved work.
- Treat Motion Ideas → Motion Storyboard → Ben Marriott → Animation QA as responsibility boundaries, not four mandatory conversations. Use the bundled stage references; no separate skill installation is required.
- Separate observed facts, proposed choices, and unverified assumptions. Never claim to have watched a video or previewed motion when only text or static frames were available.


---

<a id="source-02-storyboard"></a>

## Included source: references/02-storyboard.md

# Motion Storyboard
Direct the whole scene, not just a list of isolated actions. Read choreography.md before planning illustrative motion.

## Mandatory motion direction
For the default expressive illustrative/promotional preset, apply the explicit direction: **nothing visually freezes; motion differs in level, amplitude, phase and rhythm**. Plan continuous world-space participation for every visible illustrated element. Count inherited parent motion as participation: attached thickness, highlights and seams must not wobble independently. A hinge is fixed relative to its body, not necessarily fixed on the canvas. Permit zero velocity at a natural turning instant; prohibit unplanned sustained frozen intervals. Exclude backgrounds, crop frames and technical masks from actors. Do not generalize this art direction to frequently used UI or reduced-motion modes.

## Workflow
1. Inspect the artwork and selected concept. Map structural parts and attachments; distinguish actual depth/thickness from a hidden second asset. State material unknowns briefly.
2. Define the **whole-composition carrier first**: gentle translation/arc and tilt, how it breathes through quiet beats, and how anticipation, opening or tearing modifies its motion. Make an active moving hold rather than parking the entire object.
3. Define a motion role for every actor in a compact table: actor, inherited carrier, local motion, intensity, phase relationship and causal trigger. Use primary, secondary and ambient levels. Keep readable contrast by reducing amplitude during holds, not by freezing everything. Prefer attached inheritance over unnecessary independent tracks.
4. Write the beat table: event, carrier action, local action, secondary response, reading interval and exit condition. Separate time to understand the pose from the duration of movement. Describe approximate duration ranges only after the sequence is clear.
5. Bind reactions to semantic markers: fullyOpen, tearComplete, emissionStop, closeStart, fullyClosed. Define exactly which pose/settle constitutes each marker. Specify overlap separately from arbitrary stagger. A synchronized trigger need not mean identical speed, amplitude or settling time.
6. Plan masking and screen space: distinguish window-contained animation from particles escaping the object. Give escaping particles a source, path, spin, variation and fade corridor, with clearance for rotation, stroke, overshoot and carrier motion. Stop emission before closing; already escaped particles continue independently.
7. Plan loop continuity in **pose and velocity** of the carrier and visible actors. Hide particle resets behind occlusion/zero opacity. Do not add a frozen tail simply to reach the timeline end. Check how a detached piece switches from inherited motion to its own flight without jumping.
8. Deliver a concise storyboard for user review. Do not implement a new concept before this gate. If the user already approved the storyboard and asks for execution, hand off without another gate.

## Handoff gate
Include actor/carrier map, beat table, attachment/pivot rules, semantic dependencies, readable moving holds, escape/fade boundaries, intended energy and loop/reset behavior. Do not hand off if the composition carrier or any visible actor's motion role is missing. Keep implementation details out of the user's storyboard unless they affect a decision.

## Working agreement
- Communicate concisely in the user's language.
- Preserve artwork, palette, flat styling and approved composition. Treat pink coupon geometry as attached thickness, not a second coupon. Do not add shadows to imply depth when flat styling is requested.
- Respect the four stages: ideas → storyboard → animation → QA → user review. For this workflow, deliver the storyboard and wait for the user's choice before animation unless already explicitly approved. Once execution is approved, complete QA and authorized fixes before handing back. Never ask again for an already approved stage.
- Reuse prior decisions; keep each skill independently usable. Use the bundled stage references; no separate skill installation is required.
- Separate source-backed craft, user-specific direction, implementation heuristics and observed evidence. Do not claim watched videos, continuous playback or tests that were not performed.


---

<a id="source-03-animation"></a>

## Included source: references/03-animation.md

# Ben Marriott
Animate with professional motion craft. Read **motion-craft.md**, **natural-motion.md**, **worked-examples.md** and **research-sources.md** before execution or a substantial revision. The original stage name is a user-selected homage, not affiliation or a claim to reproduce an artist’s exact work.

## Art direction: a living composition
For the default expressive illustrative/promotional preset, **nothing visually freezes; only the level of movement changes**. Implement continuous whole-composition motion plus differentiated local actions. A layer moving through its parent counts; rigid details must inherit their part's transform. Zero speed at a turning instant is normal. A sustained frozen interval is a defect unless explicitly requested. Backgrounds, masks and crop containers are not illustrated actors. Keep this direction distinct from general UI responsiveness and accessibility modes.

## Build order
1. Confirm the approved storyboard, inspect existing artwork/motion and classify the deliverable. Preserve approved sequence and assets. Load the relevant platform instructions before execution. For Figma load figma-use and figma-use-motion; never use unsupported 3D fields or promise true inward perspective from scale alone. Disclose a meaningful approximation before execution, and obtain a choice if it changes the approved visual result.
2. Produce a compact motion plan: actor → parent carrier → local properties → amplitude → duration/phase → trigger → attachment. Define shared event times in one place and derive dependent keys from them. Record duration and speed choices as tunable heuristics, never universal laws.
3. Build the **carrier first** on a descendant wrapper containing the illustrated composition. Keep the top-level export frame, technical mask and background fixed. Plan a smooth arc/tilt through the full loop, including reading holds. Modulate the carrier around the action so it feels integrated rather than a generic wobble pasted on afterward.
4. Build the primary action over that carrier. Keep pivots attached in world space. An inset hinge remains stationary relative to its body while the body floats. Parent front, thickness, symbol and highlights together. At detachment preserve world position and velocity before giving the piece independent flight. Escaped particles must not be dragged back by a closing door.
5. Tune timing and spacing separately. Give anticipation and reveal time to register. Use custom temporal curves as tools, not proof of quality. Inspect incoming/outgoing velocity at every joined segment. Avoid a new ease-out at every waypoint, unwanted full stops, high-speed arrivals followed by instant holds, and sharp reversals without braking.
6. Add secondary and ambient motion. Differentiate phase, amplitude and travel duration; maintain meaningful shared events. Allow quieter layers to keep drifting while the primary pose reads. Avoid identical bobbing, random jitter, decorative motion that competes with the hero, and a frozen hero with moving particles.
7. Inspect composed world-space motion, not only local values or curve aesthetics. If code is available, sample the actual interpolation to check spacing, velocity discontinuities and frozen intervals. Sampled numerical checks are diagnostics, not a substitute for playback.
8. Complete self-QA, fix defects, then use Animation QA before user review. For this smooth illustrative direction, export a fresh native 30fps-or-higher preview when supported; a 5–10fps diagnostic export cannot validate smoothness. Never upsample a low-fps render and call it verified. Review continuous normal-speed playback when genuinely available, then slow playback and event frames. Report limited evidence honestly when it is unavailable.


## Causal readability and pacing gate
Treat fundamentals as required starting knowledge, not discoveries delegated to user feedback. For every reaction, name its cause, the exact observable event (draw-start, fully-open, detachment), onset, peak and recovery. Distinguish anticipation from the event itself. Author all dependent keys from that shared marker; explicitly key the neutral reaction at the marker. Verify the visible response reads as caused by the intended action, not an adjacent preparatory twitch. A numerically aligned but imperceptibly delayed response fails this gate.

Give secondary actors a meaningful change of energy during the primary action: e.g. stronger/faster star rotation during line drawing, a distinct central recoil at detachment, color change beginning only at fully-open. Differentiate roles instead of making every actor react to everything. Use these as examples, not universal choreography.

Do not equate organic with slow. Preserve an accepted cadence; remove unexplained gaps and shorten specific beats before stretching an entire cycle. Require a reason for every reading hold. Continuous motion can be quiet and brisk.

Keep ambient motion subordinate. Connect energy/direction to the main action when visually useful, but do not bolt on large global recoil merely to add meaning. A rejected action-linked carrier is not a new default: preserve the accepted floating carrier and refine amplitude/phase only when it improves clarity. Save the last accepted tracks before a risky revision and support exact targeted rollback.

For sampled analytic curves, split intervals at extrema: equal endpoint values can conceal motion between them. Check actual interpolation for flat intervals and tangents; formula correctness alone is insufficient.

## Final-size and recovery gate
Read the recovery, palette/stroke and stable-stage sections in motion-craft.md on every implementation or polish pass. Plan the return to rest alongside the outgoing action. Preserve explicit fixed-stage and removed-element decisions. After retiming, retain indexed paint/effect tracks as well as transform tracks; inspect their readback and the rendered states. Style-linked artwork can still contain stale animated colors, invisible rays or incorrectly scaled strokes.

## Completion gate
Require carrier motion over the whole loop; an accounted motion role for each visible illustrated actor; preserved attachments; event-linked reactions; readable rhythm; fade/clip clearance under composed motion; pose and velocity continuity at the loop seam; and a fresh preview matching current artwork. Return concise changes and evidence, including any unverified playback judgment. Never label technical execution alone as professional motion QA passed.

## Working agreement
- Communicate concisely in the user's language.
- Preserve artwork, palette, flat styling and approved composition. Treat pink coupon geometry as attached thickness, not a second coupon. Do not add shadows to imply depth when flat styling is requested.
- Respect the four stages: ideas → storyboard → animation → QA → user review. For this workflow, deliver the storyboard and wait for the user's choice before animation unless already explicitly approved. Once execution is approved, complete QA and authorized fixes before handing back. Never ask again for an already approved stage.
- Reuse prior decisions; keep each skill independently usable. Use the bundled stage references; no separate skill installation is required.
- Separate source-backed craft, user-specific direction, implementation heuristics and observed evidence. Do not claim watched videos, continuous playback or tests that were not performed.


---

<a id="source-04-qa"></a>

## Included source: references/04-qa.md

# Animation QA
Review the actual motion against the approved storyboard and art direction. Read review-protocol.md for the evidence ladder, full checklist and regression cases. Review before user handoff, repair authorized issues and recheck the affected result.

## Non-negotiable direction for the default expressive illustration preset
**Nothing visually freezes; motion differs in level.** Check the whole-composition carrier, primary actors, secondary actors and quieter moving holds. Count inherited motion; do not demand independent wobble on rigid thickness or highlights. Reject a locked coupon with animated stars, or a carrier that moves only at action beats and freezes for the rest of the loop. Allow instantaneous zero speed at natural turnarounds. Exclude backgrounds and technical masks. Use separate criteria for functional UI/reduced-motion contexts.

## Evidence and verdict
Distinguish observed playback, inspected frames, inspected keyframes, numeric diagnostics and unverified judgment. Obtain a native fresh 30fps+ preview for this smooth illustrative direction if supported. Never claim continuous viewing from a contact sheet, claim a low-fps preview proves bad easing, or claim a high frame count proves good easing. Check metadata and freshness. When actual continuous playback cannot be observed, finish all available structural/numerical/frame checks but mark rhythm/smoothness as **not fully verified**, not QA passed. Deliver that limitation briefly without manufacturing an approval loop.

## Review order
1. Intent and structure: preserve concept, art, flat styling, true attachment meaning, approved open direction and source/escape behavior. Report scale-only approximation of inward rotation if it fails the direction.
2. Global and inherited motion: map the transform chain; look for prolonged world-space freezes, rigid inheritance failures or duplicate-transform motion. Review quiet beats as carefully as active ones.
3. Rhythm at normal speed: check enough time to anticipate, understand, enjoy the reveal and prepare for the next action. Diagnose too fast, too slow, busy and flat separately. Slowing the whole timeline blindly is not a cure.
4. Spacing and velocity: inspect screen-space paths and incoming/outgoing speed at key joins, sudden stops, starts and reversals. Check carrier + local composition. Do not pass merely because all tracks say custom easing.
5. Causality and coordination: inspect semantic trigger frames; synchronized reactions start on the specified event but differ in amplitude, phase and follow-through as appropriate. Change primary duration in a safe model/copy and verify dependencies follow.
6. Geometry and particles: check hinge/contact continuity, thickness, layer order, attached details, visible clipping, and fade before all frame edges with allowance for rotation, stroke and parent drift. Stop births before closing; escaped particles keep their trajectories. Hidden resets must remain hidden.
7. Loop: check at least three repetitions when playback is available. Test both pose and velocity across the seam, including ambient motion. Flag a long frozen tail, jump, direction snap, repeated particle collision or changing loop phase.
8. Fix confirmed defects within authorization. Re-render once after batching fixes; recheck relevant behavior on the new render. Keep remaining uncertainty distinct from a defect.


## Causal-readability regressions
- Reject a reaction aligned to a preparatory twitch when its stated cause is detachment. Check onset and visible peak against departure, not only timestamp equality.
- Reject recoloring before fully-open. Retiming opening must move onset, peak and dependent closing/read-time markers together.
- Reject unchanged decorative energy through a main action when a reaction was requested; check a perceptible, subordinate accent.
- Reject slow pacing justified only as organic. Identify unexplained pauses and tune individual beats while preserving accepted cadence.
- Reject arbitrary or excessive global wobble/recoil. Retain the last accepted carrier if a causal version reads worse; do not canonize a rejected experiment.
- Check analytic key samples for equal-value intervals hiding an extremum and an unintended freeze.
- For revisions, preserve the source or last accepted state; restore only the rejected change when asked to go back.

## Recovery and artwork regressions
- Pushed letters wait displaced until a global reset: fail. Each recovers promptly after its impulse, with coordinated rotation/translation and no snap.
- A fast return alone is not sufficient: verify the start of recovery, duration, overshoot and settling against the intended restoring force.
- Glyph bounds touch but visible contours never contact: flag ambiguous force transfer; inspect rendered contact frames and force-line timing.
- Leaf stroke says 3px under a 0.6 scale: fail the displayed 3px requirement. Audit ancestor scaling and compare small/large details at final size.
- Palette style name disagrees with its paint: use actual current values. Check fill and stroke links plus animated color endpoints.
- Retiming retains transform tracks but drops indexed background color tracks: fail; compare background at night, transition and day after every relevant edit.
- Rays have valid opacity keys but disappear against the current background: fail visual contrast. Inspect day and night frames, not only track existence.
- Sun arrives as a plain disk and rays appear late: fail semantic arrival; coordinate reveal with travel.
- User explicitly fixed the toggle stage: pass its stationary body; fail a newly imposed carrier wobble.
- A removed circle/border or rejected recoil returns in a later revision: fail preservation of accepted decisions.

## Natural-motion model check
Check that the driver, material and restoring force explain the observed movement. Reject unexplained self-propelled followers, disproportionate recoil, mandatory bounce everywhere or rubber deformation on a rigid brief. Recheck dependent overlap after changing the driver. For interactive implementations, test mid-flight reversal without a pose/velocity reset where supported; for timelines, inspect the corresponding transition joins. Read natural-motion.md when diagnosing these faults.

## Report
Return a concise verdict, concrete fixes and remaining limits. Use an issue table only when useful: severity, time/event, evidence, correction, recheck. Passing means the required checks have evidence; no fixed issue quota or ceremonial sign-off.

## Working agreement
- Communicate concisely in the user's language.
- Preserve artwork, palette, flat styling and approved composition. Treat pink coupon geometry as attached thickness, not a second coupon. Do not add shadows to imply depth when flat styling is requested.
- Respect the four stages: ideas → storyboard → animation → QA → user review. For this workflow, deliver the storyboard and wait for the user's choice before animation unless already explicitly approved. Once execution is approved, complete QA and authorized fixes before handing back. Never ask again for an already approved stage.
- Reuse prior decisions; keep each skill independently usable. Use the bundled stage references; no separate skill installation is required.
- Separate source-backed craft, user-specific direction, implementation heuristics and observed evidence. Do not claim watched videos, continuous playback or tests that were not performed.


---

<a id="source-choreography"></a>

## Included source: references/choreography.md

# Choreography and handoff

## Three simultaneous levels
- Carrier: the illustrated assembly's overall arc, bob and tilt. Keep subtle life across all visible beats.
- Action: opening, tearing, revealing, swapping. Shape its accents around the carrier.
- Secondary/ambient: star drift/spin, lag and settling. Differentiate intensity and phase, preserve hierarchy.
Use a descendant carrier wrapper so camera/crop and background remain stable. An attached detail may have no local track but still move in world space. Never separately animate geometry that should stay rigidly attached merely to satisfy an “everything moves” instruction.

## Starter motion budget — user-specific heuristics, not sourced laws
For a roughly 240px illustrated object inside a 480px frame, start with about 3–7px carrier vertical travel and 0.7–1.8 degrees tilt over a 5–7s illustrative loop. Tune at normal viewing size; different artwork needs different values. Add small lateral arc/phase differences rather than forcing position and tilt to peak together. Reduce travel during reading beats while retaining motion. Never turn these ranges into an automatic acceptance test.

## A reviewable coupon storyboard
| Beat | Carrier | Action | Secondary | Dependency |
|---|---|---|---|---|
| Quiet introduction | Soft rising arc and slight tilt | Closed coupon | External stars drift differently | Start from a moving pose |
| Preparation | Counter-tilt builds intention | Small anticipatory push | Star drift continues quietly | Before openStart |
| Opening | Continuous arc, lower amplitude | Right part rotates inward at seam | Attached pink thickness follows | Pivot is body-relative |
| Readable reveal | Moving hold; no frozen carrier | Door stays at open angle | Star stream begins and rises | fullyOpen starts emission |
| Closing | Counterbalance and recovery | Door closes | No new births; escaped stars rise/fade | emissionStop before closeStart |
| Loop join | Carrier returns with matching tangent | Closed, ready for next cycle | Particles hidden; drift repeats coherently | Match pose AND velocity |
Approximate durations belong to a later motion specification; keep enough time for the reveal and compare slower pacing if the first pass feels hurried.

## Retiming contract
Define event times once; derive all reactions and trailing holds from them. Avoid retiming a door without its reveal, color or emission markers. Specify whether fullyOpen means first arriving at the angle or completing its settle. A change in reveal duration must preserve reading time before closing. Moving holds are independent of a door-angle hold: a constant local angle does not require a frozen composition.

## Provenance
User direction: all illustrated elements participate continuously at different levels; pink is coupon thickness; flat artwork, no shadows; review storyboard before implementation; QA before user viewing.
Craft support: School of Motion moving holds and follow-through, Figma sequencing, Adobe interpolation. See research-sources.md for source URLs and access limitations.


---

<a id="source-motion-craft"></a>

## Included source: references/motion-craft.md

# Motion craft

## Composition, attachment and continuous life
Apply the user's illustration direction literally at the visible assembly level. Make the whole scene breathe; layer primary and secondary actions over its carrier. Parent attachments coherently. A physically attached seam can have zero local movement while its parent floats. A backdrop or mask is not an actor. Distinguish continuous life from nonstop large activity: amplitude drops during reading holds. Avoid random noise as a replacement for choreography.

## Timing, spacing, paths and easing
Timing determines when and how long; spacing determines positions over those intervals. Curves are tools: judge the actual screen-space result. Temporal easing is separate from the spatial arc. An eased speed graph does not fix the wrong pivot, a corner in a path or an over-fast reveal.
Strong custom curves create rate contrast, as in the user's sketch. Do not interpret the unlabeled sketch as a unique curve specification, and do not mistake steepness for professionalism. A high-speed ending followed by a held pose produces a stop; a new high-speed ease-out immediately after a settled key produces a restart. Use the right curve for each action, preserve speed across through-points, and ease to zero only for intended turnarounds/stops. Parent movement can continue while a local action settles.

## Velocity continuity diagnostic
For scalar position q(t)=q0+(q1-q0)*E((t-t0)/(t1-t0)), physical velocity is (q1-q0)/(t1-t0)*E'(u). Equal normalized curve slopes do NOT imply equal physical velocities when displacement or duration differs. Compare incoming/outgoing physical speeds at joined segments. Also inspect acceleration where a visible jerk remains. In transformed hierarchies, evaluate world-space points: parent rotation/scale changes child paths.
At an intentional smooth reversal, velocity passes through zero without a sudden sign flip. In loops, match the last-to-first pose and tangent, not just equal values. A sine/cosine carrier is a useful starting model when supported, but keyframe approximations must preserve the intended arc and not introduce stops at every sample. Avoid dense linear keys that create chatter.

## Readable rhythm — starting hypotheses
Choose timing from the action's purpose and accepted cadence, not a fixed cycle-length recipe. A coupon may need a readable reveal; a pushed letter needs a prompt restoring response. Neither requires an arbitrary long hold. Use distinct preparation, impulse, reveal and recovery durations. If rushed, lengthen the specific unreadable beat; if sluggish, remove dead time before slowing or speeding the full timeline. Energetic local accents can coexist with calm ambient motion.

## Follow-through and overlap
Related parts lead and lag intentionally. A reaction starts at its semantic event but need not peak with the hero. Small decorations get different phase, amplitude and settling duration. Keep rigid parts rigid; use flexible deformation only when material/brief allows it. Never use universal bouncing or identical sinusoidal motion on every layer.

## Depth and masking
Do not conflate scale compression with true perspective or with a specified inward/outward opening direction. Verify platform capability before promising the effect. Disclose visual compromises that affect the concept. Flat art may suggest depth through occlusion and shape; it does not need a new shadow.
For particle emission, seed repeatable variation in size, color, path, duration and spin. Stop births before closing and let escaped particles finish. Keep opacity zero during resets. Compute clearance using full rotated/stroked bounds under carrier motion, not center-point position. Fade early enough that no visible pixels reach a clipping edge. Do not accidentally clip escaping stars to the coupon window.

## Render and evidence
For this smooth style, use a native fresh 30fps+ render for rhythm review when supported. Low-rate diagnostic renders are for geometry/order only; interpolating 10fps to 30fps cannot restore missing motion. Native high fps alone does not prove good motion. Observe normal-speed playback when possible, then inspect slow/event frames. If tools show only stills, report that perceptual rhythm remains unverified even if temporal calculations pass.


## Impulse, restoring force and return to rest
Treat recovery as part of the action, never an end-of-loop reset. When a push displaces an actor from equilibrium, release into a restoring response at the displacement peak; do not park it until the whole cast finishes. Return faster when the brief calls for snappy physical motion. Couple translation and rotation so they settle together, with at most a small, damped overshoot when appropriate. Avoid a slow ceremonial return, teleport, abrupt reversal or excessive bounce. A short illustrative spring is an artistic model, not a claim of gravity simulation.
For a letter-to-letter push, define visible contact/release markers per pair. Transfer energy along the word; each actor starts after its own contact and recovers on its own schedule. Force lines appear at that contact, not during an unrelated idle beat. Check actual glyph contours and transformed spacing, not just text-box edges. Preserve typeface and all-caps treatment. Rotation should read at output size without losing legibility. Use separate actors only for independent physical interaction, while retaining the editable source word; prefer native text animation for simple staggered reveals when supported.

## Readable reactions without repetitive tricks
A fully-open event can trigger a color change plus a brief star-scale accent. A central symbol may keep rotating gently and gain an extra half-turn at that event rather than receiving the same scale pulse as every star. Continuous rotation must accumulate coherently; do not reset its angle visibly. These are examples of differentiated roles, not mandatory effects for every scene. Soften a rigid arrival with a small follow-through of the moving part while preserving its hinge/contact. Avoid adding the same bounce to every actor.

## Illustration, palette and displayed stroke
Read current palette styles/tokens and their actual paint values before editing: names may be stale (a style named Ice Blue may now be orange). Keep fills AND strokes connected to current styles wherever supported; do not copy old hardcoded palette values into new work. If a color is animated, derive key colors from the current palette and recheck after a palette change.
When the brief specifies a uniform 3px line, verify the visible final-size stroke after every ancestor scale, SVG resize, import and scale animation. Setting a leaf to 3 is insufficient if its wrapper scales it down. Bake geometry to its intended size and reset stroke widths, or use a supported non-scaling stroke approach. Avoid scale pulses that noticeably violate the requested line consistency. Check small hearts, rays, stars, outlines and highlights together. Use short rounded highlight endpoints when requested; animate them subtly without making details drive the concept. Keep silhouettes iconic; inspect whether abstract wings read as wings rather than claws.

## Stable stages and background contrast
Respect an explicitly fixed functional stage, such as a toggle body. Move the sun/moon and their details inside it; do not reintroduce a global floating carrier because of the illustration default. Coordinate the background transition with the moving symbol. A sun must read as a sun during arrival, with its rays appearing in time, rather than as a plain disk that remembers its rays afterward. Check both day and night for contrast: dark rays on a dark track can be present in data and invisible on screen. Do not re-add a removed knob circle or border.


---

<a id="source-natural-motion"></a>

## Included source: references/natural-motion.md

# Natural motion: a practical decision model
Research reviewed 2026-11-09. Read alongside motion-craft.md; use the source ledger for attribution. These are craft choices, not proof that a rendered result is good.

## Choose the physical story before the curve
Name the driver, intended material and attachment: impulse, hinge, elastic tether, free flight or deliberate self-propelled motion. Do not mix them accidentally. Gravity does not pull an arbitrary displaced letter back to its starting x coordinate; that is an equilibrium/restoring-force metaphor. Use the user's language conversationally, but implement a coherent model. Rigid cup walls need not wobble like rubber; flexible wings can lag their body. A freely released particle should not return merely because a parent resets.

## Spring response is not synonymous with bounce
Josh W. Comeau's spring introduction distinguishes mass, stiffness and damping. Decide whether the motion needs overshoot at all. More damping can suppress oscillation while retaining a smooth response. Do not copy one spring preset across all objects or use physical springs indiscriminately for color/opacity. Tune in the renderer's actual parameter system rather than assuming parameter numbers transfer between libraries.
As an engineering model, m*x'' + c*x' + k*(x-target)=0 describes a linear damped spring. With fixed positive mass/stiffness, damping near 2*sqrt(k*m) gives a non-oscillatory, critically damped response; lower damping allows oscillation. This equation is a derived implementation aid, not a perceptual guarantee. A brief, damped response can fit a snappy return better than a long bounce. Preserve current position and velocity when an interactive target changes, where the runtime supports it; do not visibly restart from a stored initial pose.

## Follow the driver, proportionately
Animation Mentor's overlap lesson treats lag and recovery as responses to the main movement. Establish the driving action first, then tune dependent parts; retime them together when the driver changes. The follower should not mysteriously lead unless it has its own intentional action. Match lag and amplitude to attachment and apparent material. A tiny push should not produce an enormous unmotivated recoil. Related parts can finish at different moments without becoming unrelated noise.

## Deform with purpose
Comeau's squash/stretch example pairs lengthening with narrowing and favors restraint in actual use. Use brief deformation at the impulse or impact rather than a permanently stretched state when the intent is a transient accent. For stylized 2D art, approximate area preservation can be a useful heuristic (scaleY near 1/scaleX), but do not impose it on perspective, rigid objects or a deliberate graphic effect. Recheck outlines and lettering after deformation; respect the final-size stroke contract.

## UI responsiveness is a separate brief
Emil Kowalski recommends responsive feedback, stronger custom curves, modest nonzero entrance scales and origins tied to triggers. Use these for appropriate UI entrances; do not ban scale-from-zero for deliberately emerging illustrative particles or apply one UI duration to an entire campaign loop. High-frequency interactions may need less motion. The shortest understandable response is often preferable to adding flourish. Retain reduced-motion support in functional implementations.

## A/B review
Compare two focused variants at the same playback speed: driver/lag, damping, return duration or arc. Change one meaningful factor at a time. Judge cause, material, readability and settling, not whether the graph looks sophisticated. Check at final output size. Record the accepted variant and retain a targeted rollback. If only sampled frames are available, separate geometry findings from unverified rhythm.


---

<a id="source-output-contract"></a>

## Included source: references/output-contract.md

# Delivery and portability

## Choose the implementation target
A skill is reusable instructions, not a renderer or access credential. Figma execution requires a connected Figma tool and its current platform skills; code execution requires a supported runtime. If absent, produce a storyboard/specification and explain what remains to implement. Never imply the shared skill grants application access.

Prefer editable artwork and separate meaningful parts. When drawing is authorized, create simple iconic vector art from the brief. Confirm the important silhouette/material structure before animating; a technically editable wing that reads as a claw is an illustration-quality defect. Keep steam, highlights and particles secondary; the main silhouette/action must carry the concept. Preserve requested palette, straight lid edges, rounded highlight endpoints and no drinking slot when that is the approved brief. These are example project choices, not universal cup rules.

## Deliverable choices
- Figma: editable node hierarchy, animation timeline and a node-specific link. Respect a request for Present instead of an MP4 handoff; obtain and verify the actual presentation link when possible. Never claim playback verification when browser access is blocked. A design-frame link is not a standalone video player.
- Preview: a fresh native 30fps+ MP4 for this smooth preset when supported. Offer a directly viewable preview/download when the user is mobile; do not send only an editor link. Follow the current file-saving instructions.
- Code: appropriate CSS/SVG/JS or a supported motion library, with the same motion/event contract. Claim execution parity only after implementing and validating that target.
- JSON: clarify whether the user needs a neutral motion specification, Lottie, a platform schema or design tokens. Never call arbitrary keyframe JSON a working Lottie export. A neutral spec should include schema/version, duration/fps, actors with parent/pivot, shared events, typed tracks/easing and reset rules. Describe it as a specification until a target consumes it successfully.

## Public-claim discipline
Do not promise perfect motion, assert measured token savings without measurements, claim that native high fps proves smoothness, or imply all ChatGPT configurations include Figma write access. Separate observed outcomes from available future delivery routes.

## Maintenance
This package bundles a snapshot of four stages plus shared references. It does not depend on or automatically synchronize from separately installed personal skills. When asked to revise the suite, edit and validate the relevant bundled stage and shared reference together. If the owner also wants separate skills kept aligned, explicitly include that scope. Preserve skill ownership/sharing rules supplied by the current platform.


---

<a id="source-research-sources"></a>

## Included source: references/research-sources.md

# Research and evidence ledger
Reviewed 2026-11-06; expanded 2026-11-09. Paraphrase below; no claim of completing paid courses or watching an entire YouTube channel. Keep user direction and implementation heuristics separate from source claims.

| Source | Material actually accessed | Applicable lesson | Limit |
|---|---|---|---|
| https://www.benmarriott.com/motion-foundation | Public course curriculum text | Treat fundamentals, pacing, speed/value graph work, reveals, loops, storyboards and animatics as a connected workflow | Syllabus establishes scope, not access to paid lessons or specific demonstrated techniques |
| https://www.benmarriott.com/about | Public author's process statement | Balance foundational animation and workflow with final polish | Not a technical tutorial |
| https://schoolofmotion.com/blog/animation-tricks-follow-through-after-effects | Article and publicly embedded tutorial transcript | Related parts move at different times; follow-through and coherent rigging prevent stiffness | Transcript reviewed; not continuous video viewing. Puppet-pin implementation does not imply those APIs exist in Figma |
| https://schoolofmotion.com/blog/how-to-animate-character-takes | Article, pose/timing breakdowns and moving-hold discussion | Anticipation, accent, settle and a gently evolving held pose preserve life | Character examples inform illustration; do not copy exaggerated character timing to all objects |
| https://www.animationmentor.com/blog/slow-in-and-slow-out-the-12-basic-principles-of-animation/ | Author's instructional article | Distinguish timing from spacing; evaluate actual visible paths, not just tidy graph curves | General character craft, adapted to object animation |
| https://helpx.adobe.com/after-effects/desktop/animate-in-after-effects/speed-between-keyframes/speed.html | Official speed-control documentation | Control velocity/influence; match incoming/outgoing velocity for continuity; Easy Ease introduces zero-speed keys | AE documentation informs craft; API details are not transferable verbatim to Figma |
| https://helpx.adobe.com/after-effects/desktop/animate-in-after-effects/animation-keyframes/keyframe-interpolation.html | Official interpolation documentation | Separate temporal/spatial interpolation; understand through-keys, abrupt linear joins and hold behavior | Figma easing direction must be checked in its own current API docs |
| https://schoolofmotion.com/blog/graph-editor-after-effects | Instructional article | Customize the motion between keyframes instead of relying on default ease presets | Supporting overview; not evidence that any particular rendered result is smooth |
| https://help.figma.com/hc/en-us/articles/41239278373271-Motion-design-fundamentals-Sequencing | Official sequencing guide | Coordinate multiple actions with intentional rhythm and overlap | Functional UI examples do not prescribe the duration of illustrative loops |
| https://emilkowal.ski/ui/7-practical-animation-tips | Author's UI tips article | Custom easing and origin-aware transforms; responsiveness in UI | UI timing advice is not an illustration-loop cap |

## User-specific decisions, not universal research conclusions
Gonen requires continuous movement in these illustrative loops: everything participates at different movement levels; the composition carrier never parks through a sustained beat. The sketch favors pronounced rate contrast. The coupon's pink is thickness. Keep flat styling, no new shadows. Distinct storyboard review precedes execution; self-QA precedes user review. These directions override generic “some parts remain still” advice for this project.

## Derived engineering checks, not attributed quotations
World-space freeze diagnostics, physical-velocity formula, frame-edge clearance and native 30fps+ review policy are implementation/review procedures derived for this workflow. Duration/amplitude ranges in motion-craft.md are starting hypotheses to tune, not measurements established by the sources.


## Natural-motion expansion — 2026-11-09
Read public article text; interactive demos and embedded videos were not played. No course completion is claimed.

| Source | Material accessed | Added lesson | Scope/limit |
|---|---|---|---|
| https://www.joshwcomeau.com/animation/a-friendly-introduction-to-spring-physics/ | Author's article text: mass, tension, friction and transition tradeoffs | Tune stiffness/damping to the response; spring does not mean repeated bounce | Ignore historical browser-support statements; verify current implementation docs before coding |
| https://www.animationmentor.com/blog/follow-through-and-overlapping-action-the-12-basic-principles-of-animation/ | Drew Adams's public instructional text | Establish the driver first; material, attachment and force govern follower lag and amplitude | Character/pendulum teaching adapted to objects; rigid artwork does not require independent wobble |
| https://www.joshwcomeau.com/animation/squash-and-stretch/ | Author's public text, deformation and event-based accent sections | Pair stretch with squeeze, keep deformation restrained and transient when appropriate | Do not copy demo parameter values or make every object rubbery |
| https://emilkowal.ski/ui/7-practical-animation-tips | Re-read author's public text: scale, easing and transform origin | Responsive, origin-aware UI transitions and modest entrance scale | UI advice is conditional; not a ban on illustrative emergence or a loop-duration rule |

Apply these through [Natural motion](#source-natural-motion). The damped-spring equation, area-preservation heuristic, velocity-preserving retargeting and A/B procedure are engineering synthesis, not quotations or a claim that the articles prove our animation quality.


---

<a id="source-review-protocol"></a>

## Included source: references/review-protocol.md

# Review protocol

## Evidence ladder
1. Read the current approved storyboard/art direction and actual current tracks/hierarchy.
2. Confirm preview freshness and native fps. For this smooth illustration direction, use 30fps+ when supported and enough image size to see seams and small particles. A 10fps test is for geometry; upsampling is not a new native render.
3. Observe at normal speed for at least three loops when a continuous playback surface is genuinely available. Slow playback follows; do not infer rhythm from contact sheets.
4. Inspect event frames and numeric/screen-space diagnostics to locate causes. Diagnose the animation separately from a dropped-frame player or low-fps preview.
5. If playback is unavailable, complete steps 1, 2 and 4 where possible, mark perceptual rhythm/smoothness unverified, and never claim full QA passed. State the practical limitation briefly.

## Concrete acceptance checks
| Category | Passing evidence | Failure example |
|---|---|---|
| Carrier life | Continuous world-space arc/tilt across quiet and active beats | Coupon locked while stars alone move |
| Actor coverage | Each visible illustrated actor inherits motion or has intentional local motion | External decoration forgotten for most of loop |
| Attachment | Rigid details follow their part; hinge/contact holds under parent transform | Pink thickness drifts independently or hinge slides |
| Readability | Normal-speed pose/action can be understood; moving hold supports it | Reveal disappears before viewer can read it |
| Continuity | Through-point velocities agree; intended reversals brake; loop seam matches pose/tangent | Every segment restarts with ease-out; equal endpoints but a direction snap |
| Causality | Reactions derive from shared semantic events | Star color/emission starts on unrelated absolute time |
| Boundaries | Rotated/stroked bounds and parent drift stay clear while visible | Tip clips despite center being inside |
| Particles | No new births during close; escaped particles continue; reset at zero opacity | Stars sucked back by door or reset visibly |
| Evidence | Current native preview plus genuinely observed playback, or explicit limited verdict | Contact-sheet review presented as verified fluidity |

## Freeze and continuity diagnostics
Count inherited transforms, not just per-layer keyframe existence. Sample world-space corners/centroid/orientation at 30Hz or finer using the actual interpolation and hierarchy when feasible. A zero-speed sample at a natural turnaround is expected; a repeated unplanned flat interval merits inspection. Do not use compression-identical pixels as proof of no intended motion, nor subpixel movement as sufficient proof of perceptual life.
At each join compare physical velocity, not normalized bezier slopes alone. Check the loop's wraparound tangent. Use diagnostics to flag candidates; context and playback decide severity. Evaluate slower pacing when rushed, but do not blindly scale every duration including short accents.

## Required regression cases when updating this skill
- Locked coupon + animated stars: fail carrier-life criterion even if all local tracks have easing.
- Floating carrier + rigid pink thickness: pass actor participation; do not demand an independent thickness wiggle.
- Long moving hold: preserve subtle visible motion while primary angle is held.
- Adjacent ease-outs: flag speed restart unless a deliberate accent justifies it.
- Loop with equal pose but mismatched tangent: flag loop continuity.
- 10fps contact sheet only: geometry findings allowed; smoothness verdict remains unverified.
- Retimed opening with fixed reaction timestamps: flag causality and lost reading time.
- Stars near top with parent bob and rotation: test transformed bounds; fade before any visible clipping.
- Functional UI tooltip/reduced-motion state: do not impose perpetual illustration motion.

## Revision regression pass
After any retime, recolor, resize or hierarchy edit, compare the affected result against the last accepted version. Include quiet states and recovery, not just the action peak. Check all affected property families: transforms, opacity, indexed fills/strokes/effects, style bindings and timeline duration. In Figma, spreading only ordinary transform keys can silently discard indexed color tracks; preserve nested collections and verify their readback using the current API. Read only a bounded sample rather than dumping dense tracks. Inspect rendered contact, full-open, day/night, fade and loop states as applicable. A successful API write is not proof that these states survived.

## Report format
Say what was fixed and what was actually checked. Distinguish confirmed faults from preferences and unverified judgments. Use concise time/event evidence. Recheck the fresh render after fixes. Do not claim an independent review if the animator merely restated their own plan. Read research-sources.md for source provenance when needed.


---

<a id="source-worked-examples"></a>

## Included source: references/worked-examples.md

# Worked examples and regression failures

## Frozen body with moving stars
Failure: coupon sits at identical world-space transform except during opening; stars alone drift.
Correction: build a parent carrier spanning every beat. Keep the coupon, attached thickness, symbols and decorative stars under the intended composition hierarchy; add local star variation. Verify the whole carrier continues through the reveal and resting beats. Parent inheritance counts; do not wiggle thickness separately.

## Every waypoint uses ease-out
Failure: movement reaches a point at zero speed, then next segment starts at high speed. Each key says custom easing but playback stutters.
Correction: decide whether the waypoint is a turnaround, through-point or actual accent. Match physical velocity at through-points, brake for reversals, use a moving hold instead of an accidental freeze. Compare composed screen-space motion, not labels.

## Retiming breaks reactions
Failure: opening changes from 0.6s to 0.8s while stars still react at 0.4s.
Correction: derive reaction onset from fullyOpen; shift downstream reveal/close markers to retain readable time. The exact event can synchronize start while secondary amplitudes and durations differ.

## Particle edge clipping
Failure: star center stays within frame but a rotated tip or carrier drift crosses the edge before fade.
Correction: use transformed shape/stroke bounds plus a safety corridor; complete fade before crossing. Include side/bottom edges, not only top. Let already escaped stars keep rising when the coupon closes.

## False QA completion
Failure: 10fps export and a contact sheet are described as verified smooth animation.
Correction: inspect fresh native 30fps+ metadata, then actual continuous playback if possible. Contact sheets establish geometry/order only. Numeric audits can detect discontinuities, not certify taste. Report rhythm unverified if continuous playback cannot be observed.

## Request discipline
If asked to improve the skills, update the skills; do not silently edit live Figma artwork. If asked to implement after an approved storyboard, build then self-QA before handoff. If asked for a new concept only, keep storyboard review before execution.
