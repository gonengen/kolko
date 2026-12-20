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
