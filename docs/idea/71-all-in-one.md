# 📦 71. All in one package

**One install takes a game from an idea to its players, and keeps it alive afterwards.** Everything a game needs is in the box or has one recommended partner, already connected. Nothing is locked: each part can be left out or swapped.

Planned design as of 2026-12. "In the box" means planned for this repository, in the phase shown on the [build page](../build/primitives-by-phase.md).

## The whole journey

| Step | In the box | Recommended beside it, never required |
|---|---|---|
| **Have an idea** | `ag new "<idea>"`, [genre knowledge](26-one-prompt-to-game.md), prototypes | Any coding agent |
| **Write the game** | [Declarations](64-declare-the-game.md), Lua, C++ blocks, [patterns](65-patterns-and-generated-code.md) | [Universal LSP](19-companion-tools.md#-universal-lsp-a-map-of-the-code-for-agents), a code map for agents |
| **Build places** | [Drawings, generators, imports](66-maps-levels-scenes.md) | Tiled, LDtk, Blender |
| **Make art** | Shapes and textures from code, sprite baker, [stand-ins](24-project-organization.md#default-layout) | [ts23d](59-assets-from-code.md), Kubeez, human artists |
| **Make sound** | Mixer, music logic, sound from numbers | Any audio tool |
| **Tell a story** | [Scenes, dialogue, video](67-cutscenes-and-video.md) | Ink-style scripts |
| **Make it look good** | [Rungs from text to photoreal](52-graphics-ladder.md) | Upscalers from GPU makers |
| **Play together** | [Netcode, server, backend](09-online.md) | |
| **Test it** | Bots, replays, balance, soak, budgets | |
| **Have a website, accounts pages, admin** | Game API and data | **[Ultimate](https://github.com/developerz-ai/ultimate)**, below |
| **Translate and include everyone** | [Text, fonts, accessibility](42-ux-accessibility-localization.md) | Translation service |
| **Ship it** | [Builds for every device](56-every-device.md), stores, patches | Store accounts |
| **Run it** | Telemetry the player agreed to, events, support tools | Hosting of your choice |
| **End it well** | Offline mode, archive, server release | |

**Three sizes of the same box:** a jam game installs a kit and nothing more. An online game adds the backend. A live world adds the site, the fleet and the tools for a team. The first pays nothing for the third.

## The web side: bundle Ultimate

Most games need a page before they need a server: a landing page, news, a press kit, and later accounts and an admin screen. AnyGame does not build a second web framework for that. **[Ultimate](https://github.com/developerz-ai/ultimate) is the recommendation:** MIT, made for coding agents, from the same organisation, and with the same habits (one declaration, clear errors, one command that says "ready").

```sh
ag add site          # creates web/ with Ultimate, connected to this game
ag dev               # runs game, server, database and site together
```

| `ag add site` creates | From |
|---|---|
| Landing page with trailer, screenshots, store links | Captures made by `ag capture` |
| Playable demo in the page | The browser build |
| News and patch notes | The release notes of `ag release` |
| Press kit | Pictures, facts and logo from the project |
| Wiki of items, creatures, maps | The game's own tables, so it is never out of date |
| Account and profile pages | The game's `identity` |
| Leaderboards, match history, replays in the browser | Results that game servers publish |
| Admin: players, reports, refunds, events, translations | The same `policy` rules the game uses |
| Player support and bug reports | Crash reports with seed and replay |

Each line is optional, and any web stack can take Ultimate's place, because the connection is an ordinary HTTP API described by the game's schema. Ultimate's own limits apply: Bun and Postgres only, deployed as containers ([details](19-companion-tools.md#-ultimate-the-web-side-of-a-game)).

## Who owns the data?

**One owner for each fact.** Choose a shape at the start, and change it later with a migration.

| Shape | For | Accounts, saves | Match results | Money and items |
|---|---|---|---|---|
| **No server** | Single-player, jam, puzzle | On the device | None | None |
| **Site as backend** | Turn-based, idle, card, leaderboards | Ultimate, on Postgres | Sent to an Ultimate `action` | Ultimate, in a transaction |
| **Game backend plus site** | Shooters, MOBA, co-op | AnyGame `identity` and `persist` | Game server writes, the site reads | AnyGame `economy` |
| **World plus site** | MMO, live service | AnyGame, on Postgres | Replication layer and history | AnyGame `economy`, with a ledger |

| Rule | Why |
|---|---|
| **Nothing inside a match touches the web side** | A slow page must never slow a fight |
| **The site never decides a game result** | It shows what the server decided |
| **Types come from the schema** | A changed field breaks the build of the site, not the evening of the players |
| **One database server is fine, one schema for each owner** | Simple to run, and still clear |
| **The game works when the site is down** | [Offline first](49-single-player-offline.md) |

## Everything talks the same language

| Shared | Between |
|---|---|
| IDs and tables | Game, server, site, wiki, translations |
| Actions and rules for who may do what | Player, admin, bot, agent |
| `ag verify` and Ultimate's `x verify` | One result: can this ship? |
| Look: colours, fonts, logo | Game menus and site |
| Commands over MCP | An agent can run the game, the database and the site in one session |

## What we do not put in the box

| Left out | Why | Instead |
|---|---|---|
| Our own hosting, store or account | [No required services](../decisions/007-mit-no-required-services.md) | Adapters for any |
| A web framework | One exists that fits | Ultimate, or yours |
| A modelling or painting program | Good ones exist | Import, and assets from code |
| Kernel-level anti-cheat | [Our stance](09-online.md#fair-play-an-opinionated-stance) | Server decides, replays prove |
| An advertising or tracking kit by default | [No regrets](31-no-regrets.md) | A game may add its own |

## Proof

| Check | Passes when |
|---|---|
| One install | On a clean machine, one command prepares a game, a server, a database and a site |
| One session | An agent goes from a sentence to a playable web page with a leaderboard, using only `ag` |
| Leave things out | A build with no site and no server contains nothing of either |
| Swap | The leaderboard page works against a site written in another framework, through the same API |
| Site down | Matches start, finish and store results while the site is stopped |
| Changed field | Renaming a field in the game fails the site's build with the place and the fix |
