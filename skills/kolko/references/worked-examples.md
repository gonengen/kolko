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
