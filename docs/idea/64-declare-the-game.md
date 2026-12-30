# ✍️ 64. Declare the game: how an AI writes any game

**The less the user's AI has to write, the better.** It says what the game is, and the engine works out how to run it. The same words build a one-screen maze and an online world, on every device. The hard parts (memory, threads, ordering, saving, networking) are not in the vocabulary, so they cannot be written wrong.

Proposed design as of 2026-12. Nothing here is built, and every name is illustrative. The surface syntax is [open question 20](../build/open-questions.md).

## Ten ways not to write code

Before the author writes a line, the engine tries these in order. **Every step down costs tokens, bugs and context, so the design goal is to stop as high as possible.**

| # | Way | Example |
|---|---|---|
| 1 | **It comes for free** | Health exists, so there is a health bar, a save field and a sync rule |
| 2 | **It is found by name** | `wraith` uses `wraith.glb` and `wraith_hit.wav` [from its folder](24-project-organization.md#default-layout) with no line of code |
| 3 | **The kit has it** | `kit = "maze"` brings grid movement, rounds, lives, pause, menus and tests |
| 4 | **It is like something** | `like = "hunter"`, then only the differences |
| 5 | **It is solved** | Say how high the jump goes, not what gravity is |
| 6 | **It is generated** | A place with rules it `must` satisfy |
| 7 | **Someone published it** | `use = { "inventory", "day_night" }` |
| 8 | Declare it | A few lines, below |
| 9 | Write a function | One rule, in the same file |
| 10 | Write a C++ block | Once, and then it is step 1 to 4 for everybody |

**A missing picture or sound never stops the game.** The engine draws a labelled placeholder, so the first playable version needs no art at all.

## Designed from the author's seat

The author is an AI. This page was drafted by one, starting from the question *what would I want to type?*

| An AI author is | So the layer gives it |
|---|---|
| **Good** at rules, stories, tables, patterns, tests | Short sentences and tables that are the game, not a description of it |
| **Bad** at coordinates | Text drawings and relations: `behind`, `reachable`, `visible_from` |
| **Bad** at tuning numbers | It states the result it wants, and the engine finds the number |
| **Blind** | A text picture and a list of consequences after every change |
| **Forgetful** between sessions | `ag brief`: what this game is, what changed, what is missing |
| **Limited** in how much it can read | Any change needs a few thousand tokens, in a game of any size |
| **Confident** when wrong | Closed words, checked names, bots that play the result |

## Five notations, one game

A game has different shapes inside it. Each part is written in the form that fits, and all five are plain text an AI already writes well.

| Notation | For | Looks like |
|---|---|---|
| **Rule** | Events, effects, abilities, goals | `on = "keeper takes lantern"` |
| **Table** | Items, enemies, prices, waves, dialogue lines | A markdown table |
| **Drawing** | Rooms, mazes, arenas, HUD layout | A text map with a legend |
| **Graph** | Quests, progression, world layout, music states | `arrive -> find_bell -> boss` |
| **Timeline** | Attacks, combos, cutscenes, songs | Events at times |

## Small: a whole arcade game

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

**Six short declarations and a drawing.** When `afraid` ends, its speed, brain and tint leave together, because they belong to the effect. Everything below was never written:

| The author wrote | The engine supplies |
|---|---|
| `player = 1` | Touch, keys, gamepad, remapping, icons for the device in hand |
| `has = { lives = 3 }` | HUD, save field, game over at zero, a counter bots can read |
| `ag.score(200)` | Score display, best score, a leaderboard if one is switched on |
| The drawing | Collision, camera, navigation, a check that every ember can be reached |
| `like = "hunter"` | Movement, a brain, footstep and hit sounds by name, a placeholder look |
| `kit = "maze"`, a [starter](10-kits.md) | Title, pause, settings, accessibility options, rounds, attract mode |
| Nothing | Replay, crash report with seed and inputs, bot playthrough, a win-rate test, builds for every declared device |

`ag explain ember_maze` prints the full expanded game, so nothing is hidden, and any line of it can be copied into the file and changed.

## Online: one file, both sides

A lane-battle game, five against five. The author writes one description. **The compiler splits it into a server half and a client half, and refuses to build a leak.**

```lua
ag.game "three_rivers" {
    kit     = "moba",
    match   = { teams = 2, players = "5 per team", length = "about 25 min" },
    online  = "orders",                          -- the client asks, the server decides
    win     = ag.destroyed "enemy_shrine",
    offline = { bots = true },                   -- same rules, no server needed
}

ag.thing "tidewarden" {
    like      = "melee_hero",
    has       = { health = 640, mana = 300, speed = "3.3 m/s" },
    abilities = { "undertow", "shell_ward" },
}

ag.ability "undertow" {
    aim  = "line 9 m", cost = { mana = 70 }, cooldown = "12 s",
    hits = "enemies", stops_at = "first",
    does = { ag.damage(80, "magic"), ag.pull "3 m", ag.give("target", "soaked", "2 s") },
}

ag.effect "soaked" { speed = "x0.8", look = "dripping" }
```

| From those lines | Client | Server |
|---|---|---|
| `online = "orders"` | Sends move, attack and cast | Checks, orders and applies them |
| `abilities` | Aim preview, button, cooldown ring, instant feedback | Range, cost, cooldown and hit test again |
| `teams = 2` | Draws what arrives | **Never sends what a team cannot see** |
| `does` | Numbers and effects on screen | Damage, pull, effect, kill credit |
| `match` | Lobby, loading, rejoin, result screen | Matchmaking ticket, process per match, result |
| Nothing | Replay, spectating with a delay | Input log, crash report, bot takeover for a player who left |

- **Server-only by default.** A field with no visibility class is not sent. Showing it is one word: `shows = "team"`.
- **Code goes where it is safe.** A function that decides a result is stripped from the client build. One that only draws never reaches the server.
- **The same file plays offline,** because the "server" is then a World inside the game ([offline](49-single-player-offline.md)).
- **One command runs it all:** `ag dev --clients 2 --bots 8 --ping 80` starts a server and two clients on one machine, with a bad network.

The full model, with authority profiles for shooters, fighting games, MMOs and turn-based games, is in [client and server](35-client-server-models.md).

## Huge: the same words

One zone of an online world. More content, no new way of thinking, and still mostly facts rather than instructions.

```lua
ag.place "saltmarch" {
    size    = "4 x 4 km",
    players = "up to 800",
    mood    = "cold, tidal, half drowned",
    grows   = { seed = "saltmarch", terrain = "tidal_flats", villages = 6 },
    must = {
        ag.reachable("harbour", "lighthouse", { on_foot = "under 9 min" }),
        ag.visible_from("harbour", "lighthouse"),
    },
}

ag.graph "the_drowned_bell" [[
    arrive -> harbourmaster -> find_bell
    find_bell -> drain_marsh | wake_tidecaller
    drain_marsh -> ending_quiet
    wake_tidecaller -> boss -> ending_storm
]]

ag.table "blades" [[
| id         | damage | swing | weight | found_in    |
|------------|--------|-------|--------|-------------|
| driftblade | 12     | 0.8 s | 3 kg   | sunken_road |
| bellknife  | 7      | 0.4 s | 1 kg   | harbour     |
]]

ag.timeline "tidecaller_slam" {
    { "0.0 s", ag.telegraph "arc in front", ag.sound "chain_rattle" },
    { "0.9 s", ag.hit { shape = "arc 5 m 90 deg", damage = 40 } },
    { "1.1 s", ag.open_to_counter "0.6 s" },
}
```

The author never says which server owns the zone, what is predicted, what a client may see, how the map streams or when it saves. Those come from the kind of thing declared ([client and server](35-client-server-models.md)), with an override for each.

| Dial | Tiny | Huge | What the author changes |
|---|---|---|---|
| Players | `1` | `up to 5000` | One value, plus `match` or `world` rules |
| Space | A drawing | `place` inside `place` inside `place` | Nesting |
| Content | 1 table | Hundreds of tables, generators with `must` | More files, same form |
| Look | Glyphs | [Rung 9](52-graphics-ladder.md) | The `look` package |
| Team | One agent | Hundreds of agents | Features and contracts, below |

## Three ideas that change the job

### 1. Ask for the result, not the number
An AI guesses badly at gravity, speeds and prices. It is good at saying what should happen.

```lua
ag.tune "wraith.speed" {
    between = { "6 tiles/s", "9 tiles/s" },
    so_that = ag.win_rate("average_bot", 0.55),
}

ag.thing "runner" { jump = { clears = "3 tiles up, 5 across", lands_after = "0.7 s" } }
```

Simple cases, such as the jump, are solved with a formula. The rest are searched offline by bots, and the winner is pinned in a lock file that a person can read and change. **The game itself never runs a search**, so results stay stable. ts23d already tunes 3D shapes this way ([assets from code](59-assets-from-code.md)).

### 2. Holes that run
A missing part is a legal part of the game.

```lua
ag.hole "tidecaller_phase_two" {
    wants      = "angrier, floods half the arena, players must climb",
    must       = { ag.lasts "60 to 120 s", ag.uses "flood" },
    until_then = "tidecaller_phase_one",
}
```

**The game is playable from the first minute**, and a hole says exactly what "finished" means for the next agent. `ag holes` is the to-do list, and a release refuses to ship one by default.

### 3. Every change answers back
"Build passed" tells an AI almost nothing. After each edit it gets the consequences:

```text
changed   wraith.speed 7.5 -> 8.5
wins      62 % -> 41 %          (100 seeds)
run time  2:10 -> 1:24
new       38 deaths at the east corridor, was 3
unchanged score, frame time, every test
picture   out/last/frame.txt    (text), frame.png
```

`ag whatif wraith.speed="8.5 tiles/s"` gives the same answer without editing a file. `ag why <event>` gives the chain of causes.

## Big games, small context

**No author ever needs the whole game in view.** The project can be read at any zoom, and each level is checked against the one below it, so the summary cannot go stale.

| Zoom | Shows | Size target |
|---|---|---|
| `ag brief` | What the game is, last changes, holes, next step | Half a page |
| `ag map` | Features, and the events and counters between them | One page |
| `ag context <feature>` | Everything one change needs | Under 4,000 tokens |
| The files | One feature per folder, under about 150 lines each | |

```text
strong model   idea ─► features, events, tests, holes            (the contracts)
small models   take one hole ─► write ─► check ─► bots ─► done    (many in parallel)
strong model   plays it, compares it with the idea, moves the contracts
```

Features talk only through named events and counters. Two agents can work side by side for a week and still fit together.

## Every device, without extra work

The author states intent. Each device gets its own answer ([every device](56-every-device.md)).

| The author writes | Phone | Handheld, console | PC | VR |
|---|---|---|---|---|
| `action "dodge"` | Swipe or button | Face button | Key, remappable | Physical step or button |
| `hud` with priorities | Two items, thumb-safe | Large text | Full | Wrist or world |
| `look` range `3 to 7` | Rung 3 | Rung 6 | Rung 7 | Rung 6, high frame rate |
| `session = "5 min"` | Suspend anywhere | Suspend anywhere | Autosave | Comfort breaks |

If a declared action cannot work on a listed device, the checker says so before anyone builds for it.

## Every genre

The kinds are general, so a genre is a mix of them and not a mode of the engine ([45 game shapes](55-any-game-any-dimension.md)). **No genre is special, and no genre is blocked.**

| Game | Mostly written as | Usual clock and authority |
|---|---|---|
| Puzzle, arcade | Drawings, rules | Fixed, local |
| Platformer, metroidvania | Drawings, a graph of gates, outcomes for the jump | Fixed, local |
| Visual novel, adventure, point and click | Graph, dialogue tables, scenes | On event, local |
| Card, board, tactics | Tables, rules, turns as states | `turn` |
| Fighting | Timelines, states | `rollback` |
| Action, soulslike | Timelines, states, brains | `action` |
| Shooter | Tables of weapons, brains, drawings of arenas | `action` |
| MOBA, hero battler | Abilities, tables, lanes as a graph | `orders` |
| RTS, tower defence, auto-battler | Tables, waves, brains | `lockstep` or `orders` |
| Racing, sports, vehicles | Outcomes for handling, a track as a graph with widths and banks | `action` |
| Rhythm | Timelines on the audio clock | Local |
| City, theme park, factory, management | Tables, recipes, needs, brains for visitors | Fixed, often `lockstep` |
| Survival, sandbox, building | Recipes, places, generators | `action` |
| Roguelike | Tables, generators with `must` | `turn` or fixed |
| RPG, open world, MMO | Places, graphs, economy tables, generators | `mmo` |
| Party, idle, casual, learning | Rules, tables | Any |
| **Something nobody has named yet** | Start with `kit = "blank"`, and add kinds of your own | Any |

## Borrowed from Ultimate

[Ultimate](https://github.com/developerz-ai/ultimate) does this for web apps: one `action` becomes the route, the typed client, the job, the agent tool and the tests. The same habits, for games:

| Ultimate | Here |
|---|---|
| **Define once, project everywhere** | One `thing` becomes the prefab, save schema, sync rules, HUD binding, bot view, docs and test |
| **Eight primitives, and nothing ships outside them** | A short list of kinds. A new idea is a **recipe over an existing kind**, not a new kind |
| **One way to do each thing** | One word per job. No synonyms, no second style |
| **Zero questions to a running app** | `ag new` asks nothing and starts a playable game |
| **Conventions are build errors** | A file in the wrong place fails with the command that moves it |
| **Errors are instructions** | Stable code, cause, exact `fix:` |
| **One command means shippable** | `ag verify` |
| **An app wraps a primitive for its own house style** | A game writes `boss = ag.wrap("thing", {...})` once, and uses it everywhere |
| **The small end pays nothing for the large end** | The maze above and the zone below it use the same words |

One difference stays: Ultimate has a fixed stack and no plugins. Here every kind, kit and block can be replaced, because games differ far more than websites do ([agent dev cycle](18-agent-dev-cycle.md#ultimate-but-for-games)).

### How many words is right?
Few words mean little to learn and little to confuse. Too few push authors into functions. **Proposed limit: about 30 kinds and 150 verbs across the whole engine,** with each game seeing only those its kit and packages load. Adding a word needs two real games that wanted it.

## One model, several doors

```text
 Luau files        ─┐
 JSON edits (MCP)  ─┼─► GAME MODEL ─► check ─► compile ─┬─► ECS components, prefabs
 Importers         ─┘   (schema, IDs)                   ├─► rule and effect tables, run by C++
                                                        ├─► save, replication, UI, input
                                                        ├─► bytecode, only for custom functions
                                                        ├─► tests, bots
                                                        └─► ag map, ag describe
```

| Door | Best for |
|---|---|
| **Luau files** | Reading, reviewing, larger edits |
| **JSON edits**: `ag add effect --json`, also over MCP | Small models. Flat lists that name their parent, because [hosted schema modes reject recursive shapes](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules). Our own checker runs either way |
| **C++ blocks** | New words for everyone |

A **kind** is a schema plus a compile step, registered by a module. Any package can add one. Kinds land on the existing [twelve primitives](23-primitives.md#the-twelve-things-an-agent-declares), so there is no second object model.

### Not a new language
The repo rule stands: [no new programming language](../decisions/014-wrap-solvers-and-languages.md). This is a vocabulary inside Luau, which the engine already plans to embed.

**The tripwire:** maps, tables, arrows and values such as `"8 tiles/s"` are data formats. An event is always three words, who, verb, what, with verbs from a closed list. The moment a string holds a condition, a variable or a loop, someone is writing a language. Stop, and use a function.

**Flat, never a tree.** A rule has one condition and one list of actions. The second condition makes it a function. A brain is a list of named states, not a nested tree. Models are bad at logic hidden in nesting ([evidence](#what-the-evidence-says)).

**Nothing live exists outside a function.** `ag.thing "wraith"` returns a name, not a wraith. Comparing it to a number is a type error, because that line runs once, when the game is built, and never during play.

**Why not plain English?** It is easy to read and hard to write. Many phrasings look right and only one works, so the author guesses. A closed form with a "did you mean" is shorter and safer.

## Four levels, one file

**Dropping a level affects one declaration, never the project.** Data-driven systems usually fail here: the last few percent force a rewrite.

| Level | You write | Runs as |
|---|---|---|
| **0 Values** | A number, a name | Data |
| **1 Declarations** | The five notations | Native C++, in batches |
| **2 Functions** | Typed Luau inside a declaration | Sandboxed, metered script |
| **3 Blocks** | C++ with a schema | Native |

```lua
ag.brain "ambusher" {
    every = "0.25 s",
    run = function(me, world)                    -- level 2, same file
        local target = world.nearest(me, "keeper")
        if not target then return ag.wait() end
        return ag.go_to(target.tile + target.facing * 3)
    end,
}
```

A function several games need becomes a block, and then it is a word at level 1. **The vocabulary grows from real games** ([flywheel](27-flywheel.md)).

## Out of your way

**There is never a wall, only a next step.** Everything this page provides can be changed, wrapped, replaced or ignored, one piece at a time.

| You want to | You do | The rest of the game |
|---|---|---|
| Change a value | Set it | Unchanged |
| Change what a word does | `ag.wrap("lose", function(next, ...) ... end)` | Still says `lose` |
| Replace a whole system | Name yours in the manifest | Same data, same tests |
| Add a kind or a verb | Register a schema and a compile step | Gains `ag describe`, checks and docs for it |
| See and own the generated part | `ag eject <thing>` writes it out as plain source | Stops generating that one thing |
| Write it all in C++ | Do so, against the same data | Other parts can stay declared |
| Use another language | Another [script adapter](05-extending.md#adapters-the-shape-of-every-integration) | Same model underneath |
| Skip a check | Say so in the manifest | Reported, never blocked |

Two promises: **no question is asked when a default exists, and no default is hidden.** `ag explain` shows every one.

## No penalty for Lua

Lua is the front door, so it must not be the slow door or the second-class door.

**Equal rights.** A system, component, screen, test or package written in Lua appears in the same schedule, the same `ag describe` and the same docs as a C++ one. No warning ever suggests moving it.

**Equal speed, in four steps.** Each step is worth more than the one after it:

| Step | How | What is left to pay |
|---|---|---|
| 1. **Declarations do not run as Lua** | Lua describes the game once, at build time. Play runs the C++ made from it | Nothing |
| 2. **Work in batches** | A function gets whole columns and is called once per group, never once per entity | One call per group |
| 3. **No garbage** | Vectors, handles and IDs are plain values. Collection runs inside a fixed slice of the frame | A small fixed slice |
| 4. **Typed functions become native code** | Ahead of time, because iPhone and consoles allow no JIT. The interpreter stays for instant reload | Close to C++ |

**What is known:** in Natural Selection 2, a game written in Lua, [the calls between Lua and C++ were the main bottleneck](https://www.lua.org/wshop12/Cronin.pdf), which is why steps 1 and 2 come first. **Capcom ships big games this way:** [all game logic is in a script language on its own virtual machine](https://www.docswell.com/s/CAPCOM_RandD/KW1NQ1-RE2023), as bytecode while developing and as C++ made ahead of time for release, with no C++ written per game. Their language is C#, so typed from the start. [Pallene](https://hugomg.github.io/publications/2018-pallene), a typed relative of Lua compiled ahead of time, reports speed similar to LuaJIT.

**What is not:** Luau's own native code needs memory that can be made executable, and [Roblox itself enables it only in some places](https://create.roblox.com/docs/luau/native-code-gen). An ahead-of-time path for iPhone and consoles would be our own work. **Build it if steps 1 to 3 miss the target,** and only for typed functions.

A bonus from Capcom's rule: **a script error is always the game's, and a native crash is always the engine's.** Nobody has to guess who fixes it.

**Still slower, and we say so:** untyped code, and code that makes many tables every frame. `ag profile` names the line, the cost and the cheaper form.

| Target, not a result | Value |
|---|---|
| Declared rule against the same rule hand-written in C++ | Within 5 % |
| Typed batch function, native | Within 2 times C++ |
| Collector, worst frame on a phone | 0.5 ms |
| Script share of the frame in kit samples | Under 1 ms |

## How much of a game?

**Target: 90 to 98 % of even a complicated game's own logic is written in this vocabulary, with no C++.** A goal to test, not a result.

| Kind of game | In the vocabulary (levels 0 to 2) | With no function at all (first guess) | What will need more |
|---|---|---|---|
| Arcade, puzzle, platformer, visual novel, card, idle | 98 to 100 % | 80 to 95 % | A signature mechanic |
| RPG, MOBA, tower defence, fighting, survivors-like | 95 to 98 % | 70 to 90 % | Unusual abilities |
| Shooter, third-person action, racing, strategy, survival | 90 to 95 % | 60 to 80 % | Special movement, enemy brains |
| Open world, MMO | 90 % of gameplay | 60 to 80 % | World systems, scale work |
| Factory, falling sand, new physics toys | 60 to 80 % | Low | **The simulation is the game.** Write it in C++, declare around it |

`ag stats --levels` prints both columns for a real project. **A low score is a gap in our vocabulary, so it is our bug.** It is never a gate, and never a reason to push logic into data: a clear six-line function beats a clever declaration.

## Mistakes that stop being possible

| Common AI mistake | What prevents it |
|---|---|
| Invents a function | Closed words. The error offers the nearest real one |
| Misspells an ID | Every reference resolves before the game runs |
| Forgets to clean up | Lifetimes belong to an effect, state, round or place |
| Mixes seconds, ticks, metres, pixels | Values carry units |
| Updates in the wrong order | Order comes from what each rule reads and writes |
| Trusts the client | Authority comes from the kind |
| Leaves a dead-end state or quest | Graphs are checked for unreachable and stuck nodes |
| Writes an endless loop | Rules have a chain limit, functions a quota |
| Breaks old saves | A rename needs `was = "old_name"`, which writes the migration |
| Says "done" too early | Untested declarations and open holes are listed |

```text
AG_REF_UNKNOWN  game/lantern/lantern.luau:6
  effect "afriad" does not exist. Did you mean "afraid"?  (game/lantern/lantern.luau:2)
  fix: ag fix AG_REF_UNKNOWN game/lantern/lantern.luau:6
```

## Fast because it is declared

| Written as | The engine can |
|---|---|
| Declaration | Run one C++ system over every match, in parallel, with no script call |
| Rule with a filter | Turn it into a query, and wake only on change |
| Something this level never uses | Not load it ([smart loading](57-smart-loading.md)) |
| Function | Run it metered, and show its cost separately in `ag profile` |

A thousand burning enemies cost one pass over one array. **The easy way to write it is also the fast way**, the opposite of most script layers.

## What the evidence says

Read on 2026-12-30. Most of these are preprints, and none tests a full game written this way.

| For this design | Source |
|---|---|
| A small model scored 100 % against 60 % for Python on multi-step tasks in a tiny made-up language taught in about 100 lines. One form per job, named steps, words over symbols. Single author, only 10 such tasks | [Anka](https://arxiv.org/pdf/2512.23214) |
| Compiler errors fed back took one model from 22 to 54 of 56 tasks in a rare language | [Idris study](https://arxiv.org/pdf/2602.11481) |
| A 2,100-token reference took models from under 16 % to about 40 to 50 %, and beat searching the docs | [CangjieBench](https://arxiv.org/pdf/2603.14501) |
| Agents making Godot games fail most on missing or misplaced nodes, in 63 % of failures. A schema can catch those | [GameDevBench](https://arxiv.org/pdf/2602.11103) |
| Looking at the scene before editing adds up to 13 points | [OpenGameEval](https://arxiv.org/pdf/2610.02563) |
| Large games put nearly all gameplay in one high-level layer: Natural Selection 2 in Lua, [Expedition 33 about 95 % in Blueprints](https://www.gamedeveloper.com/programming/unreal-engine-6-to-remove-blueprints-and-actor-gameplay-framework-from-the-beginning), by press reports | Both are general-purpose languages |

| Against it | What we changed |
|---|---|
| Across 18 domain languages, models got 12 % of tasks right on average. GDScript led with 47 %, and **behaviour trees in XML scored 0.7 %** ([DSL-Bench](https://arxiv.org/pdf/2611.05168)) | Real Luau, flat forms, no nested logic |
| The same gameplay was built more reliably in C++ than in Blueprint, by 30 to 43 points ([CraftBench-UE](https://arxiv.org/pdf/2609.23142)) | Text, never node graphs |
| Valid is not playable: in puzzle games written by models, few had levels that could all be solved ([ScriptDoctor](https://arxiv.org/pdf/2506.06524v1)) | Bots play every change |
| Compile errors were only 2 % of runs in one 3D benchmark ([UnityBench](https://arxiv.org/pdf/2610.35980)) | Effort goes to consequences and pictures, not syntax |
| [UnrealScript was dropped](https://forums.unrealengine.com/t/why-c-for-unreal-4/2311?page=2) over two worlds and two debuggers. [Doom 3's script "got overused"](https://fabiensanglard.net/doom3/interviews.php) | One model, one debugger, batches |
| Rules engines tend to grow [into a worse programming language](https://mikehadlow.blogspot.com/2012/05/configuration-complexity-clock.html) | The tripwire |

**No source supports 90 % or more in declarations alone.** That is why functions are part of the vocabulary and not a failure.

## What could go wrong

| Risk | Sign | Answer |
|---|---|---|
| The vocabulary becomes a language | Conditions inside strings, nested tables | The tripwire is a lint in our own repo |
| Too many words | Two words for one job | The word limit, and a quarterly cull |
| Magic nobody can follow | "Why did it do that?" | `ag why`, `ag explain`, `ag eject` |
| Every game looks alike | Kits show through | Kits give rules, never a look or a story |
| Models know older versions | Words that no longer exist | Old words stay as aliases that print the new one |
| Lock-in | A game cannot leave | Ejected source is plain Luau and C++, and the data is open |

## Try it before building it

Paper and a small prototype, before any kernel work depends on it. This is [open question 20](../build/open-questions.md).

| Step | What |
|---|---|
| 1 | Write 40 gameplay tasks from ten genres, each with a hidden bot test |
| 2 | Solve them in three forms: this vocabulary in Luau, the same as JSON edits, and plain Luau against an engine API |
| 3 | Use one small, one middle and one large model, each with the same 2,000-token reference |
| 4 | Count tasks solved, tokens written and rounds needed |
| **Keep it if** | The small model solves at least 20 points more than with plain Luau, with half the tokens |
| **Drop it if** | The large model does worse than with plain Luau, or authors reach for functions in most tasks |

## Proof

| Check | Passes when |
|---|---|
| Small game | The maze above builds and is won by a bot, from the text on this page |
| Same words | A maze and a zone sample share one reference of under 2,000 tokens for the common part |
| Weak author | A small model completes a listed set of holes, checked by bots, with no human edit |
| Explain | Building the output of `ag explain` gives a game with the same replay hashes |
| Eject | Ejecting any one thing changes no test and no other file |
| Way out | A sample moves one rule from a declaration to Lua to C++ and keeps its replay |
| Lua speed | The four targets hold on the reference phone |
| Honest numbers | `ag stats --levels` runs on every sample game in CI, and the table above is replaced by its output |
