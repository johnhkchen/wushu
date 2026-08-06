# Vend — Demand (the pull board)

Thin demand **signals**, not epics — one line of "what + why it might matter." Epics are
**pulled** from here just-in-time when there's capacity; clearing (signal → epic →
stories/tickets) happens on pull, never ahead of demand. Cleared signals crystallize to
one line in `docs/archive/demand-cleared.md` and are deleted from here.

---

Owner-authored from the project seed, 2026-07-03 (see `SEED.md` and
`docs/knowledge/architecture.md` for the roadmap these come from):

- **physics-walking-skeleton** — Rust workspace + deterministic 2D physics world; a stick ragdoll drops, crumples, comes to rest, rendered to PNG frames; the brick every later brick renders through.
- **golden-replay-net** — replay format v0 with state-hash determinism tests; gates the physics-engine choice before anything is built on it.
- **stand-and-balance** — first RL-trained motor policy (ragdoll stands, recovers from shoves); builds the entire training harness: env API, training loop, weight serialization.
- **first-punch** — a goal-conditioned strike that generates force from the ground and lands contact at (x, y), with deterministic refusals; the core promise of the system.
- **move-vocabulary-v0** — the Smash grammar (direction × button × tap/smash/held) as a versioned spec; the shared contract between the motor and fighter layers.
- **chi-and-first-special** — metered chi wrenches (the only sanctioned non-contact thrust) with costs derived by chi-penalized training; a stickman performs the Tatsumaki Senpukyaku — the engine isn't functional until it can.
- **locomotion** — walk, dash, jump, get-up entries; fights need footwork before they need combos.
- **two-actor-contact** — hit/hurt resolution, damage, stun, knockdown; where weight and stakes come from.
- **fighter-self-play** — decision-point policy with precog rollouts and the hit–hurt reward; the first emergent sparring replay is the proof of concept.
- **style-pass** — render-time hit-stop and slow-mo (time remapping), smears, impact accents, camera grammar; what makes footage read as xiao xiao.
- **export-and-player** — replay → MP4 plus a WASM in-browser player; scenes people can watch and share.
- **llm-systems-harness** — the loop where frontier models iterate rewards, curricula and architectures against metrics and preview strips; tokens buy systems, not frames.
