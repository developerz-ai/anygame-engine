# 🗂️ 24. Organising a game project

**An agent should always know where a thing goes, and where to find it.** One rule does most of the work: **everything about one feature lives in one folder.** The lantern's rules, picture, sound and test sit together, so changing the lantern means opening one place, and deleting it means deleting one folder.

Planned design as of 2026-12. This is a suggested default: a game can rename, move or ignore any of it through its manifest ([rule 8](01-thesis.md#design-rules)).

## Start with three files

`ag new` asks nothing and writes this. It already runs.

```text
ember_maze/
├── anygame.toml     # engine version, kit, devices
├── game.luau        # the whole game, until that hurts
└── CLAUDE.md        # the game's rules for agents. AGENTS.md links to it
```

Folders appear when they are needed, never before. `ag split lantern` moves one feature out of `game.luau`, with its tests.

## Default layout

What the same project looks like once it has grown.

```text
mygame/
├── anygame.toml          # modules, adapters, devices, budgets
├── anygame.lock          # exact versions, tuned values, seeds
├── CLAUDE.md  AGENTS.md  llms.txt
├── docs/
│   ├── idea/             # pitch, core loop, world, art direction
│   ├── build/            # milestones, slices, status
│   └── decisions/        # choices that are hard to undo, with what was rejected
├── game/
│   ├── game.luau         # the front page: kit, win, list of features
│   ├── lantern/          # ONE FEATURE, COMPLETE
│   │   ├── lantern.luau        # things, effects, rules
│   │   ├── lantern.test.luau   # what must stay true
│   │   ├── lantern.glb         # look, found by name
│   │   ├── lantern_take.wav    # sound, found by name
│   │   └── lantern.text.toml   # words the player reads
│   ├── wraith/
│   ├── shop/
│   │   ├── shop.luau
│   │   ├── shop.server.luau    # never leaves the server
│   │   ├── shop.client.luau    # never runs on the server
│   │   └── AGENTS.md           # only when the feature has traps
│   └── shared/           # words two or more features use: tags, effects, units
├── places/               # levels, maps, zones, one folder each
├── content/              # what belongs to no single feature
│   ├── data/             # big tables: items, prices, curves
│   ├── look/             # style, palette, shared materials, fonts
│   ├── sound/            # music, ambience, mix
│   └── text/             # translations, exported and imported
├── modules/              # the game's own C++ blocks
├── services/             # accounts, shop backend, leaderboards
├── schema/               # versions and migrations of saved data
├── packages/             # reusable across games, and overlays on engine parts
├── tests/                # what spans features: replays, golden pictures, load
├── tools/                # project scripts
└── out/                  # generated. Never edited, never committed
```

**Found by name, in this order:** the feature's folder, then `content/`, then the kit, then a labelled placeholder. So `wraith_hit.wav` works in either of the first two places with no line of code, and a missing file never stops the game.

## Where does it go?

| I am adding | Put it in |
|---|---|
| A thing, an effect, a rule | `game/<feature>/<feature>.luau` |
| A word that a second feature now needs | `game/shared/` |
| A rule only the server may know | `<feature>.server.luau` |
| Something only for eyes and ears | `<feature>.client.luau` |
| A balance number | The declaration, or `content/data/` when there are many rows |
| A level, map or zone | `places/<name>/` |
| A picture, model or sound for one feature | Beside the feature |
| The style of the whole game | `content/look/` |
| A screen or HUD part | `game/<feature>/` if it belongs to one, else `game/hud/` |
| A new kind, verb or hot system in C++ | `modules/<name>/` |
| Work that outlives a match | `services/<name>/` |
| A change to saved data | `schema/`, as a migration |
| A bug that was found | A replay in `tests/replays/`, then the fix |
| A choice that is hard to undo | `docs/decisions/` |
| Something another game wants | `packages/` |
| A patched engine part | `packages/` overlay, never a fork |

`ag where "<thing>"` answers this from the project itself.

## Organise by feature as it grows

| Size | Shape | People and agents |
|---|---|---|
| **Jam** | Three files | 1 |
| **Small game** | `game/<feature>/`, flat | 1 to 5 |
| **Medium** | Features grouped by area: `game/combat/parry/`. Each area has an `AGENTS.md` | 5 to 30 |
| **Large** | Areas become packages with their own version, tests and owner | 30 to 300 |
| **Live service, several games** | One repository: `games/*`, `packages/*`, `services/*` | Any |

Each step is a command (`ag refactor area combat`), and no step changes a feature's own files.

The same words at three sizes:

| | Maze game | Three-lane battle game | Online world |
|---|---|---|---|
| `game/` | `ember`, `lantern`, `wraith` | One folder per hero, plus `lanes`, `fog`, `shop` | Areas: `combat`, `crafting`, `guilds`, `mounts` |
| `places/` | `first_night` | One map, with bot routes | One folder per zone, each a package with an owner |
| `content/data/` | None | Items, experience curve | Items, creatures, drops, prices |
| `services/` | None | Matchmaking, ranks | Accounts, trade, mail, guilds, chat |
| `modules/` | None | None | One or two hot systems |

## The rules behind it

| Rule | Why | Checked by |
|---|---|---|
| **Delete test.** Removing a feature's folder and its line in `game.luau` leaves a game that builds | Proves features are separate | `ag doctor --delete-test`, nightly |
| **Features talk through named events and counters,** never by reaching into each other | Two agents can work side by side | Dependency check |
| **Arrows point one way:** feature → `shared` → kit → engine | No knots | Dependency check |
| **`shared/` needs two users** | It would become a drawer for everything | Lint |
| **Small files,** about 150 lines, one idea each | Fits in an agent's view, few conflicts | Lint |
| **One owner per folder** | Someone answers for it | `owners` in the manifest |
| **A name is said once.** Folder, file and ID match: `lantern/lantern.luau` declares `lantern` | Search finds it, renames are safe | Lint, `ag rename` |
| **Names say what the player sees:** `wraith`, not `enemy_type_2` | The next agent understands it | Review |
| **Server files never reach a player** | Secrets and rules stay secret | Build error |
| **Generated output stays in `out/`** | Nobody edits it by mistake | Git ignore, marker line |
| **One file per placed object** in shared maps | [People edit one map without conflicts](66-maps-levels-scenes.md) | Map format |
| **Every feature has a test that plays it** | "Done" can be checked | `ag stats` |

They are advice by default. A game can turn any of them into an error, or off.

## Names

| Kind | Form | Example |
|---|---|---|
| IDs, files, folders | `lower_snake_case` | `tidecaller_slam` |
| Things and places | Nouns | `lantern`, `saltmarch` |
| Actions | Verbs | `dodge`, `open_map` |
| Events | Who, verb, what | `keeper takes lantern` |
| Sounds and pictures | Thing, then moment | `wraith_hit`, `wraith_idle` |
| Variants | Thing, then difference | `wraith_ice` |
| Tests | A sentence that is true | `an afraid wraith never attacks` |

IDs never change once players have saves. `ag rename` writes `was = "old_name"` for you.

## Big files

Pictures, sound and models are far larger than code, and they cannot be merged.

| Trick | Detail |
|---|---|
| **Store the recipe when there is one** | [Shapes and textures from code](59-assets-from-code.md) stay small and can be compared |
| **Text beside binary** | A small `.toml` holds settings, so changes to those can be reviewed |
| **Content store by hash** | Git keeps a pointer. The file is fetched when needed, once per machine |
| **Lock before editing** what cannot be merged | `ag lock wraith.glb` |
| **Partial checkout** | An agent working on `shop` does not need 200 GB of zones |
| **Cooked results are shared** | Nobody cooks what a colleague already cooked |

## Working together

| Practice | Shape |
|---|---|
| **One slice, one branch, one feature folder** | Small reviews, and parallel agents that never meet |
| **Holes as tasks** | [`ag holes`](64-declare-the-game.md#2-holes-that-run) is the to-do list, kept in the code |
| **Contracts first** | A strong agent writes events, tests and holes. Others fill them in |
| **Always playable** | The main branch can be played at any time. A break is fixed or reverted within the hour |
| **Flags with an end date** | Unfinished work ships dark, and an old flag is reported |
| **Seasons as packages** | A winter event is added and removed as one folder |
| **Release branch, fixes forward** | Fixes land on main first, then go back |
| **Issues live where they happened** | A bug report carries place, tick, seed and inputs |

## Keeping a project friendly to agents

| Habit | Why |
|---|---|
| `CLAUDE.md` stays under a page | It is read every time |
| `ag brief` before starting, `ag brief --write` at the end | The next session knows what changed and what is missing |
| `AGENTS.md` in a feature only when it has traps | Loaded only when relevant |
| Decisions keep the rejected options | The next agent does not argue them again |
| Examples beat explanations | One good feature is the pattern for the rest |
| No dead code, no old copies | Agents copy what they find |

## From idea to organised project

1. `ag new mygame` or `ag new "<the idea in one sentence>"`.
2. The agent writes the idea down in `docs/idea/`, in half a page.
3. It builds the smallest playable slice in `game.luau`.
4. It splits out features as they grow, with a hole for every missing part.
5. It records hard choices in `docs/decisions/`.

`ag doctor` reports drift, misplaced files and missing tests as advice. It never blocks a build unless the game asks for that.

## Proof

| Check | Passes when |
|---|---|
| First minute | `ag new` followed by `ag run` plays, with three files on disk |
| Delete test | Every kit sample passes it for each feature |
| Strange agent | Given a project it has never seen, an agent finds the right file for ten changes using only `ag where` and `ag map` |
| Growing up | A sample moves from jam to large with commands only, and its replays still pass |
| Side by side | Five agents add five features at once with no merge conflict |
