# ✨ 53. The look stack: twelve techniques behind a good image

**Surface, light, air, lens. Get them right in that order.** Great colour grading cannot save flat lighting, and great lighting cannot save a broken normal map. Every technique has a cheap version for a phone or a sprite, and a rich one for a high-end PC.

Planned design as of 2026-12. Linked facts were read on the linked page on 2026-12-30 unless marked *excerpt*. Which version belongs on which device is our proposal, not a claim by the source. Rungs come from the [graphics ladder](52-graphics-ladder.md).

| Layer | Techniques |
|---|---|
| **Surface** | 1 noise · 2 normal map · 3 roughness map · 4 ambient occlusion |
| **Light** | 5 sky light · 6 soft shadows · 7 planar reflection · 8 subsurface scattering |
| **Air** | 9 particles · 10 volumetric light |
| **Lens** | 11 motion blur · 12 colour grade |

## Surface

### 1. Procedural noise
Smooth randomness from a formula. It breaks up everything that looks tiled, still or new.

| | |
|---|---|
| Phone, 2D | Bake it to tiling textures at cook time |
| Desktop | 2D noise live, 3D noise from a small volume texture |
| High-end | Live 3D noise, warped by more noise |
| In 2D | Cloud drift, water, dissolve, palette cycling. Snap to the art's pixel grid |
| Breaks when | It shimmers far away. Bake with mips, or fade it by distance |
| Module | `pcg.noise`, `render.material` ([more on noise](54-procedural-everything.md#noise)) |

### 2. Normal map
Stores which way each texel faces, so a flat surface catches light like a carved one.

| | |
|---|---|
| Phone, 2D | One map, or a matcap |
| Desktop | Base plus detail map |
| High-end | Same, over real or displaced geometry |
| In 2D | [Dead Cells renders a small 3D model to sprites and exports a normal map with every frame](https://www.gamedeveloper.com/production/art-design-deep-dive-using-a-3d-pipeline-for-2d-animation-in-i-dead-cells-i-) |
| Blend two maps with | [Reoriented normal mapping. Plain overlay flattens both](https://blog.selfshadow.com/publications/blending-in-detail/) |
| Module | `render.material`, `assets.bake` |

| Breaks when | Fix |
|---|---|
| Imported as colour (sRGB) | Always linear. The importer sets it by map role |
| Bumps look like dents | Green channel is flipped. [glTF uses +Y up](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html). Importer field `normal_y` |
| Blocky highlights | BC5 on desktop, [ASTC with the normal preset](https://github.com/ARM-software/astc-encoder/blob/main/Docs/Encoding.md) on mobile |
| A mirrored sprite is lit from the wrong side | Flip the matching channel with the sprite |

### 3. Roughness map
Decides how wide a highlight is. **It does more for realism than any other map**, because real surfaces differ in roughness more than in colour.

| | |
|---|---|
| Phone | Roughness mips cooked from the normal map |
| Desktop | Plus [geometric specular anti-aliasing, about 0.1 ms in the paper's tests](https://www.jcgt.org/published/0010/02/02/paper-lowres.pdf) |
| High-end | Layered: clear coat, wetness, wear |
| In 2D | Optional gloss mask, so wet stone and metal answer a torch |
| Module | `render.material`, `assets.cook` |

**The one failure to design out:** when a detailed normal map is shrunk, its bumps average away, and distant ground turns mirror-smooth and sparkles. The lost variation must be [moved into roughness for each mip](https://realtimerendering.com/advances/s2018/MaterialAdvancesInWWII-course_notes.pdf). The cooker does this by default, at no runtime cost.

### 4. Ambient occlusion
Darkens creases and contacts, where little sky light reaches.

| | |
|---|---|
| Phone, 2D | Baked map, vertex colour, or a blob under the feet |
| Handheld | Screen space at half resolution |
| Desktop | [XeGTAO, or a visibility-bitmask variant](https://github.com/GameTechDev/XeGTAO) |
| High-end | Ray traced, or nothing if ray-traced GI already covers it |
| Voxels | [Per-vertex, from three neighbours](https://0fps.net/2013/07/03/ambient-occlusion-for-minecraft-like-worlds/) |
| Module | `render.post`, `assets.bake` |

| Breaks when | Fix |
|---|---|
| It darkens sunlight | AO applies to **indirect light only** |
| Baked and screen AO stack | Take the darker one, do not multiply |
| Dark halos round thin objects | Bitmask variant |

## Light

### 5. Sky light (HDRI or simulated sky)
The sky lights the whole scene, not only the background.

| | |
|---|---|
| Phone, 2D | One small pre-filtered cube, or a two-colour gradient |
| Desktop | Local probes, plus a simulated sky |
| High-end | Simulated sky that updates the lighting live |
| Good news for phones | [Hillaire's sky model ran at about 1 ms on an iPhone 6s](https://diglib7.eg.org/bitstream/handle/10.1111/cgf14050/v39i4pp013-022.pdf), so time of day is not a desktop luxury |
| Module | `render.sky`, `render.gi.probes` |

**Take the sun out of the photo.** [Paint it out of the HDRI and add a real directional light](https://blog.selfshadow.com/publications/s2016-shading-course/unity/s2016_pbs_unity_hdri_notes.pdf). Otherwise the sun is counted twice, and its shadow can never move.

### 6. Soft shadows
Sharp where an object touches the ground, soft further away. The eye reads this as real.

| | |
|---|---|
| Phone | Blob, or one filtered map near the player |
| Desktop | Cascades, with [contact hardening](https://developer.download.nvidia.com/shaderlibrary/docs/shadow_PCSS.pdf) on the sun |
| High-end | [Virtual shadow maps with short traced rays](https://dev.epicgames.com/documentation/en-us/unreal-engine/virtual-shadow-maps-in-unreal-engine), or ray traced |
| In 2D | Occluder shapes, or [a rotated copy of the sprite](https://www.gamedeveloper.com/programming/graveyard-keeper-how-the-graphics-effects-are-made) |
| Breaks when | Few samples look noisy. Use blue noise with temporal filtering, or a fixed pattern in stylised games |
| Module | `render.shadows` |

### 7. Planar reflection
Draws the scene again, mirrored. The only cheap way to a perfect mirror, and expensive in busy scenes.

| | |
|---|---|
| Phone | A baked cube, or a short list of objects at quarter size |
| Desktop | Screen-space reflections and probes. One true planar surface for a hero shot |
| Cheaper option | [Pixel-projected reflections: 0.95 ms at 4K on a GTX 1070](https://www.advances.realtimerendering.com/s2017/PixelProjectedReflectionsAC_v_1.92_withNotes.pdf), for flat mirrors and on-screen content only |
| High-end | Ray traced |
| In 2D | Draw the sprites upside down below the waterline, with a small wave |
| Module | `render.reflection` |

**Lowering its resolution barely helps**, because [the cost is drawing objects, not pixels](https://dev.epicgames.com/documentation/en-us/unreal-engine/planar-reflections-in-unreal-engine). Cut the object list, distance and detail level instead.

### 8. Subsurface scattering
Light enters skin, wax, leaves or snow and comes out nearby. Without it, faces look like plastic.

| | |
|---|---|
| Phone | A colour ramp or wrap lighting |
| Desktop | [Two blur passes: 0.39 ms for a portrait at 1080p on PS4](https://www.activision.com/cdn/research/Separable_Subsurface_Scattering_Expanded_Technical_Report_NEW.pdf) |
| High-end | [Importance-sampled disk: 1.16 ms at 1080p on PS4](https://www.advances.realtimerendering.com/s2018/Efficient%20screen%20space%20subsurface%20scattering%20Siggraph%202018.pdf) |
| In 2D | A warm edge where light turns to shadow, a glow through leaves and ears |
| Breaks when | Skin turns to wax because the texture was blurred too. Blur light, not colour |
| Module | `render.sss` |

**Decide early.** It needs diffuse and specular light in separate buffers, so it changes what the lighting pass writes.

## Air

### 9. Particles
Dust, sparks, rain, smoke. The cheapest way to make a still scene feel alive.

| | |
|---|---|
| Phone, 2D | Small count, flipbooks, tight-cut shapes, 4 to 8 fps for pixel art |
| Desktop | GPU simulation, soft edges, [lighting cached per particle, as DOOM (2016) does](https://www.adriancourreges.com/blog/2016/09/09/doom-2016-graphics-study/) |
| High-end | Particles that fill the fog volume and cast shadows |
| Module | `vfx` |

| Breaks when | Fix |
|---|---|
| Overdraw melts the GPU | [Draw at low resolution, downsampling depth with max](https://developer.nvidia.com/gpugems/gpugems3/part-iv-image-effects/chapter-23-high-speed-screen-particles) |
| Upscaling smears them | They have no motion vectors. [Write a reactive mask](https://github.com/GPUOpen-Effects/FidelityFX-FSR2/blob/master/README.md) |
| Dead particles still draw | [Factorio cut its count by 15 % by removing fully transparent smoke](https://factorio.com/blog/post/fff-281) |

### 10. Volumetric light
Light you can see in the air: shafts, fog, beams.

| | |
|---|---|
| Phone | Height fog plus a few additive shaft meshes |
| Desktop | A coarse 3D grid in front of the camera, [1.1 ms on Xbox One in Assassin's Creed 4](https://www.advances.realtimerendering.com/s2014/wronski/bwronski_volumetric_fog_siggraph2014.pdf) |
| High-end | Finer grid, shadowed lights, volumetric clouds |
| In 2D | Stacked fog sprites, so tall objects stick out |
| Breaks when | A muzzle flash leaves a glowing trail. [Give short-lived lights no scattering](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine) |
| Module | `render.atmosphere` |

## Lens

### 11. Motion blur
Hides the gap between frames. It helps most at 30 fps and is a matter of taste above 60.

| | |
|---|---|
| Phone, competitive, VR | Off |
| Desktop | [Per-object blur along the strongest motion in each tile](https://casual-effects.com/research/McGuire2012Blur/McGuire12Blur.pdf), short length |
| In 2D | Drawn smear frames. Blur breaks a pixel grid |
| Breaks when | The camera cuts, and one frame smears across the screen |
| Always | [An off switch](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/117) |
| Module | `render.post` |

**One engine event, `camera.cut`,** resets motion blur, temporal anti-aliasing, fog history and exposure together.

### 12. Colour grade
The last artistic decision, and the cheapest: one table lookup per pixel changes the whole mood.

| | |
|---|---|
| Phone | A 16³ to 32³ table, merged into the tone-mapping pass |
| Desktop | 32³ with a log-style curve in front, blended between areas and times of day |
| In 2D | The strongest tool there is. [Graveyard Keeper blends about ten artist-made tables through the day](https://www.gamedeveloper.com/programming/graveyard-keeper-how-the-graphics-effects-are-made) |
| Pixel art | Read the table with no smoothing, or it invents colours outside the palette |
| Module | `render.post` |

**Grade before tone mapping.** A table applied after it [stops working on HDR displays](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-lookup-tables-for-color-grading-in-unreal-engine). Keep that kind for retro looks.

## The neighbours that make them work

| Piece | Default | Why |
|---|---|---|
| Tone mapping | [GT7's operator, published as MIT code](https://blog.selfshadow.com/publications/s2025-shading-course/pdi/supplemental/gt7_tone_mapping.cpp) | One operator for SDR and HDR displays |
| Colour-exact art, shops, flat shading | [Khronos PBR Neutral](https://github.com/KhronosGroup/ToneMapping/blob/main/PBR_Neutral/README.md) | Keeps the base colour. SDR only |
| Pixel art | None | The palette is the look |
| Bloom | Many small blurs of the HDR image, no threshold | Stable glow without flicker |
| Exposure | Automatic within limits set per area | Dark rooms stay dark |
| Final dither | [Noise before the 8-bit write](https://loopit.dk/rendering_inside.pdf) | No bands in skies and fog |

These are proposed defaults, each behind a render-graph node a game can replace.

## Frame order

The order matters more than any single pass. This follows [Unity HDRP's published order](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.4/manual/rendering-execution-order.html), checked against a [frame study of DOOM (2016)](https://www.adriancourreges.com/blog/2016/09/09/doom-2016-graphics-study/).

```text
 1 depth, normals, motion vectors      8 particles, transparents
 2 shadow maps                         9 temporal AA or upscaler
 3 AO, contact shadows, reflections   10 depth of field
 4 light the opaque scene             11 motion blur
 5 subsurface blur                    12 bloom
 6 sky                                13 grade + tone map
 7 fog volume                         14 UI ─► 15 final dither
```

| Needs | Must already exist |
|---|---|
| AO, soft particles, depth of field, fog | Depth |
| Fog lighting | Shadow maps |
| Temporal upscaling, motion blur | Motion vectors |
| Bloom | An anti-aliased image, or bright pixels flicker |
| UI | The tone-mapped image, so the HUD is never blurred or graded |

Everything up to step 8 runs at render resolution, and everything after step 9 at display resolution. On phones, step 1 usually has no separate depth pass ([why](56-every-device.md#rules-for-phone-graphics-chips)).

## Map rules the importer enforces

| Map | Channels | Colour space |
|---|---|---|
| Base colour | RGB, alpha = coverage | sRGB |
| Emissive | RGB | sRGB |
| Normal | XY, Z rebuilt | Linear |
| **ORM** | R = occlusion, G = roughness, B = metal | Linear |

These are [glTF's own rules](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html). Other tools pack differently, so the importer reads an explicit `packing` field and never guesses from a file name.

## Safety

| Rule | Source |
|---|---|
| No more than three flashes a second over a large part of the screen. Red counts sooner | [Xbox guideline 118](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/118) (archived page) |
| One "reduce effects" setting caps blur, shake, bloom flicker, screen flashes and grade pulses | Proposed default |
| The flash check runs on the **final** image in CI | Bloom and exposure change brightness after the effect was authored |

## How an agent uses this

```toml
# content/looks/night-harbour/look.toml: illustrative
surface = { noise = "salt-wear", normal = true, roughness = true, ao = "auto" }
light   = { sky = "moon-overcast", shadows = "soft", mirror = ["harbour_water"], skin = "auto" }
air     = { particles = ["drizzle", "moths"], fog = { height_m = 6, shafts = true } }
lens    = { motion_blur = "off", grade = "cold-teal" }
```

1. Start grey: no textures, one sun, one sky. Fix the light first.
2. Add surface maps, and check each one alone in the debug views.
3. Add air. Stop when it hides something the player needs.
4. Add the lens last, and compare with it off.
5. `ag look strip` renders the scene with each layer added in turn, so a person can see what each one buys.
6. `ag profile --budget`, on the weakest target.

## Proof

| Check | Passes when |
|---|---|
| Map roles | A normal or ORM map tagged as colour fails the cook with a fix |
| No distant sparkle | A slow camera move over reference gravel stays under a set flicker limit |
| Fallbacks | Every technique renders on every rung it claims, with no missing effect |
| Camera cut | The first frame after a cut has no blur or ghost |
| Flash | A test strobe is caught, and every sample game passes |
| Cost | Each technique reports its own GPU time on each reference device |
