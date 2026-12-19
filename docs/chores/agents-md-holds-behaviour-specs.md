# AGENTS.md holds behaviour specifications

## Finding

`AGENTS.md` has 337 lines; the module table cells describe detailed behaviour (refiner rules, heat end estimation,
LENEX refinement, lock protocol). That is a second copy of what the code and the specs in `docs/superpowers/` say, so it
drifts, and the rules that guide changes are hard to find among it. 18 Maven modules for about 15k lines add to the
reading cost; two api modules are already in doubt (`lenex-api-or-lenex.md`, `ui-core-api-usage.md`).

Found by the overall architecture review of 2026-12-19.

## Suggested approach

Keep in `AGENTS.md` what guides a change (purpose of each module in one line, rules, contracts); move behaviour
descriptions into specs or class Javadoc. Use api modules only at product boundaries (`legacy-api`, the future timing
contract) and packages checked by ArchUnit inside the product (`enforce-api-module-rule.md`).

## Done when

The module table has one line per module and the behaviour lives in specs or code documentation.
