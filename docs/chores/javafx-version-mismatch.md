# javafx.version differs from filechooser's

## Finding

`AGENTS.md` (*alphatimer-distribution*) says `javafx.version` in the root POM must match filechooser's. It is 25.0.4
here and 25.0.5.1 in filechooser and JAuswertung. The standalone bundle copies the JavaFX platform jars of this version
next to a filechooser built against another, and the JAuswertung installer resolves both into one class path. Symptom of
third-party versions being kept in step by hand across the workspace POMs (workspace review: one shared BOM).

Found by the overall architecture review of 2026-12-19.

## Done when

`javafx.version` equals filechooser's, and the rule is checked by the build or by a shared BOM instead of by hand.
