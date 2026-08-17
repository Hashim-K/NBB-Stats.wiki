# Development and Contributing

Contributions are welcome. Protecting the shared source server is the first constraint for every change.

## Local setup

```sh
git clone https://github.com/Hashim-K/NBB-Stats.git
cd NBB-Stats
npm ci
npm run check
```

Requirements:

- Node.js 22.5 or newer;
- npm compatible with the lockfile;
- no live source access is required for the normal unit test suite.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run typecheck` | TypeScript checking without output |
| `npm test` | one Vitest run |
| `npm run test:watch` | Vitest watch mode |
| `npm run build` | ESM, CommonJS, declarations, and final package layout |
| `npm run check` | typecheck, tests, build, and package dry run |

Run `npm run check` before submitting a change.

## Project structure

```text
src/
  client.ts          domain client and query option types
  fetcher.ts         cache envelopes, queue, locks, timeout, circuit breaker
  parse.ts           normalization and pure data helpers
  schedule.ts        season and source-aware refresh calculations
  crawlers.ts        crawler detection and cache-only request policy
  types.ts           normalized data models
  cache/
    sqlite.ts        default Node SQLite backend
    sql.ts           PostgreSQL/MySQL adapter backend
    redis.ts         Redis backend
    memory.ts        process-local test backend
  react/
    index.tsx        optional components
    styles.css       responsive light/dark styles
tests/
examples/
docs/
```

## Contribution guardrails

Every contribution must preserve these rules:

- Use compact documented feeds or an explicitly reviewed JSON-output endpoint.
- Never add automatic retrieval of HTML pages.
- Keep at least 15 seconds between public-source request starts by default.
- Preserve cross-process queue and refresh-lock atomicity.
- Add tests for parsing, caching, scheduling, or component behavior that changes.
- Preserve original source fields on each model's `raw` object.
- Keep React components presentation-only.
- Do not start hidden timers or background schedulers.
- Do not add automatic retries that amplify failures.
- Keep crawler cache-only mode capable of guaranteeing zero source traffic.

## Parser changes

When adding a normalized field:

1. Add it as optional unless the documented endpoint guarantees it.
2. Accept known source naming variants where appropriate.
3. Leave the source object untouched in `raw`.
4. Add a test fixture covering presence and absence.
5. Throw `NbbResponseError` only when the response cannot be meaningfully normalized.

Do not silently invent required IDs or convert a missing required identifier to zero.

## Client methods

New source-facing methods should:

1. map to a compact JSON script or an explicitly reviewed JSON-output endpoint;
2. validate positive identifiers;
3. use `CachedJsonFetcher.json()` through the client;
4. apply a season-aware policy;
5. return a normalized model or a clearly documented raw object;
6. avoid combining extra cold source requests unless the method name makes that cost explicit.

`standingsWithRecords()` is an example of an intentionally explicit multi-response helper.

## Cache backend changes

All backends must satisfy the complete contract:

- expiring and permanent values;
- atomic compare-and-set;
- atomic delete-if-value;
- safe coordination between independent backend instances;
- optional clean shutdown.

The cache tests exercise basic behavior and SQLite cross-instance coordination. Integration tests cover PostgreSQL, MySQL, and Redis when the corresponding test environment variables are present.

## React component changes

Keep components:

- router-independent;
- free of network calls;
- usable with English and Dutch labels;
- accessible with semantic tables, buttons, links, and SVG labels;
- responsive without internal scrolling containers;
- compatible with `.dark` and `[data-theme="dark"]`;
- customizable through `--nbb-*` CSS variables.

Add server-rendered markup tests for new behavior.

## Testing traffic behavior

Never make tests depend on the public NBB Database. Inject a mock `fetch`, a test base URL, a short interval, and `MemoryCache`:

```ts
const nbb = new NBBStats({
  clubId: 57,
  cache: new MemoryCache(),
  baseUrl: "https://example.test/db/json/",
  fetch: mockFetch,
  minRequestIntervalMs: 1,
});
```

Test the number of calls, canonical parameters, and call start spacing.

## CI

GitHub Actions runs `npm run check` on Node 22 and Node 24. CI provisions PostgreSQL 17, MySQL 8.4, and Redis 8 services so integration backends can be exercised.

The CI workflow has read-only repository permissions.

## Documentation changes

Update all affected surfaces:

- public TypeScript declarations and JSDoc;
- README quick-reference material;
- examples when the recommended setup changes;
- this Wiki for detailed operational or API behavior;
- integration listing text when public guarantees change.

The Wiki is a separate Git repository at:

```text
https://github.com/Hashim-K/NBB-Stats.wiki.git
```

## Pull request checklist

- [ ] `npm run check` passes.
- [ ] No live-source test traffic was added.
- [ ] New cache operations are atomic across processes.
- [ ] The 15-second default and JSON-only policy remain intact.
- [ ] Tests cover the changed behavior.
- [ ] `raw` source data remains preserved.
- [ ] React changes remain presentation-only and localized.
- [ ] README/Wiki documentation is updated where needed.
- [ ] The change is narrowly scoped and explains source-traffic impact.

## License and data

Code contributions are accepted under the repository's MIT license. Basketballstats/NBB data, names, and logos remain subject to their respective owners' terms.
