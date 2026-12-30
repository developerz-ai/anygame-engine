# Continuous work

**Proves:** AI-first and no-fork. Runs alongside every phase. **Read:** [extending](../idea/05-extending.md), [scripting and tools](../idea/11-scripting-modding-tools.md), [AI-first](../idea/12-ai-first.md).

| Track | Standing rule |
|---|---|
| CLI | Every new capability is an `ag` command with JSON output, listed in the [catalogue](../idea/69-developer-experience.md) |
| MCP | Exposes the same commands as the CLI, with no separate logic |
| Live viewer | Changes nothing that is not also a command |
| Modding and workshop | Mods use the same package mechanism as game content, with fewer permissions |
| Lifecycle | Each phase adds its part of [idea to distribution](../idea/25-idea-to-distribution.md): planning primitives from Phase 0, `distribute` adapters from Phase 1 |
| One-prompt eval | Each kit adds a genre playbook and a [one-prompt](../idea/26-one-prompt-to-game.md) eval scored by a bot |
| Flywheel | Every game's friction can become a block, fix or playbook update through the opt-in [flywheel](../idea/27-flywheel.md) |
| Docs | Markdown with runnable examples that CI executes |
| Conformance | Every interface ships a suite any replacement must pass |
| Museum | Every sample game ever shipped still builds, is finished by a bot and loads its old saves, on every release ([the regression rule](../idea/63-kernel-for-games.md#1-the-rule-about-regressions)) |
| Vocabulary | A new word in the [declaration layer](../idea/64-declare-the-game.md) needs two real games that wanted it. Unused words are removed |
| Generated code | [Regenerate and compare](../idea/65-patterns-and-generated-code.md#rules-for-a-generator) in CI |
| Budgets | Each module declares CPU, GPU and memory budgets. CI fails on regression |
| Clean-room | Every contribution follows [CONTRIBUTING.md](../../CONTRIBUTING.md) |
