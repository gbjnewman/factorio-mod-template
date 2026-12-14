# Runtime modules

This directory is optional. Factorio does not automatically load arbitrary Lua files here; load them from the root `control.lua` with `require("runtime.module_name")`.

Use it when runtime behaviour has grown beyond a small, readable `control.lua`. Group modules by cohesive responsibility or gameplay system. Avoid creating one-file-per-function structures.

Keep event registration easy to find. A module should have a clear interface and should not depend on hidden load order unless that dependency is documented. Persistent runtime state belongs in Factorio's `storage` table.

Only Lua files under this directory are included in the published ZIP.
