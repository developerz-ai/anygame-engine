# 🔥 68. Friendly to every core and every GPU

**The author describes the game. The engine decides which core, which queue and which arena.** Good use of the hardware is a default, not an achievement. This page shows one whole frame, where every byte lives, and the GPU half of the story.

Details live elsewhere: [threads and jobs](45-concurrency.md), [cache and SIMD](50-cpu-cache-simd-layout.md), [allocators](29-cpp-decisions.md#pick-an-allocation), [loading](57-smart-loading.md). Planned design as of 2026-12. Numbers are targets.

## One frame, everything at once

```text
             0 ms                                                          16.6 ms
Workers      [ input ][ simulate frame N, many jobs   ][ extract ][ next frame starts ...
Workers                [ animation ][ particles ][ culling jobs for N-1 ][ audio prep ]
Render       [ record commands for N-1, split over workers  ][ submit ]
GPU graphics     [ depth ][ shadows ][ main colour ][ transparent ][ post ][ present N-2 ]
GPU compute          [ light clusters ][ ambient occlusion ][ sky, fog ][ particles ]
GPU copy     [ textures and meshes arriving, never blocking the others          ]
Disk         [ reads, by deadline          ][ unpack on spare workers          ]
Sound thread [ mix ][ mix ][ mix ][ mix ]     its own clock, never waits for a frame
```

| Rule | Why |
|---|---|
| **Nothing waits for something it does not need** | Each lane has its own work |
| **No main thread for the game** | It only talks to the operating system |
| **The sound thread never locks, allocates or reads files** | A click is worse than a dropped frame |
| **Copies between lanes are small and planned** | One extract step, one upload step |
| **At most two frames in flight** | More hides stalls and adds delay |

## The whole memory map

**Memory belongs to a lifetime, not to an object.** Freeing is resetting an arena, on both sides.

| Lifetime | Processor side | GPU side | Freed |
|---|---|---|---|
| A few lines | `ArenaScope` | | When the scope ends |
| One job | Worker arena | | When the job ends |
| One frame | Frame arena, two of them | Upload ring, transient targets that share memory | When the GPU is done with that frame |
| A bullet, a spark | Pool | Slot in one big buffer | Slot returned |
| Entities | 16 KB chunks | A mirror of the columns the GPU reads | Chunk returned |
| A place | Tagged heap | Pages of a large heap | Whole tag, when leaving |
| A match | World arena | | When the World ends |
| The game | Start-up arena | Pipelines, fonts, fallback textures | At exit |

- **Large ranges are reserved once and filled as needed,** so addresses stay stable and nothing moves.
- **Many small resources share few large GPU allocations.** Asking the driver for memory during play is an error in development builds.
- **Every byte has a tag.** `ag profile --memory` prints one tree for both sides, against the [device's budget](56-every-device.md).
- **On phones and many consoles both sides share one memory.** The upload step then becomes a write in place, with no copy.

## Friendly to the GPU

| Rule | Because |
|---|---|
| **Same layout on both sides.** A component column is uploaded as it is | No conversion, no second format |
| **Send only chunks that changed** | [Change tracking](04-kernel.md) already knows them |
| **Group by pipeline, then material, then mesh** | Changing state is the slow part |
| **Never read back in the same frame** | It stops both sides. Ask, and read the answer two or three frames later |
| **Let compute run beside graphics** | Depth and shadows leave most of the shader units idle |
| **Avoid tiny triangles and thin slivers** | They waste shading in groups of four pixels |
| **Do not touch memory twice** | Bandwidth is the limit on phones and integrated chips |
| **Stay inside the tile on phones** | [Rules for phone graphics chips](56-every-device.md#rules-for-phone-graphics-chips) |
| **Halves instead of floats** where precision allows | Less bandwidth, more at once |
| **Cull before you shade, and shade once** | Hidden pixels cost the same as visible ones |
| **All pipelines known before play** | [No shader stutter](57-smart-loading.md#no-shader-stutter) |

The [render graph](06-rendering.md#foundation) applies most of them itself: it knows every pass, so it orders them, shares memory between targets, places barriers and moves independent passes to the compute queue.

## Processor, GPU, or neither?

| Work | Best place | Because |
|---|---|---|
| Rules, scores, anything the server decides | Processor | Must be exact, small and testable |
| Brains, paths, story | Processor, spread over frames | Many branches |
| Movement of up to about 100,000 simple things | Processor with SIMD | No round trip |
| Millions of particles, grass, cloth for show | GPU | Wide, and nobody needs the answer back |
| Culling | GPU in 3D, processor in 2D | It feeds the drawing directly |
| Skinning | GPU | Used by several passes |
| Unpacking textures | GPU when it is free, else spare workers | Frames come first |
| Falling sand and fluids that matter to the rules | Processor workers | [They must be exact, and be read at once](55-any-game-any-dimension.md) |
| Small networks for the picture | GPU or neural chip | Never for rules |
| **Something nobody would miss** | Nowhere | [Remove it first](58-optimization-playbook.md) |

**A simple test:** does the game need the answer this frame? Then the processor. Is it only for the eyes? Then the GPU.

## Async without tears

| The author writes | What happens |
|---|---|
| `ag.after("2 s", action)` | A record in the World's own clock. It is saved, replayed and rolled back like any other data |
| `local map = ag.load "saltmarch"` | Returns at once. The stand-in is used until it is ready |
| A slow search | Runs in slices, and the last answer stays valid |
| A call to a `service` | Answer arrives as an event, with a timeout already set |
| Ten rules that touch different things | Run at the same time, with no word about threads |

**No thread, lock, atomic or barrier appears in any game file.** Only authors of C++ blocks meet them, and there the [job API](45-concurrency.md#which-tool-do-i-use) covers almost everything. A wrong declaration of what a system reads or writes is caught in development, by checking every access.

**No function ever sleeps halfway.** A paused function lives on a script stack that cannot be saved, sent or rolled back safely. So waiting is always data: an `after`, a timeline or a state.

Two dangers, handled by the engine:

| Danger | Answer |
|---|---|
| A delayed action arrives in a world that has moved on | It belongs to a thing, an effect or a state. When the owner goes, so does the action |
| Parallel work gives a different result each time | Results merge by a stable key. [Deterministic worlds](08-simulation.md) prove it with hashes |

## From one core to a hundred

| Machine | What changes |
|---|---|
| Old phone, browser without threads | Same jobs, run one after another |
| Four cores | Simulation and rendering overlap |
| Eight, mixed fast and slow | Frame work on fast cores, loading on slow ones |
| Sixteen and more | More overlap. **If memory is the limit, extra workers sleep** |
| Server with many matches | One match per core or less, no shared state |

The scheduler measures and picks. A game never names a core count ([future-ready](22-future-ready.md)).

## Tricks worth knowing

| Trick | Gain |
|---|---|
| **Extract by double column.** Swap two pointers rather than copy, for data that changes completely | No copy for positions |
| **Bounded slices.** Each background job gets a time, not a count | No spike when work varies |
| **Bake the schedule.** The job order of a kit is computed when building | Nothing to plan in the frame |
| **First touch.** A worker fills the memory that it will use | Near memory on big servers |
| **Warm-up.** Pools, pages and pipelines are touched while loading | First fight is as smooth as the tenth |
| **Quiet frames pay for loud ones.** Spare time in a menu or a calm moment prepares the next | Smoother peaks |
| **Overlap by design.** Passes that use different units are placed together | Fuller GPU |
| **Late input.** Camera direction is read again just before submitting | Less delay, free |

## Proof

| Check | Passes when |
|---|---|
| Lanes | `ag profile --timeline` shows one picture with workers, three GPU queues, disk and sound |
| No surprises | A ten-minute run of each sample asks the driver and the system heap for memory zero times during play |
| No stall | No processor wait on the GPU, apart from frame pacing |
| Scaling | The crowd sample runs at least 5 times faster on 8 equal cores than on 1 |
| Same answer | One, four and sixteen workers give the same hash in deterministic worlds |
| One core | Every 2D sample is playable with threads off |
| Memory | Entering and leaving a place 100 times ends with the same bytes in use |
| Author's view | No kit sample contains a thread, a lock or a barrier outside `modules/` |
