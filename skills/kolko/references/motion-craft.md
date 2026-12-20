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
