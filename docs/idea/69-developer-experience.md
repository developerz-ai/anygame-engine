# 🧰 69. Developer experience: every command and script

**One command for each intention, and each one says what to do next.** This page is the full catalogue of `ag`, the habits every command keeps, and the scripts a project gets for free. Other pages explain the features. This one owns the names.

Planned design as of 2026-12. Nothing exists yet. "Phase" is when the first version should land.

## The feeling to aim for

```console
$ ag new ember_maze
  ember_maze/ created. 3 files. Playing in a window and at http://localhost:4100
$ # the agent edits game.luau. The game is still running.
  12:04:10  wraith.speed 7.5 -> 8.5   reloaded in 0.3 s
            wins 62 % -> 41 % (100 seeds), 38 deaths at the east corridor, was 3
$ ag verify
  9 of 9 steps green. Shippable for: web, linux, windows, android
```

No account, no questions, no configuration, no window to click in. **The first minute decides whether anyone stays.**

## What every command keeps

| Habit | Shape |
|---|---|
| **Speaks to people and machines** | Plain text for people, `--json` with a stable shape for agents |
| **Short by default** | A verdict and the next step. `--full` for the rest, written to a file |
| **Errors are instructions** | Code, place, cause, and a `fix:` that can be run |
| **Tells what comes next** | The last line is the most useful next command |
| **Can be tried first** | `--dry-run` shows the changes. Anything that writes can be undone with `ag undo` |
| **Same words everywhere** | `--on <device>`, `--seed`, `--at tick=N`, `--since <commit>` mean one thing in all commands |
| **Fast** | Under 50 ms to start. Only what is asked is loaded |
| **Safe to repeat** | Running it twice changes nothing more |
| **Works offline** | The network is used only by commands that say so |
| **Guesses kindly** | A typing mistake gets the nearest command |
| **Exit codes mean something** | 0 good, 1 the game has a problem, 2 the command was wrong, 3 the machine is missing something |
| **Free to script** | No prompt when no person is there |

## The commands

### Every day
| Command | Intention | Phase |
|---|---|---|
| `ag new <name>` or `ag new "<idea>"` | Start something playable | 0 |
| `ag dev` | Run the game, reload on save, show consequences. `--clients 2 --ping 80` for online | 1 |
| `ag check` | Is what I wrote valid? Under 5 s | 0 |
| `ag test [name]` | Does it still do what we said? | 0 |
| `ag verify` | Can this ship? The same command as CI | 1 |
| `ag fix [code]` | Apply the suggested repairs | 1 |
| `ag undo` | Take back the last command that wrote something | 1 |

### Understand
| Command | Intention | Phase |
|---|---|---|
| `ag brief` | What is this game, what changed, what is next? | 1 |
| `ag map` | Which features exist, and what connects them? | 1 |
| `ag context <feature>` | Everything one change needs, and no more. Richer [with `ulsp`](19-companion-tools.md#-universal-lsp-a-map-of-the-code-for-agents) | 1 |
| `ag find "<need>"` | Does a block, kit or trick for this exist? | 1 |
| `ag where "<thing>"` | Where does this go, or where is it? | 1 |
| `ag describe <name>` | How is this used? With an example that works | 0 |
| `ag explain <name>` | What did the engine add to my few lines? | 1 |
| `ag playbook <genre>` | How are games like this made? | 3 |

### Make
| Command | Intention | Phase |
|---|---|---|
| `ag add <kind> <name>` | Add one declaration, as text or JSON | 1 |
| `ag generate <kind> <name>` | A working draft with data, test and stand-in art | 0 |
| `ag add site` | A website, admin and leaderboards beside the game, [with Ultimate](71-all-in-one.md) | 4 |
| `ag tune <value>` | Find the number that gives this result | 2 |
| `ag idea` | Give me a mix worth trying | 3 |
| `ag proto new <idea>` | A tiny scene for one idea: keep, merge or drop | 1 |
| `ag rename`, `ag split`, `ag refactor` | Change names and structure everywhere at once | 1 |
| `ag eject <name>` | Give me the generated part as source | 1 |
| `ag holes` | What is still missing? | 1 |

### See and ask
| Command | Intention | Phase |
|---|---|---|
| `ag run --headless --ticks N` | Play without a screen, and give the final hash | 0 |
| `ag capture` | Picture, video, depth, IDs, or a text picture | 1 |
| `ag query "<question>" --at tick=N` | What was true at that moment? | 0 |
| `ag why <event>` | What caused this? | 1 |
| `ag whatif <change>` | What would happen, without changing a file? | 2 |
| `ag trace <command>` | Follow one input from finger to picture | 1 |
| `ag replay <file>` | Watch, step, go back, or stop where two runs differ | 2 |

### Judge
| Command | Intention | Phase |
|---|---|---|
| `ag playtest` | Can bots finish it, and where do they fail? | 1 |
| `ag balance` | Is something too strong or never chosen? | 2 |
| `ag profile` | What costs time, memory, bandwidth or loading? | 1 |
| `ag size` | What makes the download big? | 1 |
| `ag look compare <a> <b>` | Which picture is better? | 3 |
| `ag soak --all-maps` | What breaks after a night? | 3 |
| `ag stats` | Written against generated, tests, growth | 1 |
| `ag review design` | Questions a good designer would ask | 1 |
| `ag scorecard` | How good is it overall? | 3 |

### Build and ship
| Command | Intention | Phase |
|---|---|---|
| `ag build --on <device>` | Make it | 0 |
| `ag cook` | Prepare assets. Usually runs by itself | 1 |
| `ag port --to <device>` | What must change for this device? | 3 |
| `ag cert check` | Will the store accept it? | 4 |
| `ag release <stage>`, `ag publish` | Prepare, then send. A person approves the second | 4 |
| `ag patch`, `ag live`, `ag archive` | After launch | 4 |

### Look after
| Command | Intention | Phase |
|---|---|---|
| `ag doctor` | Is the machine and the project healthy? | 1 |
| `ag upgrade` | Move to a newer engine. Runs `ag migrate` | 1 |
| `ag migrate`, `ag db migrate` | Update code and content, or stored data | 0, 4 |
| `ag use <package>` | Add a package, showing its size, licence and permissions first | 1 |
| `ag bisect <test>` | Which change broke this? | 2 |
| `ag plan`, `ag status` | [Where are we, what is blocked?](25-idea-to-distribution.md) | 1 |
| `ag feedback`, `ag contribute` | Help the engine, [only when asked to](27-flywheel.md) | 4 |

**More specialised views** hang under one word each: `ag net`, `ag ai`, `ag physics`, `ag audio`. They follow the same habits.

## What `ag dev` does alone

| While you work | It |
|---|---|
| A file is saved | Reloads only what changed, and keeps the game's state |
| A value is changed | Plays 100 seeds in the background, and prints what became different |
| A picture is missing | Draws a labelled stand-in and lists it |
| An error happens | Pauses, shows the cause and the fix, and goes on when the file is saved |
| A phone is on the same network | Shows a code to scan, and the game runs there too |
| Nothing happens | Uses no processor time worth mentioning |

**The console is one page:** `http://localhost:4100/_ag` with the running game, entities, the timeline of the last minutes, costs, network and holes. It reads through the same protocol as the commands, so an agent can ask for everything a person can see. It is a [viewer, not an editor](../decisions/006-no-gui-editor-in-core.md).

## Scripts a project gets for free

`ag new` keeps the project small, so scripts appear with the first feature that needs them. All are thin and readable, and call `ag`.

| Script | Does |
|---|---|
| `tools/setup` | One command from a fresh clone to a running game. Safe to repeat |
| `tools/check` | What the commit hook and CI run. The hook covers only changed files |
| CI file | One job for pull requests, one each night with bots, soak and devices |
| `tools/<your own>` | Any language. `ag <name>` finds and lists it |

A game or a package adds a command by placing a file with a one-line description. It then has `--json`, `--dry-run`, help and completion **without writing them**.

## Tricks that make a tool loved

| Trick | Effect |
|---|---|
| **The first error, not the first hundred** | The rest are usually its children |
| **Remember what was fixed** | If the same mistake returns, the message says how it was solved last time |
| **Colour, sound and pop-ups only for people** | Agents get clean text |
| **A time estimate for anything over 2 s** | From earlier runs on this machine |
| **Results are kept** | An unchanged question is answered at once |
| **Share the work** | Cooked assets and compiled code are shared by the team, by content |
| **Reports as links** | A failed night gives a picture, a replay and a command, in one place |
| **Copy, paste, run** | Every example in the docs is run by CI, so it works |
| **Time to first fun is tested** | From nothing to playing, on a clean machine, every night |
| **No dead ends** | Each message ends with something you can do |

## Learning without reading

| Need | Way |
|---|---|
| First day | `ag new` puts one question in the console: "Make the wraith faster". Then the next |
| A new word | `ag describe` shows the smallest example that runs, then a larger one |
| "How did they do that?" | `ag explain` on any sample game |
| Coming from another engine | A page of "there you say, here you say" for Unity, Godot, Unreal, GameMaker, Roblox and Love |
| An agent with no memory | `llms.txt`, then `ag brief`. Under 3,000 tokens to start working |

## Proof

| Check | Passes when |
|---|---|
| First minute | From an empty machine to a running game in under 60 s on a home connection |
| Speed | Save to screen under 1 s for script and data, under 5 s for C++ |
| Same as CI | `ag verify` and CI never disagree on the same commit |
| No secrets in the names | An agent that has only `ag --help` finishes ten common tasks |
| Every error | A test runs each `fix:` line and checks that the error is gone |
| One word each | No two commands in this catalogue answer the same question. CI compares it with the real list |
| Quiet | `ag dev` on an idle game uses under 1 % of one core |
