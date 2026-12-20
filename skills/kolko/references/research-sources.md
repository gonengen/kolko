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

Apply these through [Natural motion](natural-motion.md). The damped-spring equation, area-preservation heuristic, velocity-preserving retargeting and A/B procedure are engineering synthesis, not quotations or a claim that the articles prove our animation quality.
