# 🧭 Decisions

One record per hard-to-reverse choice, with the rejected options. **Read before proposing to change one.** Re-proposing a rejected option requires stating what changed. Never edit history: a new record supersedes the old one.

| # | Decision | Status |
|---|---|---|
| 001 | [A game is a manifest over a small kernel](001-kernel-plus-modules.md) | accepted |
| 002 | [The engine is written in C++23](002-cpp23-engine-language.md) | accepted |
| 003 | [Headers plus PCH by default, named modules opt-in](003-headers-default-modules-optin.md) | accepted |
| 004 | [Modules connect through C ABI ports and adapters](004-c-abi-ports-and-adapters.md) | accepted |
| 005 | [One archetype ECS is the only object model](005-single-ecs-data-model.md) | accepted |
| 006 | [The core has no GUI editor](006-no-gui-editor-in-core.md) | accepted |
| 007 | [MIT license and no required services](007-mit-no-required-services.md) | accepted |
| 008 | [Repo tooling is Bun and TypeScript](008-bun-repo-tooling.md) | accepted |
| 009 | [The kernel compiles to wasm32 from Phase 0](009-kernel-targets-wasm32.md) | accepted |
| 010 | [No maintainer automation until the engine is ready](010-unmaintained-until-ready.md) | accepted |
| 011 | [The kernel has six parts and a runtime-only budget](011-kernel-scope-and-budget.md) | accepted |
| 012 | [Determinism is promised in tiers](012-determinism-guarantee-tiers.md) | accepted |
| 013 | [Tools ship separately and never in the game binary](013-tooling-ships-separately.md) | accepted |
| 014 | [Wrap proven solvers and script languages](014-wrap-solvers-and-languages.md) | accepted |
| 015 | [Every kit and platform has a scheduled phase](015-kit-and-platform-schedule.md) | accepted |
| 016 | [The engine builds with CMake and Ninja](016-cmake-ninja-build.md) | accepted |
| 017 | [The `ag` CLI is an interpreted Bun wrapper](017-ag-cli-bun-wrapper.md) | accepted |
| 018 | [Any game may use the AnyGame badge](018-anygame-badges.md) | accepted |
| 019 | [Cross-platform determinism may use controlled hardware floats](019-controlled-floats-for-determinism.md) | proposed |
| 020 | [Games are declared in a typed vocabulary inside Luau](020-declaration-layer-in-luau.md) | proposed |
