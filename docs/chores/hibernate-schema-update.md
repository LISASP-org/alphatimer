# Hibernate alters project files beside SchemaMigrations

## Finding

`TimingDatabase.buildFactory` (`alphatimer-project-db`, line 190) sets `hibernate.hbm2ddl.auto=update`, so the
Hibernate version decides which DDL runs on a user's work copy, next to the explicit `SchemaMigrations`. Every
Hibernate upgrade can change the schema of users' files in ways the fixture tests only catch for what they contain;
[hibernate-7-enum-check-constraints.md](../issues/hibernate-7-enum-check-constraints.md) is one instance.

Found by the architecture review of 2026-12-18.

## Suggested approach

Make `SchemaMigrations` the only writer of DDL (create and alter; freeze the current schema as an explicit creation
step first) and switch Hibernate to `validate` or `none`. Extend `Version1FixtureTest` to assert that the schema after
opening equals the schema of a new file.

## Done when

Hibernate writes no DDL; a new file and a migrated old file have the same schema (test).
