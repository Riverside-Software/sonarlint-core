---
name: merge-upstream
description: Merge a new upstream SonarSource sonarlint-core tag into the Riverside OpenEdge-<major>.<minor> branch, bump the version to <major>.<minor>.99001, check the build, then list what to test. Use when asked to merge, integrate or upgrade to an upstream sonarlint-core tag or release.
argument-hint: <upstream-tag>
---

# Merging a new upstream sonarlint-core tag

Upstream tag to merge: `$ARGUMENTS` (if empty, ask which tag to merge).

The commands below use this example: upstream tag `12.0.2.87499`, previous branch `OpenEdge-11.10`. Substitute the actual tag and branches.

1. Fetch the upstream tags:
   ```
   git fetch upstream --tags
   ```
2. Create the new branch from the previous OpenEdge branch, so it keeps all Riverside changes:
   ```
   git checkout OpenEdge-11.10
   git checkout -b OpenEdge-12.0
   ```
   If only the patch version changes (same `<major>.<minor>`), stay on the existing branch instead.
3. Merge the tag and keep git's default message (`Merge tag '<tag>' into OpenEdge-<major>.<minor>`):
   ```
   git merge --no-edit 12.0.2.87499
   ```
   Resolve any conflicts. Riverside changes must survive, and the upstream changes must be applied as well.
4. Bump the version in **every** `pom.xml`, including `its/**` and `buildSrc/**`. Replace the upstream `<x.y.z>-SNAPSHOT` version (parent and project versions) with `<major>.<minor>.99001`. For example, `12.0.2-SNAPSHOT` becomes `12.0.99001`. Then check that no `-SNAPSHOT` of the sonarlint-core version is left anywhere.
5. Commit the version bump on its own, with the message `Version <major>.<minor>.99001`.
6. Build to check that the merge compiles:
   ```
   mvn -Dmaven.test.skip=true -P dist-no-arch clean package
   ```
7. Write the list of items to test in this version. Change nothing in the repository: the list goes in the final answer.
   - Collect the upstream changes with `git log --no-merges --oneline <previous-tag>..<tag>` and `git diff --stat <previous-tag> <tag>`. `<previous-tag>` is the upstream tag of the merge before this one: second line of `git log --first-parent --merges --grep='^Merge tag' -2 --format=%s`. Upstream PR numbers and `SLCORE-` ticket ids are in the commit titles. `git diff <previous-tag> <tag> -- API_CHANGES.md` gives the API changes, but not the behavior changes.
   - Read the diff of every commit that changes production code. Commit titles alone are not enough to say what to test.
   - Keep only what can affect the fork: OpenEdge analysis, standalone and connected mode, in the two clients that embed this core:
     - Eclipse: `../sonarlint-eclipse`
     - VSCode: `../sonarlint-language-server` (the code that calls this core) and `../sonarlint-vscode`
   - Leave out:
     - analyzers that the fork doesn't ship (java, javascript, php, python, html, xml, OmniSharp...)
     - CI, test-only and build-only changes
     - features that neither client uses. Check for a caller of the RPC method or an implementation of the client callback in `../sonarlint-eclipse` and `../sonarlint-language-server`, rather than guessing from the title. Changes internal to the core (storage, synchronization, plugin loading, HTTP...) have no direct caller: keep them if a feature used by a client depends on them.
   - Dependency updates (including the bundled JRE): group them in one item, with the feature that exercises them (e.g. HTTP client → connection to SonarQube and synchronization). Give one its own item only if it is a major version or is likely to change behavior.
   - Give extra attention to code that the fork customizes: files with conflicts in step 3, and the files of `git diff --stat <tag> HEAD -- '*.java'`. Mainly:
     - `SonarLanguage`, `SonarPlugin` and both `Language` enums: `OPENEDGE` / `OPENEDGE_DB`, and `.cls` removed from Apex
     - `AnalysisService` and `BackendInputFile`: source file charset (`sonar.vscode.sourceEncoding` in VSCode, charset of the file in Eclipse)
     - `.sonarlint-cabl` instead of `.sonarlint` (user home and project folder), `.sonarlintcabltmp_` temporary folders. Also look for new upstream code with a hardcoded `.sonarlint`.
     - `AnalysisConfiguration`: `sonar.oe.license` truncated in the logs
     - `MCPServerConfigurationProvider`: Riverside Docker image
   - Database migrations (`backend/commons/src/main/resources/db/migration`): if there are new ones, add an item to upgrade with an existing `.sonarlint-cabl` folder from the previous version, not only a clean one.
   - For each item, give: the client (Eclipse, VSCode or both), what to do, the expected result, and the source (commit or ticket). Sort by risk, highest first.
   - List separately the API changes that need a code change in a client (removed or changed RPC method, new callback to implement), with the calling class.
   - End with these smoke tests, needed for every version, in both clients:
     - the backend starts without error in the SonarQube log, with the expected core version
     - standalone analysis of an OpenEdge project: issues found on `.p`, `.w`, `.cls` and `.df` files, rule description displayed
     - analysis of a file with non-ASCII characters in a non-UTF-8 project: issues at the right position
     - connected mode: create a connection, bind an OpenEdge project, synchronize, check that issues and quality profile match the server
   - Finally, list in one line the changes that were left out and why, so that the selection can be checked. Say so if a change could not be assessed.
8. **Never push** unless explicitly asked.
