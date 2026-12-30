# Phase 2: Determinism

**Proves:** the snapshot and determinism design. **Depends on:** Phases 0 and 1, [decision 012](../decisions/012-determinism-guarantee-tiers.md), proposed [decision 019](../decisions/019-controlled-floats-for-determinism.md). **Read:** [kernel](../idea/04-kernel.md), [online](../idea/09-online.md), [kits](../idea/10-kits.md), [replays and rejoin](../idea/47-layers-rejoin-replay-spectate.md), [mechanics](../idea/37-gameplay-mechanics.md).

## Build order

1. `loop.deterministic` with the chosen maths mode and ordered jobs.
2. Input log, `replay`, and nightly checksum test.
3. `net.rollback`.
4. `kit.fighting` with a small complete game.
5. `net.lockstep`, flow fields, fog of war.
6. `kit.rts` with a small complete game.

## Exit checks

- A recorded match replays to an identical final checksum on every platform the guarantee covers.
- Rollback re-simulation fits inside the frame budget at the kit's maximum rollback window.
- A lockstep desync is detected and reports the first divergent tick.
- A server re-simulates an input log and rejects a tampered result.
- Both kit games are playable online between two machines.
- Script state is part of the snapshot: save, load and run gives the same hash as running straight through.
- 10,000 units hold the [army budget](../idea/58-optimization-playbook.md#thousands-of-units-rts-and-simulation) on the reference desktop.
- `ag tune` and `ag balance` give the same answer twice for the same seeds.
