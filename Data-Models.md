# Data Models

The client normalizes common source fields into stable TypeScript models. Every normalized model includes a `raw: JsonObject` property containing the original source object.

Optional properties are omitted when the source has no usable value.

## JSON primitives

```ts
type JsonPrimitive = string | number | boolean | null;
type JsonValue = JsonPrimitive | JsonObject | JsonValue[];
type JsonObject = {
  [key: string]: JsonValue | undefined;
};
```

## `NbbClub`

| Field | Type | Description |
| --- | --- | --- |
| `id` | `number` | NBB Database club ID |
| `organizationId` | `number?` | Organization ID |
| `number` | `string?` | Club or association number supplied by the source |
| `name` | `string` | Club name |
| `shirtColor` | `string?` | Shirt color description |
| `address` | `string?` | Club address |
| `postalCode` | `string?` | Postal code |
| `city` | `string?` | City |
| `website` | `string?` | Club website |
| `homeCity` | `string?` | Registered home city |
| `logo` | `string?` | Logo URL or source value |
| `raw` | `JsonObject` | Original club object |

## `NbbGame`

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` | Game ID normalized to a string |
| `season` | `string` | Season associated with the response |
| `startAt` | `string` | ISO timestamp converted from Amsterdam wall-clock time |
| `homeTeam` | `string` | Home team display name |
| `awayTeam` | `string` | Away team display name |
| `homeTeamId` | `number` | Home team ID |
| `awayTeamId` | `number` | Away team ID |
| `homeClubId` | `number` | Home club ID |
| `awayClubId` | `number` | Away club ID |
| `homeLogo` | `string?` | Home logo source value |
| `awayLogo` | `string?` | Away logo source value |
| `homeScore` | `number?` | Final home score when available |
| `awayScore` | `number?` | Final away score when available |
| `quarterScores` | `{ label; home?; away? }[]` | Q1, half-time, Q3, and final score snapshots |
| `venue` | `string?` | Venue name |
| `city` | `string?` | Venue city |
| `court` | `string?` | Court or field label |
| `locationId` | `number?` | Venue ID |
| `latitude` | `number?` | Venue latitude |
| `longitude` | `number?` | Venue longitude |
| `competitionId` | `number` | Competition ID |
| `gameNumber` | `string?` | Source game number |
| `statisticsAvailable` | `boolean` | True when the source marks statistics as available |
| `selectedClubAtHome` | `boolean` | True when the client's configured club is the home club |
| `completed` | `boolean` | True when both final scores are present |
| `raw` | `JsonObject` | Original game object |

`startAt` is an ISO UTC string. React components display it in `Europe/Amsterdam`.

## `NbbTeam`

| Field | Type | Description |
| --- | --- | --- |
| `id` | `number` | Team ID |
| `clubId` | `number` | Club ID |
| `competitionId` | `number` | Competition ID for this team entry |
| `name` | `string` | Team display name |
| `season` | `string` | Requested season |
| `type` | `string?` | Source team type |
| `phase` | `string?` | Source phase or season-half value |
| `raw` | `JsonObject` | Original team object |

A club team can have multiple entries in one season when it participates in a league, a cup, or multiple competition phases. Use both `id` and `competitionId` rather than assuming one row per display name.

`NbbTeamCompetition` extends this model with:

| Field | Type | Description |
| --- | --- | --- |
| `competitionName` | `string` | Resolved competition label |
| `isCup` | `boolean` | Inferred from team type or competition name |

## `NbbCompetition`

| Field | Type | Description |
| --- | --- | --- |
| `id` | `number` | Competition ID |
| `name` | `string` | Competition name |
| `number` | `string?` | Competition number or code |
| `organizationId` | `number?` | Organization ID |
| `season` | `string` | Requested season |
| `raw` | `JsonObject` | Original competition object |

## `NbbStandingEntry`

| Field | Type | Description |
| --- | --- | --- |
| `teamId` | `number` | Team ID |
| `clubId` | `number` | Club ID |
| `position` | `number` | Current table position |
| `team` | `string` | Team display name |
| `abbreviation` | `string?` | Short display name |
| `logo` | `string?` | Team or club logo source value |
| `played` | `number` | Games played |
| `wins` | `number?` | Wins, when supplied or calculated |
| `losses` | `number?` | Losses, when supplied or calculated |
| `draws` | `number?` | Draws, when supplied or calculated |
| `points` | `number` | Competition points |
| `pointsFor` | `number` | Scored points |
| `pointsAgainst` | `number` | Conceded points |
| `difference` | `number` | Points difference |
| `percentage` | `number?` | Source percentage when available |
| `raw` | `JsonObject` | Original standing row |

## `NbbStandings`

| Field | Type | Description |
| --- | --- | --- |
| `competitionId` | `number` | Queried competition ID |
| `competitionNumber` | `string?` | Source competition code |
| `name` | `string?` | Competition name |
| `season` | `string` | Response or requested season |
| `entries` | `NbbStandingEntry[]` | Rows sorted by ascending position |
| `raw` | `JsonObject` | Original standings response object |

Use `standingsWithRecords()` when wins, losses, and draws are missing and the extra competition-game query is acceptable.

## `NbbLocation`

| Field | Type | Description |
| --- | --- | --- |
| `id` | `number` | Location ID |
| `name` | `string` | Venue name |
| `address` | `string?` | Street address |
| `postalCode` | `string?` | Postal code |
| `city` | `string?` | City |
| `latitude` | `number?` | Latitude |
| `longitude` | `number?` | Longitude |
| `raw` | `JsonObject` | Original location object |

## `NbbStandingsHistory`

The animated React chart consumes prepared snapshots:

```ts
type NbbStandingsHistory = {
  dates: string[];
  series: Array<{
    name: string;
    teamId?: number;
    positions: number[];
  }>;
};
```

Each `positions[index]` corresponds to `dates[index]`. `standingsWithHistory()` prepares these snapshots from cached game JSON and aligns the final frame with the official standings. NBB-Stats never scrapes the expensive HTML standings-history graph.

## Cup models

```ts
type NbbCupCompetition = {
  id: number;
  name: string;
  games: NbbGame[];
};

type NbbCupStage = {
  id: string;
  key: string;
  order: number;
  kind: "group" | "knockout";
  name: string;
  competitions: NbbCupCompetition[];
  games: NbbGame[];
};
```

`groupCupStages()` turns already-fetched cup competition data into ordered stages. It does not make network requests.

## `ClubSyncReport`

```ts
type ClubSyncReport = {
  clubId: number;
  season: string;
  startedAt: string;
  finishedAt: string;
  resources: {
    clubs?: number;
    games?: number;
    teams?: number;
    teamHistory?: number;
    competitions?: number;
    locations?: number;
  };
  errors: Array<{
    resource: string;
    message: string;
  }>;
};
```

Counts appear only for completed resource steps. Inspect `errors` before treating a scheduled synchronization as fully successful.

## Raw data policy

Normalized fields are the stable convenience layer. `raw` exists for:

- source fields not normalized yet;
- debugging a changed response;
- gradual adoption of newly documented fields;
- lossless storage or auditing.

Do not mutate `raw` and assume normalized values will change. The two representations are plain values produced at parse time.
