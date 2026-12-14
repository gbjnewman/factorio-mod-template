# Factorio Mod Template

A practical starting point for Factorio 2.1 mods by **pybren**.

This repository is a GitHub template, not a framework. It provides a small, working foundation for metadata, Lua compatibility checks, packaging, CI, documentation and AI-assisted development. Add architecture only when the mod needs it.

## Start a new mod

1. On GitHub, select **Use this template → Create a new repository**.
2. Rename the mod in `info.json`. The internal name must be lowercase and use hyphens or underscores.
3. Update the matching keys in `locale/en/base.cfg`.
4. Set the title, description, author, Factorio version and dependencies in `info.json`.
5. Replace this README with the new mod's purpose, features, settings and credits.
6. Replace the starter changelog entry with the mod's actual first release notes.
7. Choose a licence. Copy the full licence text into a file named `LICENSE`; `LICENSE.template` is only a reminder, not a licence.
8. Add a thumbnail and Mod Portal listing material when preparing to publish.
9. Review `.modfiles` whenever you add a new kind of game file or directory.
10. Delete setup-only checklist items from `TODO.md` when complete.

The template defaults to Factorio 2.1 and uses `base >= 2.1`. Change those deliberately if the project has a different compatibility target.

## Repository layout

```text
.
├── .github/                 # CI, issue forms and pull-request template
├── compat/                  # Optional-mod integrations (add as needed)
├── docs/                    # Architecture, development, release and rationale
├── locale/en/               # Player-facing text
├── prototypes/              # Optional data-stage modules (add as needed)
├── runtime/                 # Optional runtime modules (add as needed)
├── tests/                   # Packaging tests and guidance for game tests
├── tools/                   # Development-only scripts; never shipped
├── AGENTS.md                # Instructions for AI coding agents
├── TODO.md                  # Current project work
├── .modfiles                # Explicit allowlist for the published mod ZIP
├── control.lua              # Factorio runtime entry point
├── data.lua                 # Factorio prototype entry point
├── info.json                # Mod metadata
└── changelog.txt            # Factorio changelog
```

Factorio entry points stay in the repository root. The `runtime/`, `prototypes/` and `compat/` directories are optional places for modules loaded explicitly with `require`; they are not alternative mod roots.

## Local checks

Requirements: Python 3.10+ and Lua 5.2.

Check Lua syntax:

```bash
find . -type f -name '*.lua' -not -path './.git/*' -print0 | xargs -0 -r -n 1 luac5.2 -p
```

Run the packaging tests:

```bash
python3 -m unittest discover -s tests -p 'test_*.py' -v
```

Build and validate the Factorio ZIP:

```bash
python3 tools/package_mod.py
```

The ZIP is written to `dist/<mod-name>_<version>.zip`. It contains one top-level folder named after the mod and version. Development documentation, tests, CI files and tools are excluded by the `.modfiles` allowlist.

## CI and releases

Pull requests and pushes to `main` run Lua 5.2 syntax validation, packaging tests and a package build. CI uploads the validated ZIP as an artifact.

CI does **not** publish to the Factorio Mod Portal. Publishing is an explicit release operation; follow [the release guide](docs/release.md).

## Project guidance

- [Architecture](docs/architecture.md)
- [Development and testing](docs/development.md)
- [Release checklist](docs/release.md)
- [Template design rationale and research](docs/template-design.md)
- [AI agent instructions](AGENTS.md)
