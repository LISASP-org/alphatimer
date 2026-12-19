# Names and coordinates do not match the product

## Finding

- The repository and the artifactIds are `alphatimer`/`alphatimer-*`, the product and groupId are AlphaTiming
  (`org.lisasp.alphatiming`), and the code has two package roots (`org.lisasp.alphatimer.*` for the protocol and
  refiner modules, `org.lisasp.alphatiming.*` for the rest).
- `org.lisasp:basics-jre` and `basics-notification` (`basics.version` 1.0.3, used by five modules) come from a
  project outside the workspace and outside `../build-dependencies.sh`; the workspace guide does not list it.

Found by the overall architecture review of 2026-12-19.

## Suggested approach

Add the basics project to the workspace table (or replace the few classes used). Align names on occasions that touch
them anyway; renaming the protocol packages has no user-visible effect, artifactIds change the JAuswertung POMs.

## Done when

Every dependency of AlphaTiming is listed in the workspace guide, and a decision on the naming is recorded.
