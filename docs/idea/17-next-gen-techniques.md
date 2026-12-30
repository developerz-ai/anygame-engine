# 🚀 17. Next-gen techniques

What to adopt beyond [rendering](06-rendering.md), [world](07-world.md) and [simulation](08-simulation.md), and what to wrap instead of build. As of 2026-12-30.

Which of these a game needs depends on its look: see the [graphics ladder](52-graphics-ladder.md) and the [look stack](53-look-stack.md).

**Evidence level:** rows changed in 2026-12 were read on the linked pages. Older rows come from search extracts, not full reads. Library license, release and activity data was read from GitHub on 2026-11-21 unless a row says otherwise. Items marked `unverified` need a primary check before a decision depends on them.

## Adoption rules

- **Every technique is a module or render-graph pass.** Nothing here enters the kernel.
- **Not loaded means not linked.** No vendor SDK, ML runtime or ray-tracing path in a build that does not select it.
- **Every advanced feature has a fallback tier.** A capability check picks the tier at load. A missing GPU feature never crashes a game.
- **Vendor features sit behind a neutral interface.** One `render.upscale` interface, many providers.
- **Inference stays out of deterministic simulation.** Neural output may drive pixels and animation presentation, never `loop.deterministic` state, unless the model is proven bit-exact on every covered platform.
- **A technique graduates by measurement.** It needs a conformance test and a budget on its target tier.

| Maturity | Meaning |
|---|---|
| **Ship now** | Default for its tier |
| **Optional module** | Real and useful, but limited by hardware, license or genre |
| **Watch** | Spike only. No roadmap commitment |

## GPU APIs

| Technique | State as of 2026-12 | Maturity | Module | Tier |
|---|---|---|---|---|
| Bindless resources | Core design assumption of the [RHI](06-rendering.md#foundation). [Still experimental in WebGPU](https://toji.dev/2026/10/06/webgpu-bindless.html), so the browser needs a path without it | Ship now | `render.rhi` | Desktop, high-end |
| D3D12 Shader Model 6.10 | [Retail with Agility SDK 1.621, 2026-12-02](https://devblogs.microsoft.com/directx/agility-sdk-1-621-retail-and-shader-model-6-10/). Adds matrix maths for small networks. **6.9 stays the safe floor:** NVIDIA still needs a developer driver for most of 6.10 | Ship now | `render.rhi.d3d12` | Desktop, high-end |
| Vulkan descriptor heaps | [`VK_EXT_descriptor_heap` is ratified](https://docs.vulkan.org/refpages/latest/refpages/source/VK_EXT_descriptor_heap.html). [NVIDIA 610+ supports it](https://developer.nvidia.com/blog/streamlining-resource-binding-with-end-to-end-support-for-vulkan-descriptor-heaps/), and [Mesa lists it done for Intel and AMD](https://gitlab.freedesktop.org/mesa/mesa/-/blob/main/docs/features.txt). [vkd3d-proton keeps it off by default](https://github.com/HansKristian-Work/vkd3d-proton/releases/tag/v3.1) because of driver quality | Optional module | `render.rhi.vulkan` | Desktop. Keep a descriptor-indexing path |
| Metal 4 | [Argument tables need Metal 4 and Apple7+. Mesh shading is Metal 3 and 4](https://developer.apple.com/metal/limits) | Ship now on supported devices | `render.rhi.metal` | Mobile, desktop |
| Mesh shaders | Available across D3D12, Vulkan and Metal, with uneven low-end coverage | Ship now with vertex fallback | `render.meshlet` | Desktop, high-end |
| D3D12 work graphs | [Spec v1.012, Feb 2026](https://microsoft.github.io/DirectX-Specs/d3d/WorkGraphs.html). Compute nodes are retail. **Mesh nodes are not:** the [1.621 retail headers](https://github.com/microsoft/DirectX-Headers) define tier 1.0 only, and the [HLSL proposal](https://github.com/microsoft/hlsl-specs/blob/main/proposals/0019-mesh-nodes.md) is "Under Consideration". Vulkan has only an experimental AMD extension | Watch | `render.workgraph` | High-end, never required |
| Shaders delivered with the download | [On AMD, Intel, NVIDIA and Qualcomm under Windows 11 since 2026-10-21](https://devblogs.microsoft.com/directx/advanced-shader-delivery-is-available-now-across-hardware). `ag cook` records one neutral list of pipelines and exports it for each API ([no shader stutter](57-smart-loading.md#no-shader-stutter)) | Ship now | `render.pipeline_list` | All |
| Small networks in shaders | Matrix maths in Shader Model 6.10, and [`VK_EXT_cooperative_vector` ratified in 1.4.370](https://github.com/KhronosGroup/Vulkan-Docs/blob/main/ChangeLog.adoc). Always with a version that needs no network | Optional module | `render.neural` | High-end |

**Rule:** no pass may require work graphs. D3D12-only scheduling would split content across platforms. Compute plus indirect dispatch stays the portable baseline.

## Lighting and path tracing

| Technique | State as of 2026-12 | Maturity | Module | Tier |
|---|---|---|---|---|
| Irradiance probes | Fallback GI that survives weak hardware | Ship now | `render.gi.probes` | Mobile (baked), desktop |
| Radiance cascades, 2D | [Holographic variant reports 1.85 ms at 512² on an RTX 3080 Laptop](https://arxiv.org/abs/2505.02041), and the same paper 7.67 ms at 1024². Shipped in Core Keeper and Kyora, per the [Split Radiance Cascades paper](https://arxiv.org/abs/2607.20384) | Ship now | `render2d.gi` | 2D, all capable GPUs |
| Radiance cascades, screen-space 3D | [Studied in a 2025 thesis. Off-screen geometry cannot contribute](https://odr.chalmers.se/items/9e42007a-bb60-440f-ba28-04410822758f). [Used in Path of Exile 2](https://arxiv.org/abs/2607.20384), whose camera is fixed | Optional module | `render.gi.cascades` | Desktop |
| Radiance cascades, world-space 3D | [Split Radiance Cascades, sparse probes in a hashmap, 2026](https://arxiv.org/abs/2607.20384): 13.2 ms for one frame | Watch | `render.gi.cascades` | High-end |
| Many lights, a few samples each | Pick a few lights per tile or pixel at random, then denoise. Portable, and needs no vendor library | Optional module | `render.lights.stochastic` | Desktop, high-end |
| ReSTIR direct lighting | Many-light sampling through [RTXDI](https://github.com/NVIDIA-RTX/RTXDI) v3.2.0, under an NVIDIA license | Optional module | `render.rt.restir` | High-end |
| ReSTIR PT | [ReSTIR PT Enhanced reports 2 to 3x speedup](https://research.nvidia.com/labs/rtr/publication/lin2026restirptenhanced/). No confirmed shipped game found. ReSTIR **GI** has shipped, [in two Capcom games](https://docswell.com/s/CAPCOM_RandD/5DM2NL-gdc2026-implementing-real-time-path-tracing-in-re-engine) | Watch | `render.rt.path` | High-end |
| Ray query | [Few phones expose the full ray-tracing pipeline](https://vulkan.org/user/pages/09.events/vulkanised-2026/Mobile-Ray-Tracing-Demystified-Iago-CalvoLista-Arm.pptx.pdf), so `render.rt` traces from ordinary shaders first | Ship now, as the portable path | `render.rt` | Mobile to high-end |
| Opacity micromaps, shader reordering | [Retail in DXR 1.2](https://devblogs.microsoft.com/directx/shader-model-6-9-retail-and-more/), ratified in Vulkan, uneven hardware | Optional module | `render.rt` | High-end |
| Ray-tracing denoising | [NRD](https://github.com/NVIDIA-RTX/NRD) v4.18, under an NVIDIA license | Optional module | `render.denoise` | High-end |

**Default GI ladder:** baked probes, then dynamic probes, then ray-traced GI. Same content on all three.

## Upscaling and frame generation

| Technique | State as of 2026-12 | Maturity | Module | Tier |
|---|---|---|---|---|
| Spatial upscaling | Cheap, no motion vectors | Ship now | `render.upscale.spatial` | Mobile |
| Temporal upscaling on phones | [Arm ASR](https://github.com/arm/accuracy-super-resolution) runs on any mobile GPU. Neural versions need new Arm chips | Optional module | `render.upscale.*` | Mobile |
| Temporal upscaling | FSR, XeSS, DLSS and MetalFX as providers | Ship now | `render.upscale.*` | Desktop, high-end |
| Denoised upscaling | [MetalFX version needs Apple9](https://developer.apple.com/metal/feature-sets). DLSS Ray Reconstruction is the NVIDIA equivalent | Optional module | `render.upscale.*` | High-end |
| Frame generation | [MetalFX interpolates after tone mapping](https://developer.apple.com/videos/play/wwdc2025/211/). Vendor providers on PC | Optional module | `render.framegen` | High-end |

**Rules:**

- Every geometry pass writes motion vectors and depth from the first 3D renderer, because all temporal providers need them.
- Frame generation is off by default in `kit.fighting`, `kit.fps`, rhythm and VR. Interpolation adds input latency.
- Generated frames never count toward simulation or input timing.
- HUD composes after interpolation where the provider allows it.
- **Transparent and fast-changing pixels go into a reactive mask,** or every temporal upscaler smears them.
- **A network that repaints the picture is not an upscaler.** [DLSS 5 changes light and materials](https://www.nvidia.com/en-us/geforce/news/hogwarts-legacy-war-thunder-dlss-5-3d-guided-neural-rendering/), so it gets its own interface, `render.neural_grade`: off by default, and switched on only by the game's author.

## Geometry and new primitives

| Technique | State as of 2026-12 | Maturity | Module | Tier |
|---|---|---|---|---|
| Meshlet culling | Mature, built with meshoptimizer | Ship now | `render.meshlet` | Desktop |
| Cluster LOD DAG | [meshoptimizer ships hierarchical cluster LOD support](https://zeux.io/2025/09/30/billions-of-triangles-in-minutes/) and a [reference `clusterlod.h`](https://raw.githubusercontent.com/zeux/meshoptimizer/master/demo/clusterlod.h) | Optional module | `render.virtualgeo` | High-end |
| Open virtual geometry | [Bevy's implementation](https://jms55.github.io/posts/2025-03-27-virtual-geometry-bevy-0-16) is the best public design log | Study | `render.virtualgeo` | High-end |
| Ray tracing of cluster LOD | **D3D12:** [in preview since 2026-10-28](https://devblogs.microsoft.com/directx/clas-ptlas-preview/) on NVIDIA RTX, AMD RX 9000 and Intel Arc B-series, [retail expected in 2027](https://devblogs.microsoft.com/directx/agility-sdk-1-621-retail-and-shader-model-6-10/). **Vulkan:** [NVIDIA-only extensions](https://github.com/KhronosGroup/Vulkan-Headers/blob/main/registry/vk.xml). Samples: [`vk_lod_clusters`](https://github.com/nvpro-samples/vk_lod_clusters), [RTXMG](https://github.com/NVIDIA-RTX/RTXMG). Cook clusters of at most 256 triangles and 256 vertices with stable IDs, so one asset serves both paths | Watch | `render.virtualgeo.rt` | High-end |
| Gaussian splats | [`KHR_gaussian_splatting` is ratified](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_gaussian_splatting/README.md), with no ratified compression yet. [Unreal 5.9 imports PLY and SPZ, experimental](https://radiancefields.com/unreal-engine-5-9-ships-experimental-gaussian-splats) | Optional module | `render.splat` | Desktop, high-end |
| Neural texture compression | [Shipped in Assassin's Creed Mirage](https://www.ubisoft.com/en-us/studio/laforge/news/415slmB3ZGzv8d2LhO9QT/shipping-neural-texture-compression-in-assassins-creed-mirage): ordinary BC1 textures plus a tiny decoder, about 30 % less memory, on some assets | Optional module | `render.neural.texture` | High-end |

**Splats:** use for captured backdrops and static scenes. They are not a replacement for meshes in gameplay, because collision, relighting and animation need separate handling. Import glTF, PLY and SPZ in the cooker, because tools export the last two today. Keep glTF as the open source format.

## Animation and character AI

| Technique | State as of 2026-12 | Maturity | Module | Tier |
|---|---|---|---|---|
| Motion matching | Production proven. [Open reference implementation](https://github.com/orangeduck/Motion-Matching) | Ship now | `anim.matching` | Desktop, high-end |
| Learned motion matching | [Ubisoft replaced each stage with networks and removed animation data from memory](https://www.ubisoft.com/en-us/studio/laforge/news/3NWqwcMU9lMfumgfPAEfka/learned-motion-matching). [Reported 70x memory reduction](https://dtf.ru/gameindustry/181778), secondary source | Optional module | `anim.matching.learned` | Mobile to high-end, where memory is the limit |
| GPU skinning and crowd instancing | Standard for the crowd tier | Ship now | `anim.crowd` | Desktop, high-end |
| Physics-based RL controllers | [Shipped for machines in ARC Raiders](https://80.lv/articles/inside-the-magic-of-machine-learning-that-powers-enemy-ai-in-arc-raiders): one policy per task, switched by a behaviour tree. For people, [DReCon](https://www.ubisoft.com/en-us/studio/laforge/news/VjEIwquaIyEZZSw5RZI0V/drecon-datadriven-responsive-control-of-physicsbased-characters) tracks a motion-matching controller. Runtime cost is unpublished | Watch | `anim.physical.rl` | High-end |

**Rule:** learned models need training pipelines and data. Keep them as optional cooked assets with provenance, never as a build requirement.

## Simulation and streaming

| Technique | State as of 2026-12 | Maturity | Module | Tier |
|---|---|---|---|---|
| Sub-stepped soft-constraint 2D solver | [Box2D v3 Soft Step with multithreading and SIMD](https://box2d.org/posts/2024/08/releasing-box2d-3.0) | Ship now | `physics2d.box2d` | All |
| Deterministic 3D physics | [Jolt: same-binary deterministic. A cross-platform build option costs about 8%](https://jrouwe.github.io/JoltPhysics/#deterministic-simulation). Broadphase queries are not deterministic | Ship now | `physics.jolt` | Desktop, high-end |
| Multithreaded cellular sim | [Noita's GDC talk](https://gdcvault.com/play/1025695/Exploring-the-Tech-and-Design): chunks with dirty rects. [Checkerboard chunk updates](https://github.com/BradFitz66/BeefSand) per a secondary source | Ship now | `sim.cellular` | All |
| GPU cellular sim | Fast for local rules, harder for one-pixel-per-tick movement and CPU readback. No shipped reference confirmed | Watch | `sim.cellular.gpu` | Desktop |
| DirectStorage with GPU decompression | [1.4 is retail since 2026-12-01](https://devblogs.microsoft.com/directx/directstorage-1-4-and-the-game-asset-conditioning-library-1-2-are-now-available/): Zstandard on CPU or GPU. [Keep requests at 256 KiB or less](https://github.com/microsoft/DirectStorage/blob/main/Docs/DeveloperGuidance.md). The MIT [conditioning library](https://github.com/microsoft/Game-Asset-Conditioning-Library) helps textures pack smaller | Optional module | `io.directstorage` | Windows |
| `io_uring` asset I/O | [`liburing`](https://github.com/axboe/liburing) is active. **No published game-streaming benchmark found.** [Blocked by Docker's default profile](https://github.com/moby/moby/pull/46762) and absent from [Android's app allowlist](https://android.googlesource.com/platform/bionic/+/refs/heads/main/libc/SECCOMP_ALLOWLIST_APP.TXT), so probe at run time | Optional module. Keep only if it beats the thread pool in our own test | `io.uring` | Linux desktop, some servers |

**Rules:**

- `io` is one async interface with thread-pool I/O as the portable default.
- Cook assets in chunks ≤ 256 KB so one package format serves every backend.
- Use Jolt's cross-platform option only in deterministic kits. Others keep the 8%.
- In deterministic worlds, broadphase-based gameplay queries need stable ordering or a rule against them.

## ECS storage evidence

| Storage | Wins at | Loses at | Source |
|---|---|---|---|
| Archetype | Large-scale iteration, cache efficiency | Component add/remove | [Staffordshire study, 2025](https://eprints.staffs.ac.uk/9315/1/cgvc20251224.pdf) |
| Sparse set | Cheap add/remove | Iteration scaling | Same study |
| EnTT owning groups | Fastest two-component iteration in one suite | Needs up-front group design | [`ecs_benchmark`](https://github.com/flecs-hub/ecs_benchmark), self-published, older snapshot |

**Consequences for the [kernel](04-kernel.md):**

- Archetype chunks stay the default.
- High-churn tags (stunned, on fire) must not force archetype moves. Provide per-chunk enable bitmasks or a sparse side store.
- Batch all structural changes through command buffers.
- Benchmark on AnyGame's own workloads before accepting a storage change.

## Build vs wrap

Wrap by default. Each row sits behind an AnyGame interface so it can be replaced. License and last release checked on GitHub, 2026-11-21.

| Domain | Library | License | Latest / activity | Decision |
|---|---|---|---|---|
| 3D physics | [Jolt](https://github.com/jrouwe/JoltPhysics) | MIT | v5.7.0, 2026-11 | **Wrap**, default |
| 3D physics, alt | [PhysX](https://github.com/NVIDIA-Omniverse/PhysX) | [Apache-2.0 source](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/LICENSE.md). Check the terms of ready-made binaries | 5.13.0, 2026-12 | Community provider |
| 3D physics, watch | [Box3D](https://github.com/erincatto/box3d) | MIT | 0.1.0, alpha | Second adapter, to prove the port |
| 2D physics | [Box2D](https://github.com/erincatto/box2d) | MIT | v3.2.0, 2026-10 | **Wrap**, default rigid body |
| Navmesh | [Recast/Detour](https://github.com/recastnavigation/recastnavigation) | Zlib | Last release 2023, commits in 2026-12 | **Wrap**, pin a commit |
| Shaders | [Slang](https://github.com/shader-slang/slang) | Apache-2.0 WITH LLVM-exception | v2026.24.2, 2026-12 | **Wrap**, proposed answer to [open question 9](../build/open-questions.md) |
| Shader cross-compile | [SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross) | Apache-2.0 | Active | Tooling fallback |
| Mesh processing | [meshoptimizer](https://github.com/zeux/meshoptimizer) | MIT | v1.3, 2026-09 | **Wrap** in the cooker |
| Texture transcoding | [Basis Universal](https://github.com/BinomialLLC/basis_universal), [KTX](https://github.com/KhronosGroup/KTX-Software) | Apache-2.0 | Active | **Wrap** |
| glTF import | Default and alternative in [libraries](28-libraries-and-profilers.md#-data-and-assets) | MIT | | **Wrap** in the cooker |
| GPU memory | [VMA](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator), [D3D12MA](https://github.com/GPUOpen-LibrariesAndSDKs/D3D12MemoryAllocator) | MIT | Active | **Wrap** |
| Platform layer | [SDL3](https://github.com/libsdl-org/SDL) | Zlib | 3.4.20, 2026-11 | **Wrap** for window and input on desktop and mobile |
| Audio mixer | [miniaudio](https://github.com/mackron/miniaudio) | Public domain or MIT-0 | Active | **Wrap**, default |
| Spatial audio | [Steam Audio](https://github.com/ValveSoftware/steam-audio) | Apache-2.0 | Active | Optional module |
| Scripting | [Luau](https://github.com/luau-lang/luau) | MIT | 0.751, 2026-12 | **Wrap**, default VM. Its compiler uses exceptions and its VM need not, so games ship bytecode and the VM only |
| Transport | [GameNetworkingSockets](https://github.com/ValveSoftware/GameNetworkingSockets) | BSD-3-Clause | Last push 2026-10 | **Wrap** behind `net.transport` |
| Profiling | [Tracy](https://github.com/wolfpld/tracy) | BSD-3-Clause | Active | **Wrap**, compiled out of shipping builds |
| Debug UI | [Dear ImGui](https://github.com/ocornut/imgui) | MIT | Active | **Wrap**, tools only |
| Async I/O | [liburing](https://github.com/axboe/liburing) | MIT | Active | **Wrap**, Linux module |
| Windows I/O | [DirectStorage](https://github.com/microsoft/DirectStorage) | MIT per GitHub. Check redistributable terms | Active | **Wrap**, Windows module |
| Upscaling | [AMD FSR SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) | **Samples are MIT. [The SDK may be redistributed in binary form only](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/blob/main/docs/license.md)** | Active | External package only |
| NVIDIA RTX | [RTXDI](https://github.com/NVIDIA-RTX/RTXDI), [NRD](https://github.com/NVIDIA-RTX/NRD), [Streamline](https://github.com/NVIDIA-RTX/Streamline) | **NVIDIA proprietary terms** | Active | External package only, never a default |

### Build ourselves

| Part | Why |
|---|---|
| ECS | It is the data contract, tied to schema, snapshots, change detection and handles. [Flecs](https://github.com/SanderMertens/flecs) (MIT) and [EnTT](https://github.com/skypjack/entt) (MIT) are design references |
| Job scheduler | Needs read/write-set scheduling and deterministic order |
| Allocators and handles | Need module tags and hot-reload survival |
| API registry | The core extension mechanism |
| Reflection and schema | Drives every other system |
| Render graph | The main rendering extension point |
| Netcode models | Depend on schema annotations and snapshots. Transport is wrapped |
| `ag` and the command protocol | The product surface for agents |

### Wrapping rules

These bind the engine's own packages. A game can swap any default or add any dependency it chooses ([rule 8](01-thesis.md#design-rules)).

- No third-party type crosses a module boundary. Only the `ag_*` C ABI does.
- Every wrapped library is pinned, with its license recorded in the package manifest.
- A CI check fails on a dependency whose license is not on the allowlist.
- Copyleft and proprietary libraries never enter the default kit. They can exist as external packages the game opts into.
- Each wrapper passes its domain's conformance suite, so a replacement can prove parity.
