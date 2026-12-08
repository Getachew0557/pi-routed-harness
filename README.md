# pi-routed-harness

A model routing plugin for the **Pi** coding agent (`@earendil-works/pi-coding-agent`), built for Copperline (TRP2 Week 1: *The Routed Harness*).

## Repository Layout

- `interim/` — Interim submission: Sim Hours world & scenarios (`world/`), Admission results (`ADMISSION.md`), and mechanism citations (`SOURCES.md`).
- `PREDICTIONS.md` — Failure scenario probabilities committed at the Interim deadline.
- `src/` — Pi routing plugin source (policy, swappable decision engines, switch-cost pricing, JSONL traces, `/route` command, sub-task routing).
- `scripts/` — Harbor batch runner and evaluation metrics scripts.
- `tests/` — Unit and integration tests.
- `runs/` — Harbor run outputs for configurations `A`, `B`, and `Best` on `HELDOUT.md`.
- `traces/` — JSONL decision records from `Best` runs.

## Pinned Platform (To Be Filled)

- **Pi version:** `@earendil-works/pi-coding-agent` (TBD)
- **Harbor version:** (TBD)
- **Agent adapter:** (TBD)
