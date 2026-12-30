# Phase 3: 3D desktop

**Proves:** mainstream 3D and client-server. **Depends on:** Phases 0 to 2, [open question](open-questions.md) 9. **Read:** [rendering](../idea/06-rendering.md), [simulation](../idea/08-simulation.md), [online](../idea/09-online.md), [client and server models](../idea/35-client-server-models.md), [next-gen techniques](../idea/17-next-gen-techniques.md), [NPCs and AI](../idea/36-npcs-and-ai.md), [mechanics](../idea/37-gameplay-mechanics.md), [physics](../idea/38-physics.md), [tactical shooters](../idea/48-tactical-shooters.md), [rejoin and spectating](../idea/47-layers-rejoin-replay-spectate.md).

## Build order

1. Full RHI on D3D12, Vulkan, Metal, and the shader toolchain.
2. Render graph, extract step, GPU-driven scene.
3. Desktop tier: meshlets, clustered lighting, probe GI, cascades. Follow the [frame order](../idea/53-look-stack.md) and [rungs 5 to 7](../idea/52-graphics-ladder.md). Every pass also writes motion vectors and a reactive mask.
4. 3D physics behind an interface, wrapping a Jolt-class library.
5. Animation with timeline events.
6. `net.replication`: prediction, lag compensation, relevancy, server fog.
7. `kit.fps` and `kit.thirdperson`, each with a small complete game.

## Exit checks

- A plugin adds a render pass with no engine source change.
- Physics backends are swappable and pass `physics.conformance`.
- No shader compilation happens during gameplay. A scripted run with an empty driver cache reports zero pipelines missing from the cooked list.
- Every material also draws without bindless resources, for the browser.
- One reference scene renders on every rung built so far, with no object missing.
- One file declares an online ability, and a build that would send a hidden field fails to compile.
- Empty 3D shipped binary is under 25 MB.
- A dedicated server runs headless with no render, audio or input modules.
- Headless bots complete a full `kit.fps` match in CI.
- The server sends a client no state that client cannot perceive, proven by a packet audit that includes sounds and effects.
- A client reconnects mid-match with correct state, including after a client crash.
- Same inputs at 30, 144 and 500 fps give identical movement and projectile paths.
- A delayed spectator relay cannot receive a tick before its configured delay.
- A modified bot client sending impossible commands gains nothing.
