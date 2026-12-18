# The api/implementation rule is not enforced

## Finding

`AGENTS.md` says only `alphatimer-ui-core` wires implementation modules. Through transitive compile dependencies the
front ends import implementation packages (`serial.com`, `project.db`, `heats`) directly: `alphatimer-ui-common`
25 imports in 8 files, `alphatimer-ui` 5 in 4, `alphatimer-tui` 5 in 4, `alphatimer-cli` 8 in 3. No ArchUnit test or
dependency check guards the rule, so it erodes without a signal. Related:
[ui-core-api-usage.md](ui-core-api-usage.md).

Found by the architecture review of 2026-12-18.

## Suggested approach

Decide whether `heats` and the `project-db` types the front ends use are application API, or re-export what they
need from `ui-core`; then one ArchUnit test (or `dependency:analyze` with `failOnWarning`) with the current
violations as a frozen baseline.

## Done when

A build check fails on a new import of an implementation package outside `ui-core`.
