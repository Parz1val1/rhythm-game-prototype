# Agent Domain Sources

This is a single-context repository. Load its domain knowledge progressively:

- Combat mechanics, cadence, resources, or prototype questions → [`docs/combat/README.md`](../combat/README.md)
- Domain terms used by the task → [`CONTEXT.md`](../../CONTEXT.md)
- Story, setting, world, characters, or tone → [`docs/world/WORLD.md`](../world/WORLD.md)
- Non-combat player-facing behavior or repository scope → [`docs/PRODUCT.md`](../PRODUCT.md)
- System boundaries, data flow, or seams → [`docs/ARCHITECTURE.md`](../ARCHITECTURE.md)
- Established technical choices touched by the task → [`docs/DECISIONS.md`](../DECISIONS.md)
- Priorities → [`docs/ROADMAP.md`](../ROADMAP.md)
- Active medium/large effort → [`plans/current.md`](../../plans/current.md)
- Proposing a feature, mechanic, presentation, or scope change → [`docs/REJECTED_IDEAS.md`](../REJECTED_IDEAS.md), then [`docs/IDEAS.md`](../IDEAS.md)
- Past traps in the areas a task touches → [`docs/LESSONS.md`](../LESSONS.md)

This repository keeps lightweight ADR entries together in `docs/DECISIONS.md`
rather than individual files under `docs/adr/`. Combat System v1 is authoritative
for target combat behavior; code and architecture describe the current prototype.
Use glossary terms as defined and surface an ADR conflict explicitly instead of
silently choosing new terminology or architecture.

Start with `AGENTS.md`, select only the sources triggered by the task, then inspect
the relevant implementation. Historical records under `docs/superpowers/` and
`docs/status/history/` are evidence, not current instructions.
