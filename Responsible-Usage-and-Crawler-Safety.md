# Responsible Usage and Crawler Safety

Responsible source access is a functional requirement of NBB-Stats, not an optional optimization.

The NBB Database runs on shared infrastructure. Search engines and AI crawlers can discover thousands of combinations of season, team, game, and competition routes. If each page render generates source traffic, one crawler can unintentionally create the load of many human visitors.

## The required deployment rules

1. Use compact JSON responses only; never retrieve expensive HTML pages automatically.
2. Keep at least 15 seconds between upstream request starts.
3. Persistently cache responses.
4. Share one queue backend across every source-capable process.
5. Prewarm common current-season data after source imports.
6. Retain historical data instead of refetching it.
7. Make crawler requests cache-only.
8. Block indexing of deep generated archives where appropriate.
9. Do not run the client in the browser.
10. Do not build automatic retry loops around source errors.

The library implements rules 1–7 when configured correctly. The application and infrastructure must implement route indexing policy and bot controls.

## Cache-only crawler requests

```ts
import {
  NbbCacheMissError,
  requestOptionsForUserAgent,
} from "nbb-stats";

export async function loadSchedule(userAgent: string | null) {
  const options = requestOptionsForUserAgent(userAgent);

  try {
    return await nbb.games(options);
  } catch (error) {
    if (error instanceof NbbCacheMissError) return [];
    throw error;
  }
}
```

Known crawlers can read prewarmed or previously visited data. A cold crawler miss throws before queueing or networking.

`requestOptionsForUserAgent()` returns:

```ts
{ refresh: isLikelyCrawler(userAgent) ? "cache-only" : "background" }
```

The detector includes common search, social preview, headless, and AI crawler identifiers. It is a backstop, not an authentication mechanism; a malicious bot can use a false User-Agent.

## Express example

```ts
import express from "express";
import { NbbCacheMissError, requestOptionsForUserAgent } from "nbb-stats";

const app = express();

app.get("/schedule", async (request, response, next) => {
  try {
    const options = requestOptionsForUserAgent(request.get("user-agent"));
    const games = await nbb.games(options);
    response.json(games);
  } catch (error) {
    if (error instanceof NbbCacheMissError) {
      response.status(404).json({ error: "Not prewarmed" });
      return;
    }
    next(error);
  }
});
```

## Next.js server example

Keep the client in a server-only module and pass the request User-Agent into the query policy:

```ts
import "server-only";
import { headers } from "next/headers";
import { requestOptionsForUserAgent } from "nbb-stats";

export async function getGamesForRequest() {
  const requestHeaders = await headers();
  const options = requestOptionsForUserAgent(
    requestHeaders.get("user-agent"),
  );
  return nbb.games(options);
}
```

Handle `NbbCacheMissError` at the route or page boundary with a cached empty state, 404, or a non-indexable fallback.

## Robots policy

Use `robots.txt` to reduce discovery of combinatorial archives:

```text
User-agent: *
Disallow: /games/archive/
Disallow: /teams/*/history/
Disallow: /competitions/*/history/
```

Adjust paths to the application's routes. Keep useful current pages indexable if desired, but ensure their server query still uses the crawler policy.

For pages that can be navigated by people but should not be indexed, add:

```html
<meta name="robots" content="noindex,nofollow">
```

Robots rules are advisory. Some aggressive bots ignore them, so cache-only request handling remains necessary.

## Infrastructure controls

Consider rate limiting or blocking at the CDN/reverse-proxy layer for:

- repeated enumeration of deep archive URLs;
- known abusive autonomous-system ranges;
- suspicious clients that rotate fake User-Agents;
- excessive parallel requests from one session or address;
- paths that should never be public.

Infrastructure controls protect the application itself. The shared NBB-Stats queue protects the upstream server if such traffic reaches application code.

## Prewarm before crawlers arrive

Run `syncClub()` after source refresh windows:

```ts
const report = await nbb.syncClub();
if (report.errors.length) {
  console.error(report.errors);
}
```

This covers clubs, the configured club schedule, teams, the single-request all-season team overview, competitions, and home/away locations. Niche game and competition routes can remain navigation-driven; once fetched by a real user, historical entries are retained indefinitely.

## Avoid browser-side source access

Do not do this in a Client Component:

```tsx
// Wrong: source access and traffic policy would move into each browser.
useEffect(() => {
  fetch("https://api.basketballstats.nl/db/json/wedstrijd.pl?... ");
}, []);
```

Instead:

1. fetch with NBB-Stats on the server;
2. cache and normalize there;
3. pass serialized models to the page or component;
4. render with `nbb-stats/react` if desired.

## Avoid automatic retries

Do not wrap a failure in an immediate retry loop:

```ts
// Do not do this against the public source.
while (true) {
  try {
    return await nbb.games({ refresh: "force" });
  } catch {}
}
```

NBB-Stats already retains stale data and opens a circuit breaker after repeated failures. Log the problem and wait for a later request or scheduled run.

## Use `force` sparingly

`force` bypasses a fresh cache entry. It does not bypass the queue, but repeated forced calls consume source slots and provide no new information between imports.

Suitable uses:

- a deliberate operator recovery after corrupted local state;
- a controlled integration test against a private compatible server;
- a one-off diagnosis coordinated with the data maintainer.

Normal page requests should use `background`; scheduled refreshes should use `wait`.

## Contact information

Set a useful contact identity:

```ts
new NBBStats({
  clubId: 57,
  contact: "https://example.nl/contact",
});
```

This makes unexpected traffic easier to resolve cooperatively.

## Operational checklist

- [ ] The client exists only in server code.
- [ ] A persistent cache is mounted or provisioned.
- [ ] Every instance shares that backend and namespace.
- [ ] `minRequestIntervalMs` remains at least 15 seconds.
- [ ] Scheduled current-season prewarming runs after source imports.
- [ ] Deep archive routes are disallowed or marked `noindex` where appropriate.
- [ ] Request User-Agents are converted to cache-only policy for bots.
- [ ] `NbbCacheMissError` is handled without a fallback source request.
- [ ] The app has CDN/reverse-proxy controls for bots that lie or ignore robots rules.
- [ ] No automatic retry or bulk-force loop exists.
- [ ] A valid operator contact is configured.
