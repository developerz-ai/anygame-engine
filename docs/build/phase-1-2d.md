# Phase 1: 2D stack

**Proves:** pay for what you use, mobile, first real games. **Depends on:** Phase 0, decisions [013](../decisions/013-tooling-ships-separately.md) and [014](../decisions/014-wrap-solvers-and-languages.md). **Read:** [rendering](../idea/06-rendering.md), [simulation](../idea/08-simulation.md), [scripting and tools](../idea/11-scripting-modding-tools.md), [physics](../idea/38-physics.md), [animation and feel](../idea/39-animation-camera-feel.md), [audio](../idea/40-audio.md), [UX](../idea/42-ux-accessibility-localization.md), [visual modes](../idea/44-visual-modes.md), [single-player and offline](../idea/49-single-player-offline.md).

## Build order

1. **Text look first:** a World drawn as characters, so games and bots run before any GPU work ([ladder, rung 0](../idea/52-graphics-ladder.md)).
2. Lua VM plugin with quotas and schema-generated bindings.
3. [Declaration layer](../idea/64-declare-the-game.md) v0: things, effects, rules, drawings. **Only after its [trial](../idea/64-declare-the-game.md#try-it-before-building-it) passes** ([open question 20](open-questions.md)).
4. RHI subset and `render2d`: sprite batcher, tilemaps, pixel-perfect camera.
5. `physics2d.kinematic`, input with buffering, audio playback and buses.
6. Retained UI and immediate-mode debug UI.
7. Asset cooking, hot reload, and the [resource lifecycle](../idea/34-resource-lifecycle.md): on-demand loading, caching, eviction. The [floor pack](../idea/57-smart-loading.md#1-something-is-always-there) and the [3D-to-sprite baker](../idea/59-assets-from-code.md).
8. `ag dev` with consequences after each save ([commands](../idea/69-developer-experience.md)).
9. `kit.platformer2d` with a small complete game, and the maze from [doc 64](../idea/64-declare-the-game.md) as a second sample.
10. Android and iOS, with static linking on iOS.

## Exit checks

- The kit's game is playable start to finish on desktop, Android and iOS.
- An agent passes a headless gameplay test using only `ag` commands.
- Empty 2D shipped binary is under 5 MB and contains no 3D, navmesh or netcode symbols.
- Idle memory for an empty project is under 30 MB.
- 100,000 simple moving sprites hold 60 fps on a mid-range phone.
- The sample game boots and finishes with networking disabled, and an audit sees no connection.
- Killing the process during every save phase never loses the last good save.
- Eviction chaos mode runs the sample game with no crash or stale handle.
- Memory returns to baseline after repeated level changes.
- Script reload takes under 1 s and C++ module reload under 5 s.
- `ag new` to a playable game takes under 60 s on a clean machine, with three files written and no question asked.
- With every asset missing, the sample game still runs from labelled stand-ins.
- Every generated or drawn level ships with the input log of a bot that finished it, and CI replays it.
- `ag stats --levels` reports how much of each sample needs a function or C++.
- A declared rule costs within 5 % of the same rule written in C++.
