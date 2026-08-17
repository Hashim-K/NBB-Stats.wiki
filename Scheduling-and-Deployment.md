# Scheduling and Deployment

NBB-Stats never starts background timers. The application scheduler decides when to prewarm current data.

## Recommended schedule

The default cache boundaries are:

- every day at 00:30 Europe/Amsterdam;
- Saturday and Sunday at 17:00 Europe/Amsterdam.

These times follow roughly one hour after the source import starts. Use `syncClub()` at those boundaries.

## Synchronization script

Create a small server-side script:

```js
// scripts/sync-nbb.mjs
import { NBBStats } from "nbb-stats";

const clubId = Number(process.env.NBB_CLUB_ID);
if (!Number.isInteger(clubId) || clubId <= 0) {
  throw new Error("NBB_CLUB_ID must be a positive integer");
}

const nbb = new NBBStats({
  clubId,
  contact: process.env.NBB_CONTACT,
  sqlite: {
    filename:
      process.env.NBB_CACHE_FILE ?? "./data/nbb-cache.sqlite",
  },
});

try {
  const report = await nbb.syncClub();
  console.log(JSON.stringify(report, null, 2));
  if (report.errors.length) process.exitCode = 1;
} finally {
  await nbb.close();
}
```

`syncClub()` uses `wait` by default and processes clubs, games, teams, the all-season team overview, competitions, and locations sequentially. Re-running within the same freshness window is a cache hit and does not resend source requests.

## Cron

Use Amsterdam time explicitly:

```cron
CRON_TZ=Europe/Amsterdam

# After the nightly import, every day
30 0 * * * cd /srv/app && /usr/bin/node scripts/sync-nbb.mjs

# After the extra afternoon import, weekends only
0 17 * * 6,0 cd /srv/app && /usr/bin/node scripts/sync-nbb.mjs
```

Ensure the cron user can read the application, write the SQLite directory, and access required environment variables.

## systemd

Example service:

```ini
# /etc/systemd/system/nbb-stats-sync.service
[Unit]
Description=Prewarm NBB-Stats club cache

[Service]
Type=oneshot
WorkingDirectory=/srv/app
EnvironmentFile=/srv/app/.env
ExecStart=/usr/bin/node /srv/app/scripts/sync-nbb.mjs
User=app
Group=app
```

Example timer:

```ini
# /etc/systemd/system/nbb-stats-sync.timer
[Unit]
Description=Schedule NBB-Stats cache prewarming

[Timer]
OnCalendar=*-*-* 00:30:00 Europe/Amsterdam
OnCalendar=Sat,Sun *-*-* 17:00:00 Europe/Amsterdam
Persistent=true
RandomizedDelaySec=120
Unit=nbb-stats-sync.service

[Install]
WantedBy=timers.target
```

A small randomized delay is source-friendly when many clubs use the same integration.

Enable it:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now nbb-stats-sync.timer
systemctl list-timers nbb-stats-sync.timer
```

## Docker with SQLite

```yaml
services:
  web:
    image: ghcr.io/example/club-site:latest
    restart: unless-stopped
    environment:
      NBB_CLUB_ID: "57"
      NBB_CONTACT: "webmaster@example.nl"
      NBB_CACHE_FILE: "/app/data/nbb-cache.sqlite"
    volumes:
      - nbb-data:/app/data

volumes:
  nbb-data:
```

Run the scheduled command in the same container through the host scheduler, or create a dedicated scheduler service using the same image and volume.

```yaml
services:
  nbb-sync:
    image: ghcr.io/example/club-site:latest
    profiles: ["jobs"]
    command: ["node", "scripts/sync-nbb.mjs"]
    environment:
      NBB_CLUB_ID: "57"
      NBB_CONTACT: "webmaster@example.nl"
      NBB_CACHE_FILE: "/app/data/nbb-cache.sqlite"
    volumes:
      - nbb-data:/app/data
```

Do not run two SQLite-backed replicas with separate volumes. They would have separate caches and separate request queues.

## Multiple replicas or hosts

Use PostgreSQL, MySQL, or Redis:

```ts
const nbb = new NBBStats({
  clubId: 57,
  cache: new RedisCache({
    url: process.env.REDIS_URL!,
    prefix: "production:nbb",
  }),
});
```

Every replica must use:

- the same API/history base URLs and `queueKey`;
- the same cache database;
- the same Redis prefix or SQL table;
- the same traffic interval policy.

That is what makes the 15-second queue global across the deployment.

## Serverless platforms

Do not rely on the default SQLite file in an ephemeral serverless function. Each cold instance can receive a new filesystem and therefore a new queue.

Use:

- managed Redis;
- managed PostgreSQL;
- managed MySQL;
- a long-lived backend implementing `CacheBackend` atomically.

Run `syncClub()` from the platform's scheduled jobs and let request handlers use normal `background` or crawler-aware cache-only policy.

## Kubernetes

Recommended pattern:

- Deploy web replicas with one shared Redis/SQL cache.
- Add a Kubernetes CronJob for nightly and weekend prewarming.
- Prevent overlapping CronJobs with `concurrencyPolicy: Forbid`.
- Keep the 15-second interval unchanged.
- Store contact and club configuration in normal environment configuration, not source code.

The application queue protects against accidental overlap, but scheduler-level non-overlap keeps logs and job status clearer.

## Graceful shutdown

For a long-running server:

```ts
async function shutdown() {
  await nbb.close();
  process.exit(0);
}

process.once("SIGTERM", shutdown);
process.once("SIGINT", shutdown);
```

Close application-owned PostgreSQL, MySQL, or externally supplied Redis clients separately after the NBB client stops using them.

## Monitoring scheduled runs

`syncClub()` returns a partial report instead of throwing on the first resource failure:

```ts
const report = await nbb.syncClub();

console.info({
  durationMs:
    Date.parse(report.finishedAt) - Date.parse(report.startedAt),
  resources: report.resources,
  errors: report.errors,
});
```

Alert on a non-empty `errors` array, but do not immediately hammer the source with retries. Let the next scheduled or human request use the normal stale and circuit-breaker behavior.

## Verify schedule calculations

```ts
console.log({
  season: nbb.currentSeason,
  nextRefresh: nbb.nextRefreshAt().toISOString(),
});
```

This is useful for detecting a misconfigured time zone or refresh clock before deployment.

## Deployment checklist

- [ ] Node.js is at least 22.5.
- [ ] The NBB client runs only on the server.
- [ ] `contact` identifies an operator.
- [ ] Cache storage survives deployments.
- [ ] Every source-capable replica shares one backend.
- [ ] A prewarm job runs at 00:30 Amsterdam daily.
- [ ] A second job runs at 17:00 Amsterdam on weekends.
- [ ] Scheduled jobs inspect `report.errors`.
- [ ] Crawler requests use cache-only policy.
- [ ] Deep generated routes have an intentional robots/indexing policy.
- [ ] Shutdown closes owned resources.
