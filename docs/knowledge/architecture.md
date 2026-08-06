# wushu — Architecture (layers and bricks)

The layer map the project grows into, and the order of bricks. Layers are listed
inside-out; each consumes only the layers above it. All code Rust; all durable data
schema-validated JSON; policies as versioned weight files.

## Layers

### 1. Deterministic physics core

The 2D sagittal world: an articulated stick ragdoll (capsule bones, ball head — the
rig *is* the figure), joint motors driven by torque commands, ground/wall/prop
contacts. The action space is joint torques plus **chi wrenches** — bounded external
forces that are the only sanctioned non-contact thrust, metered per tick against the
actor's chi meter (see the chi system below). Fixed timestep (60 ticks/s), seeded
RNG, no wall clock. One pure function: `step(state, actions) → state`. Default candidate: Rapier2D with its
`enhanced-determinism` feature; the golden-replay net (below) gates that choice — a
bespoke core happens only if Rapier fails it.

### 2. Move vocabulary (the Smash grammar)

A small discrete alphabet — direction × button (A/B) × modifier (tap / smash / held)
— the shared contract between the two AI layers: the motor layer implements each
entry, the fighter layer chooses among them. Entries can be goal-conditioned (strike
at (x, y)). The button axis carries the physics split: **A-entries (normals) are
physics-only; B-entries (specials) may spend chi** and carry their derived chi cost.
Schema-versioned; this spec is a durable asset (charter P3).

### 3. Motor layer (learned moves)

Neural policies trained by RL to *perform* vocabulary entries on the ragdoll — force
generated from ground contact, hips, counter-rotation; realism emerges from physics
plus reward, never from keyframes. Goal-conditioned where the entry takes a target:
"punch at (x, y)" is a conditioning input, and out-of-envelope targets fail
deterministically with a reason. Rewards: task completion + balance + energy
penalties + style shaping derived from `style-bible.md` (visible anticipation, fast
contact, follow-through). Policies serialize to versioned weight files; inference is
deterministic and embedded in-sim.

### 4. Fighter layer (the YOMI mind)

A decision-point policy: at each decision tick it reads full world state and — because
the world is deterministic — can roll candidate futures forward before committing
(**precog**), then issues one vocabulary entry with frame-perfect timing. Trained by
self-play on the simple **hit–hurt reward** (damage dealt minus damage taken). The
chi meter is world state and a budget — when to spend it is a fighter decision,
which makes specials deliberate and pacing emergent. Hit reactions (stun, knockback,
juggle, knockdown) are world dynamics, never scripted.
Two fighters sparring at decision-point deliberateness, played back at full speed,
read as superhuman fighting — that is the footage.

### 5. Replays (the durable scene)

A replay = initial state + seeds + the ordered decision log + the recorded per-tick
**action stream** (torques and chi emissions). The action stream is what lets a
replay re-simulate bit-identically **without the networks that produced it** —
policies are needed to create a scene, never to play one back — so scenes outlive
every retrain. Self-play matches and directed choreography share the format:
directed work is an authored decision log performed once by the motor layer to
record its stream. Schema-versioned; the replay archive is the compounding artistic
asset.

### 6. Renderer & style pass

State history → frames. Bones render as the stick figure per `style-bible.md`
(stroke discipline, ink on paper). Style is render-time: hit-stop, slow motion and
speed ramps are **time remapping** over the deterministic history; smears, impact
accents and camera grammar layer on top. The sim never wastes ticks on theatrics —
training runs clean, footage gets the punctuation. One code path, two hosts:
headless CPU raster (tiny-skia) for export, WASM/canvas for the player.

### 7. Toolchain

CLI verbs: `sim` (replay → state history), `train` (motor | fighter), `spar`
(self-play match → replay), `render` (history → PNG frames), `encode` (frames →
MP4/WebM), `preview` (fast strip renders for authoring loops), `validate` (schemas).
Golden-replay (state-hash) and golden-frame (pixel-hash) tests live here.

### 8. LLM role: build the systems, not the frames

Frontier models write and iterate the machinery — environment code, reward
functions, curricula, network architectures, training runs — judged against metrics
and rendered preview strips (charter P5). The harness closes the loop: the model
sees what its system learned to do.

## The chi system (the rule of cool, priced)

Some canon moves are physically implausible on purpose — the acceptance test is the
**Tatsumaki Senpukyaku**: a hovering horizontal spin that needs thrust from nowhere.
Chi is how the engine grants it without lying anywhere else (charter P6):

- **In physics (layer 1):** chi wrenches are the only non-contact external forces;
  emissions are metered against the actor's chi meter and logged per tick.
- **Deriving a cost (layer 3):** start with the named move in mind; write its task
  spec (trajectory objectives — airborne rotation, sustained height, travel,
  multi-contact); train the motor policy with chi channels available but
  **penalized**. The converged policy spends chi only where physics genuinely can't
  deliver, so its usage *is* the move's derived cost — measured, not hand-assigned —
  and is frozen into the vocabulary entry.
- **In the fight (layer 4):** the meter makes chi an economy the fighter budgets
  under the hit–hurt reward; specials land as deliberate bursts — pacing for free.
- **On screen (layer 6):** chi expression stays in ink (see the style bible):
  denser smears, longer speed lines, a flash at release. No auras.

## Tech commitments (and why)

- **Rust end-to-end** — sim, training, rendering, CLI — with a WASM build for the web
  player. Determinism, headless many-times-real-time rollouts for RL, and one
  toolchain for the LLMs to master.
- **Physics: Rapier2D (`enhanced-determinism`) as default candidate**, validated
  early by the golden-replay net; replaced only if it fails.
- **Policies are small (MLP-scale).** NN crate (burn / candle / tch) is decided at
  the RL-harness epic's Design phase; hard requirements are deterministic inference
  and in-sim embedding (precog rollouts need the policy inside `step`'s world).
- **JSON + JSON Schema for all durable data** (vocabulary, replays, rig/world
  config); versioned weight files for policies; migrations over silent breaks.
- **tiny-skia for headless raster** (CPU-deterministic, good for golden-frame
  tests); ffmpeg for encode; the web player joins the b28 family (vendored
  `b28-clay.css`) while the fight itself stays ink-on-paper.

## Brick roadmap (order of pull)

1. **physics-walking-skeleton** — Rust workspace; deterministic world; a ragdoll
   drops, crumples, comes to rest; frames to PNG. The walking skeleton.
2. **golden-replay-net** — replay format v0 + state-hash determinism tests; gates
   the physics choice before anything is built on it.
3. **stand-and-balance** — first trained motor policy (stand, recover from shoves);
   builds the whole RL harness: env API, training loop, weight serialization.
4. **first-punch** — a goal-conditioned strike: force from the ground, contact at
   (x, y), deterministic refusals. The core promise of the system.
5. **move-vocabulary-v0** — the Smash grammar as a versioned spec; punch/kick
   variants fill the first entries.
6. **chi-and-first-special** — chi wrenches and metering in the core;
   chi-penalized training derives a cost; a stickman performs the Tatsumaki
   Senpukyaku. The engine isn't functional until this brick lands.
7. **locomotion** — walk, dash, jump, get-up entries; footwork before combos.
8. **two-actor-contact** — hit/hurt resolution, damage, stun, knockdown.
9. **fighter-self-play** — decision points, precog rollouts, hit–hurt reward; the
   first emergent sparring replay.
10. **style-pass** — time-remapped hit-stop and slow-mo, smears, impact accents,
    camera grammar.
11. **export-and-player** — replay → MP4; a WASM in-browser replay player.
12. **llm-systems-harness** — the loop where models iterate rewards, curricula and
    architectures against metrics and preview strips.

Each brick is a candidate epic. Pull one signal at a time (`vend chain`), and every
epic ends renderable (charter P4).
