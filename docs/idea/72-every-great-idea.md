# 🌍 72. Every great idea people put into games

**People have designed games for about 4,600 years, and good ideas do not expire.** This page collects the ones that lasted, from dice on a clay board to worlds shared by thousands, and says which block carries each. Use it to find a mechanic, or to mix two that have never met.

Written 2026-12-30. Linked facts were read as search extracts. **Everything without a link is common knowledge from memory,** so check before quoting a date or a "first". Ideas belong to everyone. Names, characters, art and text do not ([contributing](../../CONTRIBUTING.md)).

## Why people play at all

Two old lists still cover almost everything. Use them as a checklist: a game should be strong in two or three, not present in all.

| [Caillois, 1958](https://en.wikipedia.org/wiki/Man,_Play_and_Games) | In games | | [Hunicke, LeBlanc, Zubek, 2004](https://users.cs.northwestern.edu/%7Ehunicke/MDA.pdf) | |
|---|---|---|---|---|
| **Contest** | Skill against skill | | Challenge, competition | Obstacles, rivals |
| **Chance** | Dice, cards, loot | | Submission | A calm habit |
| **Pretending** | Being somebody else | | Fantasy, narrative, expression | Roles, stories, building |
| **Dizziness** | Speed, falling, spinning | | Sensation | Sound, touch, beauty |
| | | | Discovery, fellowship | Maps, friends |

## Before computers

| Idea | From | Why it lasts | Block |
|---|---|---|---|
| **A race with dice and safe squares** | [The Royal Game of Ur, about 2600 BC](https://www.britishmuseum.org/blog/top-10-historical-board-games) | Luck and choice in one move | `rng`, rules |
| **Two rules, endless depth** | [Go, over 2,500 years](https://en.wikipedia.org/wiki/Go_(game)) | Simple parts, rich positions | Rules, `ag balance` |
| **Different pieces, one goal** | Chess | Each move is a trade | `thing` tables |
| **Sowing: move many by moving one** | Mancala | The move changes the whole board | Rules |
| **Hidden hands and bluff** | Card games, poker | What you do not know matters most | [Visibility classes](35-client-server-models.md) |
| **Tricks, trumps and partners** | Whist, bridge | Talk through play alone | `kit.cardgame` |
| **Pushing your luck** | Dice games | Stop now, or once more? | `rng` with shown odds |
| **Tag, hide and seek** | Every playground | Roles that swap | `gameplay.state` |
| **A referee and hidden armies** | [The Prussian war game, 1824](https://en.wikipedia.org/wiki/Kriegsspiel) | Fog of war, orders rather than moves | `net.spotting`, `orders` |
| **Anything can be tried, a person judges** | [Braunstein, then tabletop role-playing](https://en.wikipedia.org/wiki/David_Wesely) | Freedom, and a world that answers | `ai.director`, `narrative` |
| **Trading and auctions** | Board games | Players set the prices | `economy` |
| **Deck building** | Modern card games | The engine you build is the game | Tables, rules |
| **Worker placement** | Modern board games | A place taken is a place lost | Rules |
| **Play together against the game** | Cooperative board games | Fellowship with real tension | `ai.director` |
| **The secret traitor** | Party games | Talk is the mechanic | `owner` fields |
| **Pinball: keep it alive** | Arcades before screens | Score, near misses, multiball | `physics2d`, feel |
| **The ride that builds and releases** | Roller coasters, theatre, magic | Tension needs rest | `ai.director` pacing |
| **Offside, shot clock, handicap** | Sport | Rules that force the good part to happen | `gameplay.tuning` |

For hundreds more from the table, with diagrams, see [Building Blocks of Tabletop Game Design](https://www.routledge.com/Building-Blocks-of-Tabletop-Game-Design-An-Encyclopedia-of-Mechanisms/Engelstein-Shalev/p/book/9781032985107).

## The video game ideas

### Moving
| Idea | Seen in | Block |
|---|---|---|
| A jump you can steer and cut short | Side-scrolling platformers | `physics2d.kinematic`, [forgiveness](61-studio-tricks.md#mechanics-and-feel) |
| Turning into a ball, or any second body | Metroidvanias | States |
| Swinging, gliding, climbing anything | Superhero and open-air adventure games | `physics.query`, stamina |
| The drift that charges a boost | Kart racers | `physics.vehicle`, `feel` |
| Rocket jumping: a weapon as a leg | Arena shooters | Forces as rules |
| Portals | Physics puzzlers | View links, `world.coords` |
| Gravity that changes | Planet hoppers | Gravity as a field |
| Moving only when time moves | Time puzzlers | `clock` per thing |

### Fighting
| Idea | Seen in | Block |
|---|---|---|
| Rock, paper, scissors under every system | Fighting and strategy games | `ag balance matrix` |
| Cancelling one move into the next | Fighting games | `timeline` windows |
| The parry: risk everything for a moment | Action games | `timeline`, `input.buffer` |
| Enemies who take turns | Third-person brawlers | Tokens, `ai.director` |
| Break the part, change the enemy | Hunting games | Hit zones, states |
| Health that comes back by attacking | Fast shooters | Effects |
| Lose your riches where you fell, and go back for them | Soulslikes | Persistent things |
| Bullets as patterns, a tiny hurtbox | Bullet hell | `timeline`, `render2d.batch` |
| Slow time as a resource | Third-person shooters | `clock` |

### Thinking
| Idea | Seen in | Block |
|---|---|---|
| Falling pieces and a filling well | Block puzzles | `rng.bag`, rules |
| Pushing, never pulling | Box puzzles | Rules, solver |
| The rules are blocks you can push | Word puzzles | Rules as things |
| Learn a language with no words | Line and symbol puzzles | [Teaching by levels](66-maps-levels-scenes.md) |
| Knowledge is the only key | Loop mysteries | `narrative` facts |
| Programming as play | Factory and assembly puzzles | Sandboxed functions |
| One more turn | Turn-based strategy | Overlapping goals |

### Building and living
| Idea | Seen in | Block |
|---|---|---|
| Dig anywhere, build anything | Block worlds | `world.voxel`, `ugc` |
| A line that feeds a line | Factory games | `sim.batch`, `sim.rules` |
| People with needs, objects with offers | Life simulations | `gameplay.smartobjects` |
| A park, and guests who judge it | Tycoon games | [The park example](70-custom-engines.md#the-same-kind-of-game-in-our-words) |
| Stories that write themselves | Colony simulations | [World memory](62-imagination-lab.md) |
| A small farm, one day at a time | Farm games | `world.environment`, calendars |
| Creatures to raise, trade and miss | Monster collectors, virtual pets | Tables, `persist`. [Check patents](61-studio-tricks.md#patents-to-know-about) |
| The game goes on without you | Idle games | Formulas, `job` |

### Exploring and telling
| Idea | Seen in | Block |
|---|---|---|
| A locked door you remember for ten hours | Metroidvanias | Graph of gates |
| A map you draw yourself | Exploration games | Map as an item |
| Follow the wind, not an arrow | Open worlds | [Shared fields](62-imagination-lab.md) |
| A new world each time you die | Roguelikes | `pcg`, seeds |
| Death moves the story on | Story roguelikes | `narrative.run` |
| Choices that come back later | Role-playing games | Facts with owners |
| Notes, ruins and corpses that tell what happened | Shooters with a past | Placed facts |
| The narrator reacts to you | Narrated games | `narrative.bark` |
| The game knows it is a game | Fourth-wall games | Facts about saves. Stay honest and harmless |
| No words at all | Quiet adventures | Look, sound, motion |

### Together
| Idea | Seen in | Block |
|---|---|---|
| Two on one sofa | Arcade and console classics | Split screen |
| Uneven teams, one against many | Asymmetric games | Rules per role |
| Ghosts of other players | Racing, soulslikes | `replay`, `social.async` |
| Messages left for strangers | Soulslikes | `social.async` |
| Forty people, one boss | Online role-playing games | Zones, `ai.director` |
| Player-run economies and wars | Space sandboxes | `economy`, `shard` |
| The shrinking circle | Battle royale | One rule that solves pacing |
| Lanes, waves and towers | Hero battle games | [The MOBA example](64-declare-the-game.md#online-one-file-both-sides) |
| Emotes instead of chat | Family games | Closed vocabulary |
| Players make the games | Creation platforms | `ugc`, packages |
| A crowd controls one character | Stream experiments | `command` with voting |
| Dance, swing, shout, draw | Motion and party games | `input` adapters |

### Feeling and rhythm
| Idea | Seen in | Block |
|---|---|---|
| Hits on the beat | Rhythm games | `audio.clock` |
| Music that grows with the action | Many | [`audio.music`](40-audio.md) |
| Screen shake, freeze, flash | Arcade | `feel`, with comfort limits |
| One sound that means safety | Survival horror | State music |
| Doing a chore beautifully | Cleaning, cooking, packing games | Feel first |

## Ideas that shaped how games are made
| Idea | Effect |
|---|---|
| Levels as data, apart from the program | Tools, then mods, then whole genres |
| Giving players the tools | Tower defence and hero battles grew from [player-made maps](11-scripting-modding-tools.md#modding-the-warcraft-iii-lesson) |
| Shareware: the first part free | Demos, then early access |
| Saving anywhere | Longer games, freer experiments |
| Difficulty and help as settings | More people finish |
| Playing on any device with one save | The device stops mattering |

## Mix two

**Most "new" games are two old ideas with one honest reason to be together.** Poker met a roguelike. Bingo met a colony. Golf met a dungeon.

```sh
ag idea                          # three mixes nobody has published in our library
ag idea --mix "sowing, stealth"  # one page: loop, risk, first test
ag proto new sowing_stealth      # play it in ten minutes
```

A mix is worth a prototype when it passes four questions:

| Question | Good sign |
|---|---|
| Does each idea fix a weakness of the other? | Chance makes a solved puzzle fresh |
| Can it be said in one sentence? | People repeat it to a friend |
| What does the player do every five seconds? | A verb, not a menu |
| What becomes possible that was not before? | A story players will tell |

**Then take one thing away.** The best designs here are short lists.

## Never been done, as far as we know

| Seed | Built from |
|---|---|
| A strategy game where orders travel by messenger, and can be intercepted | War game umpire, `job` with delay |
| A city whose streets are the melody you wrote | [Playable music](40-audio.md), `pcg.city` |
| A platformer where every past run is still there, as ground | Ghosts, `replay` as collision |
| An online world with one shared winter each year, remembered by the map | Seasons, shared fields |
| A detective game where the culprit is a bot that plays by the same rules | Hidden roles, `replay` |

More, with first tests and reasons to drop them, in the [imagination lab](62-imagination-lab.md). Search before believing any of them is truly new.

## Proof

| Check | Passes when |
|---|---|
| Carried | Every row's block exists in the [catalogue](23-primitives.md), or is listed as a gap |
| Small | Twenty rows, picked at random, are each built as a prototype in under 100 lines |
| Mixed | `ag idea` gives mixes that a person rates as "I would try this" at least one time in five |
| Original | Every sample uses its own names, art and story |
