# Testing

The default CI checks are intentionally lightweight:

- Compile every Lua file with a Factorio-compatible Lua 5.2 syntax checker.
- Run the Python standard-library tests for the package builder.
- Build and validate the exact Factorio ZIP layout.

These checks do not prove that the mod behaves correctly inside Factorio.

For meaningful runtime behaviour, add a small Factorio headless test mod/scenario and run it against the intended Factorio version. Prefer a few focused integration cases that protect real behaviour over a large collection of low-value assertions.

For pure Lua logic, keep functions independent of Factorio globals where practical so they can be tested separately. Do not introduce a third-party test framework until its benefits justify the maintenance cost.
