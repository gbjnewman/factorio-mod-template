# Template design rationale

This template is based on Factorio's documented load/package model and a review of several public modding projects. The examples informed the design; their code and licences have not been copied.

## Primary constraints

1. Factorio's recognised entry points remain in the mod root.
2. Nested Lua modules are loaded explicitly with `require`.
3. Settings, prototype/data and runtime code remain separate.
4. Save compatibility is treated as a first-class concern.
5. The published ZIP is built from an explicit allowlist.
6. The default CI is useful but small; in-game integration tests are added when warranted.
7. Release publication is explicit rather than an automatic side effect of pushing code.

## Sources reviewed

- [Factorio 2.1 Mod Structure](https://lua-api.factorio.com/latest/auxiliary/mod-structure.html) — authoritative description of recognised files, directories and ZIP naming.
- [Factorio 2.1 Data Lifecycle](https://lua-api.factorio.com/latest/auxiliary/data-lifecycle.html) — explains settings, prototype, runtime and migration stages.
- [Logistic Train Network source](https://github.com/0ptera/Logistic-Train-Network) — an example of keeping root entry points while separating prototype modules, runtime systems, graphics, locale and migrations. Its public repository history is not treated as a current Factorio 2.1 implementation reference.
- [Factorio Standard Library 2.1 Continued](https://github.com/goakiller900/stdlib2) — useful examples of Lua 5.2 validation, style guidance, organised tests and separate CI responsibilities. Its extensive library-specific harness is not copied into this general template.
- [Alans-Factory Mod Template](https://github.com/Alans-Factory/mod-template) — a current Factorio 2.1 starter example; its explicit package file list informed this template's allowlist approach. Its automatic publication-on-push workflow was deliberately not adopted.
- [Faketorio](https://github.com/JonasJurczok/faketorio) — an older project illustrating the value of testing behaviour inside Factorio. It is a design reference, not a recommended current dependency.

## Deliberate non-goals

- No mandatory framework or third-party Lua dependency.
- No fixed architecture for every gameplay system.
- No automatic Mod Portal publishing.
- No default headless Factorio download on every CI run.
- No requirement to create every possible Factorio stage file or directory.
- No `src/` directory that moves Factorio's root entry points.

The goal is a maintainable starting point, not a pre-built software platform.
