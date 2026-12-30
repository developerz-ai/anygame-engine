# 🔮 62. Imagination lab

**Ideas that AnyGame's architecture makes cheap and most engines make expensive.** None is built, tested or promised. Each one names what it rests on, the smallest spike that would prove it, and the result that should kill it. As of 2026-12.

Some have relatives in shipped games. The claim here is not "first", it is "cheap for any AnyGame project, because the parts already exist in the design".

## Why this list is possible

| Property of the design | What it unlocks |
|---|---|
| Several Worlds in one process ([kernel](04-kernel.md)) | Games inside games, time bubbles, scale jumps |
| Simulation never reads rendering ([visual modes](44-visual-modes.md)) | One game as pixels, sound, text or paper |
| Snapshots and input logs ([replay](47-layers-rejoin-replay-spectate.md)) | Proofs, ghosts, rewind, explanations |
| Everything derives from seeds ([procedural](54-procedural-everything.md)) | Worlds bigger than memory |
| Everything described by schema | Rules and tuning an agent can edit safely |
| Headless at many times real speed | Bots that search, not just test |

## Worlds

### 1. The arcade cabinet in the tavern
A complete single-screen maze game runs as its own World inside an MMO tavern. It has its own tick rate, its own look and its own rules. Patrons watch over your shoulder, and the high score is an item in the outer world. **One process, from the smallest kind of game to the largest.**

| | |
|---|---|
| Rests on | Multiple Worlds, looks as render presets, input routing |
| First spike | A 2D sample World drawn onto a quad in a 3D sample scene, each at its own tick rate |
| Drop it if | An idle nested World costs over 0.1 ms, or a snapshot of one leaks into the other |

### 2. Citizens as functions
Five million residents, none of them simulated. Each is a pure function: `where(seed, id, time)` gives home, job and position on a daily timetable. **Nobody exists until a player is close enough to notice.** Then the resident becomes a full entity in the right place, mid-errand. If the player changes their life, that one resident gains a stored difference. Everyone else stays a formula. A relative exists in print: [alibi generation](http://www.gameaipro.com/) gives a background person a history only once a player looks at them (Game AI Pro, volume 1, chapter 37).

| | |
|---|---|
| Rests on | Hierarchical seeds, simulation LOD, `persist` storing differences |
| First spike | One million residents on a road graph. Query any square, at any time, in any order |
| Drop it if | Queries need more than 1 ms for a visible district, or neighbours visibly contradict each other |

### 3. The powers of ten zoom
Galaxy, planet, street, room, circuit board, microbe, with no cut. Each scale is a separate World with its own units, so no float ever holds both a light year and a millimetre.

| | |
|---|---|
| Rests on | Nested reference frames, multiple Worlds, streaming |
| First spike | Three scales, hand-off at a matching silhouette, one continuous input |
| Drop it if | The hand-off needs hand-made art for every object |

### 4. The world that lived without you
Load a save after a month, and a month has happened. The engine replays the gap with statistical simulation, not every tick, and tells you as rumours, new graves, higher prices and a repaired bridge.

| | |
|---|---|
| Rests on | Three-band simulation LOD, event log, `world.population` |
| First spike | A ten-NPC village. Compare a fast-forward with a full simulation over the same month |
| Drop it if | Players read the changes as random. Offer it as an option, and never punish absence |

### 5. Desire paths
Where players walk, grass wears down and paths appear. Where they linger, a stall opens. Where they die, others avoid the place. The map is drawn by use.

| | |
|---|---|
| Rests on | Fields (idea 6), opt-in anonymous traces, `world.population` |
| First spike | Bot traffic wears a texture and lowers path cost for the next bots |
| Drop it if | It needs data players did not agree to share. Local-only must work too |

## Senses

### 6. One field, every sense
Wind, wetness, heat, sound, scent, light and foot traffic live in **one shared grid of simulated fields**. The renderer bends grass with the same wind that carries smoke, scent to a guard's dog and arrows off course. Rain darkens stone, makes steps louder and puts out fires, because all of them read `wetness`. Ghost of Tsushima already [shares one wind between cloth, particles, grass and leaves](https://blog.playstation.com/2021/01/12/how-stunning-visual-effects-bring-ghost-of-tsushima-to-life/). This widens that to every sense, and to gameplay.

| | |
|---|---|
| Rests on | A `world.fields` module, read by render, audio, AI and physics as data |
| First spike | One wind field driving grass, particles, a scent trail and an arrow |
| Drop it if | Systems need such different resolutions that sharing saves nothing |

This is the most useful idea here. It turns four separate fakes into one truth that players can learn and exploit.

### 7. Honest shadows
In stealth games, "hidden" is often a trigger volume that disagrees with the picture. Here the simulation keeps its own coarse light field from the same lamps the renderer draws. **If it looks dark, it is dark.** Shoot the lamp and both agree. A server can run it with no GPU.

| | |
|---|---|
| Rests on | Idea 6, light sources as simulation data |
| First spike | Compare the coarse field with rendered luminance at 1,000 random points |
| Drop it if | They disagree at more than 5 % of points players would call obvious |

### 8. The game you can hear
A look can replace visuals completely. In the audio look, walls hum by distance, enemies have voices in space, and the path forward has a tone. **A blind player and a sighted player can share a match.** It is a real way to play, not a menu narrator.

| | |
|---|---|
| Rests on | Looks as packages, spatial audio, haptics, [accessibility](42-ux-accessibility-localization.md) |
| First spike | A top-down room game finished by blind testers with no sighted help |
| Drop it if | Testers find it worse than a purpose-made audio game. Then learn from those |

### 9. The text look, eyes for agents
Any game can render to a grid of characters with a legend. A coding agent reads the level as text, for a fraction of the cost of a screenshot, and can point at `row 12, column 40`. Players get a terminal version for free.

```text
tick 480   legend: @ player  G guard(alert)  # wall  ~ water  * torch  . floor
####################
#..*.....G...~~~...#
#........|...~~~...#   G sees 6 cells, @ is 4 left and 2 down
#....@.......~~~..*#
####################
```

| | |
|---|---|
| Rests on | The `ascii` preset, `ag query`, schema names |
| First spike | An agent finds five planted layout bugs from text alone |
| Drop it if | Screenshots find more bugs per token |

**Build this first.** It is small, belongs in [Phase 1](../build/phase-1-2d.md), and helps every later phase.

## Proof and play

### 10. Levels that carry their own proof
Every generated level ships with the input log of a bot that finished it. Checking the proof is a replay, not a search. The same log gives a par time, a difficulty estimate and a hint system that knows a real solution.

| | |
|---|---|
| Rests on | Deterministic loop, input logs, solver bots |
| First spike | 10,000 seeds of a small dungeon, each stored with a verified log |
| Drop it if | Logs break with every small tuning change and cannot be regenerated overnight |

### 11. A run in a postcard
Seed, version and input log fit in a link or a QR code. A friend opens it and sees your exact run, takes over at any moment, or races your ghost. No upload, account or video needed.

| | |
|---|---|
| Rests on | Determinism, compact logs, browser build |
| First spike | A two-minute run in under 2 KB, opened in a browser |
| Drop it if | Balance patches make old postcards useless and pinning old versions is too heavy |

### 12. Why did I die?
Every event keeps a link to what caused it. After a death the game can answer: *torch went out → you stepped on gravel → guard heard → alarm → second guard cut the exit*. Players learn. Agents debug with the same query.

| | |
|---|---|
| Rests on | Typed events, tick log |
| First spike | `ag why <event>` prints a chain of at most six causes |
| Drop it if | Chains are too long to read and no simple rule shortens them |

### 13. Breeding levels overnight
Bots do not only test levels, they search for them. By morning there is a **map of levels**, sorted by difficulty and pace, with the best one in each square. A designer picks from the map and edits the winner.

| | |
|---|---|
| Rests on | Headless speed, level metrics, quality-diversity search |
| First spike | A 10 × 10 map for one platformer room generator |
| Drop it if | Designers prefer hand-made rooms in a blind test |

### 14. Last night's strangest moments
Bots play all night and keep the twenty moments least like anything seen before: a guard on a roof, a boat in a tree, a win in nine seconds. The developer starts the day with twenty short clips. Some are bugs, and some are the next feature.

| | |
|---|---|
| Rests on | Bots, replay, a novelty score over world state |
| First spike | Plant ten odd bugs, and see how many reach the top twenty |
| Drop it if | It finds fewer than random sampling |

## Direction

### 15. The taste dial
A person says "heavier" or "crunchier". Those words map to measured changes across hit-stop, camera, animation, sound and particles together. The agent moves the dial, shows three versions side by side, and the person picks.

| | |
|---|---|
| Rests on | Feel as data ([animation and feel](39-animation-camera-feel.md)), capture |
| First spike | Five words, one sword swing, a blind test that people match word to version |
| Drop it if | People agree no better than chance |

### 16. One mood track
A single authored curve, such as calm to dread, drives colour grade, fog, music layers, spawn pressure and wind at once. Everything breathes together because everything reads one number.

| | |
|---|---|
| Rests on | [Look stack](53-look-stack.md), adaptive [audio](40-audio.md), AI director |
| First spike | One corridor played with and without the track |
| Drop it if | Authors keep needing exceptions for every scene |

### 17. Take it apart
Assets [made from code](59-assets-from-code.md) already have named parts, pivots and sockets. So every machine can explode into a labelled diagram, be repaired bolt by bolt, break along its real joints, and show its insides as a cutaway, with no extra art.

| | |
|---|---|
| Rests on | Part hierarchy in the manifest, `physics.destruction` |
| First spike | One engine block: exploded view, assembly puzzle and break-up from the same file |
| Drop it if | Parts are too coarse to be interesting without a second modelling pass |

### 18. Load as weather
When a region gets crowded or a phone gets hot, the engine must do less. Let the world explain it: sea fog rolls in and draws the horizon closer, or night falls early. **A limit the player reads as mood** is better than a lower setting they read as a fault.

| | |
|---|---|
| Rests on | Thermal and load governor, atmosphere pass, server tick budget |
| First spike | Fog density tied to frame time. Ask players what changed |
| Drop it if | It affects fairness. Never in ranked play, and always shown in the debug view |

### 19. One world, unequal windows
A console player pilots the ship. A phone player is the navigator with the map. A browser visitor is a ghost who can only light candles. Each device gets the role that suits its screen and power, in one shared World.

| | |
|---|---|
| Rests on | Per-player looks, [visibility classes](35-client-server-models.md), [every device](56-every-device.md) |
| First spike | Two roles, two devices, one ten-minute scenario |
| Drop it if | The small role is a chore |

### 20. The frame-time auction
Each system bids for spare milliseconds with the improvement a player would notice. The governor buys the best value each second. When nothing moves, shadows win. In a fight, input latency and animation win.

| | |
|---|---|
| Rests on | Per-module budgets, a quality metric per system |
| First spike | Three bidders on a recorded route, compared with fixed settings by an image metric |
| Drop it if | Quality visibly flickers, or fixed presets score the same |

## Which to try first

| Order | Idea | Phase | Why |
|---|---|---|---|
| 1 | Text look (9) | 1 | Small, and makes every agent better |
| 2 | Levels with proof (10) | 1 to 2 | Turns random generation into a promise |
| 3 | Why did I die (12) | 2 | Same tool for players and debugging |
| 4 | One field, every sense (6) | 3 | Changes how worlds feel, and saves duplicate work |
| 5 | Citizens as functions (2) | 5 | The realistic route to huge living cities |
| 6 | Arcade cabinet (1) | 3 | The best single demo of "any kind of game" |

## Rules of the lab

- **An idea is not a plan.** It enters [the build](../build/README.md) only through a spike with a measured result.
- **Failed spikes are written down,** with the number that killed them.
- **No kernel edits.** An idea that needs one has found a missing extension point ([rule 5](01-thesis.md#design-rules)).
- **Check for patents before shipping a mechanic,** and check for prior games before calling it new.
- **Games can ignore all of it.**
