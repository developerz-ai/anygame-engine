# 🧠 57. Smart loading

**The player never waits, and never knows why.** Everything loads as late as possible, but always just before it is needed. The rules of the lifecycle (states, handles, eviction) belong to [load, cache, unload](34-resource-lifecycle.md). This page is about being clever with them.

Planned design as of 2026-12. Linked facts were read on 2026-12-30. Facts from GDC talks marked *captions* come from automatic captions, so small numbers may be off.

## The four rules

| Rule | Meaning |
|---|---|
| **1. Something is always there** | A low version of everything stays in memory. Loading only makes it better |
| **2. Know what comes next** | Load for where the player will be, not where they are |
| **3. Everything has a deadline** | The queue is ordered by when it is needed, not by when it was asked for |
| **4. Do not load it at all** | Generate it, share it, fold it to a few bytes, or leave it out |

## 1. Something is always there

| Shipped example | What stays resident |
|---|---|
| [Ghost of Tsushima](https://www.youtube.com/watch?v=Ur53sJdS8rQ) (*captions*) | The low mips of every texture in the game, in one file read at start |
| [Marvel's Spider-Man](https://www.youtube.com/watch?v=KDhKyIZd3O8) (*captions*) | One low-detail copy of the whole city: about 110 MB of models and 85 MB of textures |
| [Nanite](https://advances.realtimerendering.com/s2021/Karis_Nanite_SIGGRAPH_Advances_2021_final.pdf) | The coarsest page of every mesh |

**Default:** the cooker builds a **floor pack**: the smallest mip, the lowest mesh, the collision and the name of everything a level can show. It loads first and is never evicted. For [ts23d assets](59-assets-from-code.md#what-it-costs-measured), the far version is about 3 % of the near one.

Consequences: no invisible objects, no grey boxes, no crash on a late file. The worst case is blurry for a moment.

## 2. Know what comes next

| Signal | Look-ahead | Used for |
|---|---|---|
| Speed and direction | Seconds | Tiles ahead. Spider-Man loads only the three in front |
| The road, corridor or rail | Many seconds | A route limits the choices |
| Doors, lifts, cutscene list | Exact | The next room, the next camera |
| Aim and gaze | Under a second | The high mips of what is being looked at |
| Quest and level script | Minutes | The boss, before the boss door |
| Matchmaking result | Before the match | [Destiny starts 15 s before a swap](https://www.youtube.com/watch?v=Iryq1WA3bzw) (*captions*) |
| Recorded bot runs | At cook time | The order files sit in the package |

**Do the arithmetic before designing a level.** Spider-Man's version: a tile is 128 m, the player moves at about 32 m/s, and three tiles load at once, so each has 1.33 s. At 20 MB a tile that is about 15 MB/s, before audio and missions.

```text
time per tile  = tile size / (top speed × tiles loading at once)
megabytes each = drive speed on the worst device × share for streaming × time per tile
```

`ag stream plan` does this for a declared top speed and device list, and fails when it cannot work. It is far cheaper to learn that from a formula than from a finished city.

**Prediction from player data:** it works in other fields, and no published game study with accuracy numbers was found. **Patents exist on predictive preloading, so get legal advice before building a learned version.** Rules and bot recordings come first.

## 3. Everything has a deadline

```text
request = { what, needed_at, quality, fallback }
queue   = earliest deadline first, then visible size
```

| Trick | Detail |
|---|---|
| **Cancel** | The player turned around. Drop the request |
| **Split big reads** | A voice line must not wait behind a mountain |
| **Quality falls before time does** | Over budget, ask for one mip less, everywhere, until it fits. Ghost of Tsushima does this with one global number |
| **Spend half early, half later** | Spider-Man loads 20 MB for shape at full speed and 20 MB of detail when the player slows |
| **Measure the real drive** | [Rift Apart on PC adapts to live bandwidth](https://blog.playstation.com/?p=382407) |
| **Nothing in the frame may wait for a load** | [Cyberpunk runs decompression at the lowest priority, and no frame job depends on it](https://media.gdcvault.com/gdc2024/Slides/GDC+slide+presentations/Tremblay_Charles_Anatomy_of_a.pdf) |
| **Teleport with a warning** | Every camera cut and fast travel announces itself early |

## 4. Do not load it at all

| Trick | Evidence |
|---|---|
| **Fold sleeping things** | Spider-Man keeps 600,000 far props as 40-byte records: 24 MB instead of 230 MB |
| **Load what is seen** | [Microsoft found the GPU often used under a third of loaded texture data](https://news.xbox.com/en-us/2020/07/14/a-closer-look-at-xbox-velocity-architecture/). Its feedback feature reports exactly what was touched |
| **Compute instead of store** | Spider-Man builds reflection maps at runtime rather than shipping 8 GB |
| **One copy** | [Helldivers 2 removed duplicates and went from about 154 GB to 23 GB](https://www.pcgamer.com/games/action/helldivers-2-cuts-its-install-size-from-154gb-to-23gb-in-a-beta-you-can-opt-into-now-defeating-liberty-hating-storage-reqs-with-no-functional-differences-between-versions/), and loads changed by seconds at most |
| **A seed instead of a file** | [Procedural everything](54-procedural-everything.md) |

## Lazy everything

**Lazy is not only for textures.** Anything with a cost can wait until someone needs it.

| Thing | Loaded when |
|---|---|
| Engine module | A level uses it |
| Script | Its first event |
| Menu screen | It opens, prefetched when its button gets focus |
| Language and voice pack | It is chosen |
| Interior | The door is close and in view |
| Far person | A player looks ([citizens](62-imagination-lab.md#2-citizens-as-functions)) |
| Quest | It becomes possible |
| High-end shaders | The device can use them |
| Server zone | Someone enters it |
| Old save data | It is touched, then migrated |

Three things are never lazy: input, the pause menu, and anything needed to save the game.

## First start

| Step | Goal | How |
|---|---|---|
| 1 | Something moves in under 1 s | A tiny boot pack: logo, font, input |
| 2 | Read the save **before** choosing what to load | Then load only that place |
| 3 | Start everything that can overlap | Boot is a job graph with no fixed order |
| 4 | Playable, not complete | Floor pack first, then detail while the player is already moving |
| 5 | Next time, faster | Keep a checked snapshot of the state after start. [Factorio's cache took one heavily modded start from 25 s to 4 s](https://www.factorio.com/blog/post/fff-326) |

**Play while it downloads.** The cooker sorts content into `start`, `next` and `later`, and each store gets it in its own form:

| Platform | Feature |
|---|---|
| Android | [Install-time, fast-follow and on-demand packs](https://developer.android.com/guide/playcore/asset-delivery) |
| Apple | [Background Assets](https://developer.apple.com/documentation/backgroundassets). On-Demand Resources is deprecated |
| Xbox | [A `launch` chunk starts the game, and the rest streams in](https://learn.microsoft.com/en-us/gaming/gdk/docs/features/common/packaging/overviews/streaming_install-intelligent_delivery) |
| Browser | [Compile while downloading](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/JavaScript_interface/instantiateStreaming_static), [split rarely used code](https://emscripten.org/docs/optimizing/Module-Splitting.html), [read parts of files](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests) |

**A single-player world must not need a server to load.** Offline is a promise here ([offline](49-single-player-offline.md)).

## No shader stutter

The most hated hitch on PC. Five layers, each catching what the last one missed:

| Layer | What it does |
|---|---|
| 1. **Few pipelines** | A small fixed set by design. [One outside study counted about 500 in Doom Eternal](https://simoncoenen.com/blog/programming/graphics/DoomEternalStudy) |
| 2. **Recorded list** | Bots play every level, and the cooker stores every pipeline used |
| 3. **Delivered ready** | [Windows can download shaders already compiled for the exact GPU](https://devblogs.microsoft.com/directx/advanced-shader-delivery-is-available-now-across-hardware), and consoles ship them |
| 4. **Compiled while loading** | From the list, on all cores, with real progress shown |
| 5. **A general shader as a stand-in** | [Dolphin's answer](https://www.pcgamer.com/the-dolphin-emulator-developers-spent-two-years-fixing-a-nearly-impossible-to-solve-stuttering-problem): slower for a moment, never frozen |

**Test with the driver's cache cleared,** or every test machine hides the problem. The check is simple: a scripted run reports zero pipelines missing from the list.

## Packages

| Choice | Default | Why |
|---|---|---|
| Read size | 256 KiB or less, each decodable alone | Fits [DirectStorage's Zstandard limit](https://github.com/microsoft/DirectStorage/blob/main/Docs/DeveloperGuidance.md) and every other backend |
| Codec | Zstandard, or LZ4 where decode speed wins | [About 1.5 and 3.9 GB/s per core in Zstandard's own test](https://github.com/facebook/zstd) |
| Textures | GPU format, arranged so the codec packs them well | No decode step at load |
| Meshes | [meshoptimizer](https://github.com/zeux/meshoptimizer), 3 to 6 GB/s | |
| Order | Grouped by level, then by recorded first use | Fewer seeks, better read-ahead |
| Pack size | [1 to 2 GB, contents table without scattered offsets](https://partner.steamgames.com/doc/sdk/uploading) | A small change stays a small patch |
| Duplicates | None by default | Copy only when a measurement on the worst drive says so |

**Order and patches pull against each other.** Re-sorting a pack makes loads faster and the next patch huge. So the order is fixed at release, and re-sorting waits for a major update.

## Memory

- One budget per tag and device class ([every device](56-every-device.md)).
- **Virtual memory first.** Ghost of Tsushima gave meshes virtual ranges and reclaimed them at once, with no moving around.
- Temporary render targets share the same memory within a frame.
- Eviction stays cost-aware LRU. Newer methods such as [S3-FIFO](https://s3fifo.com/) and [SIEVE](https://cachemon.github.io/SIEVE-website/) win on web traffic, and **SIEVE's own authors say it does not resist scans**. A fast drive across a map is a scan. Compare them on our own recorded routes before switching.

## Hide what cannot be removed

| Trick | Example |
|---|---|
| A move that takes time | Lift, squeeze, airlock, long door |
| A camera that looks away | [GTA V's character switch covers about 5 s](https://www.adriancourreges.com/blog/2015/11/02/gta-v-graphics-study-part-2/) |
| Limit top speed or view | Fog, winding streets |
| Respawn close by | Most data is still there |
| Something to play with | [The old loading-game patent expired in 2015](https://patents.google.com/patent/US5718632A/en) |

If loading is too fast to read the tips, [as two studios found](https://www.techradar.com/news/horizon-forbidden-west-loads-so-fast-on-ps5-the-developers-had-to-slow-it-down), show the tips somewhere else. Do not slow the game down.

## The usual culprit

**Long loads are often not the drive.** [Rockstar thanked and paid a player](https://www.pcgamer.com/rockstar-thanks-gta-online-player-who-fixed-poor-load-times-official-update-coming/) who found that GTA Online's load times came from code that could be improved. In Helldivers 2, [building the level took longer than reading it](https://www.tomshardware.com/video-games/pc-gaming/helldivers-2-install-size-slashed-from-154gb-to-just-23gb-85-percent-reduction-accomplished-by-de-duplicating-game-data-an-optimization-for-older-mechanical-hard-drives).

`ag profile --load` prints what each second was spent on: reading, unpacking, parsing, creating, waiting. Parsers must be linear, and a test doubles the input to prove it.

## Proof

| Check | Passes when |
|---|---|
| Floor pack | With all other loading blocked, every level is complete, blurry and playable |
| Route | Bots cross each map at top speed on the slowest supported drive, with no frame over budget |
| Cold start | First frame under 1 s and playable under 10 s on the minimum PC. Targets until measured |
| Cache cleared | The first run on a new driver has no hitch over 50 ms |
| Turn around | Reversing at top speed cancels at least 80 % of useless requests |
| Unseen | Under 10 % of loaded bytes were never used, per level |
| Patch size | Changing one texture produces a patch near the size of that texture |
| Slow drive | At a tenth of the bandwidth the game gets blurrier, never slower |
