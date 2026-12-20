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
