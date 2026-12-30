# 🗺️ 66. Maps, levels and scenes

**Say what a place is for, draw it roughly, and let checks prove it can be played.** The same four words cover a puzzle room, a battle arena and a continent.

Planned design as of 2026-12. Linked facts were read on 2026-12-30. What makes a level *good* is in [game and level design](41-game-and-level-design.md). Making one from a seed is in [procedural everything](54-procedural-everything.md). Loading it is in [smart loading](57-smart-loading.md).

## Four words

| Word | Is | Examples |
|---|---|---|
| **Scene** | A reusable group of things, with holes for changes | A lamp, a car, a tavern, a menu |
| **Place** | A scene you can be in: it has edges, ways in and rules | A level, a room, an arena, a track, a zone |
| **World** | Places, and how they connect | A map screen, a city with interiors, a planet |
| **Layer** | A thin list of differences on top | Winter, "after the fire", hard mode, a mod |

**One idea for big and small.** Godot already uses [one concept for prefab and level](https://docs.godotengine.org/en/stable/getting_started/step_by_step/instancing.html), and it is a large part of why it is easy to learn. In the [vocabulary](64-declare-the-game.md), `level` is simply a place written as a drawing.

## Five ways to make a place

| Way | Best for | The author writes |
|---|---|---|
| **Drawing** | 2D, grids, first drafts of anything | Characters and a legend |
| **Rooms and links** | Dungeons, buildings, metroidvanias, whole games | A graph, then a part set fills it |
| **Relations** | 3D scenes, towns, decoration | `behind`, `on`, `facing`, `along`, `between` |
| **Generator with `must`** | Large or endless places | Seed, style, and what must be true |
| **Import** | Artists and existing tools | A file from [LDtk](https://ldtk.io/json/), [Tiled](https://doc.mapeditor.org/en/stable/reference/json-map-format/), Blender (glTF), [TrenchBroom](https://trenchbroom.github.io/manual/latest/), or a height picture |

They mix. A generated island holds a drawn village with an imported castle.

```lua
ag.place "sunken_mill" {
    parts = "damp_timber",
    rooms = [[
        entrance -> wheel_hall
        wheel_hall -> loft | cellar
        cellar -> flooded_way
    ]],
    holds = { loft = "lever", flooded_way = "miller" },
    locks = { flooded_way = "lever" },
    dress = {
        ag.put("lantern", "beside every door"),
        ag.put("crates", "along the longest wall of cellar", { about = 6 }),
        ag.see("wheel", "from entrance"),
    },
    must = { ag.finishable(), ag.no_dead_end(), ag.lasts "3 to 6 min" },
}
```

**Why not coordinates?** Language models place things badly by number and well by relation. Numbers still work everywhere, and a person can move anything afterwards.

## What engines learned the hard way

| Lesson | From | Our rule |
|---|---|---|
| One big map file locks out the team | [Unreal moved to one file per object](https://dev.epicgames.com/documentation/en-us/unreal-engine/one-file-per-actor-in-unreal-engine). [The Witness had 10,422 small text files](http://the-witness.net/news/2011/12/engine-tech-concurrent-world-editing/) | Large places: one small text block per thing |
| Text alone does not merge | [Unity's scenes are text and still need a merge tool](https://docs.unity.com/en-us/engine/6000.3/manual/get-started/project-configuration/version-control/smart-merge) | Stable IDs, sorted fields, defaults left out |
| IDs added later hurt | [Godot got lasting node IDs only in 4.6](https://docs.godotengine.org/en/stable/engine_details/file_formats/tscn.html) | IDs from version 1 |
| Waiting for a bake kills ideas | [Quake maps took 10 to 30 minutes](https://www.phatcode.net/res/224/files/html/ch70/70-02.html), and up to an hour for Quake 2 | **Every place is playable unbaked** |
| Rewriting everything for one change | [Minecraft split the actors out of its chunks](https://learn.microsoft.com/en-us/minecraft/creator/documents/actorstorage) | Save differences per thing |
| Too many ways to override | [USD has seven strengths](https://openusd.org/release/glossary.html) | Three: base, instance, layer. Last one wins, and `ag why` shows it |

**What you write is not what the game loads.** Many small readable files go in. A few packed cells come out, sized for [each device](56-every-device.md).

## Part sets: many places from few pieces

[Eight level designers and two artists built over 400 Skyrim interiors from seven kits](https://www.gamedeveloper.com/design/skyrim-s-modular-approach-to-level-design) in about two and a half years. Their rules, as checks:

| Rule | `ag parts test` tries |
|---|---|
| One door size in the whole game | Every pair of openings |
| Sizes are multiples of each other | A loop that must meet itself |
| The narrowest way fits two characters | Two bots passing |
| Parts can be used in ways nobody planned | Stacked, mirrored, end to end |
| Names people can read | `corner_inner`, not `c04b` |

(They call it a kit. We say *part set*, because a [kit](10-kits.md) is a genre here.) One can be written as [code that makes the shapes](59-assets-from-code.md), so a new size is a number.

## Sizes come before shapes

**Write the measures of the player first.** How high is a jump, how wide a door, how far a dash, how tall cover?

```toml
# places/metrics.toml: illustrative
[player]
step = "0.4 m"
jump = { up = "1.2 m", across = "4 m" }
door = { wide = "1.2 m", high = "2.2 m" }
cover = { low = "1.0 m", high = "1.8 m" }
```

Every place is checked against it. Change the jump, and each ledge that no longer works is listed.

## Rough first

| Stage | Look | Question |
|---|---|---|
| 1. **Drawing** | Characters | Does the idea work? |
| 2. **Blocks** | Plain shapes, with **colours that mean something**: climb, danger, cover, goal | Is it fun to move here? |
| 3. **Dressed** | Parts, light | Do people find the way? |
| 4. **Finished** | Everything | Does it still play the same? |

Shapes that carry meaning, and logging every missed jump, come from [a Naughty Dog designer's talk](https://www.davidshaver.net/DShaver_Invisible_Intuition_DirectorsCut.pptx). **Measure again after stage 4:** in Gears of War, [finished art had lowered walls and moved where people died](https://www.engadget.com/2014-08-11-gears-dev-hard-data-human-wisdom-both-vital-to-fine-tuning-gam.html).

## Checks that a machine can do

Models that write levels produce pretty ones that cannot be finished. In one study [the best model got 93 % of puzzle games to compile, and all levels solvable in only 20 %](https://arxiv.org/pdf/2506.06524). So every place passes through this before anyone sees it:

| Check | Reports |
|---|---|
| **Can it be finished?** In every order of keys | The room where a player gets stuck |
| **Can everything be reached?** | The item, and how far short the jump was |
| **Sizes** | Each door, step and gap that breaks the measures |
| **Is the way visible?** | Where a new player looks when they arrive |
| **How long?** | Time for slow, average and fast bots |
| **Fair?** For versus maps | Win rate per side, time to the middle, sight lines |
| **Cost** | Memory, draw time and sounds, by area |
| **Where do they fail?** | Map of deaths, wins and routes. **It reports, and never fixes alone** |

Answers name a tile, a room or a thing. A score alone teaches nobody.

A clear map beats a dense one: [Bungie fixed a level where players wandered in circles](https://www.wired.com/2007/08/ff-halo-2/) by adding drops that cannot be climbed back.

## Moving between places

| Link | Feels like | Use |
|---|---|---|
| `cut` | Fade, next level | Arcade, puzzle, chapters |
| `door` | Step into another space | Interiors larger than their outside |
| `stream` | Nothing | Open worlds |
| `server` | Short moment, new server | Online zones, matches |

All four are one word, `ag.link`, with the target, the arrival point and how early to start [loading](57-smart-loading.md). On a `server` link, [the server decides who may pass](https://create.roblox.com/docs/projects/teleport).

## What stays, and what comes back

Each thing in a place has one policy.

| Policy | After leaving and returning |
|---|---|
| `reset` | As new. Common enemies, pots |
| `keep` | As you left it. Your house, opened doors |
| `once` | Never again. The boss, the letter |
| `for "2 days"` | As left, then new. Shops, berries |

The default comes from the kind of thing. Anything thrown away on leaving must say so, because [silent loss when a place streams out](https://create.roblox.com/docs/workspace/streaming) is a hard bug to find.

**Old saves on new maps:** a save holds the place, its version and the changes by ID. Removing or renaming something needs a `was` line, or the build fails. A player who would wake up inside a wall is moved to the nearest free spot, and it is logged.

## Player-made places

| Rule | Why |
|---|---|
| **Data only by default.** Scripts only in the sandbox, with limits | Safety |
| **Must be finished by its author, or a bot, before sharing** | No impossible levels |
| **Works by sending a file** | No server needed |
| **Named versions** for engine and game | [Updates should not break a long save](https://partner.steamgames.com/doc/features/workshop/itemversioning) |
| **Report, hide, appeal, remove** are ready | Required by law in some regions |
| **The maker owns what they made**, by default | The game may choose otherwise, and must say so |

## Every kind of game

| Game | Place is | Drawn as |
|---|---|---|
| Puzzle, arcade | One screen | Drawing |
| Platformer | A strip or a web of rooms | Drawings and a graph |
| Fighting | A stage with edges | Relations |
| Shooter, MOBA | An arena with sides and lanes | Drawing, then blocks. Mirrored by one word |
| Racing | A line with width, bank and checkpoints | A graph of curves |
| Strategy, city, park | Ground with rules per square | Drawing or generator, several heights per square |
| Dungeon, roguelike | Rooms and locks | Graph with a generator |
| Open world | Regions with a purpose | Places inside places |
| Space | Bodies in orbits | Table and links |
| Visual novel, point and click | A backdrop with hot spots | Relations on a picture |
| Rhythm | Time is the place | [Timeline](67-cutscenes-and-video.md) |

## Proof

| Check | Passes when |
|---|---|
| Same word | One sample uses a scene inside a place inside a world, with one format |
| Merge | Two people move different things in one place, and the changes merge without help |
| Unbaked | Every sample place starts within a second of a change, with nothing baked |
| Finishable | CI plays every place in every sample, in every order of keys |
| Imports | Files from LDtk, Tiled and Blender open, change in their tool, and update without losing edits made here |
| Old save | Saves of each released version load after places have changed |
| Author's test | A small model adds a room to a dungeon it has never seen, and the checks pass within three tries |
