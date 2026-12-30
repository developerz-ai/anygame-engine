# ⚡ 58. Optimisation playbook

**Measure, remove, then speed up.** The fastest work is work that does not happen. This page is the order to try things in, the evidence that each one pays, and the maths for the heavy cases: huge armies, crowded online worlds, weak phones.

Defaults that keep a game small are in [small and fast](21-small-and-fast.md). Data layout is in [cache and SIMD](50-cpu-cache-simd-layout.md). Loading is in [smart loading](57-smart-loading.md). As of 2026-12-30: linked numbers come from other people's games, and ours are targets until CI measures them.

## The order

| Step | Question | Typical gain |
|---|---|---|
| 1. **Measure** | Which stage is slowest, on which device? | Stops wasted work |
| 2. **Remove** | Does the player notice if this is gone? | Everything it cost |
| 3. **Do it less often** | Every frame? Every tenth? Only on change? | 2 to 100 times |
| 4. **Do it for fewer** | Near ones only? One for the group? | 2 to 100 times |
| 5. **Do it earlier** | While cooking, loading, or in a quiet frame? | Moves it off the frame |
| 6. **Better algorithm** | Is anything growing with the square? | Unlimited |
| 7. **Better layout** | How much of each cache line is used? | 2 to 10 times |
| 8. **More cores** | Is memory already the limit? | Up to the core count, often far less |
| 9. **SIMD, GPU, intrinsics** | Is it a hot, flat loop? | 2 to 8 times |

**Most teams start at 8.** Factorio's authors tried: threads took one system [from 0.5 to 0.39 ms while its processor use rose from 0.5 % to 15 %](https://www.factorio.com/blog/post/fff-421), because memory was the limit. In the same post, step 3 took another system from 1 ms to 0.025 ms.

## Steps 2 to 4 pay the most

| Trick | Evidence |
|---|---|
| **Sleep until something changes** | [Factorio's roboports: 1 to 0.025 ms](https://www.factorio.com/blog/post/fff-421) |
| **Store the gaps, not the things** | [Factorio's belts: move two integers rather than every item, 50 to 100 times less work](https://www.factorio.com/blog/post/fff-176) |
| **Let the few stand in for the many** | [About 10,000 people on 40 real AIs](https://www.gdcvault.com/play/1022411/Massive-Crowd-on-Assassin-s) (talk summary) |
| **Update slowly, blend smoothly** | [VALORANT's server animates every fourth tick: 75 % cheaper](https://technology.riotgames.com/news/valorants-128-tick-servers) |
| **Skip what nobody can see** | [The same server's visibility check fell from 50 % to under 2 %, and it sends less](https://technology.riotgames.com/news/demolishing-wallhacks-valorants-fog-war) |
| **Pay for motion only while it moves** | [Fortnite switches off vertex animation per object](https://www.unrealengine.com/en-US/tech-blog/bringing-nanite-to-fortnite-battle-royale-in-chapter-4) |
| **Keep last frame's answer** | [Doom Eternal keeps shadow maps while nothing in them moves](https://simoncoenen.com/blog/programming/graphics/DoomEternalStudy) (outside study) |
| **Wake by distance walked** | [Ghost of Tsushima: 12 µs rather than 300 µs for hundreds of zones](https://www.youtube.com/watch?v=Ur53sJdS8rQ) (video captions) |

The engine does the first, fourth and last on its own: `ecs.sleep`, `sim.lod`, `spatial.wake`.

## The GPU

| Trick | Evidence | From rung |
|---|---|---|
| **Draw less, then draw it once** | Doom Eternal's culling [removes about 70 % of triangles, up to 5 ms](https://advances.realtimerendering.com/s2020/RenderingDoomEternal.pdf) | 6 |
| **Let the GPU decide what to draw** | Assassin's Creed Unity: [10 to 100 times fewer draw calls](https://advances.realtimerendering.com/s2015/aaltonenhaar_siggraph2015_combined_final_footer_220dpi.pdf), but under 10 % less GPU time | 6 |
| **Store IDs, not materials** | [64 MB rather than 398 MB at 1080p with 8 samples](https://jcgt.org/published/0002/02/04/paper.pdf) | 7 |
| **Tiny triangles in compute** | [About 3 times faster than the hardware path](https://advances.realtimerendering.com/s2021/Karis_Nanite_SIGGRAPH_Advances_2021_final.pdf) | 8 |
| **Shade coarsely where it is dull** | [Up to 14 % in Gears](https://devblogs.microsoft.com/directx/gears-vrs-tier2/) | 7 |
| **Skin once, use it in every pass** | Doom Eternal, same study | 6 |
| **Real leaves can beat transparent cards** | [Fortnite's trees](https://www.unrealengine.com/en-US/tech-blog/bringing-nanite-to-fortnite-battle-royale-in-chapter-4) | 8 |
| **Stay inside the tile on phones** | [3.9 GB/s down to 0.5 GB/s for one target](https://documentation-service.arm.com/static/67a62b17091bfc3e0a947695) | All |
| **Few pipelines** | About 500 in Doom Eternal, same study | All |
| **Draw nothing when nothing changed** | Menus, turn-based games, puzzles | 1 to 4 |

Rungs are in the [graphics ladder](52-graphics-ladder.md).

## Smooth beats fast

**A steady 40 feels better than a jumping 60.** Average frame rate hides the problem.

| Rule | Why |
|---|---|
| Report p50, p99 and the worst frame | Players remember the worst |
| Move things by **when the frame will be shown** | [A game can present on time and still stutter if animation uses processor time](https://www.youtube.com/watch?v=n0zT8YSSFzw) (video captions) |
| Pace frames with the system | [Android's pacing library](https://developer.android.com/games/sdk/frame-pacing), [Vulkan present wait](https://docs.vulkan.org/refpages/latest/refpages/source/VK_KHR_present_wait2.html) |
| Start late, not early | Keeping the queue empty cuts delay |
| Leave 10 to 20 % free | One bad frame must fit |
| Offer 40 on 120 Hz screens | Between 30 and 60, and it divides evenly |
| Cool phones play longer | [Arm's demo gained up to 57 % by lowering quality before the chip throttled](https://developer.android.com/stories/games/arm-adpf) |

**Latency has its own budget,** from finger to light: input, simulation, render, queue, screen. `ag profile --latency` shows the whole chain, because a fast frame with three queued behind it is still slow.

## Thousands of units: RTS and simulation

**Big armies are a data problem.** Three shipped answers:

| Game | Answer |
|---|---|
| [Age of Empires](https://www.gamedeveloper.com/programming/1500-archers-on-a-28-8-network-programming-in-age-of-empires-and-beyond) | Sending units would have allowed about 250 moving at once. Sending commands allowed 1,500, over a 28.8 modem |
| [Supreme Commander](https://www.forrestthewoods.com/blog/synchronous_rts_engines_and_a_tale_of_desyncs/) | Rules run 10 times a second, and the picture is blended in between |
| [Crusader Kings III](https://accu.org/conf-docs/PDFs_2023/XMultiThreadingModelinParadoxGamesPastPresentandFuture.pdf) | Each system prepares in parallel without writing, then commits in order. Easy to teach, and always the same result |

**A steady delay beats a short one here.** Age of Empires players accepted 250 ms, and preferred a constant 500 to one that jumped. The rules:

| Rule | Shape |
|---|---|
| **One system, one pass** | Movement for all, then combat for all. Never "update unit" |
| **Decide rarely, move always** | Orders at 4 to 10 Hz, spread over ticks. Steering each tick |
| **Groups think, units follow** | One path for the group. A flow field when hundreds share a goal |
| **Ask "can I?" before "how?"** | Compare two area labels first. [The search that fails is the expensive one](70-custom-engines.md#crowds-parks-and-cities) |
| **Prepare, then commit** | The default shape of a system: read in parallel, write in order |
| **Find neighbours once** | One grid pass gives targets, separation and sight |
| **Staggered targets** | A tenth of the units look for an enemy each tick |
| **Send orders, not units** | [Lockstep](35-client-server-models.md#choose-an-authority-profile): traffic depends on clicks, not on army size |
| **Or send only what is seen** | `orders`, with the server hiding the rest. Costs traffic, stops map cheats |
| **Draw by type** | One draw per mesh. Animation read from a texture for the far ones |

A sketch of the frame, as **targets** for a middle desktop processor at 20 simulation steps a second:

| 10,000 units | ms per step |
|---|---|
| Grid rebuild and neighbours | 1.5 |
| Steering and avoidance | 3.0 |
| Combat and effects | 1.5 |
| A tenth of the brains | 1.5 |
| Paths, as a fixed slice | 1.5 |
| Fog of war | 1.0 |
| **Total** | **10.0 of 50** |

The other 40 ms stay free for rendering, catching up and slower machines. **In lockstep the slowest player sets the pace,** so the budget is for the minimum device.

**Three tests that find desyncs early:** save and load on every tick, as [Factorio's heavy mode](https://wiki.factorio.com/Desynchronization) does. Recompute every cache and compare. Keep a hash for each system, so a mismatch names its culprit.

| Choose | When |
|---|---|
| `lockstep` | Many units, few players, replays matter. Needs [determinism](08-simulation.md) from the first day, and gives every client the whole map |
| `orders` with a server | Cheating matters, players join late, or units number in the hundreds |

## Thousands of players: MMO

**The cost grows with who can see whom, not with who is online.** A thousand players spread over a map is easy. A hundred around one boss is the hard case.

```text
100 players who all see each other  = 100 × 99  =    9,900 updates per step
500 players who all see each other  = 500 × 499 =  249,500
```

Twenty-five times the work for five times the players. So every trick here breaks the square:

| Trick | Effect |
|---|---|
| **Only the nearest matter fully** | Best 40 at full rate, the next 100 slowly, the rest as positions or a crowd |
| **Shared packets by map cell** | Encode once, send to many |
| **Rate by importance** | Target and attacker each step, a passer-by twice a second |
| **Send changes** | A standing player costs nothing |
| **Bits, not floats** | Position in the cell: 2 bytes per axis |
| **Client-side crowds** | Far players become a crowd, with their colours |
| **Split the world** | [Zones, then sharding inside a zone](46-distributed-servers.md) |
| **Slow time rather than dropping work** | [EVE's time dilation](https://www.eveonline.com/news/view/introducing-time-dilation-tidi) |
| **Design against the pile** | Several goals, layered areas, no single best place to stand |

At 12 bytes a visible player, with 40 at 10 Hz and 100 at 2 Hz, one client needs `(40 × 10 + 100 × 2) × 12 = 7,200 bytes a second`, about 58 kbit/s. **That stays the same with 200 or 2,000 players in the zone.** An example to check, not a measurement.

Phases, tests and server costs are in [distributed servers](46-distributed-servers.md) and [phase 7](../build/phase-7-mmo.md).

## Lightweight, everywhere

| Target | Value | Owner |
|---|---|---|
| Empty 2D game | Under 5 MB | [Engineering practices](13-engineering-practices.md) |
| Empty 3D game | Under 25 MB | Same |
| Memory, empty project | Under 30 MB | Same |
| First frame | Under 1 s | Same |
| Toolchain, without console kits | Under 1 GB, installed by one command | New |
| `ag check` after a small edit | Under 5 s | [Agent dev cycle](18-agent-dev-cycle.md) |
| Runs with no internet | Always | [Offline](49-single-player-offline.md) |
| Dependencies of the kernel | None that a game can see | [Libraries](28-libraries-and-profilers.md) |

**How it stays light:** every pull request shows bytes and milliseconds added, per module. A growth over 1 % needs a sentence that says what the player gets for it. The same report names what could go, since things are rarely removed unless somebody asks.

A useful trick from the demo scene: [run the game, record what never executes, and drop it](https://fgiesen.wordpress.com/2012/04/08/metaprogramming-for-madmen/). Its author calls that brittle. We use it as a **report** and never as an automatic cut.

## Catch it the same day

| Test | How |
|---|---|
| **Every map, every night** | A camera on a grid turns through eight directions, and slow spots become pins on the map |
| **A real match** | Recorded inputs replayed on each reference device |
| **Compare with history, not a limit** | [Change-point detection cut false alarms at MongoDB](https://arxiv.org/abs/2003.00584) compared with fixed thresholds |
| **Counts first** | Instructions, draw calls, bytes and allocations do not vary between runs |
| **Bisect alone** | The machine finds the commit and names the zone that grew |

## Advice that is often wrong

| Common advice | Better |
|---|---|
| "Use more threads" | Check memory bandwidth first |
| "Object pooling is always faster" | Only when creating them is expensive. An arena is often enough |
| "Branches are slow" | Unpredictable ones are. Sort the data |
| "Smaller textures fix it" | Only if texture reading is the limit |
| "Merge all the draw calls" | Bigger batches cannot be culled |
| "GPU-driven makes everything faster" | It saves processor time first |
| "Optimise at the end" | Layout, authority and time model cannot change at the end |

## Proof

| Check | Passes when |
|---|---|
| Order of steps | `ag profile` names the slowest stage and suggests the first applicable step |
| Sleep | A world with 100,000 idle things costs under 0.1 ms a step |
| Army | 10,000 units hold the table above on the reference desktop |
| Pile | 200 bots in one spot stay within the per-client bandwidth |
| Smooth | Displayed-time error in the scripted route stays under 1 ms at p99 |
| Growth | A planted 3 % regression is found, bisected and named within one night |
