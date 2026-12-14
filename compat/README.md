# Compatibility modules

This directory is optional. Keep integrations with other mods separate from the mod's core behaviour.

Use a dedicated module when an integration has meaningful data-stage or runtime logic. Check that the target mod or remote interface is present before accessing its prototypes, settings or API. Keep shared core behaviour independent of optional mods.

Load data-stage compatibility from the appropriate data-stage entry point and runtime compatibility from `control.lua` or a runtime module. Do not load runtime-only APIs during the data stage.

Only Lua files under this directory are included in the published ZIP.
