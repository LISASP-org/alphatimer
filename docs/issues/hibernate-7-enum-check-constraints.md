# Hibernate 7 writes CHECK constraints for converted enums

Hibernate 7 (tried with 7.4.18.Final) cannot be used yet: it creates the enum columns of `aresmessage` with a CHECK
constraint over the current enum values, although every one of them is mapped through an `EnumNameConverter`
(`@Convert`, never `@Enumerated`). Hibernate 6.6 writes plain `varchar` columns for them. With Hibernate 7 a new
project file gets, for example:

```sql
messageType varchar(255) not null check ((messageType in ('CurrentRaceResults','OfficialEnd', …)))
```

The same happens for `kindOfTime`, `rankInfo`, `timeInfo`, `timeMarker` and `timeType`.

- **Why it matters:** the converters exist so that no CHECK is written (see `AGENTS.md` → *Persistence and
  Compatibility*). With the CHECK, a value added to one of these enums later could not be stored in files created with
  this version, and the former names that `EnumNameConverters` still reads (`UnknownValue7`, `UnknownValueB`,
  `Disqualified`) cannot be written into such a file.
- **Failing tests with 7.4.18.Final:** `TimingDatabaseTest.aNewProjectHasNoCheckConstraintsAndTheCurrentSchemaVersion`,
  the three `MessageStoreTest.theFormerNameOf…IsStillRead` tests and
  `AppControllerTest.openingAFileWhoseMessagesCannotBeReadReleasesItsWorkFileAndLock` (`alphatimer-ui-common`). All
  other tests pass, and the code compiles without changes.
- **Where:** `alphatimer-project-db`: `AresMessageEntity`, `EnumNameConverter`, `EnumNameConverters`, the native
  bootstrap in `TimingDatabase`.
- **Idea:** the mapping has to stop showing Hibernate an enum. For example, the entity could keep `String` fields and
  convert them through `EnumNameConverters` in its accessors. Another option is a Hibernate 7 setting or mapping
  annotation that suppresses the enum CHECK, if there is one. Either way the tests above must pass unchanged, and
  `Version1FixtureTest` must still open the fixture. Until then, `hibernate.version` stays on 6.6.x.
