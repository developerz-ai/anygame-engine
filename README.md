# 🎮 AnyGame Engine

> **The kernel for games: one open engine for any game.**
>
> A small kernel, replaceable blocks, and the know-how to use them. We never stand between you and your game.

Linux is one kernel under phones, servers and supercomputers. AnyGame is designed to be that for games: **one engine under a maze on one screen, a MOBA, a huge RTS, an online world, and the game nobody has thought of yet.**

| Any | From | To |
|---|---|---|
| [Genre and dimension](docs/idea/55-any-game-any-dimension.md) | Text, 2D, 2.5D | 3D, VR, and mixes of them |
| [Look](docs/idea/52-graphics-ladder.md) | Glyphs and pixel art | Photoreal |
| [Size](docs/idea/64-declare-the-game.md#huge-the-same-words) | One screen, one player, offline | A streamed world with thousands of players |
| [Device](docs/idea/56-every-device.md) | Phone, handheld, browser | PC, console |
| Maker | A first game with one agent | A studio with its own tools |

It does this with a roughly 30k-line C++23 kernel plus a catalogue of replaceable modules. A game is a manifest that picks which modules to load, so a pixel-art platformer never pays for virtual geometry and an RTS never fights a variable-step loop.

**Humans bring ideas. Coding agents build them.** AnyGame distils the best ideas from 30 years of game engines into primitives an agent can use to create any kind of next-gen 2D or 3D game, with every part pluggable, extendable and replaceable. Think [Ultimate](https://github.com/developerz-ai/ultimate), but for games.

> 🚧 **Status: design stage.** This repo currently holds the architecture and build plan. There is no engine code to run yet, every performance number is a target, and the project is not maintained until it is ready.

## 🏆 The goal

**To be for games what Linux is for computers: the engine under any game, on any device, that nobody can close.** And the best one in the world for building with coding agents. We have not earned either yet. We will [measure it with real games](docs/idea/63-kernel-for-games.md#can-it-really-build-anything), and publish the results.

## 🧠 The idea

Monolithic engines bake in one answer to four questions, and each answer rules out whole genres. AnyGame makes all four swappable modules:

| Question | Baked-in answer | What it breaks | AnyGame |
|---|---|---|---|
| Who owns time? | Variable-step loop | Fighting, lockstep, replays | `loop.*` modules |
| Who owns state? | Object graph with `Tick()` | Huge RTS, MMO density | Archetype ECS |
| Who owns authority? | One server per match | MMOs, P2P rollback | `net.*` modules |
| Who owns the frame? | Fixed 3D renderer | Pixel art, stylised, mobile | Render-graph presets |

## ✨ Principles

- 🧩 **Everything above the kernel is a plugin**, with no private APIs for first-party modules.
- 🔌 **Adapter-based:** physics, audio, upscaling (DLSS, FSR, XeSS), databases and more plug in through ports, and your manifest picks.
- 📄 **Data is the contract:** schema-described, versioned, diffable, readable by agents.
- 🔁 **Determinism is opt-in** per world, and designed in from day one.
- 🚫 **Never fork:** six extension mechanisms, up to wrapping any implementation.
- 🤖 **Headless first:** no GUI editor in the core. Every operation is a command or a text file.
- 🪶 **Pay only for what you load.**
- 🏎️ **Small and fast by default:** faster hardware should buy a better game, not a heavier one.
- 🔭 **Ready for the future:** new blocks, hardware, APIs and models arrive as modules and adapters, without changing the architecture, and old games and saves keep working.
- 📦 **Huge catalogue, tiny build:** a lot of ready-made blocks to work with, and your game ships only what it loads.
- ♻️ **No reinventing the wheel:** agents start from proven blocks, spend their effort on the game, and improve a block when they can prove it.
- 🔁 **Every game makes it better:** real problems become better blocks, errors and playbooks for the next game. Sharing is always opt-in.
- 🤝 **No regrets:** MIT, no royalties, no lock-in, no forced upgrades, no hidden telemetry. You can always leave with everything.
- 📱 **Every platform:** Linux, Windows, macOS, Android, iPhone and the browser (WebAssembly + WebGPU) from one project.
- 🎯 **No more unoptimized or buggy games:** agents bring the dev speed, so the engine focuses on performance and correctness. SOLID at the boundaries, data-oriented in hot paths.
- ♻️ **Load on demand, cache, unload:** nothing stays in memory unless the player is about to need it.
- 🏅 **Good games by default:** kits, playbooks and scorecards make the high-quality path the easy one.
- 🏠 **Single-player and offline first-class:** no internet, account or server unless your game wants one, with split-screen, LAN and bulletproof saves.
- ⚔️ **Serious online by design:** server authority, per-field fog of war, reconnects, replays and spectators, from small matches to persistent worlds.
- 👾 **Any look:** pixel art, retro 3D, toon or next-gen, even several switchable looks over one game.
- 🙌 **Help, then get out of the way:** every kit, convention, gate and recommendation is a default your game can override.
- 🛡️ **Fair play without ring-0:** server authority and server-side detection, no kernel anti-cheat.

## ✍️ What writing a game looks like

> Planned syntax, not running yet. The [full design](docs/idea/64-declare-the-game.md) includes the evidence for and against it, and a test it must pass before we build it.

**A whole arcade game.** You draw the level and say what matters. The engine supplies movement, input on every device, HUD, saves, menus, sound hooks, replays and tests.

```lua
ag.game "ember_maze" { kit = "maze", win = ag.none_left "ember" }

ag.level "first_night" [[
#############
#*....#....*#
#.##.....##.#
#....#W#....#
#.##.###.##.#
#*....K....*#
#############

# wall   . ember   * lantern   K keeper   W wraith
]]

ag.thing "keeper" { player = 1, has = { lives = 3 } }
ag.thing "wraith" { like = "hunter" }
ag.effect "afraid" { speed = "x0.6", brain = "flee", tint = "#4060ff" }

ag.rule { on = "keeper takes lantern", run = ag.give("wraith", "afraid", "6 s") }
ag.rule { on = "keeper touches wraith",
    when = ag.is("wraith", "afraid"), run = { ag.send_home "wraith", ag.score(200) },
    otherwise = ag.lose "lives" }
```

**An online battle, five against five.** One file becomes both client and server. What a team cannot see is never sent.

```lua
ag.game "three_rivers" { kit = "moba", online = "orders", win = ag.destroyed "enemy_shrine" }

ag.ability "undertow" {
    aim  = "line 9 m", cost = { mana = 70 }, cooldown = "12 s",
    hits = "enemies", stops_at = "first",
    does = { ag.damage(80, "magic"), ag.pull "3 m", ag.give("target", "soaked", "2 s") },
}
```

**Ask for the result, not the number.** Bots find the value, and it is written down for you to change.

```lua
ag.tune "wraith.speed" { between = { "6 tiles/s", "9 tiles/s" }, so_that = ag.win_rate("average_bot", 0.55) }
```

**Need more?** Write a Lua function in the same file. Need everything? Write C++ against the same data. [No step locks you in](docs/idea/64-declare-the-game.md#out-of-your-way).

## 🔮 What working on it feels like

Also planned. A person opens a coding agent and says:

> build an arcade street racer with AnyGame

The agent already has the playbooks, blocks and tricks. It builds an original playable slice, proves it with bots, and asks where to take it next ([how it works](docs/idea/26-one-prompt-to-game.md)).

```console
$ ag new ember_maze            # no questions. Three files, already playing
$ ag dev                       # reloads on save, and tells you what your change did
  wraith.speed 7.5 -> 8.5   wins 62 % -> 41 %   38 deaths at the east corridor, was 3
$ ag holes                     # what is still missing
$ ag verify                    # can this ship?
$ ag add site                  # website, leaderboard and admin, with Ultimate
```

## 📦 All in one, and nothing locked

| In the box | Beside it, recommended and optional |
|---|---|
| Kernel, 2D and 3D, physics, sound, UI, AI, story, netcode, backend, bots, builds for every device | [Ultimate](https://github.com/developerz-ai/ultimate) for the website, accounts pages and admin |
| [Any genre in 2D, 2.5D or 3D](docs/idea/55-any-game-any-dimension.md), [from text to photoreal](docs/idea/52-graphics-ladder.md) | [ts23d](https://github.com/developerz-ai/ts23d) for 3D models and sprites from code |
| [Every command](docs/idea/69-developer-experience.md) an agent needs, with fixes in the errors | [Universal LSP](https://github.com/developerz-ai/universal-lsp) as a code map for agents |

The whole journey, step by step: [all in one](docs/idea/71-all-in-one.md).

## 📚 Docs

- 🏆 **[Best practices](docs/idea/43-best-practices.md):** start here. Every game dev task mapped to its guide and primitive.
- ✍️ **[Declare the game](docs/idea/64-declare-the-game.md):** any game with the least code, small to huge, offline or online.
- 🧭 **[Any game, any dimension](docs/idea/55-any-game-any-dimension.md)** and **[every device](docs/idea/56-every-device.md):** where to start for each genre and screen.
- 🪜 **[Graphics ladder](docs/idea/52-graphics-ladder.md)** and **[look stack](docs/idea/53-look-stack.md):** how to look good on every machine.
- 🌍 **[Every great idea in games](docs/idea/72-every-great-idea.md)**, **[studio tricks](docs/idea/61-studio-tricks.md)**, **[the bookshelf](docs/idea/60-bookshelf.md)** and **[games that built their own engine](docs/idea/70-custom-engines.md):** what people already worked out.
- 🌱 **[Procedural everything](docs/idea/54-procedural-everything.md)** and **[assets from code](docs/idea/59-assets-from-code.md):** content without a large team.
- 🧠 **[Smart loading](docs/idea/57-smart-loading.md)** and **[optimisation playbook](docs/idea/58-optimization-playbook.md):** no waiting, no stutter.
- 🧬 **[The kernel for games](docs/idea/63-kernel-for-games.md):** what this engine is, and how we test "any game".
- 🔭 **[Imagination lab](docs/idea/62-imagination-lab.md):** ideas no engine has shipped.
- 💡 **[Idea](docs/idea/README.md):** the full architecture blueprint.
- 🏗️ **[Build](docs/build/README.md):** the phased roadmap, with exit checks.
- 🗺️ **[Architecture map](docs/idea/33-architecture-map.md):** layers and dependency rules on one page.
- 🧭 **[Decisions](docs/decisions/README.md)** and **[how we work](docs/build/how-we-work.md):** why things are this way, and how work moves.
- ❓ **[Open questions](docs/build/open-questions.md):** what still needs deciding.
- 🧱 **[Primitives](docs/idea/23-primitives.md):** everything planned for the game client, game server and backend.
- 🗂️ **[Project organisation](docs/idea/24-project-organization.md):** how agents structure a game, from jam to live service.
- 🚢 **[Idea to distribution](docs/idea/25-idea-to-distribution.md):** the full cycle, from pitch and project management to stores and live ops.
- 🎯 **[Quality bar](docs/idea/32-quality-bar.md):** how performance and correctness are enforced.
- 🧠 **[C++23 craft](docs/idea/16-cpp23-craft.md):** memory, RAII, sanitizers, testing.
- 🏎️ **[CPU, cache, SIMD](docs/idea/50-cpu-cache-simd-layout.md)** and **[veteran C++ tricks](docs/idea/51-veteran-cpp-tricks.md):** how to make hot code fast, with measured examples.
- 🧭 **[C++ decisions](docs/idea/29-cpp-decisions.md):** lookup tables, so any model makes the high-return choice.
- 🧰 **[Libraries and profilers](docs/idea/28-libraries-and-profilers.md):** the best allocators, libraries and profilers, one default per need.
- ⚡ **[Agent dev cycle](docs/idea/18-agent-dev-cycle.md):** from a human idea to a verified build.
- 🤝 **[Companion tools](docs/idea/19-companion-tools.md):** optional recommendations for web, 3D assets and media.

## 🗺️ Roadmap

| Phase | Deliverable |
|---|---|
| 0 | Kernel: memory, jobs, ECS, reflection, registry, snapshots, CLI |
| 1 | 2D stack, Lua, `kit.platformer2d`, mobile |
| 2 | Determinism, rollback, lockstep, `kit.fighting`, `kit.rts` |
| 3 | 3D desktop, `net.replication`, `kit.fps`, `kit.thirdperson` |
| 4 | Backend and `ag dev` full stack |
| 5 | Large worlds, `kit.openworld`, `kit.racing` |
| 6 | High-end rendering, motion matching, crowds |
| 7 | `net.mmo`, `kit.mmo` |

## 🤖 Backed by developerz.ai

AnyGame is built with AI agents. Once it is ready, [developerz.ai](https://www.developerz.ai) will maintain it. **Until then the project is not maintained, so issues and pull requests may go unanswered.** It sits alongside open-source tools like [Ultimate](https://github.com/developerz-ai/ultimate), [ts23d](https://github.com/developerz-ai/ts23d) and [wurk](https://github.com/developerz-ai/wurk), all [optional](docs/idea/19-companion-tools.md).

## 🏷️ Built with AnyGame

Any game built with AnyGame can show this badge. It is free, needs no approval, and is never required.

```md
[![Built with AnyGame](https://raw.githubusercontent.com/developerz-ai/anygame-engine/main/assets/badges/built-with-anygame.svg)](https://github.com/developerz-ai/anygame-engine)
```

[![Built with AnyGame](assets/badges/built-with-anygame.svg)](https://github.com/developerz-ai/anygame-engine)

## 🤝 Contributing

Design feedback is welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, especially the clean-room policy.

## 📄 License

[MIT](LICENSE)
