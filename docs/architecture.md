# Architecture

## Factorio load stages

Factorio separates mod execution into stages. Keep those boundaries visible in the repository.

| Stage | Root entry point | Responsibility |
|---|---|---|
| Settings | `settings.lua`, `settings-updates.lua`, `settings-final-fixes.lua` | Declare and adjust mod settings |
| Prototype/data | `data.lua`, `data-updates.lua`, `data-final-fixes.lua` | Define and modify prototypes |
| Runtime | `control.lua` | Register events and implement behaviour during a save |
| Migration | `migrations/` | Update saved prototype references or persistent state between mod versions |

Only create the entry points a mod actually needs. The root files are recognised by Factorio and must remain at the mod root.

## Root entry points and modules

The root files are the composition points:

- `control.lua` loads runtime modules and makes runtime event registration discoverable.
- `data.lua` loads prototype modules for the initial data stage.
- `data-updates.lua` and `data-final-fixes.lua` are added only when their later position in the data lifecycle is required.
- Settings-stage entry points are added only when the mod defines settings.

Factorio supports nested Lua modules through `require`. Keep the root entry points in place and put additional code in directories such as `runtime/` and `prototypes/`.

Do not split code just because a file has reached an arbitrary line count. Start simple, then split along stable responsibility boundaries.

## Runtime organisation

When runtime code grows, organise it by cohesive system or responsibility. Possible modules include GUI, scheduling, entity lifecycle, player state, compatibility and event handling. These are examples, not mandatory directories.

Prefer explicit module interfaces and local variables. Avoid global namespaces and hidden require-order dependencies.

Register event handlers during control-stage loading. Use `script.on_init` for initial persistent-state setup and `script.on_configuration_changed` for version/configuration reconciliation. Respect the restrictions on `script.on_load`; it is not a general-purpose initialisation callback.

Use Factorio's `storage` table for persistent runtime state in Factorio 2.x. Do not use the legacy `global` table for new code.

## Prototype organisation

Keep prototype definitions in the data stage. For a small mod, a single `data.lua` is fine. As content grows, extract modules under `prototypes/`.

Choose grouping based on the mod:

- Group by feature/domain when a feature's entities, items, recipes and technologies usually change together.
- Group by prototype type when the mod has a large, regular catalogue and that makes the definitions easier to navigate.

Do not force every mod into the same internal prototype taxonomy.

## Compatibility

Keep optional-mod integrations isolated from core behaviour. The template uses `compat/` for data-stage or runtime integration modules; load only the relevant module when the optional mod is present. Check that a remote interface exists before calling it.

Declare dependencies accurately in `info.json`; dependency order can affect when prototypes are available. Avoid scattering mod-name checks throughout unrelated modules. A dedicated compatibility module is appropriate once there are several integrations.

## Save compatibility and migrations

Treat internal prototype names and persistent-state shapes as compatibility contracts once saves have been released publicly.

- Avoid renaming prototypes after release unless there is a clear benefit.
- Add JSON migrations when prototype references need to be renamed or replaced.
- Add Lua migrations when saved runtime state needs transformation.
- Test upgrades using an existing save as well as new-game startup when a change can affect saves.

A migration is not a substitute for normal initialisation. Keep migration logic explicit and document why it is needed.

## Packaging boundary

The `.modfiles` file is the explicit allowlist for the published ZIP. Development material such as documentation, tests, tools, GitHub workflows and agent instructions must not be included.

When a new Factorio-recognised directory, asset directory or root stage file is introduced, update `.modfiles` and verify the resulting ZIP.
