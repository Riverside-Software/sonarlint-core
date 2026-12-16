# Agent instructions

## Java packages

When you create a new Java package — a new directory under a module's `src/main/java` that contains `.java` files — add a `package-info.java` in that directory in the same change.

Add one file per package directory, including nested packages.

Copy the shape of an existing `package-info.java` in the same Maven module:

- Keep the license header, including the module name on the second line (for example `SonarLint Core - Implementation` in `backend/core`).
- Annotate the package with `@ParametersAreNonnullByDefault`.
- Import `javax.annotation.ParametersAreNonnullByDefault`.
- Declare the new package.

## Riverside fork

This repository is Riverside Software's fork of SonarSource's sonarlint-core.

- `upstream` = `git@github.com:SonarSource/sonarlint-core.git`
- `origin` = `git@github.com:Riverside-Software/sonarlint-core.git`

Each upstream release line gets its own `OpenEdge-<major>.<minor>` branch. That branch carries the Riverside changes and versions them as `<major>.<minor>.99001`.

To merge a new upstream tag, use the `merge-upstream` skill (`/merge-upstream <tag>`).

**Never push** unless explicitly asked.
