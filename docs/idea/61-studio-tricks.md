# 🏆 61. Tricks from the best studios

**What great teams worked out, as blocks and defaults anyone can use.** One line for the idea, one for the evidence, one for what we build. Facts were read on 2026-12-30 from talks, slides, posts and interviews. Rows marked *abstract* rest on a talk's summary only.

These games are references for techniques. AnyGame copies no names, characters, art or levels ([contributing](../../CONTRIBUTING.md)).

## What they share

| Pattern | Seen at | For us |
|---|---|---|
| **One field, read by everything** | Sucker Punch's wind, Rockstar's cloud map, Nintendo's sound | [Shared world fields](62-imagination-lab.md#6-one-field-every-sense) |
| **Keep the recipe, not the result** | Media Molecule, Guerrilla | [Procedural everything](54-procedural-everything.md) |
| **A machine does the first draft, a person finishes it** | CD Projekt's dialogue, Motion Twin's rooms, FromSoftware's jump links | Generators write files that can be edited |
| **A rough map for deciding, a fine one for moving** | Digital Extremes, Factorio, Valve | `ai.tacmap` |
| **Sleep, and wake on an event** | Factorio, Riot | `ecs.sleep` |
| **Play one room at a time** | Valve, Bungie, Respawn | `ag proto` |
| **Publish what failed** | Media Molecule, Factorio, Bungie | [Decision records](../decisions/README.md) |

## Mechanics and feel

| Trick | Who | Why it works | Our block |
|---|---|---|---|
| **Three rules, endless combinations.** Elements change materials, elements change elements, materials never change materials | [Nintendo](https://www.thumbsticks.com/gdc-17-breath-of-the-wild-science-lies) | The third rule keeps the table small | `gameplay.stim` |
| **Lies are fine if they are consistent** | Nintendo, same talk | Players learn any rule that holds | Tuning over physics |
| **If it moves, physics moves it.** Mixing animated and simulated parts broke constantly | [Nintendo](https://www.gamedeveloper.com/programming/how-nintendo-did-the-impossible-with-tears-of-the-kingdom-s-physics-system) | No object with endless mass | A lint for moving bodies |
| **Learn, use, twist, prove** | [Nintendo](https://www.gamedeveloper.com/design/the-secret-to-i-mario-i-level-design) | A whole lesson in one level, with no text | Level template |
| **Hit-stop is a system.** It changes with damage, distance and type, and has a cap | [Sakurai](https://sourcegaming.info/2015/11/11/thoughts-on-hitstop-sakurais-famitsu-column-vol-490-1/) (fan translation) | Weight without slowing play | `feel.hitstop` |
| **Whole pixels, with the fraction kept aside** | [Extremely OK Games](https://maddymakesgames.com/articles/celeste_and_towerfall_physics/index.html) | Nothing overlaps, so nothing shakes | `physics2d.kinematic` |
| **Ten small kindnesses** | [Extremely OK Games](https://maddymakesgames.com/articles/celeste_and_forgiveness/) | Hard, and still fair | `input.buffer`, on by default |
| **Give players what they need for attacking** | [id Software](https://gdcvault.com/play/1024940/Embracing-Push-Forward-Combat-in) (*abstract*) | Aggression becomes safe | Drops tied to how an enemy fell |
| **A faster player needs faster enemies and bigger rooms** | [id Software](https://www.gamedeveloper.com/design/q-a-evolving-the-combat-design-of-id-software-s-i-doom-eternal-i-) | Speed removes threat | Level sizes relative to player speed |
| **Cancel windows found by playing** | [PlatinumGames](https://www.gamedeveloper.com/design/how-platinum-designed-and-tuned-i-nier-automata-i-to-feel-good) | Feel is not in a spec | Practice room in every kit |
| **No attack that cannot be dodged after seeing it** | [PlatinumGames](https://www.platinumgames.com/official-blog/article/1924) | Losing is the player's own | Check on each timeline |
| **Thirty small tweaks to a dull shooter** | [Vlambeer](https://www.gamedeveloper.com/design/vlambeer-co-founder-shares-advice-on-building-better-action-games) | Each is tiny, together they sing | A set of switches, with comfort limits |
| **Quantise sound effects to the beat** | [Mizuguchi](https://blog.eu.playstation.com/2017/10/20/classic-levels-deconstructed-tetsuya-mizuguchi-musician-adam-freeland-dissect-rez-infinites-area-5) | Anyone sounds musical | `audio.clock` |
| **Take impact from sound when the camera must stay still** | [Santa Monica, explained by other developers](https://blog.playstation.com/2022/10/04/game-developers-explain-what-makes-god-of-war-2018s-combat-tick/) | Many targets stay readable | One impact budget over four senses |
| **Design from the limit.** Few sprites per line, so hiding instead of shooting | [Kojima](https://www.theregister.co.uk/2009/03/26/gdc09_hideo_kojima_keynote/) | A new genre | [Museum of limits](62-imagination-lab.md) |

## Enemies and friends

| Trick | Who | Our block |
|---|---|---|
| **Tougher enemies look smarter.** With the same brain, "very intelligent" rose from 8 % to 43 % of testers | [Bungie](https://www.jmeiners.com/shamans/papers/ai/the_illusion_of_intelligence.pdf) | Enemy lifetime is a measured number |
| **Split by time.** Code owns the next 30 seconds, the designer owns the next three minutes | [Bungie](https://www.engadget.com/2011-07-14-half-minute-halo-an-interview-with-jaime-griesemer.html) | `ai.brain` and `ai.director` |
| **Vision narrows with distance, and takes a second to fill** | [Naughty Dog](https://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter34_Human_Enemy_AI_in_The_Last_of_Us.pdf) | `ai.perception` default |
| **Enemies do not notice a friend while you hide.** The one allowed lie | [Naughty Dog](https://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter35_Ellie_Buddy_AI_in_The_Last_of_Us.pdf) | Companion preset |
| **Objects say what they offer, people stay simple** | [Wright](https://qrg.northwestern.edu/papers/Files/Programming_Objects_in_The_Sims.pdf) | `gameplay.smartobjects` |
| **AI can play the player's game too well** | [Wright](https://www.pcgamer.com/games/the-sims/will-wright-says-the-original-sims-ai-was-actually-too-good-almost-anything-the-player-did-was-worse-than-the-sims-running-on-autopilot) | A test: autopilot against player |
| **Distance along the path, not in a line,** decides ahead or behind | [Valve](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf) | `ai.nav.flow` |
| **10,000 people from 40 real brains** | [Ubisoft](https://www.gdcvault.com/play/1022411/Massive-Crowd-on-Assassin-s) (*abstract*) | `sim.lod` |
| **Jump links made from the map, for each body size** | [FromSoftware](https://www.gamebusiness.jp/article/2022/09/09/20734.html) (Japanese) | `ai.nav.links` |

## Worlds and pictures

| Trick | Who | Our block |
|---|---|---|
| **Place 100,000 plants on the GPU in about 0.25 ms,** each point deciding alone | [Guerrilla](https://www.guerrilla-games.com/read/gpu-based-procedural-placement-in-horizon-zero-dawn) | [`pcg.place`](54-procedural-everything.md) |
| **Hills as triangles.** Over or around is a choice, and each top reveals something | [Nintendo](https://gist.github.com/idbrii/e39fe96279aa1670319bfa521d907399) (notes, second hand) | Level lint: what can be seen from here |
| **Fog, cloud and light from a few small maps** | [Rockstar](https://advances.realtimerendering.com/s2019/slides_public_release.pptx) | `render.atmosphere` |
| **Three fog samples, blue noise, and time** | [Playdead](https://loopit.dk/rendering_inside.pdf) | [Look stack](53-look-stack.md) |
| **Triangular noise on every rounded target** | [Playdead](https://loopit.dk/banding_in_games.pdf) | On by default |
| **A light for each character** | [Arc System Works](https://www.gdcvault.com/play/1022031/GuiltyGearXrd-s-Art-Style-The) (*abstract*) | `render.material.toon` |
| **3D rig, tiny 2D sprites, with normal maps** | [Motion Twin](https://www.gamedeveloper.com/production/art-design-deep-dive-using-a-3d-pipeline-for-2d-animation-in-i-dead-cells-i-) | [Sprite baker](59-assets-from-code.md) |
| **Dots pinned to the world, not the screen** | [Pope](https://web.archive.org/web/2020/https://forums.tigsource.com/index.php?topic=40832.msg1363742) | `render.post.dither` |
| **Two pipelines are better than one compromise,** phone and console | [HoYoverse](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi) (Japanese slides) | [Rungs](52-graphics-ladder.md) |
| **Price a bake in waiting time and patch size.** Baked light would have cost up to 110 GB on disk | [id Software](https://advances.realtimerendering.com/s2025/content/SOUSA_SIGGRAPH_2025_Final.pdf) | Every bake reports minutes and megabytes |
| **Light for a fixed camera with radiance cascades** | [Grinding Gear Games](https://github.com/Raikiri/RadianceCascadesPaper) | `render.gi` for 2D and top-down |

## Online

| Trick | Who | Our block |
|---|---|---|
| **Fog of war on the server, for walls too.** From half the frame to under 2 %, and less to send | [Riot](https://technology.riotgames.com/news/demolishing-wallhacks-valorants-fog-war) | `net.spotting` |
| **Peeker's advantage is a formula** | [Riot](https://technology.riotgames.com/news/peeking-valorants-netcode) | `ag net peek` |
| **Two worlds in lockstep:** the true one, and a throwaway that hides delay | [Factorio](https://www.factorio.com/blog/post/fff-302) | `net.lockstep` |
| **When overloaded, slow time in small steps** | [CCP](https://www.eveonline.com/news/view/introducing-time-dilation-tidi) | `shard.overload` |
| **Prediction the ability author never sees** | [Blizzard](https://www.gdcvault.com/play/1024653/Networking-Scripted-Weapons-and-Abilities) (*abstract*) | [Declared abilities](64-declare-the-game.md#online-one-file-both-sides) |
| **Plan to be wrong by ten times.** Traffic reached 50 times the target | [Niantic](https://cloud.google.com/blog/products/containers-kubernetes/bringing-pokemon-go-to-life-on-google-cloud) | Load test with a queue |
| **Strangers who can only help** | [thatgamecompany](https://www.shacknews.com/article/75483/interview-jenova-chen-looks-back-at-journey) | Co-op preset with no harm |
| **A like, and no dislike** | [Kojima Productions](https://www.gamedeveloper.com/game-platforms/kojima-details-the-subtly-social-gameplay-of-i-death-stranding-i-) | `social.async` |

## Story

| Trick | Who | Our block |
|---|---|---|
| **Assume anyone can be killed,** and keep one more way to tell it | [Larian](https://pcgamer.com/games/baldurs-gate/baldurs-gate-3-has-at-least-24-ways-shadowheart-can-hurl-the-main-macguffin-at-you-as-part-of-larians-new-vegas-style-n1-system-for-plot-oblivious-players-it-might-be-even-more) | A check that removes each person and item in turn |
| **Failing moves the story on** | [Supergiant](https://www.gamedeveloper.com/design/how-supergiant-weaves-narrative-rewards-into-i-hades-i-cycle-of-perpetual-death) | `narrative.run` |
| **Generate the plain version of 35 hours of dialogue scenes,** then edit | [CD Projekt](https://www.pcgamer.com/most-of-the-witcher-3s-dialogue-scenes-was-animated-by-an-algorithm) | [Cutscenes](67-cutscenes-and-video.md) |
| **Events per metre walked, not per minute** | [Valve](https://www.gamedeveloper.com/design/the-cabal-valve-s-design-process-for-creating-i-half-life-i-) | Level report |
| **Same number, kinder words.** "Half" became "double, then normal" | [Blizzard](https://www.gamedeveloper.com/game-platforms/gdc-blizzard-s-core-game-design-concepts) | A label for the player beside each value |

## Deciding and making

| Trick | Who | Our tool |
|---|---|---|
| **Interesting decisions:** a trade-off, depending on the situation, with enough known | [Meier](https://www.gamedeveloper.com/design/gdc-2012-sid-meier-on-how-to-see-games-as-sets-of-interesting-decisions) | Options everybody or nobody picks are flagged |
| **Double it, or cut it in half** | [Meier](https://www.gamedeveloper.com/game-platforms/analysis-sid-meier-s-key-design-lessons) | `ag tune --double` |
| **Change one number and study it** | [Bungie](https://www.gdcvault.com/play/1012211/Design-in-Detail-Changing-the) (*abstract*) | `ag balance diff` |
| **A hundred tiny prototypes, most thrown away** | [Respawn](https://www.gamedeveloper.com/design/understanding-i-titanfall-2-i-s-action-block-level-prototyping-process) | `ag proto new`: keep, merge or drop |
| **Keep the old version beside the new, with a switch** | [Carmack](https://web.archive.org/web/2013/http://www.altdevblogaday.com/2011/11/22/parallel-implementations/) | Two providers for one interface |
| **Bored testers throw cups** | [Valve](https://pcgamer.com/how-fidgeting-playtesters-convinced-valve-to-drastically-shorten-half-life-alyxs-intro) | A boredom signal in playtests |
| **Bug reports know where they happened,** and the world itself holds the to-do list | [Nintendo](https://gist.github.com/idbrii/e39fe96279aa1670319bfa521d907399) (second hand) | Issues pinned to places |
| **Every map, every platform, every morning** | [FromSoftware](https://www.gamebusiness.jp/article/2022/09/09/20734.html) (Japanese) | `ag soak --all-maps` |
| **Bots trained on real play guess how hard a level is** | [King](https://www.gwern.net/doc/reinforcement-learning/imitation-learning/2018-gudmundsson.pdf) | `ag playtest`, from recordings people agreed to share |
| **10,000 tests, most of them tiny** | [Rare](https://www.sambuz.com/doc/automated-testing-for-multiplayer-game-ai-automated-ppt-presentation-901544) | Test pyramid in every kit |
| **All game logic in script, release made ahead of time** | [Capcom](https://www.docswell.com/s/CAPCOM_RandD/KW1NQ1-RE2023) (Japanese slides) | [No penalty for Lua](64-declare-the-game.md#no-penalty-for-lua) |

## Lessons that say no

| Tried | Result | Who |
|---|---|---|
| More threads for a small system | 0.5 to 0.39 ms, for 30 times the processor use. Memory was the limit | [Factorio](https://www.factorio.com/blog/post/fff-421) |
| Real fluid flow in pipes | Depended on build order. A simple shared pool was better | [Factorio](https://www.factorio.com/blog/post/fff-416) |
| Randomness and moods for enemies | Players could not see them | [Bungie](https://www.jmeiners.com/shamans/papers/ai/the_illusion_of_intelligence.pdf) |
| In-between frames for 2D-style animation | Smoother, and it looked wrong | Arc System Works, from the speaker's slides (their site was down on 2026-12-30) |
| An auction house in a loot game | [Players checked it first and played second](https://pcgamer.com/diablo-3-reaper-of-souls-loot-system-designed-to-cut-the-legs-out-from-the-auction-house) | Blizzard |

## Patents to know about

**Not legal advice. Ask a lawyer before relying on a row.** Dates are Google Patents' estimates.

| Idea | State |
|---|---|
| Rivals who rise in rank by beating the player | [In force, about 2036](https://patents.google.com/patent/US10926179B2/en). **No first-party block** |
| Summoning a creature that then fights for you | [Granted 2025](https://patents.google.com/patent/US12403397B2/en), claims rejected on review in 2026, not final when read |
| Reply wheel with fixed places for tone | [About 2029](https://patents.google.com/patent/US8082499B2/en) |
| Smart ping messages | [In force](https://patents.google.com/patent/US11097189B2/en), and [pledged free of charge](https://www.ea.com/commitments/positive-play/accessibility-patent-pledge), with conditions |
| Matchmaking that pushes purchases | [About 2035](https://patents.google.com/patent/US9789406B2/en). We would not build it anyway ([no regrets](31-no-regrets.md)) |
| Playing during loading, arrows to the goal, sanity meters | [Expired](https://patents.google.com/patent/US5718632A/en) [in](https://patents.google.com/patent/US6200138B1/en) [each case](https://patents.google.com/patent/US6935954B2/en) |

## Could not be confirmed

Popular claims we leave out: exact blade counts for Ghost of Tsushima's grass, Rocket League's physics numbers, how Hades picks its lines, and the internals of THE FINALS and Enshrouded. No talk video was watched, only slides, transcripts and pages.
