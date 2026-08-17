# NBB-Stats Wiki

NBB-Stats is a server-side TypeScript/JavaScript client and optional React component kit for compact NBB Database JSON responses.

Configure a club once, then retrieve games, teams, competitions, standings, locations, clubs, and game statistics through a persistent, shared cache:

```ts
import { NBBStats } from "nbb-stats";

const nbb = new NBBStats({
  clubId: 57,
  contact: "webmaster@example.nl",
});

const games = await nbb.games();
const teams = await nbb.teams();
const standings = await nbb.standings(4180);
const history = await nbb.teamHistory();
```

## Why this library exists

The NBB Database is maintained on a shared server. A normal website visit can fan out into many source requests, and search crawlers can multiply that traffic dramatically. NBB-Stats makes responsible behavior the default:

- only compact JSON responses are requested; automatic HTML retrieval is forbidden;
- the API and all-season overview hosts share one upstream queue;
- upstream request starts are separated by at least 15 seconds;
- identical requests are cached and coalesced;
- SQLite, PostgreSQL, MySQL, and Redis can coordinate multiple processes;
- historical seasons are retained permanently;
- current data refreshes only after the source import windows;
- stale data can be served while a single process refreshes it;
- crawlers can be restricted to cache-only reads;
- no automatic retries amplify an upstream failure.

The core client is deliberately server-only. The optional React components accept data as props and never contact the source.

## Install

```sh
npm install nbb-stats
# or: pnpm add nbb-stats
# or: yarn add nbb-stats
# or: bun add nbb-stats
```

Node.js 22.5 or newer is required. React 18 or newer is an optional peer dependency and is only needed for `nbb-stats/react`.

## Documentation map

| Start here | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, club IDs, the first client, and a first query |
| [Architecture](Architecture) | Request flow, cache envelopes, locks, queues, and boundaries |
| [Configuration](Configuration) | Every `NbbStatsOptions` setting and its default |
| [Client API](Client-API) | All client methods and query option types |
| [Data Models](Data-Models) | Normalized TypeScript models and their fields |
| [Caching and Refreshes](Caching-and-Refreshes) | Refresh modes, source windows, stale data, and historical data |
| [Cache Backends](Cache-Backends) | SQLite, PostgreSQL, MySQL, Redis, memory, and custom backends |
| [Responsible Usage and Crawler Safety](Responsible-Usage-and-Crawler-Safety) | Source-friendly deployment and zero-traffic crawler handling |
| [React Components](React-Components) | Games, standings, history charts, cup brackets, styling, and localization |
| [Scheduling and Deployment](Scheduling-and-Deployment) | Cron, Docker, multi-instance, and serverless guidance |
| [Advanced Usage](Advanced-Usage) | Raw JSON, parsing helpers, cup stages, custom fetch, and schedule helpers |
| [Errors and Troubleshooting](Errors-and-Troubleshooting) | Error classes, failure behavior, diagnosis, and recovery |
| [Development and Contributing](Development-and-Contributing) | Local development, tests, project structure, and contribution rules |
| [Releases and Publishing](Releases-and-Publishing) | Versioning, CI, npm publishing, and trusted publishing |

## Project links

- [npm package](https://www.npmjs.com/package/nbb-stats)
- [GitHub repository](https://github.com/Hashim-K/NBB-Stats)
- [Issue tracker](https://github.com/Hashim-K/NBB-Stats/issues)
- [Official NBB Database JSON documentation](https://db.basketball.nl/help/koppelingen/json)
- [NBB Database ID lookup](https://db.basketball.nl/db/service/howtolink.pl)

> [!IMPORTANT]
> NBB-Stats is an independent community-maintained client. It is not an official product of Basketball Nederland or Basketballstats.nl. Basketball Nederland supplies current competition data to the database; its documentation and historical data are curated by Jaap Voets.
