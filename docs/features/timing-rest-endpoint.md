# REST endpoint for the heat model

The REST server of AlphaTiming offers only the legacy endpoints (`/legacy/heats.xml`, `/legacy/heats.json`). They
serve the lane times of `LegacyService` in the format of the former AlphaServer: finish times per lane with a status,
no split times, no backup times, no penalties, no heat state. The heat model of `alphatimer-heats` holds all of that,
but no endpoint serves it.

- **Goal:** a REST endpoint that serves the content of the heat model to JAuswertung. It replaces the legacy endpoints
  in the future; until then both are offered.
- **Behavior:**
  - `GET /timing` on the existing REST server (`LegacyHttpServer`, `HandlerPool`), in REST style; the response is
    JSON.
  - It serves what the heat model holds: the heats with their state, and per lane the times (split times, finish time,
    backup times) and the penalty flags.
  - Only `GET` is offered; other methods are answered as the legacy endpoints answer them.
- **Where:** `alphatimer-legacy-server` (`LegacyHttpServer`) or a new server module beside it; the data classes of the
  response in a module of their own that JAuswertung can depend on, like `alphatimer-legacy-api`, so the heat model can
  change without changing the contract.
- **Depends on:** the extended heat model (split and backup times, penalty flags, ReadyToStart, heats rebuilt from
  `aresmessage`), designed in `docs/superpowers/specs/`.
- **Contract:** the endpoint is the designed contract between AlphaTiming and JAuswertung that the legacy format never
  was (Found by the overall architecture review of 2026-12-19). Today's contract is the XStream form of AlphaServer's classes (`<AlphaServer.Heat …>`): no version, heat
  identity by event and heat number only, which JAuswertung re-maps heuristically (`HeatMatchingMode`), and its types
  are used directly in JAuswertung's panels. Splits, penalties, rounds and lane numbering stop at that seam.
  - Every response carries a `formatVersion`; JAuswertung rejects a newer major version instead of misreading it.
  - Heat identity includes the round (and the competition key), not only event and heat number.
  - The contract covers both directions: what JAuswertung sends to the timing system (start lists, the ids it assigns),
    so matching becomes a lookup. Today the outbound half lives in JAuswertung's `jauswertung-ares` and shares no
    definition with the inbound one.
  - The response types live in a released api module owned by AlphaTiming, with producer-written fixtures that
    JAuswertung replays in its tests (as `HttpTimesSourceTest` does for the legacy XML).
  - The legacy endpoints are frozen once `/timing` exists and get a removal date.
- **Open questions:** the exact resources below `/timing` (e.g. one heat by event, round and heat number); the
  versioning rule (major/minor); the removal date of the legacy endpoints.
