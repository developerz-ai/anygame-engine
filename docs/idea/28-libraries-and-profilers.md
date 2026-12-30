# 🧰 28. Allocators, libraries and profilers

**Start from the best proven parts.** Each row has one default, so an agent can pick without research. Every choice sits behind a port or a thin wrapper and can be replaced ([adapters](05-extending.md#adapters-the-shape-of-every-integration)).

As of 2026-12-30: licenses, releases and activity were read from each project's repository. **Defaults are proposals. Nothing here has been built or benchmarked for AnyGame yet.** Choose a final default per port by measuring a real workload.

Rendering, physics, audio, scripting and networking libraries are in [next-gen techniques](17-next-gen-techniques.md#build-vs-wrap). Text, UI, animation, geometry, storage, crypto and Boost are [below](#-the-rest-of-a-game-by-port). When to use which allocator is in [C++23 craft](16-cpp23-craft.md#allocator-choice).

## How to adopt a library

| Rule | Why |
|---|---|
| Never expose its types across a module boundary | The C ABI stays stable and the library stays swappable |
| Pin an exact version in the lockfile | Reproducible builds |
| Route its allocations through AnyGame if it supports that | Memory stays tagged and visible |
| Build it with `-fno-exceptions -fno-rtti` where supported, or contain it in one package | Matches runtime rules |
| Fuzz any parser that reads untrusted bytes | Saves, mods, packets and assets are attack surface |
| Add it only to the package that needs it | A game pays only for what it loads |
| Check license on upgrade | Licenses can change |
| Never link GPL or AGPL code into runtime modules | Games must stay free to choose their license. Using such tools in development is fine |

## 🧠 Memory allocators

The engine's arenas, pools and tagged heaps handle most allocations. A general heap serves what remains.

| Need | Default | Alternatives | License | Notes |
|---|---|---|---|---|
| General heap, client | [mimalloc](https://github.com/microsoft/mimalloc) | [rpmalloc](https://github.com/mjansson/rpmalloc), [snmalloc](https://github.com/microsoft/snmalloc) | MIT | Keep behind the `mem.heap` port |
| General heap, long-running server | mimalloc, then compare | [jemalloc](https://github.com/jemalloc/jemalloc) (BSD), [TCMalloc](https://github.com/google/tcmalloc) (Apache-2.0) | MIT | Compare fragmentation in a soak test |
| Bounded-time heap | Engine TLSF | [mattconte/tlsf](https://github.com/mattconte/tlsf) (BSD) | BSD | Active again: version 3.2 arrived on 2026-12-18 |
| Ranges inside one GPU buffer | [OffsetAllocator](https://github.com/sebbbi/OffsetAllocator), copied in | | MIT | One file, last changed in 2023, so own it |
| Vulkan memory | [VulkanMemoryAllocator](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator) | None needed | MIT | |
| D3D12 memory | [D3D12MemoryAllocator](https://github.com/GPUOpen-LibrariesAndSDKs/D3D12MemoryAllocator) | None needed | MIT | |
| Frame, scope, pool, chunk | Engine allocators | None | | Listing in [C++23 craft](16-cpp23-craft.md) |

## 📦 Containers and concurrency

| Need | Default | Alternatives | License |
|---|---|---|---|
| Hash map | [ankerl::unordered_dense](https://github.com/martinus/unordered_dense) | [Boost.Unordered](https://github.com/boostorg/unordered) flat map (BSL-1.0), [Abseil](https://github.com/abseil/abseil-cpp) (Apache-2.0), [parallel-hashmap](https://github.com/greg7mdp/parallel-hashmap) (Apache-2.0) | MIT |
| Game-oriented STL with custom allocators | Kernel containers | [EASTL](https://github.com/electronicarts/EASTL) (BSD-3) | |
| Stable-address bucket container | [plf::hive](https://github.com/mattreecebentley/plf_hive), the form in C++26 | `boost::container::hub`, pool with handles | Zlib |
| Concurrent hash map | `boost::concurrent_flat_map` | Shards of the plain map | BSL-1.0. Holds a lock while visiting, so never yield a fibre inside |
| MPMC queue, unbounded | [moodycamel::ConcurrentQueue](https://github.com/cameron314/concurrentqueue) | | BSD or Boost |
| MPMC queue, bounded | [rigtorp/MPMCQueue](https://github.com/rigtorp/MPMCQueue) | | MIT |
| Fibre switch | [Boost.Context](https://github.com/boostorg/context) `fcontext`. Copy the assembly files at a fixed tag, do not link the library | [minicoro](https://github.com/edubart/minicoro) (MIT-0 or public domain, last pushed 2024) | BSL-1.0 |
| Task scheduler reference | Kernel scheduler | [enkiTS](https://github.com/dougbinks/enkiTS) (Zlib), [Taskflow](https://github.com/taskflow/taskflow) (MIT) | |
| ECS reference | Kernel ECS | [Flecs](https://github.com/SanderMertens/flecs), [EnTT](https://github.com/skypjack/entt) (both MIT) | |

Avoid [google/marl](https://github.com/google/marl) for new work: the repo is archived.

## ⚡ SIMD, maths, hashing, compression

| Need | Default | Alternatives | License |
|---|---|---|---|
| Portable SIMD | [Highway](https://github.com/google/highway) | [xsimd](https://github.com/xtensor-stack/xsimd) (BSD-3) | Apache-2.0 or BSD-3 |
| Port existing intrinsics | [SIMDe](https://github.com/simd-everywhere/simde) | | MIT |
| Engine SIMD maths | [RTM](https://github.com/nfrechette/rtm), which the animation codec needs anyway | | MIT |
| Maths in samples and tools | [GLM](https://github.com/g-truc/glm) | [DirectXMath](https://github.com/microsoft/DirectXMath), [cglm](https://github.com/recp/cglm) (both MIT) | MIT or Happy Bunny |
| Deterministic maths | Engine fixed-point or strict module | | |
| Non-crypto hash | [xxHash](https://github.com/Cyan4973/xxHash) XXH3 | | BSD-2 library |
| Package compression | [Zstandard](https://github.com/facebook/zstd). **Pin 1.6.0 or later,** which fixes security bugs | [Oodle](https://www.radgametools.com/oodle.htm), paid, brought by a studio | BSD option |
| Fast decompression while streaming | [LZ4](https://github.com/lz4/lz4), `lib/` only. Pin 1.12.0 or later | | BSD-2 in `lib/`, GPL elsewhere |
| Deflate and gzip | [libdeflate](https://github.com/ebiggers/libdeflate) | | MIT |

Do not use a non-crypto hash for security. Package integrity and signing need a cryptographic hash.

## 📄 Data and assets

| Need | Default | Alternatives | License |
|---|---|---|---|
| Formatting | `std::format` where build cost allows | [{fmt}](https://github.com/fmtlib/fmt) | MIT |
| Logging | Kernel structured log | [spdlog](https://github.com/gabime/spdlog) in tools | MIT |
| JSON in tools and servers | [simdjson](https://github.com/simdjson/simdjson), which [asks for a 64-bit system](https://github.com/simdjson/simdjson) | [glaze](https://github.com/stephenberry/glaze) | Apache-2.0 or MIT |
| JSON in the game and on `wasm32` | [yyjson](https://github.com/ibireme/yyjson) | | MIT |
| TOML | [toml++](https://github.com/marzer/tomlplusplus) | | MIT |
| Bit-packed network and save data | Schema-generated, using [bitsery](https://github.com/fraillt/bitsery) ideas | | MIT |
| Zero-copy tooling formats | [FlatBuffers](https://github.com/google/flatbuffers) | [Cap'n Proto](https://github.com/capnproto/capnproto) (MIT) | Apache-2.0 |
| glTF | [fastgltf](https://github.com/spnda/fastgltf) | [cgltf](https://github.com/jkuhlmann/cgltf) | MIT |
| Image decode in tools | [stb](https://github.com/nothings/stb) | [tinyexr](https://github.com/syoyo/tinyexr) for EXR | MIT or public domain |
| Images from strangers: mods, avatars | [Wuffs](https://github.com/google/wuffs), safe by construction | | Apache-2.0 or MIT |
| FBX | [ufbx](https://github.com/ufbx/ufbx), so nobody needs the closed SDK | | MIT or public domain |
| Textures for phones | [astc-encoder](https://github.com/ARM-software/astc-encoder) in the cooker | | Apache-2.0 |
| GPU textures | [KTX-Software](https://github.com/KhronosGroup/KTX-Software), [Basis Universal](https://github.com/BinomialLLC/basis_universal) | | Apache-2.0. **KTX holds one file that is not open source:** build with `LIBKTX_FEATURE_ETC_UNPACK=NO` |

Fuzz image and model parsers before they read mods or downloads. `stb_image` in particular should stay in trusted tooling.

## 🧩 The rest of a game, by port

One default each. "Tool" means it runs while cooking and never ships.

| Need | Port | Default | Why, and alternatives |
|---|---|---|---|
| **Text in every script** | `text` | [HarfBuzz](https://github.com/harfbuzz/harfbuzz) for shaping, [SheenBidi](https://github.com/Tehreer/SheenBidi) for direction, [libunibreak](https://github.com/adah1972/libunibreak) for lines | **Without these, Arabic, Hebrew, Hindi and Thai are broken.** HarfBuzz is in Unreal, Godot and Chrome |
| Sharp letters at any size | `text` | [msdfgen](https://github.com/Chlumsky/msdfgen) and [FreeType](https://github.com/freetype/freetype), tool | Glyphs made while playing for Chinese, Japanese and Korean. Choose FreeType's own licence, and credit it |
| Game menus and HUD | `ui` | [RmlUi](https://github.com/mikke89/RmlUi), as a candidate | HTML and CSS style, which agents already know. Shipped in several remasters. Smallest layout only: [Clay](https://github.com/nicbarker/clay) |
| Vector pictures, Lottie | `ui.vector` | [ThorVG](https://github.com/thorvg/thorvg) | About 155 KB |
| Playing animation | `anim` | [ozz-animation](https://github.com/guillaumeblanc/ozz-animation) | Tested on WebAssembly, own allocator |
| Packing animation | `anim.compress` | [ACL](https://github.com/nfrechette/acl) | Ships inside Unreal |
| Loading Vulkan | `rhi.vulkan` | [volk](https://github.com/zeux/volk) | |
| WebGPU outside the browser | `rhi.webgpu` | [Dawn](https://github.com/google/dawn), for tests | |
| Cutting and joining shapes, 3D | `pcg`, cooker | [Manifold](https://github.com/elalish/manifold) | Result is always closed. Used by Godot |
| Cutting and joining shapes, 2D | `pcg`, cooker | [Clipper2](https://github.com/PolyClipping/Clipper2), [earcut](https://github.com/mapbox/earcut.hpp) for filling | |
| Collision shapes from a mesh | Cooker | [CoACD](https://github.com/SarahWeiii/CoACD), tool | Its predecessor V-HACD is deprecated |
| Unwrapping textures | Cooker | [xatlas](https://github.com/jpcy/xatlas), tool | No longer changing, so own a copy |
| Baking light | Cooker | [Embree](https://github.com/RenderKit/embree), tool | |
| Voice and music files | `audio` | [Opus](https://github.com/xiph/opus) | Free patent grants |
| Mods in any language | `script.wasm` | [WAMR](https://github.com/wasm-micro-runtime/wasm-micro-runtime) | About 59 KB. Can compile ahead of time for iPhone |
| Saves and tables on the device | `persist` | [SQLite](https://github.com/sqlite/sqlite) | Public domain, under 1 MB, official browser build |
| Server database, cache | `persist`, `cache` | [libpq](https://github.com/postgres/postgres), [hiredis](https://github.com/redis/hiredis) | |
| Signing, secrets | `crypto` | [libsodium](https://github.com/jedisct1/libsodium) | For packages, saves, tokens |
| Content address | `crypto` | [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) | Fast and cryptographic |
| Encryption on the wire | `net` | The system's, else [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) | |
| Web requests | `net.http` | [curl](https://github.com/curl/curl). `fetch` in the browser | |
| Light game transport | `net.transport` | [yojimbo](https://github.com/mas-bandwidth/yojimbo), as second choice | GameNetworkingSockets brings protobuf and Abseil with it |
| Crash reports | `crash` | [Sentry Native](https://github.com/getsentry/sentry-native) | **Only when the player agrees** ([no regrets](31-no-regrets.md)) |
| Small networks on the device | `ai.infer` | [ncnn](https://github.com/Tencent/ncnn) | ONNX Runtime for wider support, llama.cpp for language models |
| Video | `video` | [dav1d](https://github.com/videolan/dav1d) | [Codec choice](67-cutscenes-and-video.md#video-files) |

**New ports this adds to the plan:** `text`, `crypto`, `crash`, `video`, `ai.infer`. Each still needs a null adapter and a conformance suite ([adapter rules](05-extending.md#adapters-the-shape-of-every-integration)).

## 🚀 Boost: take four parts, and stop

[Boost](https://www.boost.org/releases/1.93.0/) is about 160 separate libraries, not one. Version 1.93 came out on 2026-12-11. Its licence asks for **no notice in a shipped game**, which is easier than MIT. The cost is weight: some parts pull in more than 50 others.

| Take | For |
|---|---|
| **Container** | `small_vector`, `static_vector`, `flat_map`, `hub`, with a hook in place of exceptions |
| **Unordered** | `concurrent_flat_map`. The standard library has nothing like it |
| **Int128** | 64.64 fixed-point multiplication where the compiler has no 128-bit integer |
| **Context** | The stack switch for fibres. Assembly files only |

| Leave | Because |
|---|---|
| Asio, Beast, Cobalt, Process | Around 50 modules each. [Standalone Asio](https://github.com/chriskohlhoff/asio) if a **server** needs it |
| Geometry, Graph, Spirit, Statechart, MSM | Long compiles, and smaller tools exist |
| Lockfree, Pool, DLL, Signals2, Test | The kernel, or a lighter default, already does it |
| Hana, Mp11, PFR, Describe | Concepts and the [schema tool](04-kernel.md#reflection-and-schema) cover it. Good to read |
| Math, Multiprecision, Interprocess | Tools only |
| JSON, Decimal, Safe Numerics | Better choices above. Money is a whole number of cents |

**Rules:** pin 1.93 or later, which fixes security and memory bugs. Define `boost::throw_exception` once, to log and stop. **No Boost type in a public header.**

`boost-ext` is a different author's work, not part of Boost.

## 📚 When the standard library is enough

The browser and Apple both use libc++, so **their support decides**, [as listed on cppreference](https://en.cppreference.com/w/cpp/compiler_support/23.html) on 2026-12-30.

| Use | Wait, and use instead |
|---|---|
| `std::expected`, `std::mdspan`, `std::pmr` | `std::move_only_function`, `std::generator`, `std::stacktrace`: **missing in libc++.** Kernel function reference, or `boost::compat` |
| `std::print`, in tools | `std::flat_map`: missing at Apple. Boost's, or a sorted array |
| | `std::inplace_vector`, `std::hive`, `std::simd`: C++26. Boost's, `plf::hive`, Highway |

## ⚖️ Licence traps

Not legal advice. `ag publish` should collect every required notice by itself.

| Trap | What to do |
|---|---|
| **CGAL** | GPL for most parts. Use Manifold and Clipper2 |
| **[Triangle](https://www.cs.cmu.edu/~quake/triangle.html)** | Not free for commercial products. Use earcut |
| **FFmpeg** | LGPL or GPL. Run it as a separate tool |
| **AMD FSR SDK** | Binary form only |
| **PhysX** | [Source is Apache-2.0](https://github.com/NVIDIA-Omniverse/PhysX/blob/main/physx/LICENSE.md), but some ready-made binaries have NVIDIA's terms |
| **libdatachannel, CDT** | MPL-2.0: changes to their files must be published. Not in default kits |
| **OpenAL Soft, libsndfile** | LGPL, awkward with static linking |
| **Two licences to choose from** | Write down the choice: Zstandard BSD, Mbed TLS Apache, RocksDB Apache, FreeType FTL, GLM MIT |

## 🧪 Testing

| Need | Default | Alternatives | License |
|---|---|---|---|
| Unit tests | [doctest](https://github.com/doctest/doctest), for fast compiles | [Catch2](https://github.com/catchorg/Catch2), [GoogleTest](https://github.com/google/googletest) | MIT |
| Micro-benchmarks | [nanobench](https://github.com/martinus/nanobench) | [Google Benchmark](https://github.com/google/benchmark) | MIT |
| Property tests | [RapidCheck](https://github.com/emil-e/rapidcheck) | [FuzzTest](https://github.com/google/fuzztest) | BSD-2 |
| Fuzzing | libFuzzer | [AFL++](https://github.com/AFLplusplus/AFLplusplus) as an external tool, AGPL: never link | |
| Record and replay debugging | [rr](https://github.com/rr-debugger/rr) on Linux | | Dev tool |

## 🔥 Profilers: which one answers my question?

| Question | Use first | Then | Platform |
|---|---|---|---|
| Why did this frame spike? | [Tracy](https://github.com/wolfpld/tracy) | `perf` | All desktop, Android |
| Which function burns CPU? | `perf record`, [Hotspot](https://github.com/KDAB/hotspot) | [samply](https://github.com/mstange/samply), [FlameGraph](https://github.com/brendangregg/FlameGraph) | Linux |
| Same, on Windows | Windows Performance Analyzer, [PerfView](https://github.com/microsoft/perfview) | Superluminal (paid), VTune | Windows |
| Same, on Apple | Instruments | samply | macOS, iOS |
| Same, on CPU-vendor counters | Intel VTune, AMD uProf | `perf stat` | Desktop |
| Did this PR get slower? | **Callgrind instruction count** | nanobench | CI, Linux |
| Cache misses? | `perf stat`, `perf c2c` for false sharing | Cachegrind | Linux |
| Who allocates, and who leaks? | [heaptrack](https://github.com/KDE/heaptrack) | Massif, Tracy memory | Linux |
| Struct padding and layout? | `pahole` from [dwarves](https://github.com/acmel/dwarves) | `-Wpadded` | Linux |
| Why is the binary large? | [Bloaty](https://github.com/google/bloaty) | Link map | All |
| Why is the build slow? | `-ftime-trace`, [ClangBuildAnalyzer](https://github.com/aras-p/ClangBuildAnalyzer) | [include-what-you-use](https://github.com/include-what-you-use/include-what-you-use) | Clang |
| Scheduling or kernel stalls? | [bpftrace](https://github.com/bpftrace/bpftrace), `perf sched` | Tracy context switches | Linux |
| What did the GPU draw? | [RenderDoc](https://github.com/baldurk/renderdoc) | PIX, Xcode Metal debugger | All desktop, Android |
| Why is the GPU slow? | PIX, NVIDIA Nsight Graphics, Radeon GPU Profiler | Vendor tools | By GPU |
| Mobile GPU and power? | Android GPU Inspector, Arm Performance Studio, Snapdragon Profiler | Xcode | Mobile |
| Why did the player's GPU crash? | [DirectX Dump Files](https://devblogs.microsoft.com/directx/directx-dump-files-are-now-released/) in PIX | Vendor tools | Windows |
| GPU tests with no GPU? | [WARP](https://devblogs.microsoft.com/directx/warp-is-now-redistributable-with-your-windows-applications/), lavapipe | | CI |
| Network behaviour? | `ag` net stats, Wireshark | `tc netem` for latency and loss | All |

[Optick](https://github.com/bombomby/optick) last saw a push in 2024 and [google/orbit](https://github.com/google/orbit) is archived, so Tracy is the default.

### Profiler rules for agents

- **Measure a Release-with-debug-info build,** with frame pointers on. Never profile a Debug build.
- **Profile the same scripted scene every time,** so before and after are comparable.
- **Report p50, p99 and worst frame.** An average hides stutter.
- **Use instruction counts for CI** because they are stable. Use wall time and hardware counters to confirm a real win.
- **Check for profiler overhead.** Tracy zones stay out of inner per-entity loops.
- **Compile instrumentation out of shipping builds.**
- **`ag profile` should wrap the common cases** and return JSON, so agents do not need to parse each tool.
