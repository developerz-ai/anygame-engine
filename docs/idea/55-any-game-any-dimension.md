# 🎛️ 55. Any game, any dimension

**A maze chase on one screen and a persistent online world are not two engines. They are different settings of the same seven dials.** Turning one dial must never force another: a pixel-art MMO, a photoreal chess game and a 3D world on a 2D plane are all normal.

Planned design as of 2026-12. Games named here are references for a technique or genre only, never something to recreate.

## The seven dials

| Dial | Settings | Owned by |
|---|---|---|
| **Time** | Turn · variable · fixed · deterministic · audio clock | [`loop.*`](04-kernel.md#time-and-simulation-models) |
| **Space** | Grid · 2D · 2D plus height · 3D · nested frames | `physics2d`, `physics3d`, `world.coords` |
| **View** | Fixed · side · top · tilted · isometric · chase · first person · map | `camera` |
| **Look** | Rung 0 (glyphs) to rung 10 | [Graphics ladder](52-graphics-ladder.md) |
| **World** | One screen · level · streamed · planet | [`world.*`](07-world.md) |
| **People** | One · couch · 2 to 16 · 100 · thousands | [`net.*`](09-online.md) |
| **Content** | Hand-made · templates · generated · player-made | `content`, [`pcg`](54-procedural-everything.md), `ugc` |

| Rule | Why |
|---|---|
| **Each dial is a manifest choice** | The unused settings are not linked |
| **Space and View are separate** | A 2D simulation can be drawn in 3D, and a 3D one from the side |
| **Except when turning the view is a move** | In perspective puzzles the camera decides what is solid, so the view is game state ([below](#when-the-camera-is-a-rule)) |
| **Pick the smallest setting that carries the idea** | A grid is easier to test, network and balance than free 3D |
| **Changing a dial later is a migration, not a rewrite** | Except Time. Choose it first, because determinism cannot be added late |

## Every shape of game

Start from the row nearest to the idea, then turn dials. "Phase" is the earliest [build phase](../build/primitives-by-phase.md) that supplies the parts. Look is a common choice, not a limit.

### Arcade, action and platform

| Shape | Time | Space, view | Look | World, people | Start from | Phase | The hard part |
|---|---|---|---|---|---|---|---|
| Single-screen maze chase | Fixed | Grid, top | 1 | Screen, 1 to 2 | `kit.platformer2d` modules | 1 | Enemies that feel different from tiny rules |
| Falling-block or match puzzle | Fixed or turn | Grid, fixed | 1 to 3 | Screen, 1 to 100 | `render2d`, `rng` | 1 | Fair randomness, input repeat, lock timing |
| Endless runner | Fixed | 2D or 3D lanes | 2 to 6 | Generated, 1 | `kit.platformer2d` | 1 | Chunks that are always survivable |
| Platformer, metroidvania | Fixed | 2D, side | 2 to 4 | Level, 1 to 4 | `kit.platformer2d` | 1 | Feel, forgiveness, map gating |
| Shoot 'em up, bullet hell | Deterministic | 2D, top or side | 2 to 4 | Level, 1 to 2 | `ecs`, `render2d.batch` | 2 | Tens of thousands of bullets that stay readable |
| Survivors-like horde | Fixed | 2D, top | 2 to 4 | Endless, 1 to 4 | `kit.topdown2d` | 3 | Crowd cost, build variety |
| Twin-stick, top-down action | Fixed | 2D, top | 2 to 6 | Level, 1 to 4 | `kit.topdown2d` | 3 | Aim on every device |
| Beat 'em up | Fixed | 2D plus height, side | 2 to 6 | Level, 1 to 4 | `kit.platformer2d` | 1 | Depth lanes that players can judge |
| Fighting | Deterministic | 2D plane, 2D or 3D art | 2 to 7 | Screen, 2 | `kit.fighting` | 2 | Rollback, frame data, latency |
| Physics puzzler | Deterministic | 2D or 3D | 2 to 7 | Level, 1 to 4 | `physics2d` | 2 | Same input, same result |
| Third-person action, soulslike | Fixed | 3D, chase | 6 to 9 | Level or streamed, 1 to 4 | `kit.thirdperson` | 3 | Camera, animation-driven hits |
| Stealth, immersive sim | Fixed | 3D | 6 to 9 | Level, 1 | `kit.fps`, `gameplay.stim` | 3 | Senses the player can predict |
| Horror | Fixed | Any | 2 to 9 | Level, 1 to 5 | `kit.thirdperson` | 3 | Darkness that is still readable |

### Shooters and vehicles

| Shape | Time | Space, view | Look | World, people | Start from | Phase | The hard part |
|---|---|---|---|---|---|---|---|
| Arena or story shooter | Fixed | 3D, first | 5 to 9 | Level, 1 to 16 | `kit.fps` | 3 | Input latency, encounter design |
| Tactical shooter | Fixed | 3D, first | 6 to 8 | Level, 10 | `kit.fps` | 3 | Fair hits ([details](48-tactical-shooters.md)) |
| Co-op horde | Fixed | 3D | 6 to 9 | Level, 2 to 4 | `kit.fps`, `ai.director` | 3 | Pacing, enemy count on the wire |
| Battle royale, large battle | Fixed | 3D | 6 to 8 | Streamed, 64 to 128 | `kit.fps`, `world.*` | 5 | Relevancy and bandwidth ([details](15-large-scale-combat.md)) |
| Arcade racing, kart | Fixed, sub-stepped | 3D, chase | 5 to 9 | Track or streamed, 1 to 16 | `kit.racing` | 5 | Speed streaming, contact under latency |
| Racing or vehicle simulation | Fixed, sub-stepped | 3D, cockpit | 7 to 9 | Track, 1 to 60 | `kit.racing` | 5 | Tyres, force feedback |
| Flight or space | Fixed | 3D, nested frames | 6 to 9 | Planet, 1 to 100 | `world.coords` | 5 | Precision, scale, speed |

### Strategy, simulation and building

| Shape | Time | Space, view | Look | World, people | Start from | Phase | The hard part |
|---|---|---|---|---|---|---|---|
| Card game | Turn | None, table | 2 to 7 | Screen, 1 to 2 | `kit.cardgame` | 4 | Rules engine, hidden information |
| Board game, turn tactics | Turn | Grid, isometric | 2 to 8 | Level, 1 to 8 | `kit.cardgame`, `kit.rpg` | 4 | Undo, preview of outcomes |
| Tower defence, auto-battler | Deterministic | Grid | 2 to 6 | Level, 1 to 8 | `kit.rts` | 2 | Balance by simulation |
| Real-time strategy | Deterministic | 2D plus height, tilted | 2 to 8 | Level, 1 to 8 | `kit.rts` | 2 | Pathing for hundreds, lockstep |
| MOBA | Fixed or deterministic | 2D plus height, tilted | 5 to 7 | Level, 10 | `kit.moba` | 4 | Ability interactions, fog |
| Grand strategy, 4X | Turn or fixed | Map graph | 2 to 7 | Planet map, 1 to 8 | `data`, `kit.builder` | 2 | Late-game cost, AI that uses the rules |
| City builder, colony | Deterministic | Grid plus height, tilted | 2 to 8 | Streamed, 1 to 4 | `kit.builder` | 2 | Agent count, cause and effect players can see |
| Factory | Deterministic | Grid, top or first | 2 to 7 | Endless, 1 to many | `kit.builder` | 2 | Sleeping what is idle |
| Farming, life sim | Fixed | 2D or 3D | 2 to 6 | Small, 1 to 4 | `kit.topdown2d` | 3 | Schedules, routine without chores |
| Voxel sandbox | Fixed | 3D grid | 5 to 8 | Endless, 1 to 100 | `kit.survival` | 5 | Meshing, edits, light |
| Survival crafting | Fixed | 3D | 6 to 8 | Streamed, 1 to 100 | `kit.survival` | 5 | Persistent player buildings |
| Falling sand, simulation toy | Fixed | Cells | 1 to 4 | Level, 1 | `sim.cellular` | 1 | Every pixel awake at once |

### Story, social, casual and worlds

| Shape | Time | Space, view | Look | World, people | Start from | Phase | The hard part |
|---|---|---|---|---|---|---|---|
| Visual novel | Variable | None | 0 to 4 | Screen, 1 | `kit.narrative` | 1 | Branching, backlog, translation |
| Point and click, walking story | Variable | 2D or 3D | 2 to 9 | Level, 1 | `kit.narrative` | 1 | Hints, pacing |
| Turn-based or party RPG | Turn or variable | Any | 2 to 9 | Streamed, 1 to 4 | `kit.rpg` | 4 | Quests that survive any order of play |
| Action RPG, looter | Fixed | 2D plus height, isometric | 2 to 9 | Generated, 1 to 8 | `kit.rpg` | 4 | Item maths, readable chaos |
| Roguelike | Turn or fixed | Grid or 2D | 0 to 6 | Generated, 1 | `kit.topdown2d`, `pcg` | 3 | Runs that are fair and different |
| Rhythm | Audio clock | Any | 1 to 7 | Screen, 1 to 4 | `loop.audio` | 1 | Latency calibration |
| Sports | Fixed | 3D, broadcast | 6 to 9 | Arena, 1 to 22 | `kit.thirdperson` | 3 | Animation contact, team AI |
| Party and couch | Fixed | Any | 2 to 7 | Screen, 2 to 8 | `kit.platformer2d` | 1 | Anyone can join in ten seconds |
| Idle, casual, live | Variable | None or grid | 1 to 6 | Screen, 1 | `kit.mobile-casual` | 4 | Offline progress, honest economy |
| Open-world action | Fixed | 3D | 7 to 9 | Streamed, 1 to 30 | `kit.openworld` | 5 | Streaming and life at once |
| MMORPG | Fixed | Any | 2 to 8 | Streamed, thousands | `kit.mmo` | 7 | Crowds, persistence, 20 years of content |
| VR | Fixed | 3D, first | 5 to 8 | Level, 1 to 8 | XR package | 6 | Frame rate as a comfort rule |
| Player-made games platform | Any | Any | Any | Many, many | `ugc`, `script.sandbox` | 4 | Safety, quotas, moderation |

No row fits? Combine two. If the combination needs a kernel change, that is a missing extension point and an engine bug ([rule 5](01-thesis.md#design-rules)).

## Dimension is three choices, not one

**Decide separately what the game computes in, what it draws in, and what the art is made in.** Shipped games use almost every combination, so a single "2D or 3D" switch cannot describe them.

| Shape | Computes in | Draws in | Art made in | Reference |
|---|---|---|---|---|
| Classic 2D | 2D | 2D | 2D | |
| Painted 2D with depth | 2D | 3D, layered planes | 2D | [Hollow Knight](https://unity.com/case-study/hollow-knight) |
| Isometric | 2D plus height | 2D, or 2D with depth | 2D or 3D | |
| Painted backdrop, 3D heroes | Navmesh | Both | Both | [Pillars of Eternity](https://eternity.obsidian.net/news/update--79-graphics-and-rendering-) |
| Pixel heroes in a 3D set | 2D plus height or 3D | 3D | Both | [Octopath Traveler](https://nintendoeverything.com/octopath-traveler-devs-on-character-origins-visual-style-initial-hd-rumble-plans-much-more/) |
| 3D art, 2D play | 2D plane | 3D | 3D | [Castlevania: Belmont's Curse](https://80.lv/articles/interview-castlevania-belmont-s-curse-built-its-2d-look-with-layers-of-3d-depth) |
| 3D made into sprites | 2D | 2D | 3D | [Dead Cells](https://www.gamedeveloper.com/production/art-design-deep-dive-using-a-3d-pipeline-for-2d-animation-in-i-dead-cells-i-) |
| 3D that looks drawn | 2D plane or 3D | 3D | 3D | [Guilty Gear Xrd](https://web.archive.org/web/2016id_/http://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf) |
| Leaning 3D that looks top-down | 2D plus height | 3D | 3D | [A Link Between Worlds](https://iwataasks.nintendo.com/interviews/3ds/a-link-between-worlds/0/3) |
| Full 3D | 3D | 3D | 3D | |

```toml
# anygame.toml: illustrative
[dimension]
simulation = "2d+height"      # grid | 2d | 2d+height | 3d
render     = "3d"             # 2d | 3d
projection = "dimetric-2:1"   # screen | dimetric-2:1 | orthographic | perspective
occlusion  = "depth-tilt"     # y-sort | topological | depth-tilt | depth-pixel
```

**Useful proof:** [Rayman Legends Retold keeps its original 2D framework for game logic, and draws with a separate 3D engine](https://news.ubisoft.com/en-us/article/7vduOCJ5HcTPgo0nEzRBeF/rayman-legends-retold-and-snowdrop-where-technology-meets-creativity).

## 2.5D: who is in front?

Most 2.5D bugs are one bug: the wrong thing is drawn on top.

| Method | Use when | Breaks when |
|---|---|---|
| **Sort by foot position** | Everything is about one tile big | A large object has neighbours on both sides |
| **[Pairwise test, then topological sort](https://shaunlebron.github.io/IsometricBlocks)** | Mixed sizes, soft painted edges | Three objects each behind the next. Split one |
| **[Tilt sprites into the depth buffer](https://gamemaker.io/en/blog/z-tilting-shader-based-2-dot-5d-depth-sorting)** | Many objects, hard edges, three-quarter view | Effects tilt too and poke through floors. Exclude them |
| **[Depth per pixel](https://webglfundamentals.org/webgl/lessons/webgl-qna-depth-sprites.html)** | Baked or pre-rendered art with real depth | A hand vanishes into a car. [One studio had the data and rejected it for this reason](https://andrewrussell.net/2016/06/how-2-5d-sorting-works-in-river-city-ransom-underground/) |

**Default:** foot sort for single-tile games, depth tilt for hard-edged art, topological for painted art. All four sit behind `render2d.order`.

## 2.5D: how each family works

| Family | Core trick | Watch out for |
|---|---|---|
| **Isometric** | [A 2:1 pixel step, really dimetric](https://en.wikipedia.org/wiki/Isometric_video_game_graphics). Mouse picking runs the projection backwards | Sorting, above |
| **Painted backdrop** | [Render the scene to colour, depth, normal and albedo, then light 3D characters against it](https://eternity.obsidian.net/news/update--79-graphics-and-rendering-) | Characters look pasted on. Sample ambient light and shadow from the painting |
| **Pixel heroes in 3D** | Upright sprites, real lights, depth of field | [Sprites seem to float when the camera turns](https://80.lv/articles/interview-how-final-fantasy-resonance-turns-hd-2d-pixel-art-into-a-cinematic-experience/). Adjust facing by camera angle, and use a separate simple shape for the shadow |
| **3D set, 2D play** | A 2D solver, or 3D bodies [locked to a plane](https://raw.githubusercontent.com/jrouwe/JoltPhysics/master/Jolt/Physics/Body/AllowedDOFs.h) | The play layer must stay readable. A very narrow lens keeps it flat |
| **3D into sprites** | Render small with no smoothing, and export a normal map per frame | Flickering pixels. Bake through the [sprite baker](59-assets-from-code.md#one-recipe-every-rung), then clean by hand |
| **3D that looks drawn** | Hand-set normals, stepped light, no in-between frames, stretched bones | The importer must keep custom vertex data and per-bone scale |
| **Rotating floor** | [One flat map whose transform changes on every line](https://www.coranac.com/tonc/text/mode7ex.htm) | One plane only. Today, a textured quad does the same |
| **Classic road racer** | [Segments projected as strips, curve added up line by line](http://www.extentofthejam.com/pseudo/) | Jitter at segment edges |
| **Grid raycaster** | [One ray per screen column](https://lodev.org/cgtutor/raycasting.html) | One wall height, no slopes |
| **Sectors and portals** | [Draw a floor plan, give each area a floor and ceiling height](https://fabiensanglard.net/duke3d/build_engine_internals.php) | No room above a room. Its real value today is fast authoring |
| **Voxel landscape** | [Height and colour maps drawn in columns](https://github.com/s-macke/VoxelSpace) | No caves or bridges |
| **Stacked slices** | [Draw thin slices with a small offset](https://ianw3214.github.io/blog/2019/10/31/sprite-stacking) | Gaps when large, and every slice is overdraw |

Raycast, sector and voxel games need their own world data and collision, so they are **world modules plus a render preset**, not a filter over a normal 3D scene.

### When the camera is a rule
In [Fez, collision follows what the player can see](http://theinstructionlimit.com/category/fez): the first solid cell along the view counts, however deep it is. Then the view axis is **simulation state**. It is saved, replayed and sent over the network, and it cannot be a personal display setting.

## Mixing 2D and 3D in one frame

```text
1 solid 3D, writes depth
2 hard-edged sprites, write depth       (pixel art mixes with 3D almost for free)
3 soft sprites and particles, test depth, sorted back to front
4 screen-space 2D and UI
```

| Problem | Answer |
|---|---|
| Painted sprites with soft edges | [Draw twice: solid pixels in step 2, soft edges in step 3](http://casual-effects.blogspot.com/2014/03/weighted-blended-order-independent.html) |
| Sprites and models lit differently | [One shared light map that everything samples](https://unity.com/blog/vespertales-flood-fill-light) |
| Sprite shadows turn edge-on | A shadow shape per sprite: upright quad, capsule or blob |
| 3D objects that must stack like sprites | An explicit mode. It gives up depth effects, so say so |

## 2D craft that players feel

| Trick | Detail |
|---|---|
| **Whole-pixel movement** | [Positions are integers, and the fraction is saved for later](https://maddymakesgames.com/articles/celeste_and_towerfall_physics) |
| **Smooth camera, crisp pixels** | Snap the camera to a pixel, then shift the finished image by the leftover. Each parallax layer needs its own leftover |
| **Any-size scaling** | [Sharp inside a pixel, blended only at its edge](https://colececil.io/blog/2017/scaling-pixel-art-without-destroying-it/) |
| **No halos** | [Premultiplied alpha](https://developer.nvidia.com/content/alpha-blending-pre-or-not-pre) |
| **No bleeding** | Pad atlas entries, at least a compression block wide |
| **Overdraw is the cost** | [Factorio's lesson: memory reads and overdraw, not sprite count](https://factorio.com/blog/post/fff-281) |
| **Falling sand on all cores** | [Noita updates 64×64 chunks in four checkerboard passes, with no locks](https://80.lv/articles/noita-a-game-based-on-falling-sand-simulation/) |

## Lessons from the smallest games

- **Personality can be one line.** In Pac-Man, [each ghost aims at a different point](https://openers.jp/en/design/design_features/4CoXi), and that alone makes four characters. `ai.target` is a block.
- **Pressure needs relief.** Its ghosts [attack in waves and then retreat](https://ritsumei.repo.nii.ac.jp/record/13380/files/rcgs_2_Miyake.pdf). That is an [AI director](36-npcs-and-ai.md), long before the name.
- **A bug can be a feature.** Galaga's bonus stage [came from enemies that flew past without shooting](https://web.archive.org/web/2022id_/https://galaga.com/en/special/int_vol1.php).
- **Fair luck is a shuffled bag.** [Deal every piece once before repeating](https://tetris.wiki/Random_Generator). `rng.bag` is a block.
- **Grid games need a swap test.** Two movers that trade tiles in one tick pass through each other unless checked.

## Scaling the same game up

What changes when a one-screen idea grows into a world. Each step is a module added, not an engine replaced.

| From | To | Add |
|---|---|---|
| One screen | Many levels | Resource lifecycle, saves |
| Levels | One continuous map | Streaming, partition, floating origin |
| One player | Friends | `net.replication` or `net.rollback` |
| Friends | A match service | Backend, matchmaking, fleet |
| Matches | A lasting world | Persistence, zones, `net.mmo` |
| 100 entities | 100,000 | Batched systems, simulation LOD |
| Hand-made | Endless | [Generators with proofs](54-procedural-everything.md) |
| One look | Several | [Look packages](44-visual-modes.md) |

## Proof

| Check | Passes when |
|---|---|
| Dials are independent | One sample changes Look, then View, then People, one manifest line each, and its simulation checksum stays the same where rules did not change |
| Three dimensions | One 2D simulation renders in 2D, 2.5D and 3D from the same replay |
| Order | A stress scene of 1,000 mixed-size objects has no wrongly ordered pair, against a brute-force reference |
| Mixed frame | Sprites, models, soft particles and UI share one scene with correct overlap |
| Row coverage | Every row in the shape tables names modules that exist, or a phase that delivers them |
