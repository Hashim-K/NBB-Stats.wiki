# Getting Started

This guide takes a new project from installation to its first cached NBB Database query.

## 1. Requirements

- Node.js 22.5 or newer
- a server-side JavaScript or TypeScript runtime
- an NBB Database club ID
- persistent storage for the cache
- React 18 or newer only when using the optional component package

The default cache uses Node's built-in `node:sqlite` module, which is why Node 22.5 is the minimum version.

> [!WARNING]
> Do not instantiate the client in browser code. Keep NBB credentials, traffic control, and caching on the server. React components from `nbb-stats/react` are presentation-only and should receive already-fetched data.

## 2. Find the database IDs

Use the [NBB Database ID lookup](https://db.basketball.nl/db/service/howtolink.pl) to find club, team, and competition IDs.

These are NBB Database IDs, not Foys IDs. Seasons use the `YYYY-YYYY` format:

```text
2026-2027
```

The client infers the current season using July as the season boundary, so most applications only need to configure the club ID.

## 3. Install the package

Choose one package manager:

```sh
npm install nbb-stats
pnpm add nbb-stats
yarn add nbb-stats
bun add nbb-stats
```

For React components, install React if it is not already part of the project:

```sh
npm install react
```

## 4. Create a client

```ts
import { NBBStats } from "nbb-stats";

const nbb = new NBBStats({
  clubId: 57,
  contact: "webmaster@example.nl",
  sqlite: {
    filename: "./data/nbb-cache.sqlite",
  },
});
```

`contact` is added to the source request's User-Agent. Use an email address or contact page that allows the data maintainer to reach the operator if a deployment causes unexpected load.

The SQLite parent directory is created automatically. In Docker, mount `./data` as a persistent volume.

## 5. Fetch data

```ts
const games = await nbb.games();
const teams = await nbb.teams();
const competitions = await nbb.competitions();
const club = await nbb.club();

console.log(club?.name);
console.log(`${games.length} games in ${nbb.currentSeason}`);
```

The first cold request may wait for the shared upstream queue. Repeating the same request reads the cache instead of contacting the NBB Database again.

## 6. Query one resource

```ts
const game = await nbb.game(540825);
const location = await nbb.location(555);
const standings = await nbb.standings(4180);
const teamGames = await nbb.teamGames(251, {
  season: "2017-2018",
});
const allTeamSeasons = await nbb.teamHistory();
const tableWithGraph = await nbb.standingsWithHistory(4180);
```

`game()` first checks the cached current club schedule. It only requests the game-specific JSON endpoint if that game is not already available there.

## 7. Close owned resources

Close the client when a short-lived process exits:

```ts
try {
  const games = await nbb.games();
  console.log(games);
} finally {
  await nbb.close();
}
```

For a long-running web server, keep one client per cache configuration and close it during graceful shutdown.

## 8. A complete script

```ts
import { NBBStats } from "nbb-stats";

const nbb = new NBBStats({
  clubId: Number(process.env.NBB_CLUB_ID),
  contact: process.env.NBB_CONTACT,
  sqlite: {
    filename: process.env.NBB_CACHE_FILE ?? "./data/nbb-cache.sqlite",
  },
});

try {
  const games = await nbb.games();
  console.log(`${games.length} games for ${nbb.currentSeason}`);

  for (const game of games.slice(0, 3)) {
    console.log(`${game.startAt}: ${game.homeTeam} – ${game.awayTeam}`);
  }
} finally {
  await nbb.close();
}
```

Run it with:

```sh
NBB_CLUB_ID=57 \
NBB_CONTACT=webmaster@example.nl \
node ./scripts/example.mjs
```

## 9. Choose the next guide

- Read [Configuration](Configuration) before changing request intervals or refresh boundaries.
- Read [Cache Backends](Cache-Backends) before deploying multiple instances.
- Read [Responsible Usage and Crawler Safety](Responsible-Usage-and-Crawler-Safety) before exposing historical routes.
- Read [React Components](React-Components) to render the normalized data.
- Read [Scheduling and Deployment](Scheduling-and-Deployment) to prewarm the club snapshot after source imports.
