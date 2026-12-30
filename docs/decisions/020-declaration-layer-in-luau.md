# 020 — Games are declared in a typed vocabulary inside Luau

Status: proposed
Date: 2026-12-30

## Context
The main author of a game is an AI agent, often a small one. The goal is that 90 to 98 % of even a complicated game's own logic needs no C++ ([declare the game](../idea/64-declare-the-game.md)). [Decision 014](014-wrap-solvers-and-languages.md) forbids inventing a language, and the [evidence](../idea/64-declare-the-game.md#what-the-evidence-says) agrees: models do badly with unknown syntax and with logic hidden in nested data, and well with a small, checked vocabulary.

## Decision
Provide a closed, typed vocabulary of kinds and verbs as ordinary Luau, and the same model as JSON edits. Both compile to one checked game model that runs as native C++. Rules are flat. Anything with a second condition is a Luau function using the same verbs. Every part can be wrapped, ejected or replaced.

## Alternatives
- A new language: why not, no training data, no tools, and it breaks decision 014.
- Data files only: why not, logic written as nested data was the worst case in the tests we read.
- Plain Luau against an engine API: the fallback, if the trial shows no gain.
- TypeScript compiled to Lua: why not first, its meaning differs from Lua in ways that surprise authors, and it adds a build step.

## Consequences
Accepted only after the trial in [open question 20](../build/open-questions.md). Until then no kernel work depends on it. The vocabulary has a size limit, and a word needs two real games.
