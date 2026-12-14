# Release procedure

Releases are deliberate operations. A push to `main` runs CI but does not publish anything.

## Before a release

1. Confirm the intended changes are complete and the working tree is clean.
2. Confirm the target Factorio version and dependencies in `info.json`.
3. Increment `info.json.version` using the appropriate semantic version change.
4. Add a matching newest section to `changelog.txt`. Its version must exactly match `info.json`.
5. Update the README, locale, thumbnail and Mod Portal listing material where needed.
6. Review save compatibility and add/test migrations if required.
7. Run the local checks in [development.md](development.md).
8. Inspect the generated ZIP. It must contain one top-level folder named `<mod-name>_<version>` and only files needed by the mod.

## Publish

1. Merge the tested release changes into the intended release branch (normally `main`).
2. Create a GitHub Release/tag for the same version if you use GitHub Releases.
3. Upload the exact validated ZIP to the Factorio Mod Portal.
4. Confirm the Portal lists the expected version and that the uploaded package is the intended build.
5. Keep the source tag, changelog and Portal version aligned.

Do not publish an artifact different from the one that was validated. Do not overwrite an existing published version with different contents.

## Automation

This template deliberately does not publish on every push. Add a manual release workflow only after the project's versioning, credentials, package validation and recovery requirements are understood. Store API keys in GitHub Actions secrets; never commit them or print them in logs.
