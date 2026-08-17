# Caching and Refreshes

NBB-Stats does not use a fixed “refresh every N minutes” TTL for current data. Freshness follows the known NBB Database import windows, because requesting more often cannot reveal data the source has not imported yet.

## Source import schedule

The source maintainer normally imports:

| Day | Standings import starts | Games import starts |
| --- | --- | --- |
| Weekdays | 23:10 | 23:20 |
| Saturday/Sunday, first run | 23:10 | 23:20 |
| Saturday/Sunday, additional run | 15:40 | 15:50 |

These operations can take time. The default NBB-Stats refresh boundaries leave roughly one hour for completion:

- `00:30` every day;
- `17:00` on Saturday and Sunday;
- time zone: `Europe/Amsterdam`.

At 16:30 on Saturday, current data stays fresh until 17:00. Immediately after 17:00, the first request for each cached URL may refresh it. At 17:01, a cached response is not repeatedly fetched; once refreshed, it remains fresh until the next boundary.

## Historical versus current seasons

`freshUntilForSeason()` classifies a valid `YYYY-YYYY` season as historical when it sorts before the client's current season.

| Data class | `freshUntil` | `staleUntil` | Result |
| --- | --- | --- | --- |
| Historical season | `null` | `null` | Retained indefinitely by a persistent backend |
| Current or future season | next boundary | boundary + stale retention | Eligible once per source refresh window |
| Non-season resources | next boundary | boundary + stale retention | Clubs and locations follow current-data boundaries |

“Indefinitely” means NBB-Stats does not expire the cache entry. The data still disappears if the application deletes its database, changes its cache key namespace, or uses ephemeral storage.

## Refresh modes

Every data method accepts one of four modes:

```ts
await nbb.games({ refresh: "background" });
await nbb.games({ refresh: "wait" });
await nbb.games({ refresh: "force" });
await nbb.games({ refresh: "cache-only" });
```

### `background` — default

| Cache state | Behavior |
| --- | --- |
| Fresh hit | return cached data immediately |
| Usable stale hit | return stale data immediately and start one coordinated refresh |
| Cold miss | wait for the coordinated upstream request |
| Refresh failure with stale data | keep returning stale data |

This is the usual mode for user-facing routes.

### `wait`

| Cache state | Behavior |
| --- | --- |
| Fresh hit | return cached data immediately |
| Usable stale hit | wait for one coordinated refresh |
| Cold miss | wait for the coordinated upstream request |
| Refresh failure with stale data | return stale data |

This is useful for scheduled synchronization and an administrator-triggered refresh where the caller wants to wait for the latest eligible response.

### `force`

`force` deliberately bypasses the freshness check. It still:

- uses the persistent refresh lock;
- waits in the shared 15-second queue;
- respects the request timeout;
- participates in the circuit breaker.

Unlike the other network modes, a failed forced refresh does not silently fall back to a stale entry.

> [!CAUTION]
> `force` is not a “get the newest data” button when the source has not imported anything new. Reserve it for operator-controlled recovery or diagnosis.

### `cache-only`

`cache-only` never contacts the upstream server.

- a usable cached entry is returned;
- a miss throws `NbbCacheMissError`;
- no queue reservation, lock, or HTTP request occurs.

Use it for crawlers, previews, and any execution path that must guarantee zero source traffic.

## Request identity

The cache key is based on the complete canonical JSON URL:

1. only defined query values are added;
2. query parameters are sorted;
3. the URL is hashed with SHA-256.

These calls therefore use separate response entries:

```ts
await nbb.games({ season: "2025-2026" });
await nbb.games({ season: "2026-2027" });
await nbb.teamGames(251, { season: "2026-2027" });
```

Repeating an identical call reuses the same entry regardless of JavaScript object property order.

## Stale retention

Current entries remain usable for 30 days after their freshness boundary by default:

```ts
const nbb = new NBBStats({
  clubId: 57,
  staleRetentionMs: 30 * 24 * 60 * 60 * 1_000,
});
```

This retention window supports:

- stale-while-revalidate responses;
- upstream outage resilience;
- safe waiting when another process owns a refresh lock;
- source protection during transient failures.

After `staleUntil`, the entry is no longer usable and the backend TTL can remove it.

## In-process coalescing

When several callers request the same cold or expired URL in one process, they share one in-flight Promise. Only the first caller starts the refresh path.

## Cross-process refresh locks

Before refreshing a URL, a process atomically creates a lock in the shared cache. A competing process waits for a newly stored entry rather than calling the source.

The lock value is a random token. It is deleted only when the deleting process still owns that token, preventing an expired lock holder from deleting a newer owner's lock.

## The shared upstream queue

All fetchers with the same `queueKey` share a queue. By default this coordinates both the compact API and all-season overview hosts because they are backed by the same source server. The queue atomically stores the next available request-start time:

```text
request A starts ── 15s minimum ── request B starts ── 15s minimum ── request C starts
```

This applies even when requests target different endpoints or originate from different application processes, provided they share one cache backend.

If the reserved start time would exceed `maxQueueWaitMs`, the request fails with “NBB request queue is full; no upstream request was sent.”

## Failure and stale behavior

NBB-Stats intentionally performs no automatic HTTP retries. After three consecutive upstream failures in one client instance, its circuit breaker opens for five minutes.

During failures:

- fresh data remains available;
- usable stale data remains available to non-forced modes;
- new network attempts stop while the circuit is open;
- historical cached data is unaffected;
- a cold miss without stale data surfaces an error.

## Prewarming

`syncClub()` requests the small club snapshot sequentially:

```ts
const report = await nbb.syncClub();
```

Sequential execution intentionally leaves queue room for other source users. A fully cold six-resource synchronization takes at least about 75 seconds at the default interval; a warm synchronization can complete entirely from cache.

Schedule it after source imports rather than on every page request. See [Scheduling and Deployment](Scheduling-and-Deployment).

## Inspect the next boundary

```ts
console.log(nbb.nextRefreshAt().toISOString());
```

This only calculates a date. NBB-Stats never starts a hidden timer, interval, worker, or cron job.

## Customize boundaries carefully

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

The helper validates the `HH:mm` clocks and accounts for daylight-saving time. Change these only when the upstream import schedule changes.
