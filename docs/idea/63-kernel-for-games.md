# 🧬 63. The kernel for games

**AnyGame is one engine for any game, the way Linux is one kernel for any computer.** One small core that runs on almost anything, thousands of parts anyone can write or swap, many distributions for different people, and no owner who can take it away. Nobody asks what Linux "is for". Nobody should have to ask which games AnyGame is for.

**It is an engine, not an operating system.** Games made with it run on Linux, Windows, macOS, phones, consoles and in the browser ([platforms](30-platforms.md)).

| Linux does not ask | AnyGame does not ask |
|---|---|
| Is this a phone or a supercomputer? | Is this one screen or a planet? [Seven dials](55-any-game-any-dimension.md) |
| Which programs will you run? | Which genre? No genre is written into the kernel |
| Which desktop do you like? | Which look? [Glyphs to photoreal](52-graphics-ladder.md) |
| Who are you? | A first game or a studio, a person or an agent |

Linux earned its place over 30 years, and AnyGame has no engine code yet. This page is what every other page is designed towards, and it names the parts still missing. As of 2026-12.

## The same shape

| Linux | AnyGame | State in the design |
|---|---|---|
| Kernel | [Six-part kernel](04-kernel.md), about 30k lines | Designed |
| Userspace programs | Games | |
| System calls, a stable promise to programs | Public ports and schemas, a stable promise to games | Designed, stronger rule below |
| Drivers | [Adapters](05-extending.md#adapters-the-shape-of-every-integration): Vulkan, Jolt, Steam, a console | Designed |
| [Virtual File System: one interface, many filesystems side by side](https://docs.kernel.org/filesystems/vfs.html) | Ports: one interface, many adapters side by side | Designed |
| Distributions | Kits, and complete community distributions | Kits designed, distributions new |
| Package manager and repositories | Package registry with semver and lockfiles | Designed |
| `/proc`, `strace`, `perf` | `ag query`, `ag trace`, `ag profile` | `ag trace` is new |
| Pipes and small tools | `ag` commands with JSON in and out | Designed |
| Manual pages | `ag describe`, playbooks | Designed |
| POSIX | Conformance suites per port | Designed |
| Long-term support releases | LTS releases | New |
| Runs from watches to supercomputers | [Every device](56-every-device.md), every [kind of game](55-any-game-any-dimension.md) | Designed |

## What to copy

### 1. The rule about regressions
Linux forbids changes that make a working application [work worse or stop working on a newer kernel](https://docs.kernel.org/admin-guide/reporting-regressions.html), so that people feel safe updating. The same rule here:

> **If a game worked on the old engine and does not work on the new one, the engine is wrong.**

It does not matter that the game relied on something undocumented. The fix goes in the engine, or the change is reverted. Its test is a museum: **every sample game ever shipped is kept, built and played by bots on every release.**

### 2. Mechanism, not policy
The kernel provides ways to do things and does not decide what should be done. It has clocks, not a game loop. It has Worlds, not levels. Policy lives in kits, where a game can change it.

### 3. Be honest about which side is stable
Linux keeps its interface to programs stable, and [refuses to promise a stable interface inside the kernel](https://docs.kernel.org/process/stable-api-nonsense.html), so the inside can improve. AnyGame draws the line at the port:

| Stable, for years | Free to change any day |
|---|---|
| Port structs, schemas, save and wire formats, command protocol | Everything behind a port |
| `ag` command names and JSON fields | Kernel internals, scheduler, storage layout |
| Error codes | Error wording |

### 4. Distributions
Most people never install "Linux". They install a distribution somebody assembled for them. **A distribution is a kernel version, a set of modules, defaults, tools and a community,** published as one package.

| Example, not a promise | For |
|---|---|
| Pixel | Small 2D games, retro looks, tiny builds, jam speed |
| Arena | Competitive online games, deterministic, strict budgets |
| Frontier | Huge open worlds, streaming, high-end rendering |
| Classroom | Teaching: fewer options, more explanation |
| Studio-internal | One company's tools, art path and platforms |

A kit starts one genre. A distribution is a whole way of working, and anybody can publish one without asking.

### 5. Everything can be inspected
On Linux you can look inside a running system with standard tools. Here every running game answers the same questions: what exists, what changed, who changed it, what it cost. `ag trace` follows one command from input to pixel, the way `strace` follows a program.

### 6. Long-term support
Linux picks some releases for [longer maintenance, usually starting with two years and extended when there is interest](https://www.kernel.org/category/releases.html). A game in live service needs the same. Proposed: one LTS release per year once the engine is stable, bug and security fixes only, two years minimum.

### 7. Many owners
No single company can close Linux. MIT already means nobody can close AnyGame either. Still to design before the first stable release: public maintainers per module, a written way to become one, and decisions recorded in the open.

## Why every developer would want it

People do not switch engines for a feature list. They switch when the first hour is better, the bad day is better, and leaving is easy. **Each reason below is a promise with a test, and none is true until its test passes.**

| Who | What they hate today | Our promise | Test |
|---|---|---|---|
| **First-time maker** | Hours of setup before anything moves | One command, no question, something playable | Under 60 s on a clean machine, timed in CI |
| **Coding agent** | Hidden state, clicking, vague errors | Everything is text and commands, and errors carry the fix | [A small model finishes real tasks](64-declare-the-game.md#proof) |
| **Solo developer** | Paying in size and speed for things they never use | [Pay only for what loads](21-small-and-fast.md) | An empty 2D game under 5 MB |
| **2D developer** | 2D as an afterthought in a 3D engine | 2D is its own renderer and its own physics | No 3D code in a 2D build |
| **Engine programmer** | Forking to change one thing | Every part can be wrapped or replaced | A stranger's module becomes the default |
| **Studio** | Surprise fees and forced upgrades | [MIT, no fees, pin a version for ever](31-no-regrets.md) | An old project rebuilds from its lock file |
| **Online team** | Netcode added at the end | [Client and server from one file](64-declare-the-game.md#online-one-file-both-sides) | A leak does not compile |
| **Artist** | Waiting for imports and bakes | Change a file, see it in the running game | Under 2 s from save to screen |
| **Modder** | Closed formats | The game's own content uses the public path | A total conversion with no special tool |
| **Player** | Stutter, huge downloads, waiting | [No shader stutter, small patches, fast start](57-smart-loading.md) | The scripted route has no hitch |
| **Teacher** | Accounts, licences, heavy machines | Offline, free, runs on an old laptop | A class works with no internet |

**The hardest one is trust.** It comes from shipped games, honest benchmarks with the losing rows left in, and years of not breaking anything. No page can claim it in advance.

## What not to copy

| Linux | Here | Why |
|---|---|---|
| Large kernel with drivers inside | Small kernel, everything else outside | A game ships its engine, so size reaches the player |
| GPL | MIT ([decision 007](../decisions/007-mit-no-required-services.md)) | Consoles and stores need private linking |
| Many ways to do each common thing | One recommended default, many alternatives | Agents guess less when there is one obvious path |
| Learning by asking an expert | The error carries the fix | The main user is an agent |
| Years before desktops were easy | Playable game from the first command | People stay when the first hour works |

## Can it really build anything?

**When a game cannot be built, the engine is wrong, not the game.** The missing extension point is a bug, and it is fixed for everyone.

**"Anything" means no architectural wall, not no work.** The kernel must never be the reason a game cannot exist. Content, taste, time and money remain the team's side of the bargain ([thesis](01-thesis.md#what-any-game-honestly-means)).

The claim is tested, not declared:

| Test | Passes when |
|---|---|
| **Smallest** | A one-screen game ships under the [2D size target](13-engineering-practices.md) and contains no 3D code |
| **Largest** | A persistent zone world runs on the same kernel binary interface |
| **Strangest** | Once a year, an outside developer picks a game idea we did not plan for. It is built with no kernel edit, or the missing extension point is published as a bug |
| **Museum** | Every past sample game still builds, plays and loads its old saves |
| **Stranger's module** | A community adapter beats a first-party one in a public conformance and speed run, and becomes the default |
| **Departure** | A team exports its game's content and data, and opens it in another tool |

## Gaps this page adds to the plan

| Gap | Goes to |
|---|---|
| Regression rule and the museum | [Continuous work](../build/continuous.md), from the first sample game |
| Distribution package type | [Extending](05-extending.md), after two kits exist |
| `ag trace` | [Phase 0 CLI](../build/phase-0-08-ag-cli.md), first version follows one command through systems |
| LTS and governance | [Open questions](../build/open-questions.md) |
