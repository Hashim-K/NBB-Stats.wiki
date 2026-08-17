# Architecture

NBB-Stats separates source access, normalization, storage, and presentation so every layer has one clear responsibility.

```mermaid
flowchart LR
    A[Application route or scheduled job] --> B[NBBStats client]
    B --> C[CachedJsonFetcher]
    C --> D{Usable cache entry?}
    D -- Fresh --> E[Return cached JSON]
    D -- Stale + background --> F[Return stale JSON]
    F --> G[Single refresh lock]
    D -- Miss / wait / force --> G
    G --> H[Shared 15-second queue]
    H --> I[NBB Database JSON feed]
    I --> J[Persistent cache envelope]
    J --> K[Normalization parsers]
    E --> K
    K --> L[Typed models]
    L --> M[Application or React components]
```

## Layer 1: `NBBStats`

The client provides domain-oriented methods such as `games()`, `teams()`, `teamHistory()`, `standingsWithHistory()`, `cupTournament()`, and `syncClub()`.

It is responsible for:

- validating positive resource IDs;
- selecting the configured club and season;
- translating option names into compact JSON query parameters;
- applying current-season or historical freshness policy;
- parsing source JSON into normalized models;
- exposing the selected cache backend for lifecycle management.

The client never builds or requests an HTML standings URL.

## Layer 2: `CachedJsonFetcher`

The fetcher owns traffic safety and source resilience:

1. Canonical query parameters are sorted.
2. The complete URL is SHA-256 hashed into a response cache key.
3. A usable cache entry is inspected.
4. The selected refresh mode decides whether to return, refresh, wait, or fail without source traffic.
5. Identical in-process requests share one Promise.
6. A backend refresh lock ensures only one process refreshes a URL.
7. A backend queue reserves one source request start at a time.
8. The response is stored as a versioned cache envelope.

The default compact-feed base URL is:

```text
https://api.basketballstats.nl/db/json/
```

The all-season team history method uses the overview's explicit JSON output:

```text
https://www.basketballstats.nl/db/overzicht/teamsperclub.pl?_output=JSON
```

Both fetchers use the same `basketballstats.nl` queue key by default, so requests to different hostnames still remain at least 15 seconds apart.

Only HTTPS base URLs are accepted, except localhost addresses used in tests.

## Cache envelope

Each response is stored as JSON with the following shape:

```ts
type CacheEnvelope = {
  version: 1;
  data: JsonValue;
  storedAt: number;
  freshUntil: number | null;
  staleUntil: number | null;
};
```

- `storedAt` records when the upstream response was received.
- `freshUntil` is the next source-aware refresh boundary.
- `staleUntil` retains expired current data for recovery and stale-while-revalidate behavior.
- `null` freshness and stale boundaries mean a historical response is retained indefinitely.

Corrupt or incompatible cache envelopes are treated as misses and safely replaced.

## Cross-process coordination

The same `CacheBackend` contract stores three kinds of values:

- response envelopes;
- per-response refresh locks;
- the next available source-request timestamp.

The backend's `compareAndSet()` and `deleteIfValue()` operations must be atomic. SQLite uses transactions, SQL uses conditional writes, and Redis uses Lua scripts.

This design matters when several server processes or containers share one database. Without a shared backend, each process has its own queue and the combined deployment can exceed the intended source request interval.

## Shared request queue

Before an upstream call starts, the process atomically reserves the next timestamp. By default:

- minimum interval: 15 seconds;
- maximum queue wait: 120 seconds;
- request timeout: 20 seconds.

The interval is measured between request starts, matching the source maintainer's request. A full queue fails before contacting the source.

## Locks and request coalescing

Two mechanisms avoid duplicated traffic:

- an in-memory map coalesces identical requests within one process;
- a persistent refresh lock coalesces identical requests across processes.

When another process owns the lock, callers wait for a newly stored fresh entry. If the wait expires and stale data is available, stale data is returned.

## Failure containment

NBB-Stats does not automatically retry failed source requests. Three consecutive failures in one client instance open a five-minute circuit breaker. While open, new source requests fail before any network call.

Current data is retained for 30 days beyond its freshness boundary by default. Non-`force` requests can fall back to that stale entry when refresh fails.

## Parsing and preservation

Parsers normalize common Dutch and alternate field names into stable TypeScript models. Every model also includes its original `raw` object so newly added or source-specific fields remain accessible without sacrificing typed common fields.

Parsing failures use `NbbResponseError`. Missing optional source fields remain absent; missing required IDs produce an explicit error.

## Presentation layer

`nbb-stats/react` is intentionally independent from the fetcher. Components accept `NbbGame`, `NbbStandings`, `NbbStandingsHistory`, or `NbbCupStage` values and do not import the client or call the network.

This makes the components usable with Next.js, Remix, React Router, Vite SSR, or any other React setup that can fetch data on the server.

## See also

- [Caching and Refreshes](Caching-and-Refreshes)
- [Cache Backends](Cache-Backends)
- [Responsible Usage and Crawler Safety](Responsible-Usage-and-Crawler-Safety)
- [Data Models](Data-Models)
