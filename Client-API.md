# Client API

All primary APIs are exported from `nbb-stats`.

```ts
import { NBBStats } from "nbb-stats";

const nbb = new NBBStats({ clubId: 57 });
```

Methods return Promises unless noted otherwise. Every data method accepts a refresh mode either directly or through a season-aware option object.

## Shared request options

```ts
type RequestOptions = {
  refresh?: "background" | "wait" | "force" | "cache-only";
};

type SeasonOptions = RequestOptions & {
  season?: string;
};
```

The default refresh mode is `background`. See [Caching and Refreshes](Caching-and-Refreshes) before using `force`.

## Club methods

### `clubs(options?)`

```ts
const clubs = await nbb.clubs({
  organizationId: 1,
  updatedAfter: "2026-08-01",
  refresh: "background",
});
```

Returns `Promise<NbbClub[]>` from `club.pl`.

`ClubsOptions` fields:

| Field | Type | Source parameter |
| --- | --- | --- |
| `organizationId` | `number` | `org_id` |
| `updatedAfter` | `string` | `date` |
| `refresh` | `RefreshMode` | local cache policy |

### `club(options?)`

```ts
const club = await nbb.club();
```

Calls `clubs()` and returns the entry matching the configured `clubId`, or `undefined`.

## Game methods

### `games(options?)`

```ts
const games = await nbb.games({
  season: "2026-2027",
  daysBack: 3,
  daysAhead: 14,
});
```

Returns `Promise<NbbGame[]>` from `wedstrijd.pl`.

With no specific resource filter, the configured club is added automatically. Supplying `gameId`, `teamId`, `competitionId`, or `locationId` suppresses that automatic club filter unless `clubId` is explicitly supplied.

`GamesOptions` fields:

| Field | Type | Source parameter / behavior |
| --- | --- | --- |
| `season` | `string` | `seizoen`; defaults to `currentSeason` |
| `clubId` | `number` | `clb_ID` |
| `teamId` | `number` | `plg_ID` |
| `gameId` | `string \| number` | `wed_ID` |
| `competitionId` | `number` | `cmp_ID` |
| `locationId` | `number` | `loc_ID` |
| `updatedAfter` | `string` | `date` |
| `daysBack` | `number` | `dagen_terug` |
| `daysAhead` | `number` | `dagen_vooruit` |
| `refresh` | `RefreshMode` | local cache policy |

### `clubGames(options?)`

```ts
const games = await nbb.clubGames({ season: "2025-2026" });
```

Convenience wrapper that always passes the configured `clubId` to `games()`.

### `game(gameId, options?)`

```ts
const game = await nbb.game(540825, { season: "2026-2027" });
```

Returns `Promise<NbbGame | undefined>`.

For the current season, it first reads the configured club schedule and searches it locally. Only a miss triggers a game-specific query. This avoids a redundant upstream request for games already present in the club snapshot.

### `teamGames(teamId, options?)`

```ts
const games = await nbb.teamGames(251, {
  season: "2017-2018",
});
```

Validates a positive team ID and calls `games({ teamId, ...options })`.

### `competitionGames(competitionId, options?)`

```ts
const games = await nbb.competitionGames(4180);
```

Validates a positive competition ID and returns every game supplied by the competition query.

## Team methods

### `teams(options?)`

```ts
const teams = await nbb.teams({
  season: "2026-2027",
  clubId: 57,
});
```

Returns normalized `NbbTeam[]` from `team.pl`. The parser filters the response to the requested club.

`TeamsOptions` fields:

| Field | Type | Source parameter / behavior |
| --- | --- | --- |
| `season` | `string` | `seizoen`; defaults to `currentSeason` |
| `clubId` | `number` | `clb_ID`; defaults to configured club |
| `updatedAfter` | `string` | `date` |
| `refresh` | `RefreshMode` | local cache policy |

### `teamHistory(options?)`

```ts
const history = await nbb.teamHistory({
  seasons: ["2026-2027", "2017-2018"],
});
```

Returns every known team, season, and competition mapping for a club from one cached `_output=JSON` overview request. `seasons` filters the aggregate locally and does not create additional source requests.

`TeamHistoryOptions` fields:

| Field | Type | Behavior |
| --- | --- | --- |
| `clubId` | `number` | Defaults to the configured club |
| `seasons` | `string[]` | Optional local filter |
| `refresh` | `RefreshMode` | Cache policy for the aggregate request |

### `teamCompetitions(teamId, options?)`

```ts
const competitions = await nbb.teamCompetitions(251, {
  season: "2017-2018",
});
```

Combines team registrations with competition metadata. It preserves separate league, cup, first-half, and second-half registrations and adds `competitionName` and `isCup`.

## Competition methods

### `competitions(options?)`

```ts
const competitions = await nbb.competitions({
  season: "2026-2027",
  organizationId: 1,
});
```

Returns `NbbCompetition[]` from `competities.pl`.

`CompetitionsOptions` fields:

| Field | Type | Source parameter / behavior |
| --- | --- | --- |
| `season` | `string` | `seizoen`; defaults to `currentSeason` |
| `clubId` | `number` | `clb_ID`; defaults to configured club |
| `all` | `boolean` | omits the club filter when true |
| `organizationId` | `number` | `org_ID` |
| `updatedAfter` | `string` | `date` |
| `refresh` | `RefreshMode` | local cache policy |

### `standings(competitionId, options?)`

```ts
const standings = await nbb.standings(4180, {
  season: "2026-2027",
});
```

Returns `Promise<NbbStandings>` from the compact JSON `stand.pl` endpoint. It does not request the HTML standings graph page.

### `standingsWithRecords(competitionId, options?)`

```ts
const standings = await nbb.standingsWithRecords(4180);
```

Combines the compact standings JSON with competition games to populate wins, losses, and draws. This is explicit because a cold call can require two distinct queued source requests.

Completed games are counted by comparing final scores. Tied scores increment `draws` for both teams.

### `standingsWithHistory(competitionId, options?)`

```ts
const standings = await nbb.standingsWithHistory(4180, {
  season: "2026-2027",
});
```

Returns W-L-D plus `history` position snapshots derived from competition-game JSON. The final frame is aligned with the official standings JSON. No HTML graph request is made.

### `cupTournament(teamId, options?)`

```ts
const stages = await nbb.cupTournament(251, {
  season: "2017-2018",
});
```

Discovers the selected team's cup registrations, follows advancing teams into subsequent registered competitions, and returns every available stage through the final—even after the selected team loses.

`CupTournamentOptions` adds:

| Field | Type | Default | Behavior |
| --- | --- | --- | --- |
| `clubId` | `number` | configured club | Club owning the selected team |
| `season` | `string` | current season | Tournament season |
| `competitionIds` | `number[]` | discovered | Optional known seed registrations |
| `maxPasses` | `number` | `12` | Traversal safety bound |
| `maxCompetitions` | `number` | `64` | Competition discovery safety bound |
| `refresh` | `RefreshMode` | `background` | Applied to every cache lookup |

## Location methods

### `locations(options?)`

```ts
const locations = await nbb.locations({
  includeAway: true,
});
```

Returns `NbbLocation[]` from `locatie.pl`.

`LocationsOptions` fields:

| Field | Type | Source parameter / behavior |
| --- | --- | --- |
| `clubId` | `number` | `club_id`; defaults to configured club |
| `locationId` | `number` | `loc_id` |
| `organizationId` | `number` | `org_id` |
| `updatedAfter` | `string` | `date` |
| `includeAway` | `boolean` | sends `uitwedstrijden=1` when true |
| `sportlinkId` | `string` | `sportlink` |
| `refresh` | `RefreshMode` | local cache policy |

### `location(locationId, options?)`

```ts
const venue = await nbb.location(555);
```

Validates a positive ID, queries `locations({ locationId })`, and returns the matching entry or `undefined`.

## Statistics

### `statistics(gameId, options?)`

```ts
const statistics = await nbb.statistics(540825);
```

Returns the source `stats.pl` response as a validated `JsonObject`. The game ID must be a positive integer. The source payload remains raw because statistics field availability can vary.

## Raw documented JSON

### `raw(endpoint, parameters, options?)`

```ts
const payload = await nbb.raw(
  "wedstrijd.pl",
  { clb_ID: 57, seizoen: "2026-2027" },
  { refresh: "wait" },
);
```

Returns a validated `JsonObject` while keeping all queue, cache, freshness, timeout, and circuit-breaker behavior.

Allowed endpoint names:

- `club.pl`
- `stand.pl`
- `wedstrijd.pl`
- `locatie.pl`
- `competities.pl`
- `team.pl`
- `stats.pl`

Arbitrary paths and HTML endpoints are rejected.

## Prewarming

### `syncClub(options?)`

```ts
const report = await nbb.syncClub({
  season: "2026-2027",
  refresh: "wait",
});
```

Warms these resources sequentially:

1. clubs;
2. configured club games;
3. configured club teams;
4. all-season team history;
5. configured club competitions;
6. home and away locations.

The default refresh mode is `wait`. Each resource failure is captured in `report.errors`, so one failure does not prevent later resources from being attempted.

See [Scheduling and Deployment](Scheduling-and-Deployment) for recommended run times.

## Scheduling helper

### `nextRefreshAt(now?)`

```ts
console.log(nbb.nextRefreshAt().toISOString());
```

Returns a `Date` for the next boundary under the client's configured refresh schedule. It does not start a timer or perform a request.

## Lifecycle

### `close()`

```ts
await nbb.close();
```

Delegates to the active cache backend's optional `close()` method.

- the default SQLite cache closes its database;
- a `RedisCache` closes only a client it created itself;
- externally supplied PostgreSQL, MySQL, and Redis clients remain owned by the application.
