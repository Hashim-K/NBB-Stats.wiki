# Errors and Troubleshooting

NBB-Stats prefers explicit failures over hidden retry traffic. This page explains the exported error classes, operational failures, and safe recovery steps.

## Exported error classes

### `NbbCacheMissError`

Thrown when a `cache-only` request has no usable entry:

```ts
import { NbbCacheMissError } from "nbb-stats";

try {
  return await nbb.games({ refresh: "cache-only" });
} catch (error) {
  if (error instanceof NbbCacheMissError) {
    return [];
  }
  throw error;
}
```

Its message states that no upstream request was sent. Treat it as an expected outcome for a cold crawler or preview request, not as a reason to bypass cache-only policy.

### `NbbResponseError`

Thrown by normalization helpers when the source payload has an invalid root or is missing a required identifier:

```ts
import { NbbResponseError } from "nbb-stats";
```

Possible causes:

- the endpoint changed its response structure;
- the source returned an unexpected error document with HTTP 200;
- test fixtures are incomplete;
- a raw response is being passed to the wrong parser.

Log the endpoint and safe metadata, then preserve the unexpected payload for diagnosis. Do not start an immediate retry loop.

## Validation errors

Configuration and methods throw `TypeError` before source traffic for invalid input.

| Message pattern | Cause | Fix |
| --- | --- | --- |
| `clubId must be a positive integer` | missing, zero, negative, fractional, or invalid club ID | use the NBB Database ID lookup |
| `teamId must be a positive integer` | invalid `teamGames()` ID | pass the database team ID |
| `competitionId must be a positive integer` | invalid standings or competition-games ID | pass the competition ID |
| `locationId must be a positive integer` | invalid location ID | pass a positive location ID |
| `gameId must be a positive integer` | invalid `statistics()` ID | pass a numeric game ID |
| `Invalid refresh clock` | custom schedule is not `HH:mm` | use a valid 24-hour clock |
| `Unsafe SQL table name` | table name contains punctuation or starts with a digit | use letters, digits, and underscores |
| `The NBB JSON base URL must use HTTPS` | non-local HTTP base URL | use HTTPS or localhost for tests |
| `... is not a documented NBB JSON endpoint` | `raw()` received an arbitrary path | use one of the seven allowed scripts |

## Network and queue errors

### `NBB request queue is full; no upstream request was sent`

The next reservable request start exceeded `maxQueueWaitMs`.

Check for:

- a bulk import with too many cold URLs;
- page rendering that requests many resources at once;
- a queue wait configured below the work required;
- repeated `force` calls;
- a scheduled job overlapping a large navigation-driven import.

Do not reduce the 15-second interval. Prefer fewer calls, sequential jobs, a longer operator-side job timeout, and cache-first page design.

### `Could not reserve an NBB request slot`

The backend compare-and-set operation lost too many races. Verify backend health and atomicity. A custom backend with a non-atomic implementation is a common cause.

### `NBB JSON endpoint returned HTTP ...`

The source returned a non-success status. Preserve stale data when available and inspect whether the endpoint parameters are documented. Do not retry immediately.

### Request timeout

The default source timeout is 20 seconds. A timed-out call counts as one consecutive failure. Leave the queue interval unchanged and allow stale fallback or the next scheduled run to recover.

### `NBB circuit breaker is open; no upstream request was sent`

Three consecutive source failures opened a five-minute circuit in that client instance. This intentionally stops additional calls.

Keep serving cached data. Investigate network/source health and wait for the circuit window rather than recreating clients in a loop to circumvent it.

## Cache and backend problems

### `node:sqlite` is unavailable

Upgrade to Node.js 22.5 or newer:

```sh
node --version
```

Alternatively use a supported SQL or Redis backend, but the package engine requirement still declares Node 22.5 or newer.

### SQLite database is read-only

Check:

- the parent directory exists or can be created;
- the process user can write the directory;
- the Docker volume is mounted read-write;
- the file is not on an incompatible network filesystem;
- no deployment step replaces ownership.

### Redis says the optional package is missing

Install it in the application:

```sh
npm install redis
```

No `redis` runtime dependency is installed unless the application chooses Redis.

### SQL table creation is denied

Give the application role permission to create the cache table once, or provision the `nbb_stats_cache` table ahead of time. After creation, it needs normal select, insert, update, and delete access.

### Multiple replicas still generate duplicated source calls

Verify every replica uses exactly the same:

- cache database;
- SQL table or Redis prefix;
- SQLite file when on one host;
- API/history base URLs and `queueKey`.

Separate backends mean separate queues.

### Cache disappears after deployment

The backend is ephemeral. Mount a persistent SQLite volume or use managed Redis/SQL. Historical data is permanent only within persistent storage.

## Data questions

### Standings show dashes for W-L-D

The compact standings JSON may not include record fields. Use:

```ts
const standings = await nbb.standingsWithRecords(competitionId);
```

This can require a second queued cold request for competition games.

### A team appears more than once

This can be correct. A team may play league and cup competitions or multiple half-season phases. Distinguish entries by `id`, `competitionId`, `season`, and `phase` rather than display name alone.

### A game lookup makes an unexpected request

`game()` checks the cached configured-club current-season schedule first. It queries a game-specific URL when:

- the requested season is not the client's current season;
- the game is not in the configured club schedule;
- the schedule cache is itself a cold miss.

### A historical page fetched again

Check:

- the season is a valid `YYYY-YYYY` value;
- it sorts before `currentSeason`;
- the same canonical query parameters are used;
- cache storage persisted;
- the cache table, file, or Redis prefix did not change;
- `refresh: "force"` was not used.

### Current data looks unchanged after a game

The source first has to import the new results. Current cache entries become refreshable after the configured 00:30 daily or 17:00 weekend boundaries, not immediately after an individual game ends.

## React problems

### Components are unstyled

Import the CSS once:

```ts
import "nbb-stats/react/styles.css";
```

Ensure the bundler permits CSS imports from packages.

### A Next.js Server Component reports a hooks/client-boundary error

Wrap the component export or consuming file with:

```tsx
"use client";
```

Fetch NBB data in server code and pass models into the Client Component.

### Dark mode is not applied

The stylesheet watches `.dark` and `[data-theme="dark"]` on an ancestor. Confirm the theme attribute/class wraps the NBB components and is not applied only inside an unrelated subtree.

### History chart is empty

It returns `null` when there are no dates or no series. Ensure:

- `dates.length > 0`;
- `series.length > 0`;
- each positions array aligns with the dates;
- positions are valid positive table positions.

### Cup bracket is empty

It returns `null` for an empty stage array. Confirm the application fetched competition games and passed them through `groupCupStages()`.

## Safe diagnostics

Useful non-destructive checks:

```ts
console.log({
  clubId: nbb.clubId,
  season: nbb.currentSeason,
  nextRefresh: nbb.nextRefreshAt().toISOString(),
  cache: nbb.cache.constructor.name,
});
```

For scheduled jobs:

```ts
const report = await nbb.syncClub();
console.dir(report, { depth: null });
```

For a specific request, inspect the normalized model's `raw` property instead of performing a forced refetch.

## Reporting an issue

Open a [GitHub issue](https://github.com/Hashim-K/NBB-Stats/issues) with:

- NBB-Stats version;
- Node version;
- cache backend;
- method and options, with secrets removed;
- exact error class and message;
- whether stale/cache-only behavior was involved;
- a redacted source payload when the parser failed;
- reproduction code using a mocked response when possible.

Do not publish private database credentials, access tokens, or personal member data.
