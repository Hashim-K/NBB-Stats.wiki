# Advanced Usage

This page covers lower-level APIs and patterns beyond the common club schedule and standings calls.

## Raw documented JSON

Use `raw()` when the official feed exposes a field that is not normalized yet:

```ts
const payload = await nbb.raw("wedstrijd.pl", {
  clb_ID: 57,
  seizoen: "2026-2027",
  dagen_terug: 3,
  dagen_vooruit: 14,
});
```

The result is a `JsonObject`. The request still uses URL canonicalization, persistent caching, source-aware freshness, refresh locks, the shared queue, timeouts, and the circuit breaker.

Only documented JSON script names are accepted. A path such as `../wedstrijd/stand.pl` or an HTML URL is rejected.

## Normalization helpers

The package exports parsers for already-obtained payloads:

```ts
import {
  parseClubs,
  parseCompetitions,
  parseGames,
  parseLocations,
  parseStandings,
  parseTeamHistory,
  parseTeams,
} from "nbb-stats";
```

Signatures:

```ts
parseClubs(payload: unknown): NbbClub[];
parseGames(
  payload: unknown,
  selectedClubId: number,
  fallbackSeason: string,
): NbbGame[];
parseTeams(
  payload: unknown,
  clubId: number,
  season: string,
): NbbTeam[];
parseCompetitions(
  payload: unknown,
  season: string,
): NbbCompetition[];
parseStandings(
  payload: unknown,
  competitionId: number,
  fallbackSeason: string,
): NbbStandings;
parseTeamHistory(
  payload: unknown,
  clubId: number,
): NbbTeam[];
parseLocations(payload: unknown): NbbLocation[];
```

Parsers throw `NbbResponseError` when the root is invalid or a required identifier is missing.

`asJsonObject(payload)` validates and returns an object-shaped payload.

## Add W-L-D records

`addRecordsToStandings()` is the pure helper behind `standingsWithRecords()`:

```ts
import { addRecordsToStandings } from "nbb-stats";

const enriched = addRecordsToStandings(standings, competitionGames);
```

It counts only completed games with both final scores. Existing normalized standing rows are copied and their record fields are replaced by the calculated values.

## Multiple competitions and phases

A team can participate in more than one competition in the same season:

- a league and a cup;
- first-half and second-half leagues;
- qualifying and knockout stages.

Do not identify a team-season solely by its display name. Keep the team ID, competition ID, season, and optional phase together.

```ts
const entries = await nbb.teams({ season: "2024-2025" });

for (const entry of entries) {
  console.log({
    teamId: entry.id,
    competitionId: entry.competitionId,
    phase: entry.phase,
    type: entry.type,
  });
}
```

## Build cup stages

For a complete tournament, use the high-level traversal:

```ts
const stages = await nbb.cupTournament(251, {
  season: "2017-2018",
});
```

It follows the registrations of advancing teams through later stages, so the result continues through the final after the selected team is eliminated. Requests are intentionally performed in source-friendly sequence and remain bounded by `maxPasses` and `maxCompetitions`.

For already-fetched data, the pure `groupCupStages()` helper remains available:

Fetch the relevant cup competitions and pass their already-fetched games to `groupCupStages()`:

```ts
import { groupCupStages } from "nbb-stats";

const competitions = await nbb.competitions({
  season: "2017-2018",
});

const cupCompetitions = competitions.filter((competition) =>
  /beker|cup/i.test(competition.name),
);

const withGames = [];
for (const competition of cupCompetitions) {
  withGames.push({
    id: competition.id,
    name: competition.name,
    games: await nbb.competitionGames(competition.id, {
      season: competition.season,
    }),
  });
}

const stages = groupCupStages(withGames);
```

The loop is intentionally sequential. The shared queue would also serialize parallel cold misses, but sequential code makes the work and logs easier to understand.

Stage inference recognizes common Dutch names for:

- qualifying, group, and pool phases;
- numbered rounds;
- round of 16;
- quarterfinals;
- semifinals;
- finals.

Unknown competition names remain a separate knockout stage. Games are deduplicated by ID and sorted by start time.

`groupCupStages()` performs no source requests.

## Standings history snapshots

`standingsWithHistory()` creates chart-ready position snapshots from cached standings and game JSON:

```ts
const standings = await nbb.standingsWithHistory(4180, {
  season: "2026-2027",
});

const history = standings.history;
```

The pure `buildStandingsHistory(games, entries)` helper is also exported for already-normalized data. It groups completed games by Amsterdam game weekend, derives interim positions, and uses official positions for the final frame. It never requests HTML.

## Standalone schedule helpers

The refresh helpers can be used without a client:

```ts
import {
  amsterdamDateTimeToIso,
  freshUntilForSeason,
  inferSeason,
  isHistoricalSeason,
  nextRefreshAt,
  previousSeason,
  seasonRange,
  zonedDateTimeToUtc,
} from "nbb-stats";
```

Examples:

```ts
inferSeason(new Date("2026-08-17T12:00:00Z"));
// "2026-2027"

isHistoricalSeason("2025-2026", "2026-2027");
// true

nextRefreshAt(new Date("2026-08-22T12:00:00Z"));
// Saturday 17:00 Europe/Amsterdam as a UTC Date

amsterdamDateTimeToIso("2026-08-14 20:30:00.000");
// "2026-08-14T18:30:00.000Z"

seasonRange("2026-2027", 3);
// ["2026-2027", "2025-2026", "2024-2025"]
```

## Crawler detection helpers

```ts
import {
  isLikelyCrawler,
  requestOptionsForUserAgent,
} from "nbb-stats";

isLikelyCrawler("Googlebot/2.1");
// true

requestOptionsForUserAgent("Googlebot/2.1");
// { refresh: "cache-only" }
```

See [Responsible Usage and Crawler Safety](Responsible-Usage-and-Crawler-Safety) for deployment guidance.

## Custom source for testing

The public source interval must stay at 15 seconds or longer. Tests can use a local compatible server and a shorter interval:

```ts
const nbb = new NBBStats({
  clubId: 57,
  cache: new MemoryCache(),
  baseUrl: "http://localhost:8787/db/json/",
  minRequestIntervalMs: 1,
});
```

HTTP is accepted only for localhost and `127.0.0.1`. Remote base URLs must use HTTPS.

## Mock fetch

```ts
import { MemoryCache, NBBStats } from "nbb-stats";

const mockFetch: typeof fetch = async (input) => {
  const url = new URL(input.toString());

  if (url.pathname.endsWith("wedstrijd.pl")) {
    return Response.json({
      seizoen: "2026-2027",
      wedstrijden: [],
    });
  }

  return new Response("Not found", { status: 404 });
};

const nbb = new NBBStats({
  clubId: 57,
  cache: new MemoryCache(),
  baseUrl: "https://example.test/db/json/",
  fetch: mockFetch,
  minRequestIntervalMs: 1,
});
```

## Custom cache backend

Implement `CacheBackend` when an environment has a different atomic key-value store. Atomic compare-and-set and delete-if-owned behavior are mandatory; see [Cache Backends](Cache-Backends).

## Raw source preservation

When extending normalization, keep `raw` untouched and add optional normalized fields. That allows applications to move gradually and preserves information if the source adds new fields before NBB-Stats publishes support.
