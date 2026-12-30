# 019 — Cross-platform determinism may use controlled hardware floats

Status: proposed
Date: 2026-12-30
Would supersede: the "only with fixed-point or software-float" part of [012](012-determinism-guarantee-tiers.md). The two tiers stay.

## Context
Decision 012 allowed cross-platform replay only with fixed-point or software floats. [Box2D](https://box2d.org/documentation/md_simulation.html) and [Jolt](https://jrouwe.github.io/JoltPhysics/#deterministic-simulation) now offer cross-platform determinism on ordinary hardware floats, by controlling compiler flags, rounding and maths functions. Jolt states a cost of about 8 %.

## Decision
Tier 2 may use hardware floats when three things hold: fixed compiler flags (no fast-math, no automatic fused operations), the engine's own maths functions instead of the system's, and a CI job that compares state hashes on every supported compiler, processor and `wasm32`. Fixed-point stays available. A platform that fails the hash test is not in tier 2.

## Alternatives
- Keep fixed-point only: why not, it costs range and speed, and shuts out proven physics libraries.
- Trust the flags without a test: why not, one library update can break it silently.

## Consequences
The strict maths module and its hash test come before the first rollback or lockstep kit. Libraries used in tier 2 worlds need the same test.
