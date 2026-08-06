# CLAUDE.md

## Project

wushu — a deterministic 2D physics fight world in the xiao xiao lineage, played by
AIs to produce footage. Rust end-to-end. LLMs build the systems, not the frames:
RL-trained motor policies that learn to actually punch and kick a stick ragdoll
(Smash-style move vocabulary), and a decision-point fighter with precog lookahead
trained by hit–hurt self-play. A metered chi system buys the physically impossible
(Tatsumaki-grade specials) at a derived, accounted cost. A long-term artistic
project built brick by brick (tortoise philosophy: vend clears intent into the
board, lisa builds it).

Read before working:

- `docs/knowledge/vision.md` — what this is and the four load-bearing ideas
- `docs/knowledge/charter.md` — the value function, invariants P1–P6 (determinism; style fidelity; durable formats + harness; every epic ends renderable; tokens buy systems, not frames; rule of cool is priced) and non-goals N1–N5
- `docs/knowledge/style-bible.md` — the look; rendered output is judged against it
- `docs/knowledge/architecture.md` — layer map, tech commitments, brick roadmap



### Directory Conventions

```
docs/active/tickets/    # Ticket files (markdown with YAML frontmatter)
docs/active/stories/    # Story files (same frontmatter pattern)
docs/active/work/       # Work artifacts, one subdirectory per ticket ID
```

---

The RDSPI workflow definition is in docs/knowledge/rdspi-workflow.md and is injected into agent context by lisa automatically.
