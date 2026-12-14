# Instructions for AI coding agents

## Start here

Before changing anything, read:

1. `README.md`
2. `docs/architecture.md`
3. `docs/development.md`
4. `TODO.md`
5. The relevant source files and current tests

Use the repository as the source of truth. Do not assume that a previous conversation, a generated plan or a stale TODO entry describes the current implementation.

## Project constraints

- This is a Factorio mod. Keep Factorio's automatically loaded entry points (`info.json`, `control.lua`, `data.lua`, settings-stage files and other recognised root files) in the repository root.
- The default target is Factorio 2.1. Check `info.json` before assuming a version or dependency.
- Factorio Lua compatibility is based on the game's Lua 5.2 environment. Do not introduce syntax or standard-library calls that require a newer Lua version.
- Runtime persistent state belongs in Factorio's `storage` table. Do not introduce new uses of the legacy `global` table.
- Keep player-facing text in locale files. Do not hardcode UI text in Lua when it should be translated.
- Preserve save compatibility. Treat prototype renames, persistent-state changes and migrations as explicit engineering work.
- Keep optional-mod compatibility isolated and check that the optional mod or interface exists before using it.
- Keep development tools, tests and documentation out of the published ZIP. Update `.modfiles` when new game files or directories are introduced.

## Engineering approach

- Prefer the smallest correct change that solves the stated problem.
- Understand the existing design before proposing a new abstraction or moving files.
- Keep responsibilities cohesive. Split a module when it has a real, understandable responsibility boundary, not to meet an arbitrary file-size target.
- Avoid speculative frameworks, unnecessary dependencies, duplicate configuration and premature generalisation.
- Prefer local variables and explicit module interfaces. Avoid adding globals.
- Avoid per-tick work when a narrower event or `script.on_nth_tick` is appropriate.
- Consider multiplayer, save/load, configuration changes, mod compatibility and invalidated LuaObjects when relevant to the change.
- Do not change gameplay behaviour as part of a structural refactor unless explicitly requested.
- Do not add a test merely to increase test count. Tests should cover meaningful behaviour and likely regressions.
- Do not weaken, skip or fake a failing check. Report failures and their actual cause.

## Workflow

1. Establish the current repository state and inspect relevant code.
2. State material assumptions and risks before making a consequential change.
3. Make one coherent change at a time.
4. Run the smallest relevant checks, then the full CI-equivalent checks when practical.
5. Inspect the final diff and confirm that packaging still contains the intended files.
6. Report exactly what changed, what was tested, what failed and what remains.

Do not claim that CI, Factorio runtime tests or an in-game test passed unless the corresponding result was actually observed.

Do not publish a Mod Portal release, create a public release, change repository settings or make an irreversible external change without explicit authorisation.

Do not silently hand work to another agent or service. Keep the user informed about the tools and execution path when that affects responsibility or verification.

## Documentation and TODO

- Update documentation when implementation or established project decisions change.
- Keep `TODO.md` current. Remove completed items; do not leave stale work marked as pending.
- Record durable design decisions and the reason for them. Do not document guesses as facts.
- Keep documentation concise and useful to the next maintainer.
