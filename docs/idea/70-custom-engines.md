# 🎢 70. Games that built their own engine

**Teams write an engine to protect one idea, then spend years on everything else.** RollerCoaster Tycoon, Teardown, Noita, Factorio, Animal Well: each has one part nobody else had, surrounded by windows, sound, saves, tools and ports. This page collects what they learned, so that a game with a strange idea can bring only that idea.

> **The promise: write only the part that makes your game unique.** Not that a general engine beats a special one at its own trick. It will not.

Facts were read on 2026-12-30 in interviews, talks and developer posts. Nothing here comes from decompiled or reverse-engineered work ([contributing](../../CONTRIBUTING.md)).

## RollerCoaster Tycoon and Transport Tycoon

Chris Sawyer wrote both almost alone: [an artist, a composer and a contractor for the Windows layer](https://transporttycoon.com/anniversary) did the rest. Transport Tycoon asked for a 386 and [4 MB of memory](https://www.tt-ms.de/presse/cnet_1996.pdf).

| What was done | Why it worked | For us |
|---|---|---|
| [99 % assembly](http://www.chrissawyergames.com/faq3.htm), by the author's own count | **All** object code was lean, not a few hot spots | Packed tables and batches for everything. No assembly |
| [A slow PC for testing, a fast one for writing](https://www.pcgamesn.com/rollercoaster-tycoon/code-chris-sawyer) | Every feature was judged on the weak machine | `ag dev` reports the [minimum device](56-every-device.md) all the time |
| [Simple guests, on purpose](https://www.pcgamesn.com/rollercoaster-tycoon/code-chris-sawyer). Perfect path finding is useless if the game stops | A lost guest became advice about the layout | A time budget for brains comes first, and `ag why` for players |
| [Several things on one map square, at different heights](https://www.tt-ms.de/presse/worldonline_1999-12-08.pdf) | Bridges, tunnels and tangled coasters | Tiles hold a list with heights, not one value |
| [Track from preset curves that always fit](https://www.tt-ms.de/presse/gamespy_2002-05-09.pdf) | Every ride is valid, and easy to read | `track.pieces` with typed ends, free curves as an option |
| [One speed for the whole train, then exaggerated](http://web.archive.org/web/2024/https://medium.com/atari-club/interview-with-rollercoaster-tycoons-creator-chris-sawyer-684a0efb0f13) | No physics solver, and it feels right | `physics.rail`, with a feel dial |
| [One byte per pixel, with a palette](https://transporttycoon.com/anniversary) | Players recolour rides at almost no cost | Indexed sprites with a palette row per thing |
| [Sprites baked from 3D models](http://www.chrissawyergames.com/feature3.htm), same camera and light for all | One consistent world | The [sprite baker](59-assets-from-code.md), with its rig stored as text |
| [Content moved out of the code](https://www.tt-ms.de/presse/arcadettack_2018-08-10.pdf), in the later Locomotion | Vehicles added without touching the program | `packages` from the first day |

**What came back to bite:** the assembly tied the games to one processor, and the later C++ version [took longer than the original](https://transporttycoon.com/anniversary). Saves compared file times, so [some players lost progress when summer time began](https://www.pcgamesn.com/rollercoaster-tycoon/code-chris-sawyer). Hash the content, never trust the clock.

### The same kind of game, in our words

```lua
ag.game "gravel_park" { kit = "builder", camera = "tilted, 4 turns", win = ag.reaches("rating", 800) }

ag.thing "visitor" {
    like  = "walker",
    needs = { fun = "0.2 /min", food = "0.1 /min", rest = "0.05 /min" },
    picks = "best offer nearby",              -- places say what they give, visitors stay simple
}
ag.thing "mine_train" { like = "rail_ride", offers = { fun = "by thrill" }, price = 4, seats = 12 }
ag.thing "soup_stall" { like = "stall", offers = { food = 0.6 }, price = 2 }

ag.rule { on = "ride breaks", run = ag.send("nearest mechanic", "ride") }
ag.tune "mine_train.price" { between = { 1, 9 }, so_that = ag.queue_time("under 6 min") }
```

Crowd movement, building with undo, tracks, money, saving, a yearly simulation by bots and the phone version come from the kit. Planned for [phase 2](../build/primitives-by-phase.md), like every `builder` game.

## Crowds, parks and cities

| Trick | Where | For us |
|---|---|---|
| **One field per goal, not one path per person.** Many guests, few goals | [Planet Coaster](https://www.gamedeveloper.com/audio/game-design-deep-dive-creating-believable-crowds-in-i-planet-coaster-i-), [Supreme Commander 2](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter23_Crowd_Pathfinding_and_Steering_Using_Flow_Field_Tiles.pdf) | `ai.nav.flow`, the default for crowds |
| **The dear path is the one that does not exist.** Label connected areas, compare two numbers first | [Dwarf Fortress](https://stackoverflow.blog/2021/07/28/700000-lines-of-code-20-years-and-one-developer-how-dwarf-fortress-is-built/), [Banished](https://shiningrocksoftware.com/2013-04-29-tech-stuff-3-pathfinding/) | `ai.nav.reachable`, asked before every search |
| **A family is one particle** with several bodies | Planet Coaster | `crowd.group` |
| **Patience.** The longer people push, the smaller they become | Planet Coaster | Default against gridlock |
| **Crowd sound from a density map.** The same cost for 100 or 10,000 | [Planet Coaster](http://web.archive.org/web/2020/https://blog.audiokinetic.com/planet-coaster-part-2-crowd-audio-the-crowd-soundbox-system/) | `audio.crowd` |
| **Every edit can be undone exactly** | Planet Coaster | Edits are commands. Test: do, undo, compare hashes |
| **Four nouns, one verb.** Resources, units, maps, global values, and rules that move whole amounts | [SimCity 2013](https://www.andrewwillmott.com/talks/inside-glassbox) | `sim.rules`, for economy and factory games |
| **Objects make offers** | [The Sims](https://qrg.northwestern.edu/papers/Files/Programming_Objects_in_The_Sims.pdf) | `gameplay.smartobjects` |
| **If the rules read it, the processor. If only eyes do, the GPU** | [Planet Coaster 2's water](https://www.gamedeveloper.com/programming/deep-dive-crafting-detailed-and-dynamic-water-in-planet-coaster-2) | [Processor, GPU or neither](68-cpu-and-gpu-friendly.md#processor-gpu-or-neither) |

A warning from the same games: SimCity's agents took the shortest way and [ignored traffic](https://www.videogamer.com/news/simcity-update-will-fix-sims-and-traffic-issues) at first. Put congestion into the field from the start.

## Small teams, strange ideas

| Game | The idea worth an engine | What the rest cost | Lesson |
|---|---|---|---|
| **Teardown** | [Each object is its own small voxel grid](https://softwareengineeringdaily.com/wp-content/uploads/2024/12/SED1772-Teardown.txt) | [Multiplayer added later: a three-month merge, then a year of weekly ones](https://blog.voxagon.se/2026/03/13/teardown-multiplayer.html) | Commands and fixed ticks from the first day |
| **Noita** | [Every pixel is simulated](https://80.lv/articles/noita-a-game-based-on-falling-sand-simulation/) | [Box2D, SDL, FMOD, Lua and others around it](https://www.gamedeveloper.com/game-platforms/road-to-the-igf-nolla-games-i-noita-i-) | **The realistic goal: we are the "around"** |
| **Tiny Glade** | Many small generators, each down to its own rendering | [Kept Bevy's data model, replaced the renderer](https://80.lv/articles/exclusive-tiny-glade-developers-discuss-bevy-proceduralism-publishers-cozy-games) | Parts must be separable. This is our best proof that it works |
| **Animal Well** | [Few pixels, so everything fits in one frame with less delay](https://softwareengineeringdaily.com/wp-content/uploads/2024/05/SED1694-Animal-Well.txt) | [A first, general engine: three years, thrown away](https://gamedeveloper.com/design/why-animal-well-s-home-brewed-engine-was-key-to-its-success) | Build blocks for real games, not for a catalogue |
| **Thumper** | [Bent geometry and reflections, little else](https://www.drool.ws/s/GDC2017_ThumperPostmortem-nk2s.pdf) | Planned one or two years, took over seven | The artist waited for the programmer. Live tuning matters |
| **The Witness** | [One text file per object](http://the-witness.net/news/2011/12/engine-tech-concurrent-world-editing/), so seven people share one world | | Our [map format](66-maps-levels-scenes.md) |
| **Vintage Story** | [The game itself is three mods](https://wiki.vintagestory.at/index.php/Modding:Understanding_the_VS_Engine) on the public interface | | No private interface for first-party parts |
| **Dwarf Fortress** | A whole world with history | [Class trees for items were a mistake, and height was added late](https://stackoverflow.blog/2021/07/28/700000-lines-of-code-20-years-and-one-developer-how-dwarf-fortress-is-built/) | Components, and coordinates with a level from the start |
| **Banished** | [One person, three years, engine included](https://shiningrocksoftware.com/about/) | [A freer camera in the next game meant ten times the objects](https://shiningrocksoftware.com/?p=3274) | A camera limit is a budget |

**A custom engine does not make a game small.** By their store pages, Animal Well asks for 35 MB and Teardown for 12 GB, both custom. The engine sets the floor, the content sets the total.

## Why teams write their own, and what we must offer

This table is a checklist for AnyGame. Each row fails the engine's purpose if we get it wrong.

| Reason | Seen at | What we must offer | Check |
|---|---|---|---|
| **The simulation is unique** | Teardown, Noita, Dwarf Fortress | [Bring your own core](05-extending.md#bring-your-own-core): the game owns storage and steps, we give jobs, memory, snapshots, drawing hooks | A voxel sample with no engine mesh, on public ports only |
| **The renderer is wrong for the look** | Tiny Glade, Animal Well, Thumper | Replace one pass, the graph, or all of it. No light or effect that was not asked for | With `render.*` removed, window, input, data and sound still run |
| **Control over the frame** | Animal Well | The loop is a policy: overlap for speed, or one after another for low delay | One line in the manifest, and the delay is shown |
| **Changing things is too slow** | Remedy, IO, Basso, Thekla | Reload everything in the running game. No bake that must be waited for | Time from save to screen, in CI |
| **Too much that nobody asked for** | Berry, Glaiel, Basso | Every module is optional, even camera and physics | Bytes added by each module |
| **A bug nobody can fix** | Basso, Berry | Readable source. Patch one module and still take updates | An overlay survives an upgrade |
| **The vendor may vanish** | [Helldivers 2](https://gamedeveloper.com/production/arrowhead-ceo-confirms-helldivers-2-was-built-on-a-dead-engine), Larian, [Guerrilla](https://thenextweb.com/news/decima-game-engine-guerrilla-games), Slay the Spire 2 | MIT, no account, an exit for each dependency | Yearly drill: one dependency is gone |
| **Mods hit a wall** | Vintage Story, Teardown | The game is built from the same parts as mods | First-party packages use public headers only |
| **My files are not supported** | Glaiel, Basso, Berry | Importers as small plugins | A new one in under 200 lines |
| **Consoles, web or VR come late and hurt** | [Balatro](https://localthunk.com/blog/balatro-timeline-3aarh), [CrossCode](https://www.radicalfishgames.com/?p=6581), Celeste, Hades | Blockers listed on day one | `ag check --on switch` in the first week |
| **Everything must save** | [Teardown](https://blog.voxagon.se/2020/11/18/teardown-quicksave.html) | A snapshot that includes script state | Save, load, run, compare hashes |
| **Hidden limits** | Teardown's map size, Transport Tycoon's vehicle count | Sizes in the manifest, a warning before a limit | `ag explain limits` |
| **It is fun to write one** | Basso, Gustafsson, Berry | Small modules a person can read in an evening | A "write your own" guide for each core module |

## Why large studios leave theirs

| Studio | Reason they gave |
|---|---|
| **[Halo Studios](https://news.xbox.com/en-us/2024/10/06/halo-studios-unreal-engine-interview/)** | A large part of the staff only kept the engine alive, and every new person had to learn it |
| **[CD Projekt](https://www.gamepressure.com/newsroom/cd-projekt-explained-its-decision-to-switch-from-redengine-to-ue5/z67609)** | Hard to share one engine between several games at once |
| **[Kenshi 2](https://www.gog.com/forum/kenshi/kenshikenshi_2_development_news)** | Fewer bugs and features to own |

[Others keep theirs](https://www.gamesradar.com/au/games/we-prefer-to-keep-ownership-over-it-divinity-007-first-light-and-control-devs-on-the-power-of-custom-game-engines/) for fast changes, deep rules and control. In 2024, custom engines were [13 % of Steam releases and 42 % of units sold](https://vginsights.com/assets/reports/The_Big_Game_Engines_Report_of_2025.pdf). That is a correlation, since large studios own engines and sell more.

**What we take from both sides:** shared upkeep and public knowledge, with a team's own parts still its own. Two sample games with very different modules must build from the same engine release, with no fork.

## A warning for ourselves

**Engines built for no game fail.** Animal Well's author, Remedy and Glaiel all say so. Every AnyGame block therefore needs a sample game that wanted it ([rules for every phase](../build/README.md#rules-for-every-phase)). A block no game uses is removed, however clever.

## Could not be confirmed

Save sizes, tick rate and sprite sorting in RollerCoaster Tycoon, the highest guest counts players reached, and FromSoftware's reasons for its own engine. Many numbers online come from reverse-engineered projects, so they are left out.
