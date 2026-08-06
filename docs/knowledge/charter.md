# wushu — Charter (the value function)

What is worth allocating on this project, in order: invariants P1–P6, non-goals
N1–N5. Work that serves none of the invariants is not valuable here, however
well-formed the ticket.

## P1 — Determinism is the spine

Training may be stochastic (seeded and logged); **replays are absolute**: initial
state + seeds + decision log → identical frames, every run, every machine. Every
layer preserves this — physics, policy inference, render order. Anything that breaks
replay determinism is a critical bug; golden-replay state hashes are the regression
net. Refusals must be deterministic too — "target out of reach" is a stable,
explainable outcome, not an exception.

## P2 — Style fidelity beats feature count

A brick lands when its output *looks right* against `style-bible.md`, not when the
reward curve goes up. A small moveset that moves with weight is worth more than a
large one that floats.

## P3 — The durable assets are the formats and the harness

What compounds: the move-vocabulary spec, the replay format, the rig/world config —
all schema-versioned, migrated, never silently broken. The **replay archive is the
artistic asset**: scenes must re-simulate bit-identically across engine versions or
carry a migration. Policy weights are versioned but rebuildable; the training harness
that rebuilds them is the code most worth keeping excellent.

## P4 — Every epic ends renderable

Walking-skeleton discipline: no epic closes without a visible artifact — a PNG, a
frame strip, a clip — produced end-to-end through the real pipeline. Progress you
can't watch didn't happen.

## P5 — Tokens buy systems, not frames

LLM effort goes into machinery — environments, reward functions, curricula, network
architectures, evaluation — which then generates motion for free, forever. Per-frame
or per-move token spend is an anti-goal. Everything a model must author (systems,
configs, decision logs) gets schemas, crisp validation errors, and rendered previews,
so it can converge unassisted.

## P6 — The rule of cool is priced, not free

Physics is the default truth; **chi is the only sanctioned exception** — metered
external force a fighter spends to do what physics won't grant. Every non-physical
newton is accounted for: costs are derived by training (chi available but
penalized), recorded in replays, and bounded by the meter. Scarcity is the point —
the impossible reads as spectacular only because everything around it is physically
true. An unmetered cheat anywhere else in the stack is a bug.

## Explicitly not valuable (non-goals)

- **N1** — Real-time play, netcode, or human input handling; the game is played by
  AIs.
- **N2** — Hand-keyframed move authoring beyond debug scaffolding.
- **N3** — General-purpose animation features (other styles, other rigs) or general
  RL research beyond what the style needs.
- **N4** — 3D realism.
- **N5** — Tool polish beyond what keeps the training and authoring loops fast.
