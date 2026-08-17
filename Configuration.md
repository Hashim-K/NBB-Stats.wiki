# Configuration

Create the client with `NbbStatsOptions`:

```ts
import { NBBStats } from "nbb-stats";

const nbb = new NBBStats({
  clubId: 57,
  contact: "https://example.nl/contact",
});
```

`NbbStats` is also exported as a lowercase-acronym alias of `NBBStats`.

## Complete option reference

| Option | Type | Default | Purpose |
| --- | --- | --- | --- |
| `clubId` | `number` | required | Positive NBB Database club ID used by club-oriented queries |
| `season` | `string` | inferred | Default season, normally `YYYY-YYYY`; July starts the new inferred season |
| `contact` | `string` | unset | Email address or site URL included in the upstream User-Agent |
| `cache` | `CacheBackend` | SQLite | Shared response cache, refresh-lock store, and upstream queue coordinator |
| `sqlite` | `SqliteCacheOptions` | default SQLite settings | Configures the default SQLite backend when `cache` is not supplied |
| `refreshSchedule` | `RefreshSchedule` | Amsterdam source-aware defaults | Controls the boundaries after which current entries become refreshable |
| `baseUrl` | `string` | `https://api.basketballstats.nl/db/json/` | JSON feed base URL; primarily useful for tests or a compatible proxy |
| `historyBaseUrl` | `string` | `https://www.basketballstats.nl/db/overzicht/` | Base for the all-season `_output=JSON` team overview |
| `queueKey` | `string` | `basketballstats.nl` | Shared coordinator key covering API and history hosts |
| `fetch` | `typeof globalThis.fetch` | global `fetch` | Custom fetch implementation, commonly used for tests and observability |
| `minRequestIntervalMs` | `number` | `15000` | Minimum time between upstream request starts across a shared backend |
| `maxQueueWaitMs` | `number` | `120000` | Maximum time a request may wait to reserve an upstream slot |
| `requestTimeoutMs` | `number` | `20000` | Timeout applied to the source HTTP request |
| `staleRetentionMs` | `number` | 30 days | Time current data remains usable after its freshness boundary |
| `onBackgroundError` | `(error: unknown) => void` | unset | Optional hook for an unhandled background refresh error |

Non-positive or non-finite traffic-timing values fall back to the safe defaults.

## Club ID

`clubId` must be a positive integer. It determines:

- the default filter for `games()`, `teams()`, `competitions()`, and `locations()`;
- which club `club()` returns;
- whether `NbbGame.selectedClubAtHome` is true;
- the club snapshot warmed by `syncClub()`.

Find IDs on the [NBB Database ID lookup page](https://db.basketball.nl/db/service/howtolink.pl).

## Season

Without an explicit season, `inferSeason()` uses the Amsterdam calendar and a July boundary:

| Amsterdam month | Inferred season example for 2026 |
| --- | --- |
| January–June | `2025-2026` |
| July–December | `2026-2027` |

Set `season` when running a fixed historical import or when an application intentionally uses a different default:

```ts
const archive = new NBBStats({
  clubId: 57,
  season: "2017-2018",
});
```

Individual season-aware methods can override this with `{ season: "..." }`.

## Contact identity

Providing contact information is strongly recommended:

```ts
const nbb = new NBBStats({
  clubId: 57,
  contact: "webmaster@example.nl",
});
```

The generated User-Agent identifies NBB-Stats and appends `contact=...`. Do not put a secret or access token in this field; it is sent as an HTTP header.

## SQLite configuration

```ts
const nbb = new NBBStats({
  clubId: 57,
  sqlite: {
    filename: "./data/nbb-cache.sqlite",
    tableName: "nbb_stats_cache",
  },
});
```

| SQLite option | Default | Notes |
| --- | --- | --- |
| `filename` | `./.nbb-stats/cache.sqlite` | Resolved to an absolute path; parent directories are created |
| `tableName` | `nbb_stats_cache` | Must contain only letters, digits, and underscores and cannot start with a digit |

When `cache` is supplied, the `sqlite` option is not used.

## Refresh schedule

```ts
const nbb = new NBBStats({
  clubId: 57,
  refreshSchedule: {
    timeZone: "Europe/Amsterdam",
    daily: "00:30",
    weekend: "17:00",
  },
});
```

| Schedule option | Default | Meaning |
| --- | --- | --- |
| `timeZone` | `Europe/Amsterdam` | IANA time zone used to interpret refresh clocks |
| `daily` | `00:30` | First refresh boundary after the nightly source imports |
| `weekend` | `17:00` | Additional Saturday and Sunday refresh boundary |

Clock values must use 24-hour `HH:mm` syntax. The calculations account for daylight-saving transitions.

Only change these boundaries when the source import schedule changes or a compatible mirror uses a different schedule. Refreshing earlier cannot reveal data that has not yet been imported.

## Traffic controls

The defaults reflect the source maintainer's request:

```ts
const nbb = new NBBStats({
  clubId: 57,
  minRequestIntervalMs: 15_000,
  maxQueueWaitMs: 120_000,
  requestTimeoutMs: 20_000,
  staleRetentionMs: 30 * 24 * 60 * 60 * 1_000,
});
```

Do not reduce `minRequestIntervalMs` against the public NBB Database server. A lower interval is intended only for local tests or a separately administered compatible service.

`maxQueueWaitMs` limits accumulated cold misses. If a request cannot reserve a slot before that deadline, it fails without contacting the source.

## Custom cache

Use one shared backend for all application instances:

```ts
import { NBBStats, RedisCache } from "nbb-stats";

const cache = new RedisCache({
  url: process.env.REDIS_URL!,
  prefix: "my-site:nbb",
});

const nbb = new NBBStats({ clubId: 57, cache });
```

See [Cache Backends](Cache-Backends) for PostgreSQL, MySQL, Redis, SQLite, memory, and custom implementations.

## Custom fetch

A custom `fetch` implementation can add metrics or simulate source responses in tests:

```ts
const instrumentedFetch: typeof fetch = async (input, init) => {
  const started = performance.now();
  try {
    return await fetch(input, init);
  } finally {
    console.info("NBB request duration", performance.now() - started);
  }
};

const nbb = new NBBStats({
  clubId: 57,
  fetch: instrumentedFetch,
});
```

The library still sets its own `Accept`, User-Agent, no-store, timeout, queue, lock, and cache behavior around this function.

## Base URL safety

The base URL must use HTTPS. The only HTTP exceptions are `localhost` and `127.0.0.1`, which support local tests:

```ts
const nbb = new NBBStats({
  clubId: 57,
  baseUrl: "http://localhost:8787/db/json/",
});
```

The compact API and all-season overview use the same `queueKey` by default because both hosts are backed by the same upstream server. When testing against a compatible local service, set both base URLs while keeping a shared queue:

```ts
const nbb = new NBBStats({
  clubId: 57,
  baseUrl: "http://localhost:8787/db/json/",
  historyBaseUrl: "http://localhost:8787/db/overzicht/",
  queueKey: "local-test",
});
```

## Runtime properties

Each client exposes:

| Property | Type | Description |
| --- | --- | --- |
| `clubId` | `number` | Validated configured club ID |
| `currentSeason` | `string` | Explicit or inferred default season |
| `cache` | `CacheBackend` | Active backend instance |
| `refreshSchedule` | `RefreshSchedule` | Configured refresh schedule |

Use `nbb.nextRefreshAt()` to inspect the next current-data boundary and `nbb.close()` during graceful shutdown.
