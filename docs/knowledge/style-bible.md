# wushu — Style Bible

The look this project exists to reproduce. Rendered output is judged against this
document (charter P2). Lineage: Zhu Zhiqiang's *Xiao Xiao* Flash films (c. 2000–2002),
especially No. 3; YOMI Hustle replays for choreography rhythm; Hong Kong action cinema
for staging.

## The figure

- Solid black round head, **no face**. The head is a filled circle, roughly 1/6 of
  standing height.
- Stick limbs: uniform stroke weight (about half the head radius), round caps and
  joins. No taper, no outline, no hands or feet beyond the stroke cap.
- One canonical rig, fixed proportions project-wide. Characters are distinguished by
  a single accent color or a prop — never by proportion.
- Ink on paper: figures are warm ink (`#1c1917`) on warm off-white (`#faf8f5`, per
  the b28 palette). One figure may carry the steel-blue accent when a scene needs a
  protagonist.

## The stage

- Side view is the default and the truth: the sim world *is* the sagittal plane.
- Minimal set: a floor line, occasionally a simple grayscale prop (a pole, a crate, a
  wall edge). Props exist to be hit, stood on, or broken.
- No perspective grids, no parallax by default. Depth tricks are rare spice.

## The motion grammar

Fighting-game frame anatomy, in integer frames at a fixed tick rate. Moves are
learned on a physics ragdoll, so much of this grammar is *emergent* — you cannot
punch hard without loading first — but it remains the acceptance test: reward
shaping and the render-time style pass enforce whatever physics alone doesn't.

- **Startup** (anticipation) — the wind-up. Visible, weight-committing.
- **Active** (contact) — fast, often 1–3 frames. This is where smears live.
- **Recovery** (follow-through) — the body pays for the move.

Rules of weight (hit-stop, slow motion and speed ramps are applied at render time,
as time remapping over the deterministic sim history — the sim never wastes ticks on
theatrics):

- **Hit-stop.** On contact, both figures freeze 2–6 frames, scaled by impact. This
  single trick carries most of the perceived weight.
- **Smears.** Fast active frames draw motion smears and limb ghosts, not clean poses.
- **Impact accents.** A flash frame or radiating impact lines at the contact point,
  gone within a few frames.
- **Knockback is exaggerated.** Bodies fly, bounce off walls and floor, juggle.
  Gravity is real but theatrical.
- **Rhythm is pause → burst → pause.** Fights breathe: a beat of stillness, an
  explosion of five to ten moves, another beat. Constant motion reads as noise.

## The camera

- Locked side-on is home. Move the camera only for emphasis.
- Punch-in (a fast zoom step) on big impacts; ease back out during recovery.
- Screen shake: sharp attack, fast damping, amplitude scaled to impact.
- Slow motion / bullet time is earned — at most once a scene.

## Chi on screen

Chi (the priced exception to physics — charter P6) is expressed through motion, not
ornament. An impossible hover or a hurricane spin reads as spectacular precisely
because everything around it obeys weight — protect that contrast. Chi moves earn
the strongest accents already in the vocabulary: denser smears, longer speed lines,
a flash frame at release. No auras, no glows, no energy trails; the ink discipline
holds. And because chi is metered, chi moves are naturally the bursts in
pause → burst → pause — the meter is a pacing instrument as much as a mechanic.

## What breaks the style

Faces or expressions; variable-weight "brushy" strokes; 3/4 or top-down camera;
floaty motion (movement without startup or recovery); constant slow-mo; particle
effects beyond flashes and speed lines; detailed backgrounds.
