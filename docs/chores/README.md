# Chores

Planned clean-ups of the code or data model that are not bugs. Each chore is a self-contained file listed in the
table below; once it is done, delete its file and its row here (same rule as `docs/issues/`).

Every row has a severity and a size; keep the table ordered by severity (High, Medium, Low), then by size (S, M, L).

- **Severity:** High = the current state loses data or user settings; Medium = it invites bugs (duplicated or
  inconsistent data); Low = only redundancy.
- **Size:** S = a local change of a few lines with a test; M = several classes or a migration; L = spread over many
  modules or needs a design decision.

| Chore | Severity | Size | Summary |
| --- | --- | --- | --- |
| [javafx.version differs from filechooser's](javafx-version-mismatch.md) | Medium | S | 25.0.4 here, 25.0.5.1 in filechooser and JAuswertung, although `AGENTS.md` requires them to match |
| [The api/implementation rule is not enforced](enforce-api-module-rule.md) | Medium | M | Front ends import implementation packages through transitive dependencies (43 imports); no build check |
| [Hibernate alters project files beside SchemaMigrations](hibernate-schema-update.md) | Medium | M | `hbm2ddl=update` lets the Hibernate version decide DDL on users' files |
| [Associate `.timing` files in the JAuswertung installer](associate-timing-files.md) | Low | S | Register `.timing` files with the AlphaTiming launcher in the install4j project; blocked by opening a project from the command line |
| [serial-api holds types nobody uses](serial-api-dead-types.md) | Low | S | `SerialConnectionBuilder`, `Storage`, `NotEnoughSerialPortsException` and what only they use look like AlphaServer leftovers |
| [ares-serial-api holds the byte events of ares-serial](ares-serial-api-byte-events.md) | Low | M | The byte-level input events are only used by `alphatimer-ares-serial`; move them there |
| [Why ui-core uses legacy-api and lenex-api](ui-core-api-usage.md) | Low | M | `RecordingSession` uses `Heat`, `LenexRecording` uses `LenexMeet`; check whether it only passes them between implementation modules |
| [alphatimer-ui pulls in all of jutils-swing for about ten classes](ui-depends-on-jutils-swing.md) | Low | M | 19k lines with global state and vendored code for button bar, glass pane, borders; extract a small shared UI kit |
| [Names and coordinates do not match the product](names-do-not-match-the-product.md) | Low | M | `alphatimer` vs. AlphaTiming, two package roots; `org.lisasp:basics-*` comes from outside the workspace |
| [AGENTS.md holds behaviour specifications](agents-md-holds-behaviour-specs.md) | Low | M | 337 lines with behaviour in module table cells; keep rules there, move behaviour into specs |
| [Is lenex-api an api module?](lenex-api-or-lenex.md) | Low | L | Only `ui-core` uses it, for `LenexMeet`; keep it or merge it into `alphatimer-lenex` |
| [Lift the project-file safety parts into a shared library](share-document-file-infrastructure.md) | Low | L | `LockFile`, save protocol and `AutoSaver` are better than JAuswertung's versions but cannot be reused there |
