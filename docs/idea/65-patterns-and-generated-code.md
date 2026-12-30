# 🧬 65. Patterns and generated code

**Write a fact once. Generate everything that follows from it.** Most code in a game repeats something already known: the save function repeats the fields, the menu repeats the options, the network code repeats the state. This page lists what the engine writes by itself, how, and which design patterns are already built, so that the author's agent writes only what is new.

Planned design as of 2026-12. Block names are targets.

## Who writes the code

| Order | Writer | Why it comes first |
|---|---|---|
| 1 | Nobody: a default covers it | No tokens, no bugs |
| 2 | **A generator**, from a declaration | Always the same, free to repeat, fixed in one place |
| 3 | A search, from a goal | Finds numbers no one can guess |
| 4 | A small model, from a hole | Cheap, checked by bots |
| 5 | A large model | For what is truly new |
| 6 | A person, whenever they like | It is their game |

**An agent must never write by hand what a generator can produce.** It costs more, differs each time, and goes stale.

## One fact, many outputs

| The author states | The engine generates |
|---|---|
| **A field** of a component | Storage, queries, save, load, migration, hash, diff, network encoding, script binding, editor-free inspection, docs |
| **An action** | Keys, touch button, gamepad, remap screen, icon, network message, server check, replay entry, bot move, tutorial hint |
| **An ability** | Aim preview, cooldown display, tooltip, server test, animation events, sound hooks, balance row |
| **An effect** | Apply, stack, remove, icon, timer, save, sync |
| **A state machine** | Transition table, reachability check, trace view, test for each edge |
| **A table row** | ID, type, search index, reference check, wiki page |
| **A text key** | Typed ID, translation row, length test, voice line slot |
| **A recipe or drop table** | Exact odds by calculation, simulated economy, shop price check |
| **A shader's inputs** | Bind layout, material fields, pipeline list, default values |
| **A map drawing** | Collision, navigation, zones, preview picture, reachability test |
| **A `service`** | Client call, server stub, versioned messages, fake for tests |
| **A setting** | Menu row, saved value, command-line flag, reset, help text |
| **An error** | Code, message, `fix:`, docs page |
| **A game** | Build files, icons in every size, store text draft, crash symbols, install packs |

Others already work this way. [Unreal's header tool](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-header-tool-for-unreal-engine) reads marked C++ and writes reflection code. [Unity's netcode](https://docs.unity3d.com/Packages/com.unity.netcode@1.9/manual/testing/source-generators.html) generates its network serialisers while compiling. [World of Warcraft's servers](https://gdcvault.com/play/1017733/contactUs) use machine-written message code. God of War's team [wrote its own data language](https://victorstepanov.github.io/gdc2019-the-future-of-scene-description-on-god-of-war) that emits C++. These four were read as search extracts on 2026-12-30, not studied in full.

## When it is generated

| Moment | Good for | Tool |
|---|---|---|
| **While compiling C++** | Lookup tables, IDs, layout checks | `constexpr`, `consteval`, concepts |
| **Just before compiling** | Reflection, bindings, serialisers | The [schema tool](../build/phase-0-04-reflection-schema.md) |
| **While cooking** | Rules, state machines, query plans, shader variants, maps | `ag cook` |
| **While packaging** | What each device needs, and nothing else | [Per-device builds](56-every-device.md) |
| **At first start** | Pipelines for this exact GPU | [Loading](57-smart-loading.md#no-shader-stutter) |
| **While playing** | Worlds from seeds, never code | [Procedural](54-procedural-everything.md) |

**C++26 reflection can replace part of the schema tool later.** GCC 16 has it [behind an experimental flag](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=120775). The other compilers must have it too before we depend on it. Only the generator changes then: annotations and outputs stay.

**No code is made at run time in a shipped game.** iPhone and consoles forbid it, and fixed code is easier to test.

## Tricks for the compiler from declarations to C++

This is where the declared game becomes fast ([declare the game](64-declare-the-game.md#fast-because-it-is-declared)).

| Trick | What it does |
|---|---|
| **Merge** | Ten rules that read the same thing become one pass |
| **Sort by data** | Rules run in the order their reads and writes require |
| **Turn questions around** | "Every frame, is anyone near?" becomes "tell me when someone is near" |
| **Fold constants** | Values nobody changes disappear into the code |
| **Drop** | A verb no rule uses is not in the build |
| **Specialise** | A common pair of verbs gets its own C++ |
| **Pack** | A state with six values uses three bits |
| **Tables, not branches** | State machines become a small lookup table |
| **Bake** | Paths, visibility, distances and odds are worked out while cooking |
| **Perfect hash** | Names become numbers with no collision, checked while cooking |
| **Batch** | One effect on a thousand things is one loop, and can use SIMD |
| **Two backends, one truth** | An interpreter for instant reload, C++ for release, and a test that both give the same replay |

## Rules for a generator

| Rule | Check |
|---|---|
| **Same input, same bytes** | Two runs on two machines match |
| **Never edit the output** | It says so in the first line, and lives in `out/`, or in a folder marked generated |
| **Regenerate in the build, and compare** | CI fails on a difference, and prints the command to run |
| **Point back to the source** | An error in generated code names the line the author wrote |
| **Readable** | A person can step through it in a debugger |
| **Owned on request** | `ag eject` turns it into normal source, for one thing at a time |
| **Extensible at known places** | Hooks before and after. Nobody patches the output |
| **Small** | Generators report the size they add. Templates that multiply are flagged |
| **Tested by example** | A tiny input, and the exact output we expect |
| **Pinned** | The generator's version is in the lock file |
| **No network** | Works offline. Nothing leaves the project |

**Generated or shared?** If the outputs differ only in numbers, write one function and a table. Generate only when the types or shapes differ. Too much generated code is slow to build and crowds the instruction cache.

## Generators an agent calls

```sh
ag new "a fishing game where the lake remembers"   # asks nothing, plays at once
ag generate ability undertow --like hook           # data, test, placeholder art
ag generate test undertow --from-replay last       # turns a play session into a test
ag generate table enemies --rows 12 --curve easy   # a first balance, ready to tune
ag port --to phone                                 # layout, touch, budgets, and what will not fit
ag why AG_REF_UNKNOWN                              # cause, and a fix that can be applied
```

| Trick | Meaning |
|---|---|
| **By example** | Point at one thing that works: "twelve more like this, each different in one way" |
| **From play to test** | A person plays once, and the recording becomes a regression test |
| **From bug to test** | A crash report already holds a seed and inputs. The test writes itself |
| **From picture to layout** | A rough sketch of a screen or map becomes text, for the agent to correct |
| **Fix, not advice** | Errors carry an edit that can be applied |
| **Rename everywhere** | `ag rename wraith shade` edits files, saves, translations and tests |
| **Upgrade by script** | A new engine version ships the edits it needs |
| **Break it on purpose** | Change a rule and see whether any test notices. If none does, write one |
| **Promote** | The third copy of the same function becomes a proposal for a block |

Each one shows its changes as a diff before writing, with `--yes` for agents.

## Patterns, already built

**An agent should pick a pattern by its problem, then call the block.** Writing the pattern again is the most common waste.

### Shaping the game
| Problem | Pattern | Block | The author writes |
|---|---|---|---|
| Undo, replay, bots and network from one input | Command | `command` | The action |
| Many things react to one event | Events, with a queue | `events` | `on = "..."` |
| Behaviour that changes with the situation | State machine, with a stack to return | `ai.fsm`, `gameplay.state` | Named states |
| Buffs, poison, equipment | Modifiers with a fixed order | `gameplay.effects` | An effect |
| A new kind of enemy with no new code | Prototype and data | `prefab` | `like = "..."` |
| Mix and match abilities | Components, not inheritance | `ecs` | A list |
| Things that happen in order over time | Timeline | `timeline` | Events at times |
| Choosing between many options | Scoring | `ai.utility` | Scores |
| Reaching a goal in several steps | Planner | `ai.planner` | Goals and actions |
| Sharing what a group knows | Blackboard | `ai.blackboard` | Named facts |
| Not everyone attacks at once | Tokens | `ai.director` | A number |
| Objects that tell visitors how to use them | Smart objects | `gameplay.smartobjects` | What it offers |
| Story pieces that fit the moment | Storylets | `narrative` | Conditions and text |
| Rules that players can change | Data layers over each other | `packages` | The difference |

### Keeping it fast
| Problem | Pattern | Block |
|---|---|---|
| Thousands of short-lived things | Pool | `mem.pool` |
| A pointer to something that died | Handle with a generation | `core.handle` |
| Recomputing what did not change | Dirty flag, change query | `ecs.changed` |
| Who is near me? | Grid, tree, sorted list | `spatial` |
| Reading while writing | Two copies, swapped | `ecs`, frame packet |
| The same data in a thousand things | Shared data | `assets` |
| Too much work for one frame | Slice it | `jobs.sliced` |
| Far things cost as much as near ones | Level of detail for everything | `sim.lod` |
| Most things do nothing | Sleep, and wake on an event | `ecs.sleep` |
| Structure changes in the middle of a loop | Record now, apply later | `ecs.commands` |

### Staying correct online
| Problem | Pattern | Block |
|---|---|---|
| The client cannot be trusted | Send intent, decide on the server | [`net`](35-client-server-models.md) |
| It must feel instant | Predict, then correct | `net.prediction` |
| The same request arrives twice | An ID for each request, handled once | `service`, `job` |
| Money or items must not be copied | Ledger with two sides | `economy` |
| Save and message must both happen | Outbox | `persist`, `jobs` |
| A trade across two servers | Steps, each with an undo | `jobs.workflow` |
| Too many players at once | Queue, limit, slow time | [`shard`](46-distributed-servers.md) |
| Old clients meet new servers | Versioned messages that only grow | `schema` |

### Keeping it changeable
| Problem | Pattern | Block |
|---|---|---|
| Swap a library | Port and adapter | [`registry`](05-extending.md) |
| Change one behaviour of a block | Wrap it, and call the rest | Interposition |
| Old and new side by side | Two providers, one switch | [Parallel versions](61-studio-tricks.md) |
| A new idea at low risk | Flag, with an end date | `flags` |

The [kernel](04-kernel.md) and modules own the details. [Mechanics](37-gameplay-mechanics.md), [NPCs](36-npcs-and-ai.md) and [distributed servers](46-distributed-servers.md) explain when each one is right.

## Patterns that hurt games

| Habit | Why it hurts | Instead |
|---|---|---|
| Deep class trees | A flying enemy that swims has no place | Components |
| A manager for everything | Hidden order, hard to test | Systems with declared reads and writes |
| Global objects | No second World, no replay | World resources |
| An event for every step | Nobody can follow the chain | Direct calls inside one system, events between features |
| A virtual call for each entity | Slow, and hides the data | One call per batch |
| Time as a float that grows | Drifts after hours | Ticks |
| Logic in the interface | Fails on a server, and in tests | The interface only reads and sends actions |
| Building the general version first | Solves a problem no game has | Two real uses, then a block |

## Proof

| Check | Passes when |
|---|---|
| Field test | Adding one field to a component changes one source line, and it is saved, synced, inspected and documented |
| Fresh and equal | A clean regenerate on two operating systems gives identical files |
| Both backends | Interpreter and compiled C++ give the same replay hash for every sample |
| Blame | An error inside generated code reports the author's file and line |
| Size | Each generator's bytes appear in `ag size` |
| Less to write | For each kit sample, `ag stats` reports lines written by the author against lines generated |
| Eject | An ejected part still builds after a regenerate |
