# wushu — Vision

## What this is

wushu is a rendering support system for making 2D stickman fight animation in the
lineage of the early-2000s *Xiao Xiao* Flash films: ink-black figures on paper-white
stages, martial-arts choreography with real weight, played at a speed no human hand
could animate frame by frame.

It is a long-term artistic project. The goal is durable capability — a system that
keeps producing scenes in one recognizable style at one consistent quality — not a
one-off scene generator.

## The four load-bearing ideas

1. **Moves are learned, not keyframed.** LLMs don't draw poses and don't burn tokens
   per frame — they build the systems: reinforcement-learning harnesses that teach a
   physical stick ragdoll to actually fight. How do you throw a punch when the force
   has to come from somewhere? How do you kick without falling over? The answers are
   discovered against physics and encoded as neural **motor policies** behind a small
   Smash-style move vocabulary (direction × button × tap / smash / held).

2. **The world is a deterministic physics engine.** Fixed timestep, seeded
   randomness, a pure step function over an articulated ragdoll. "Punch at (x, y)" is
   a goal-conditioned order to a motor policy; out-of-reach orders fail
   deterministically. Same replay, same frames, every run, every machine.

3. **Scenes come from self-play.** A two-layer AI plays our game: the motor layer
   performs moves; the **fighter layer** chooses them at discrete decision points
   with frame-perfect timing and precog — the world is deterministic, so it can roll
   candidate futures forward before committing (the YOMI Hustle dynamic). Trained on
   a simple hit–hurt reward, two such fighters spar; their matches, played back at
   full speed, are the footage. Directed choreography uses the same machinery — an
   authored decision log is just a replay.

4. **Chi prices the impossible.** The canon demands moves physics won't grant — the
   Tatsumaki Senpukyaku's hovering spin needs thrust from nowhere. Chi is the metered
   exception: a general energy a fighter spends to apply forces the world couldn't
   supply. Start with a named move in mind, train it with chi channels available but
   penalized, and the converged policy's chi usage *is* the move's derived cost —
   frozen into the vocabulary as a special. Chi is the project's answer to the rule
   of cool, and the acceptance test is blunt: the engine isn't functional until a
   stickman can do the Tatsumaki.

## What done looks like

Short fight films that read unmistakably as xiao xiao lineage, produced repeatably —
and compounding libraries underneath: a move vocabulary, trained motor policies, and
a replay archive of scenes that re-simulate bit-identically long after the networks
that played them have been retrained.

## What this is not

- Not a human-facing fighting game. The game exists for AI players; the product of
  play is footage. YOMI Hustle is the choreography reference, not the product.
- Not a keyframe animation tool, and not a general RL research platform — learning is
  in service of one style, done deeply.
- Not 3D rendering. The canonical world is the 2D sagittal plane.

## How it's built

Brick by brick, tortoise philosophy: intent clears through vend into a reviewed
board; lisa builds tickets through RDSPI; every epic ends with something renderable
end-to-end. See `charter.md` for the value function, `style-bible.md` for the look,
`architecture.md` for the layer map and brick roadmap.
