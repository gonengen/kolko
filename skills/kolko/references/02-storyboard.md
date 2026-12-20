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
