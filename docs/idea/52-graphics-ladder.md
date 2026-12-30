# 🪜 52. The graphics ladder: from one colour to photoreal

**Eleven rungs, one engine, one asset format. A game stands on the rung that suits it and never pays for the ones above.** Pixel art is not a low setting, and photoreal is not a goal every game should have.

Planned design as of 2026-12. Budgets are proposed targets until CI measures them. Named games mark a level of technique only.

## The rungs

| Rung | Looks like | Typical game | Adds over the rung below | Render preset |
|---|---|---|---|---|
| **0 Glyphs** | Letters, one colour | Text adventure, classic roguelike | Character grid | `ascii` |
| **1 One screen** | Flat tiles, tiny palette | Maze chase, block puzzle | Sprites, palettes, tile layer | `retro.8bit` |
| **2 Scrolling 2D** | Parallax, 16-bit colour | Platformer, shoot 'em up | Camera, parallax, raster effects, particles | `retro.16bit`, `pixel.hd` |
| **3 Lit 2D** | Painted or pixel art with real light | Modern indie 2D | Normal-mapped sprites, soft shadows, glow, grading | `render2d.lit` |
| **4 2.5D** | Depth without full 3D | Isometric RPG, 2D heroes in a 3D set | Per-pixel depth on sprites, tilt, depth of field | `iso2d`, `hd2d` |
| **5 Early 3D** | Low-poly, chunky texels | Retro shooter, retro horror | Meshes, vertex light, lightmaps, fog | `retro.psx`, `retro.lowpoly` |
| **6 Clean 3D** | Stylised or simple realistic | Phone 3D, cartoon adventure, stylised MMO | PBR or toon, Forward+, one good shadow, baked probes | `forward.mobile`, `toon` |
| **7 Full 3D** | Modern action game | Shooter, action, fighting | Clustered lights, cascades, GTAO, volumetrics, temporal upscaling | `clustered.desktop` |
| **8 Living world** | Huge, changing, crowded | Open world, big battles | Streaming, dynamic GI, time of day, weather, crowds, far views | `clustered.world` |
| **9 Photoreal** | The best current games | GTA 6 class | Ray-traced GI and reflections, micro-geometry, virtual shadows, strand hair | `rt.highend` |
| **10 Beyond** | Nothing shipped yet | What comes after | Path tracing everywhere, neural passes, every door opens | Research, see below |

**Look and world size are separate dials** ([any game](55-any-game-any-dimension.md)). A stylised MMO is rung 6 art on a rung 8 world. A photoreal chess game is rung 9 art on one table.

## Climbing without starting over

| Rule | Why |
|---|---|
| **Author once, at the top of your range** | Full PBR maps cook down. A flat texture never cooks up |
| **Gameplay names visual IDs, never meshes** | A second look can be added years later ([visual modes](44-visual-modes.md)) |
| **Every technique declares its fallback one rung down** | The same scene still reads on weak hardware |
| **Lighting intent is data** | "Warm, low, from the left" survives from a 2D tint to ray-traced GI |
| **Climb only when a player would notice** | Compare captures side by side. If nobody can pick the better one, stay |
| **Art direction beats technique** | A consistent rung 3 looks better than a confused rung 8 |

## What each rung switches on

The twelve techniques behind the look are explained in the [look stack](53-look-stack.md). `–` means not used by default, and any game can turn it on.

| Technique | 0 to 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Procedural noise | – | Clouds, water | Sway, dissolve | Same | Vertex wobble | Wind, detail | All surfaces | Terrain, weather | Plus micro-detail |
| Normal map | – | – | On sprites | On sprites | – | Yes | Yes, filtered | Yes | Plus displacement |
| Roughness map | – | – | Optional | Optional | – | Yes | Yes, anti-aliased | Yes | Layered |
| Ambient occlusion | Drawn in | Drawn in | Baked | Baked | Vertex or lightmap | Baked | Screen space plus baked | Same | Ray traced |
| Sky light | – | Gradient | Tint per scene | Tint | Skybox | HDRI probe | HDRI or physical sky | Physical sky, clouds | Same, ray traced |
| Soft shadows | – | Blob | 2D occluders | Blob or map | Blob | One map, filtered | Cascades, contact | Cached cascades | Virtual, ray traced |
| Planar reflection | – | Flipped sprites | Flipped layer | Flipped layer | Mirrored floor | Hero surface only | Screen space, then planar | Water | Ray traced |
| Subsurface | – | – | Tint | Tint | – | Wrap or ramp | Screen-space profile | Same | Per-pixel, transmission |
| Particles | A few | Hundreds | Thousands, lit | Same | Hundreds | Thousands | GPU, 100,000 | GPU, world events | GPU, simulated volumes |
| Volumetric light | – | Drawn shafts | Sprite shafts | Fog layers | Distance fog | Height fog | Froxel fog | Froxel fog, clouds | Same, ray-traced light |
| Motion blur | – | Smear frames | Smear frames | – | – | – | Per object, optional | Same | Same |
| Colour grade | Palette | Palette | LUT | LUT | Palette or LUT | LUT | LUT, per area | LUT, time of day | Same, HDR output |

## Frame budgets

GPU time per frame on the target device. **These are planning numbers, not results.** A game sets its own.

| Pass | Rung 3, phone, 60 fps | Rung 6, phone, 60 fps | Rung 7, mid PC, 60 fps | Rung 8, console class, 60 fps | Rung 9, console class, 30 fps |
|---|---|---|---|---|---|
| Geometry and visibility | 1.5 ms | 3.0 ms | 2.5 ms | 3.0 ms | 5.0 ms |
| Shadows | 0.5 ms | 1.5 ms | 2.0 ms | 2.0 ms | 3.0 ms |
| Lighting and GI | 1.5 ms | 2.5 ms | 3.0 ms | 3.0 ms | 9.0 ms |
| Reflections | – | 0.5 ms | 1.0 ms | 1.0 ms | 4.0 ms |
| Volumetrics and sky | – | 0.3 ms | 1.0 ms | 1.2 ms | 2.0 ms |
| Particles and transparency | 1.5 ms | 1.0 ms | 1.5 ms | 1.5 ms | 2.0 ms |
| Post, upscaling, UI | 1.0 ms | 1.2 ms | 2.0 ms | 2.3 ms | 4.0 ms |
| **Spent** | **6.0 ms** | **10.0 ms** | **13.0 ms** | **14.0 ms** | **29.0 ms** |
| **Kept free** | 10.6 ms | 6.6 ms | 3.6 ms | 2.6 ms | 4.3 ms |

Phones keep the most free on purpose: a phone that runs flat out gets hot and slows down within minutes ([every device](56-every-device.md)).

## Rung 9: what the best looks like today

GTA 6 is the public reference for a photoreal open world. Everything here comes from outside analysis by Digital Foundry ([PS5](https://www.youtube.com/watch?v=qsBU0bcpONA), [Xbox](https://www.youtube.com/watch?v=F3lxGD8HX2k), read from the videos' automatic captions). Rockstar has published nothing about its engine, and leaked material is off limits ([contributing](../../CONTRIBUTING.md)).

| Observed | Our module |
|---|---|
| Ray-traced global illumination and reflections on all four consoles, lower precision on Series S | `render.rt`, `render.gi` |
| Ray-traced shadows only on PS5 Pro | `render.shadows` |
| About 1440p internally, and **720p on Series S** | `render.scaling` |
| 30 fps target everywhere, with dips under stress | Frame budget |
| Strand hair on every character | `anim.hair` |
| Clouds with local weather, lights drawn to the horizon | `render.atmosphere`, `world.environment` |
| Traffic active far away | `sim.lod` |
| Hundreds of interiors, [thought to share kits with custom layouts](https://www.youtube.com/watch?v=AksworosRdM) | `pcg.city`, [modules from code](59-assets-from-code.md) |
| No sign of virtualised geometry, but very good detail switching | `render.lod` |

**The lesson for us:** rung 9 is light, density and consistency. It does not need every new technique at once, and even the most expensive game picks its battles.

## Rung 10: beyond

**Nothing technical is public about a GTA 7.** Take-Two's CEO [declined to discuss it](https://www.dexerto.com/gta/take-two-ceo-is-shutting-down-questions-about-gta-7-just-days-after-gta-6s-launch-3430074/) at the launch of 6. So this rung is our own guess at what "the next level" means, not a description of any game.

| Direction | What it would mean | What must exist first |
|---|---|---|
| **One light** | Every light, shadow and reflection from one path-traced system | Cheap denoising, small networks in shaders ([state](17-next-gen-techniques.md)) |
| **Every door opens** | Interiors generated when needed, and remembered once visited | [Seeds plus differences](54-procedural-everything.md) |
| **Every person is someone** | A life for anyone the player decides to follow | [Citizens as functions](62-imagination-lab.md#2-citizens-as-functions) |
| **The world remembers** | Paths, wear, damage and repair that last | [Shared fields](62-imagination-lab.md#6-one-field-every-sense), persistence |
| **Same world, any screen** | Phone to PC at different rungs, one session | [Every device](56-every-device.md) |

Most of these are simulation and memory problems, not pixel problems. **That is good news: they can be prototyped at rung 3.**

## Choosing a rung

| Question | Points to |
|---|---|
| What is the weakest device it must run on? | The highest rung it allows |
| How many assets can the team finish at that quality? | Often one or two rungs lower |
| Does the game need to be readable at speed? | Lower rungs read better |
| Is the look the reason to buy it? | Spend there and save everywhere else |
| No strong opinion? | **Rung 3 for 2D, rung 6 for 3D.** Both look good, run everywhere, and suit agent-made assets |

## Proof

| Check | Passes when |
|---|---|
| One scene, every rung | The same reference scene renders from rung 1 to rung 9 with no missing object |
| Pay for what you use | A rung 3 build contains no symbol from rungs 6 to 9 |
| Budgets | Each kit's scene holds its column on the reference device |
| Climb test | Moving a sample game up one rung changes its look package and no gameplay file |
| Side by side | `ag look compare 6 7` renders both, so a person can decide whether the climb is worth it |
