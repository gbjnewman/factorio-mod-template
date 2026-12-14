# Template design rationale

This template is based on Factorio's documented load/package model and a review of several public modding projects. The examples informed the design; their code and licences have not been copied.

## Primary constraints

1. Factorio's recognised entry points remain in the mod root.
2. Nested Lua modules are loaded explicitly with `require`.
3. Settings, prototype/data and runtime code remain separate.
4. Save compatibility is treated as a first-class concern.
5. Optional-mod integrations have a clear home.
6. The published ZIP is built from an explicit allowlist.
7. The default CI is useful but small; in-game integration tests are added when warranted.
8. Release publication is explicit rather than an automatic side effect of pushing code.

## Sources reviewed

- [Factorio 2.1 Mod Structure](https://lua-api.factorio.com/latest/auxiliary/mod-structure.html) — authoritative description of recognised files, directories and ZIP naming.
- [Factorio 2.1 Data Lifecycle](https://lua-api.factorio.com/latest/auxiliary/data-lifecycle.html) — explains settings, prototype, runtime and migration stages.
- [Logistic Train Network source](https://github.com/0ptera/Logistic-Train-Network) — an example of keeping root entry points while separating prototype modules, runtime systems, graphics, locale and migrations. Its public repository history is not treated as a current Factorio 2.1 implementation reference.
- [Factorio Milestones source](https://github.com/Wiwiweb/FactorioMilestones) — a current, mid-sized example with a small root `control.lua`, runtime modules, presets, settings, locale and migrations.
- [Cerys: Moon of Fulgora source](https://github.com/danielmartin0/Cerys-Moon-of-Fulgora) — a larger content mod that keeps compatibility integrations in a dedicated `compat/` directory and separates data-stage and runtime entry points.
- [Mining Drones source](https://github.com/Klonan/Mining_Drones) — an asset-heavy mod illustrating how a `data/` subtree can group prototype code and its associated assets.
- [Factory Planner source](https://github.com/ClaudeMetz/FactoryPlanner) — a large project with separated backend/UI modules and named test suites, including Factorio headless integration tests. Its custom self-hosted CI and extensive test runner are not copied into this general template.
- [Factorio Standard Library 2.1 Continued](https://github.com/goakiller900/stdlib2) — useful examples of Lua 5.2 validation, style guidance, organised tests and separate CI responsibilities. Its extensive library-specific harness is not copied into this general template.
- [Alans-Factory Mod Template](https://github.com/Alans-Factory/mod-template) — a current Factorio 2.1 starter example; its explicit package file list informed this template's allowlist approach. Its automatic publication-on-push workflow was deliberately not adopted.
- [Faketorio](https://github.com/JonasJurczok/faketorio) — an older project illustrating the value of testing behaviour inside Factorio. It is a design reference, not a recommended current dependency.

## Decisions made from the research

- Use `runtime/` rather than `scripts/` for runtime modules in this template. Several established mods use `scripts/`; this template chooses a name that clearly distinguishes game-runtime code from development tools in `tools/`.
- Use `prototypes/` for extracted data-stage modules. A project may instead use a `data/` subtree when it groups data scripts and assets together; the package allowlist supports both.
- Use `compat/` for optional-mod integrations once they become substantial enough to isolate.
- Keep the template's default CI smaller than the test infrastructure of large mods. Add a Factorio headless suite when the mod has important runtime behaviour that warrants it.
- Keep release publication manual by default. A template should not silently publish a new Mod Portal release on every push.

## Deliberate non-goals

- No mandatory framework or third-party Lua dependency.
- No fixed architecture for every gameplay system.
- No automatic Mod Portal publishing.
- No default headless Factorio download on every CI run.
- No requirement to create every possible Factorio stage file or directory.
- No `src/` directory that moves Factorio's root entry points.

The goal is a maintainable starting point, not a pre-built software platform.
