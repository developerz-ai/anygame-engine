# 📚 60. The bookshelf

**Most hard problems in games are already solved in a book, and many of the best ones are free.** This page says which book to open for which problem, what each one teaches, and which engine block should carry the idea.

As of 2026-12-30. Editions, contents and free status were checked on author or publisher pages, except entries marked *recalled*. No paid book was read in full for this page: ideas come from contents pages, abstracts and free chapters, in our own words.

## Free to read is not free to copy

AnyGame is MIT. **Ideas may be used. Text and code follow their own licence.**

| Source | Code may go in this repo? |
|---|---|
| [Game Programming Patterns](https://gameprogrammingpatterns.com/contents.html), [Crafting Interpreters](https://craftinginterpreters.com/) | Yes, code is MIT. The prose is not |
| [Ray Tracing in One Weekend](https://raytracing.github.io/) | Yes, public domain |
| [Filament](https://google.github.io/filament/Filament.md.html), [pbrt-v4](https://pbr-book.org/) | Yes, Apache 2.0 with notice |
| [Inigo Quilez articles](https://iquilezles.org/articles/) | Snippets are MIT. Whole shader artworks are not |
| [vkguide](https://vkguide.dev/) | Yes, MIT |
| [LearnOpenGL](https://learnopengl.com/) | **No.** Non-commercial licence |
| [Khronos Vulkan Tutorial](https://docs.vulkan.org/tutorial/latest/) | **No.** Share-alike |
| [Game AI Pro](https://www.gameaipro.com/), GPU Gems, Gaffer on Games | Link and learn. Write our own version |

Never link or use a pirated copy.

## The first twelve

A coding agent that knows these can answer most questions. **Eight are free to read.**

| # | Book | Free? | Open it for |
|---|---|---|---|
| 1 | [Game Programming Patterns](https://gameprogrammingpatterns.com/contents.html), Nystrom | Yes | The shape of gameplay code |
| 2 | [Data-Oriented Design](https://www.dataorienteddesign.com/dodbook/), Fabian | Yes, reduced | Many entities, slow frames |
| 3 | [Game Engine Architecture, 4th ed.](https://www.gameenginebook.com/toc.html), Gregory | Paid | The map of a whole engine |
| 4 | [3D Math Primer](https://gamemath.com/), Dunn and Parberry | Yes | Transforms, rotations |
| 5 | [Real-Time Collision Detection](https://realtimecollisiondetection.net/), Ericson | Paid | Touch, picking, rays |
| 6 | [Filament documentation](https://google.github.io/filament/Filament.md.html), then [Real-Time Rendering](https://www.routledge.com/Real-Time-Rendering/Akenine-Moller-Haines-Hoffman/p/book/9781138627000) | Yes, then paid | Materials and light |
| 7 | [Inigo Quilez articles](https://iquilezles.org/articles/) | Yes | Shapes, noise and colour from code |
| 8 | [Game AI Pro 1 to 3, and 2021](https://www.gameaipro.com/), ed. Rabin | Yes | Shipped answers to AI problems |
| 9 | [Gaffer on Games](https://gafferongames.com/), Fiedler | Yes | Timesteps and netcode |
| 10 | [Procedural Content Generation in Games](https://www.pcgbook.com/), Shaker et al. | Yes | Generators and how to judge them |
| 11 | [Game Balance](https://www.routledge.com/Game-Balance/Schreiber-Romero/p/book/9781498799577), Schreiber and Romero | Paid, with a [free course](https://gamebalanceconcepts.wordpress.com/) | Any game with numbers |
| 12 | [The Art of Game Design](https://www.routledge.com/The-Art-of-Game-Design-A-Book-of-Lenses-Third-Edition/Schell/p/book/9781138632059), Schell | Paid | The questions to ask |

## Which book solved this?

| Problem | Open first | Then |
|---|---|---|
| Too many entities | Data-Oriented Design | [Algorithms for Modern Hardware](https://en.algorithmica.org/hpc/) (free) |
| Stacks jitter, joints explode | [Catto's solver comparison](https://box2d.org/posts/2024/02/solver2d/) (free) | [Ten Minute Physics](https://matthias-research.github.io/pages/tenMinutePhysics/index.html) (free) |
| Cloth, rope, jelly, water | Ten Minute Physics | [Position-based dynamics survey](https://matthias-research.github.io/pages/publications/PBDTutorial2017-CourseNotes.pdf) (free) |
| Default material and light | Filament | [Physically Based Rendering](https://pbr-book.org/) (free) |
| Cheap water, grass, sky, god rays | [GPU Gems 1 to 3](https://developer.nvidia.com/gpugems/gpugems/contributors) (free) | GPU Pro, GPU Zen |
| The newest rendering | [Advances in Real-Time Rendering](https://advances.realtimerendering.com/) (free slides) | GPU Zen |
| Shapes, palettes, repetition | Inigo Quilez | [Texturing and Modeling](https://shop.elsevier.com/books/texturing-and-modeling/ebert/978-1-55860-848-1) |
| Plants | [The Algorithmic Beauty of Plants](https://algorithmicbotany.org/papers/#abop) (free) | PCG in Games |
| Everyone attacks at once | Game AI Pro 1, chapter 28 | [AI for Games](https://www.routledge.com/AI-for-Games-Third-Edition/Millington/p/book/9781138483972) |
| Believable choices | Game AI Pro, utility chapters | Behavioral Mathematics for Game AI |
| Grids, hexes, paths, maps | [Red Blob Games](https://www.redblobgames.com/) (free) | AI for Games |
| Dungeon that feels designed | [Procedural Generation in Game Design](https://www.routledge.com/Procedural-Generation-in-Game-Design/Short-Adams/p/book/9781498799195), chapter 9 | PCG in Games |
| Emergent stories | [Procedural Storytelling](https://www.routledge.com/Procedural-Storytelling-in-Game-Design/Short-Adams/p/book/9781138595309) | [Designing Games](https://tynansylvester.com/book/) |
| Choosing a netcode model | Gaffer on Games | [Multiplayer Game Programming](https://www.informit.com/store/multiplayer-game-programming-architecting-networked-9780134034300) |
| Online world backend | [Hare, volumes I to III](https://leanpub.com/development-and-deployment-of-multiplayer-online-games-vol1) | [Designing Virtual Worlds](https://mud.co.uk/richard/DesigningVirtualWorlds.pdf) (free) |
| Hundreds of sounds | [Game Audio Programming 3](https://www.routledge.com/Game-Audio-Programming-3-Principles-and-Practices/Somberg/p/book/9780367348045) | Volume 4 and 5 |
| Sound with no samples | Designing Sound, [patches free](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/8375/designing_sound.zip/index.html) | [Theory and Technique of Electronic Music](http://msp.ucsd.edu/techniques.htm) (free) |
| The jump feels wrong | [Swink's article](https://www.gamedeveloper.com/design/principles-of-virtual-sensation) (free), then [Game Feel](https://shop.elsevier.com/books/game-feel/swink/978-0-12-374328-2) | [Game Anim](https://www.gameanim.com/book/) |
| The camera clips or sickens | [Real-Time Cameras](https://shop.elsevier.com/books/real-time-cameras/haigh-hutchinson/978-0-12-311634-5) | Game AI Pro 1, chapter 47 |
| Economy runs away | [Game Mechanics](https://www.informit.com/store/game-mechanics-advanced-game-design-9780321820273) (sample chapters free) | Game Balance |
| The loop is dull | The Art of Game Design | Uncertainty in Games, [A Theory of Fun](https://www.theoryoffun.com/) |
| Players get lost | [The Level Design Book](https://book.leveldesignbook.com/) (free, and readable by agents) | [An Architectural Approach to Level Design](https://www.routledge.com/An-Architectural-Approach-to-Level-Design/Totten/p/book/9781003863205) |
| Scope is slipping | Designing Games | [Agile Game Development](https://www.informit.com/store/agile-game-development-build-play-repeat-9780136527817) |

## The tricks, shelf by shelf

Each line is an idea to build, not a summary of the book. Entries already in [thirty years of tricks](20-tricks-30-years.md) are left out.

### Engine
| Idea | From | Block |
|---|---|---|
| Player and AI issue the same commands, which gives undo, replay and netcode at once | Game Programming Patterns | `command` |
| New kinds of things are data, not classes | Same | `prefab`, [declarations](64-declare-the-game.md) |
| Being in a table is the condition, so there is no `if` | Data-Oriented Design | Tag components |
| Far agents collapse into a small memory of themselves, and expand again | Same | `sim.lod` |
| Separate clocks for game, real time, animation and audio, each with pause and scale | Game Engine Architecture | `clock` |
| Console, debug drawing, debug camera and cheats are on by default in development | Same | `ag` dev tools |
| A placeholder generator for every asset type | Game Engine Gems 2 | `assets.placeholder` |
| Loose octree: moving objects rarely need reinserting | Game Programming Gems 1 | `math.spatial` |
| A state hash that updates by the change, not by a full scan | Game Programming Gems 4 | Desync checks |
| Measure first, then optimise the algorithm, then the cycles | [Abrash's Black Book](https://www.jagregory.com/abrash-black-book/) (free) | `ag bench` |
| Data-only packages created modding | [Game Engine Black Book: DOOM](https://fabiensanglard.net/gebb/index.html) (free, *recalled*) | Packages |

### Rendering
| Idea | From | Block |
|---|---|---|
| Few material sliders, and every combination plausible | Filament | `render.material` default |
| Lights in physical units, one camera exposure | Filament | `render.light` |
| Find the slowest stage before touching a shader | Real-Time Rendering | `ag profile --gpu` |
| An offline path tracer as the reference image | Physically Based Rendering | Cooker, image tests |
| Procedural textures must be filtered at the source, or they shimmer | Texturing and Modeling | `pcg.noise` |
| Roughness that changes with height gives valleys and peaks | Same (*recalled*) | `pcg.terrain` |
| Linear colour everywhere by default | GPU Gems 3 | Importer rules |
| Soft blends between simple shapes make organic forms | Inigo Quilez | SDF shapes |
| A robust offset stops rays hitting their own surface | Ray Tracing Gems (*recalled*) | `physics.query`, `render.rt` |

### Physics
| Idea | From | Block |
|---|---|---|
| Clean the mesh when cooking: weld points, fix T-joints, merge flat faces | Real-Time Collision Detection | Cooker lint |
| Many small steps beat many iterations | Catto | Solver defaults |
| Hash every body's position in CI, on every compiler and CPU | Catto | Determinism test |
| A detailed mesh rides inside a coarse soft one | Ten Minute Physics | `physics.soft` |
| Water as a height field that pushes objects and is pushed back | Same | `physics.fluid` |

### AI
| Idea | From | Block |
|---|---|---|
| Tokens limit who may attack | Game AI Pro 1, chapter 28 | `ai.director` |
| A person in the crowd gets a past only when someone looks | Game AI Pro 1, chapter 37 | `world.population` |
| Steering that scores every direction instead of adding forces | Game AI Pro 2, chapter 18 | `ai.crowd` |
| Pre-computed bounds that prune most of a path search | Game AI Pro 3, chapter 22 | `ai.nav` |
| Certainty rises with time, so sight is fair | Game AI Pro 2 | `ai.perception` |
| Accuracy as a difficulty dial | Game AI Pro 3, chapter 33 | `gameplay.tuning` |
| An AI scheduler with a time budget, able to stop anywhere | AI for Games | `ai.lod` |
| States that return to where they came from | Programming Game AI by Example | `ai.fsm` |

### Worlds and stories
| Idea | From | Block |
|---|---|---|
| Build loops, not trees, so dungeons have shortcuts and locks | Procedural Generation in Game Design | `pcg.dungeon` |
| Know when not to generate | Same | [Procedural rules](54-procedural-everything.md) |
| A generator is a seed, constraints and a score | PCG in Games | `pcg.check` |
| Keep story generators simple, and tie them to player choices | Procedural Storytelling | `pcg.story` |

### Online
| Idea | From | Block |
|---|---|---|
| Three states: the server's, the publishable one, the client's | Hare | [Visibility classes](35-client-server-models.md) |
| Game logic as a deterministic event loop: record inputs, replay the production bug | Hare | `replay` |
| Test under a simulated bad network every day | Multiplayer Game Programming | `ag net sim` |

### Sound
| Idea | From | Block |
|---|---|---|
| Sound is a process, not a file: fire, rain, engines from a few numbers | Designing Sound | `audio.synth` |
| Mix by importance to the player, not by volume | Game Audio Programming 3 | `audio.mix` |
| Rivers and roads are lines of sound, not points | Same | `audio.emitter.line` |

### Design
| Idea | From | Block |
|---|---|---|
| **The economy as a graph of flows, simulated before it is coded** | Game Mechanics | `economy.graph` |
| **Fit a cost curve, then list what is too strong for its price** | Game Balance | `ag balance` |
| Solve rock, paper, scissors for the best mix | Game Balance | `ag balance matrix` |
| Tune movement as attack, decay, sustain, release | Game Feel (*recalled*) | `feel` curves |
| Is it fun as a toy, before it has a goal? | The Art of Game Design (*recalled*) | Prototype check |
| Emotion gained, divided by attention and cost | Designing Games | Scope cutting |
| Start from the experience you want | [Game Design Workshop](https://www.routledge.com/Game-Design-Workshop-A-Playcentric-Approach-to-Creating-Innovative-Games/Fullerton/p/book/9781032607009) | [One prompt](26-one-prompt-to-game.md) |
| Where does the uncertainty come from? | Uncertainty in Games | Design review |
| Short wind-up for the player, long for the enemy, and a marked frame where the player may cancel | [Cooper's article](https://www.gamedeveloper.com/production/the-12-principles-of-animation-in-video-games) (free) | `timeline` |
| Prototype with paper and dice, then with bots | Challenges for Game Designers, [free course](https://gamedesignconcepts.wordpress.com/) | Rules-only prototype |

### Making games, and the people who did
| Idea | From |
|---|---|
| A thin slice through everything comes first | The Pragmatic Programmer (*recalled*) |
| Changing engine in the middle is the costliest risk | Blood, Sweat, and Pixels (*recalled*) |
| Honest review with no power to command | Creativity, Inc. (*recalled*) |
| Constraints shape a genre | Racing the Beam (*recalled*) |
| Doubt for years is normal | [Mechner's journals](https://www.jordanmechner.com/en/books/journals/) (*recalled*) |

## Blocks the shelf asked for

Ideas that this reading added to the plan because no doc had them.

| Block | What it does | Phase |
|---|---|---|
| **`economy.graph`** | Sources, sinks, converters and feedback loops as data, run headless for a simulated year in seconds | 4 |
| **`ag balance`** | Cost curves, payoff matrices, drop simulation, with outliers listed | 2 |
| **Context steering** | Smooth crowds with fewer deadlocks | 3 |
| **Alibi generation** | Lives for background people, on demand | 5 |
| **Line and area emitters** | Rivers, roads, crowds | 3 |
| **Audible set** | Which rooms can be heard from which, baked | 3 |
| **Mesh repair lint** | Broken meshes fail at cook time, not in play | 1 |
| **Design review** | `ag review design` asks the questions from these books, and records the answers | 1 |

## How an agent uses the shelf

1. Name the problem in one line, and find it in [which book solved this](#which-book-solved-this).
2. Read the free chapter or page itself. Do not answer from memory.
3. Check the code licence before copying a line.
4. Look for the block first with `ag find`. The idea may already be built.
5. Record the source next to the code: title, chapter, link.
