# 🌱 54. Procedural everything

**Store the recipe and the player's changes. Generate the rest.** Any content can come from rules: terrain, textures, dungeons, cities, quests, creatures, sounds. A seed is tiny, repeatable and testable, and it lets a small team or one agent fill a large world.

**The hard part is not making a lot. It is making it good, and proving it works.** So every AnyGame generator ships with a check.

Planned design as of 2026-12. Linked facts were read on 2026-12-30 unless marked *excerpt* or *abstract*, which means only a summary was seen. Patent and licence notes are not legal advice.

## Rules for every generator

| Rule | Why |
|---|---|
| **Same seed, same version, same result** | Bugs, sharing, saves and multiplayer depend on it |
| **Each piece has its own seed**: `hash(world, system, id)` | One extra dice roll must not change everything after it |
| **Any piece can be made alone, in any order** | Streaming asks for chunk 900 before chunk 1 |
| **A generator declares what it reads from its neighbours** | The end of seams |
| **Say what must be true, and check it** | Reachable, winnable, inside budget, not rude |
| **Version is saved with the seed** | A better generator must not wreck old worlds |
| **People can pin, paint and override** | The generator fills around authored work and never over it |
| **Generation has a budget** | A tiny download that takes a minute to unpack is not small |

```text
seed ─► plan (graph) ─► layout ─► dressing ─► check ─► ready
             ▲             ▲          ▲          │
          authored      painted    variants      └─ fail: retry N times, then a known-good seed
```

## When to generate

| Time | Tool | Good for |
|---|---|---|
| **Author time** | [ts23d](59-assets-from-code.md), Blender, an agent | Modules, props, base textures. Reviewed by eye |
| **Cook time** | `ag cook` | Heavy erosion, light baking, thousands of tested levels |
| **Install or first start** | Native generator | Large textures and terrain that would bloat the download |
| **Runtime** | `pcg.*` in C++ | Endless worlds, runs, reactions to the player |

**Default: as early as possible.** Earlier means more time to check. Go to runtime only when content must be endless or react.

## Layers: how endless worlds stay seamless

The strongest idea found in this research is [LayerProcGen](https://runevision.github.io/LayerProcGen/md_LayerDependencies.html): **each layer declares which layers it needs, and how far around itself it must see.** The engine then builds what is needed, in order, with no seams and no guessing.

```toml
# content/worldgen/coast.toml: illustrative
[layers]
height   = { chunk_m = 256,  needs = [] }
rivers   = { chunk_m = 4096, needs = [{ layer = "height", pad_m = 512 }] }
villages = { chunk_m = 2048, needs = [{ layer = "rivers", pad_m = 200 }, { layer = "height", pad_m = 64 }] }
roads    = { chunk_m = 4096, needs = [{ layer = "villages", pad_m = 2048 }] }
trees    = { chunk_m = 64,   needs = [{ layer = "roads", pad_m = 8 }, { layer = "rivers", pad_m = 8 }] }
```

Large chunks plan, small chunks decorate. Because this is data, the engine can schedule it on all cores, cache it, draw its graph and check it. This is the proposed core of `pcg`.

## Noise

| Need | Use |
|---|---|
| Hills, clouds, wobble | Simplex or [improved Perlin](https://mrl.cs.nyu.edu/~perlin/paper445.pdf), several octaves |
| Natural mountains from noise alone | Feed the [slope back into each octave](https://iquilezles.org/articles/morenoise/) |
| Strange, organic shapes | [Noise that bends the input of more noise](https://iquilezles.org/articles/warp/) |
| Stone, cells, cracked mud, scales | [Distance to scattered points](https://cedric.cnam.fr/~cubaud/PROCEDURAL/worley.pdf) |
| Paths and caves that usually connect | [Ridged noise, as Factorio uses](https://factorio.com/blog/post/fff-390) |
| Smoke, magic, dust in motion | [Curl noise](https://www.cs.ubc.ca/~rbridson/docs/bridson-siggraph2007-curlnoise.pdf), which never bunches particles up |
| Dithering and sampling | [Blue noise, free textures](https://momentsingraphics.de/BlueNoise.html) |

| Trap | Fix |
|---|---|
| Visible banding from a weak hash | Integer hashes such as [`pcg3d`](https://www.jcgt.org/published/0009/03/02/paper.pdf). Never `fract(sin(x))` |
| Flat result at whole numbers | Gradient noise is zero there. Offset the input |
| Breaks far from the origin | A 32-bit float moves in steps of 6 cm at 1,000 km. Hash the integer cell, and do float maths only inside it |
| GPU and CPU disagree | [The WebGPU shading language allows loose accuracy](https://gpuweb.github.io/gpuweb/wgsl/). Gameplay reads one authority, and GPU noise is for looks |
| Different on another compiler | [Standard C++ distributions are not specified exactly](https://eel.is/c++draft/rand.dist.general). `rng` ships its own, and `pcg` may not use the others |

**Wrap, do not write:** [FastNoise2](https://github.com/Auburn/FastNoise2) (MIT, SIMD, node graph) for bulk work, [FastNoiseLite](https://github.com/Auburn/FastNoiseLite) (MIT) for one file and shaders. FastNoise2 needs RTTI, so it gets its own package. It does not promise equal bits across SIMD levels, so test that before sharing worlds between machines.

## Textures and materials

| Trick | Use |
|---|---|
| **[Hex tiling](https://jcgt.org/published/0011/03/05/paper-lowres.pdf)** | One small texture covers a mountain with no visible repeat. MIT code |
| **[Two-sample projection](https://iquilezles.org/articles/biplanar/)** | Texture cliffs with no UVs, cheaper than three samples |
| **Wear from geometry** | Edges chip, hollows gather dirt, water runs down. ts23d does this at author time |
| **Wear from play** | Footprints, burns, wetness written to a small map ([one field, every sense](62-imagination-lab.md#6-one-field-every-sense)) |
| **[Reaction-diffusion](https://www.karlsims.com/rd.html)** | Spots, stripes, coral |
| **Trim sheet plus colour** | Hundreds of assets, one material |

## Terrain

| Method | Endless? | Use for |
|---|---|---|
| **[Erosion filter](https://blog.runevision.com/2026/03/fast-and-gorgeous-erosion-filter.html)** (2026) | **Yes** | Gullies on any height function, each point alone, on the GPU. Looks, not physics. MPL licence, so port with care |
| **[Analytical erosion](https://diglib.eg.org/handle/10.1111/cgf15033)** (2024, *abstract*) | No | Realistic ranges for a finished map |
| **[Uplift and stream power](https://www.cs.purdue.edu/homes/bbenes/papers/Cordonier16CGF.pdf)** (*abstract*) | No | Paint where mountains rise, get river systems |
| **[Rivers first](https://www.cs.purdue.edu/homes/bbenes/papers/Genevaux13ToG.pdf)** (*abstract*) | By region | When rivers matter more than peaks |
| Real survey data | Fixed place | ts23d imports it with its licence recorded |

**Make fields, not biomes.** [Dwarf Fortress combines temperature, rain, drainage and height](http://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter41_Simulation_Principles_from_Dwarf_Fortress.pdf), and the biomes appear by themselves. [Simulated wind and rain](https://www.redblobgames.com/maps/mapgen4/) puts deserts behind mountains.

**Caves and editable ground** need voxels turned into meshes. Default: surface nets for smooth ground, [Transvoxel](https://transvoxel.org/) to join detail levels, dual contouring for sharp corners.

## Placement and plants

| Trick | Note |
|---|---|
| **[Painted density maps, placed on the GPU](https://www.guerrilla-games.com/read/gpu-based-procedural-placement-in-horizon-zero-dawn)** | Horizon Zero Dawn: over 100,000 objects at about 250 µs average. The same maps drive weather, sound and wildlife |
| **[Even random spacing](https://www.cs.ubc.ca/~rbridson/docs/bridson-siggraph07-poissondisk.pdf)** | Nature is neither a grid nor pure chance. Use pre-made tiles for endless worlds |
| **[Branches that compete for space](https://algorithmicbotany.org/papers/colonization.egwnp2007.pdf)** (*abstract*) | Believable trees from a few numbers |
| **[Grass blade by blade on the GPU](https://www.gdcvault.com/play/1027033/Advanced-Graphics-Summit-Procedural-Grass)** (*abstract*) | Ghost of Tsushima |
| **Clear first, plant second** | Paths, doors and sight lines reserve space before decoration |

## Dungeons and levels

**Decide the promise first, then choose the method.**

| Method | Promise | Variety | Good for |
|---|---|---|---|
| [Path first, rooms after](http://tinysubversions.com/spelunkyGen/) | A way through exists | Medium | Platform roguelikes |
| [Concept graph plus hand-made rooms](https://www.gamedeveloper.com/design/building-the-level-design-of-a-procedurally-generated-metroidvania-a-hybrid-approach-) | Pacing and quality | High | Action roguelikes. **Best default** |
| [Loops first](https://www.gamedeveloper.com/design/unexplored-s-secret-cyclic-dungeon-generation-) | Locks, keys and shortcuts make sense | High | Exploration, no dead ends |
| [Wave function collapse](https://github.com/mxgmn/WaveFunctionCollapse) | Pieces fit | High | Decoration, towns, tiles |
| [Rules plus a solver](https://adamsmith.as/papers/tciaig-asp4pcg.pdf) (*abstract*) | **Anything you can state** | Medium | Puzzles, strict rules. [clingo](https://github.com/potassco/clingo) is MIT |

Wave function collapse is popular and easy to misuse:

- It only looks right up close. [Give it fixed tiles, paths and large pieces](https://www.boristhebrave.com/2020/02/08/wave-function-collapse-tips-and-tricks/), or let another system draw the plan.
- It can reach a dead end. Save the state after the fixed parts, and restart from there.
- Chunk by chunk it depends on order. [Overlapping blocks in four passes](https://www.boristhebrave.com/2021/11/08/infinite-modifying-in-blocks/) fix that.

## Puzzles that always have a solution

| Strength | How |
|---|---|
| 1 Weakest | Make it, test it, throw bad ones away |
| 2 | Start from the solved state and work backwards |
| 3 | A solver in the loop. [Simon Tatham's Mines never needs a guess](https://www.chiark.greenend.org.uk/~sgtatham/puzzles/doc/mines.html) |
| 4 Strongest | State the rules and let a solver find levels, [including no unwanted shortcuts](https://grail.cs.washington.edu/wp-content/uploads/2015/08/smith2013qop.pdf) (*abstract*) |

**Every generated level is stored with the winning moves of a bot.** Checking it later is a quick replay. The log also gives par time, difficulty and hints ([levels that carry their proof](62-imagination-lab.md#10-levels-that-carry-their-own-proof)).

Locks and keys: place each key only where the player can already go without it, as [Archipelago's fill does](https://github.com/ArchipelagoMW/Archipelago/blob/main/Fill.py).

## Buildings, roads, cities

| Step | Method |
|---|---|
| Streets | [Paint a direction field and trace along it](https://www.sci.utah.edu/~chengu/street_sig08/street_project.htm) (*abstract*), so grids and old towns mix |
| Lots | Split blocks along the street side |
| Buildings | [Split rules: mass, then facade, then detail](https://peterwonka.net/Publications/pdfs/2006.SG.Mueller.ProceduralModelingOfBuildings.final.pdf) (*abstract*). ts23d's `facade` already speaks this grammar |
| Interiors | Rooms from a floor plan, made only when someone opens the door |
| Life | [Citizens as functions](62-imagination-lab.md#2-citizens-as-functions) |

Roof shapes often use a straight skeleton. **CGAL's version is GPL**, so it cannot go in this repo.

## Creatures and motion

- **Body-independent animation.** [Spore stores what a motion means and fits it to any body](https://www.cse.chalmers.se/edu/year/2011/course/TDA361/Advanced%20Computer%20Graphics/027-hecker%20copy.pdf). Tag a clip `grasp with the front limb`, not `rotate bone 12`.
- **A few poses plus physics.** [Overgrowth moves well from very few key frames](https://www.gdcvault.com/play/1020583/Animation-Bootcamp-An-Indie-Approach) (*abstract*).
- **Feet find the ground.** Step when a foot is too far from home. One rule covers spiders, mechs and stairs.
- **Variation costs nothing.** Scale, proportion, colour, gait speed and voice from one creature seed.

## Sound and music

| Source | Use |
|---|---|
| [ZzFX](https://github.com/KilledByAPixel/ZzFX), [jsfxr](https://github.com/chr15m/jsfxr) style | Arcade effects from a few numbers |
| Impact from size and material | A bell, a crate and a coin from one function. ts23d has this |
| Plucked string, FM | Whole instruments in a few lines. Their old patents [have](https://patents.google.com/patent/US4649783A/en) [expired](https://patents.google.com/patent/US4018121A/en) |
| Layers and rules | Music that follows the game ([audio](40-audio.md)) |
| [A modelled throat for creatures](https://www.gdcvault.com/play/1024067/The-Sound-of-No-Man) (*abstract*) | No Man's Sky |

## Stories, quests, names

| Approach | How |
|---|---|
| **[Event first, reason after](https://freeholdgames.com/papers/Generation_of_Mythic_Biographies_in_CavesofQud.pdf)** | Caves of Qud picks a dramatic event, then finds a cause in what already happened. Cheap, and it reads as history |
| **Simulate it** | Dwarf Fortress runs the centuries. Rich and expensive |
| **[Storylets](https://mkremins.github.io/publications/Storylets_SketchingAMap.pdf)** | Small scenes with conditions, picked by game state. **Best default** |
| **[Text grammars](https://github.com/galaxykate/tracery)** | Names, rumours, shop signs |

- **Generated text matters when it reflects what the player did.** Otherwise people stop reading.
- **Build sentences from data, per language.** Glued strings break in translation.
- **Filter every generated name, in every language.** Elite's generator [once made a planet called Arse](https://www.techradar.com/news/gaming/-the-tech-caught-up-to-our-ambition-david-braben-on-the-return-of-elite-1248142).

## Items, enemies and rules

| Trick | Shape |
|---|---|
| Parts with a budget | Barrel + grip + rune, and strong parts cost points |
| Shuffled bag | Luck without cruel streaks |
| Enemy = body + weapon + habit | 10 × 10 × 10 gives a thousand, and a player can read each part |
| Balance by bots | Reject any drop that wins too much |

## Worlds in space

Galaxy, star, planet, continent, chunk: each level seeds the next. [No Man's Sky counts 2⁶⁴ planets](https://blog.playstation.com/2014/08/26/no-mans-sky-a-whole-universe-to-explore/), because a planet nobody has visited is only a number. **Nobody plays 2⁶⁴ planets, though.** A hundred that differ in ways people notice is the better goal.

## Is it good? Measure it

[Kate Compton's warning](https://galaxykate0.tumblr.com/post/139774965871/so-you-want-to-build-a-generator): you can make ten thousand bowls of oatmeal, each unique, and nobody will care. What counts is difference a player notices.

| Check | How |
|---|---|
| **[Spread](https://www.pcgworkshop.com/archive/smith2010analyzing.pdf)** | Make 1,000, plot two traits such as pace and danger, and look for empty or crowded areas |
| **Best of each kind** | Keep the best result in each square of that plot ([MAP-Elites](https://arxiv.org/abs/1504.04909)) |
| **Contact sheet** | 64 results on one page for a person. Sameness shows at once |
| **Name test** | Can a player describe this one in a sentence? If not, it needs a landmark |
| **Bad seeds** | No failure in 10,000 seeds still allows about 3 in 10,000. **Always ship a runtime check and a fallback seed** |

## When the generator improves, old worlds must survive

| Policy | Meaning | Seen in |
|---|---|---|
| **Freeze** | Old worlds keep the old generator | |
| **Expand** | New rules only in new places | [No Man's Sky added new stars rather than change old planets](https://www.nomanssky.com/worlds-part-ii-update/) |
| **Blend** | Old and new mix at the border | [Minecraft 1.18](https://minecraft.wiki/w/Java_Edition_1.18) |

Saves hold generator ID, version, seed, settings hash and the player's changes. **Default: expand.** Old generator versions stay in the package for as long as a save can need them.

## Machine learning

Useful as an author's assistant, risky as part of a running game.

| Use | State at the end of 2026 |
|---|---|
| Text or image to 3D | Drafts. A [2026 survey](https://arxiv.org/abs/2604.23629) (*abstract*) still finds a gap to engine-ready meshes |
| Terrain | [Seeded, endless diffusion terrain exists](https://github.com/xandergos/terrain-diffusion). Needs a strong GPU |
| Levels from language models | Works with a solver behind it, not alone |
| Agents writing generators | **The best use today.** The output is code: readable, seeded, small |

A [2026 study of 858 attempts](https://arxiv.org/abs/2605.07342) (*abstract*) had models build game scenes. Direct code often ran and was structurally almost empty, while a structured middle format scored far better. That supports [declaring the game](64-declare-the-game.md).

**Rules:** bake and review the output, record its source, and never put a neural generator inside a deterministic world. Steam asks developers to [disclose AI content that players see](https://partner.steamgames.com/doc/gettingstarted/contentsurvey), with extra detail for content made live.

## Legal traps found

| Item | State | Action |
|---|---|---|
| **Enemies promoted and changed by fights with the player** ("nemesis" systems) | [Active US patent listed to 2036](https://patents.google.com/patent/US10926179B2/en), with two related ones | No first-party block. A game that wants one needs a lawyer |
| Sharing player-made animated creatures through a server | [Listed active to 2028](https://patents.google.com/patent/US7789758B2/en) | Review before building such a service |
| Simplex noise, marching cubes | US patents expired | Free to use |
| Hunyuan3D 2.1 | [Licence excludes the EU, UK and South Korea, including its output](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1/blob/main/LICENSE) | Do not recommend |
| Houdini Engine | [Free commercial licence covers only Unity and Unreal](https://www.sidefx.com/faq/houdini-engine-faq/) | Import baked files |
| Shader-sharing sites | Often non-commercial by default | Never paste without a clear licence |

## Modules

| Module | Holds |
|---|---|
| `rng` | Streams, hashes, own distributions, shuffled bags |
| `pcg.noise` | Noise graph, CPU and GPU |
| `pcg.layer` | Layer dependencies, padding, scheduling, cache |
| `pcg.grammar`, `pcg.wfc`, `pcg.solve` | Rules, tiles, constraint solving |
| `pcg.terrain`, `pcg.place`, `pcg.city`, `pcg.dungeon` | Ready generators |
| `pcg.story`, `pcg.text` | Storylets, grammars, name filters |
| `pcg.check` | Bots, spread plots, contact sheets, proofs |

## Agent recipe

1. Write three things that make an output good, and three that must never happen.
2. Build one by hand. It is the target.
3. Pick the simplest method whose promise covers the "never" list.
4. Make 64, look at them on one sheet, and fix the biggest sameness.
5. Add the check, then run 10,000 seeds headless.
6. Pin the version, and add the fallback seed.

## Proof

| Check | Passes when |
|---|---|
| Repeatable | The same seed gives identical bytes on every supported platform, for generators that claim it |
| Order-free | Chunks built in random order on many threads equal chunks built in sequence |
| No seams | Borders match across a 10 × 10 chunk area |
| Solvable | Every shipped level kind passes 10,000 seeds, each with a stored proof |
| Old saves | Worlds from every past generator version still load unchanged |
| Budget | Runtime generation stays inside its time slice on the weakest device |
