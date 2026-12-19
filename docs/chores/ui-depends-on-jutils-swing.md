# alphatimer-ui pulls in all of jutils-swing for about ten classes

## Finding

`alphatimer-ui` depends on `jutils-swing` to look like JAuswertung's plugin window: `JButtonBar`, `JGlassPanel`,
borders, layout helpers, `DesignInit`, `WindowUtils` (12 imports in 5 files). With them comes the whole module: about
19k lines with global state and copied third-party code (SwingX autocomplete, rabbithole, xswing; see
`jutils-legacy/docs/chores/vendored-code.md`), little test coverage. AlphaTiming forbids static state and requires tests,
yet its UI rests on the least tested library of the workspace; a FlatLaf or JDK change that breaks vendored code breaks
AlphaTiming. If jutils moves into JAuswertung's repository (workspace review), AlphaTiming would depend on an artifact of
another product.

Found by the overall architecture review of 2026-12-19.

## Suggested approach

Define the shared look explicitly: the ten to fifteen classes both products need as one small, tested artifact
(`jutils-uikit` or a module beside filechooser), released on its own; `alphatimer-ui` depends only on that. Packages
can stay, so JAuswertung does not change.

## Done when

`alphatimer-ui` no longer depends on `jutils-swing`.
