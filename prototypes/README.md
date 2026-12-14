# Prototype modules

This directory is optional. Factorio only loads the root data-stage entry points automatically. Load nested prototype modules from `data.lua` (or the appropriate updates/final-fixes entry point) with `require("prototypes.module_name")`.

Start with a small number of cohesive files. Group by feature/domain when that makes related prototypes easier to change together; group by prototype type when the mod has a large, regular catalogue. Do not create every possible subdirectory in advance.

Keep data-stage code separate from runtime code. Only Lua files under this directory are included in the published ZIP.
