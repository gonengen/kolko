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
