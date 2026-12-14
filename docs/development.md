# Development

## Requirements

- Factorio version declared by `info.json` for in-game testing.
- Lua 5.2 compiler/interpreter for syntax validation.
- Python 3.10 or newer for the package builder and its tests.
- Git and GitHub CLI are useful for normal repository work but are not required by the package builder.

The game's Lua environment is based on Lua 5.2. Do not use a newer local Lua compiler as the only syntax check.

## Local checks

From the repository root:

```bash
find . -type f -name '*.lua' -not -path './.git/*' -print0 | xargs -0 -r -n 1 luac5.2 -p
python3 -m unittest discover -s tests -p 'test_*.py' -v
python3 tools/package_mod.py
```

The package builder writes a ZIP to `dist/` and verifies its top-level folder, metadata and archive integrity. The `dist/` directory is ignored by Git.

## Developing in Factorio

Use a development copy or link of the mod in the Factorio mods directory. Keep the repository itself as the source of truth; do not edit a copied release ZIP.

Test the relevant path in the game:

- Prototype changes: verify startup, placement/crafting/unlocking and localisation.
- Runtime changes: verify the event or interaction, multiplayer behaviour where relevant, and save/load.
- Settings changes: verify the setting scope and behaviour after changing it.
- Compatibility changes: test with the relevant optional mod present and absent.
- Migration changes: test both a new save and a save created by the previous released version.

Use Factorio's log and the first meaningful error to diagnose failures. Do not treat a successful Lua syntax check as proof that prototypes or runtime API calls are valid.

## Test scope

The default CI intentionally does not download and run the full Factorio headless engine. Add headless runtime tests when the mod's behaviour warrants them, and pin the Factorio version used by those tests. Keep the harness isolated under `tests/` and out of the published package.

Prefer focused tests for important behaviours and regressions. Avoid test suites whose maintenance cost exceeds the risk they reduce.
