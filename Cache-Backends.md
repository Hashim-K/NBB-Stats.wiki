# Cache Backends

The cache is not merely a performance optimization. It also coordinates response refresh locks and the global upstream queue. Production deployments must use a persistent backend shared by every instance that can contact the same source.

## Choosing a backend

| Backend | Best for | Persistence | Cross-process coordination | Extra package |
| --- | --- | --- | --- | --- |
| SQLite | one VPS, one host, Docker with a shared volume | file | yes, when processes share the file | none |
| PostgreSQL | existing PostgreSQL infrastructure, multiple hosts | database | yes | `pg` |
| MySQL | existing MySQL infrastructure, multiple hosts | database | yes | `mysql2` |
| Redis | distributed applications and short lock operations | Redis | yes | `redis` when using a URL |
| Memory | tests and short-lived one-process tools | no | no | none |

## SQLite — default

```ts
import { NBBStats } from "nbb-stats";

const nbb = new NBBStats({
  clubId: 57,
  sqlite: {
    filename: "./data/nbb-cache.sqlite",
  },
});
```

Default settings:

```text
filename:  ./.nbb-stats/cache.sqlite
table:     nbb_stats_cache
```

The backend:

- uses Node's built-in `node:sqlite` module;
- creates the parent directory and table automatically;
- enables WAL journal mode;
- sets a five-second SQLite busy timeout;
- uses `BEGIN IMMEDIATE` for atomic compare-and-set operations;
- stores permanent historical responses without an expiry;
- closes the database when `nbb.close()` is called.

### Docker volume

Mount the directory containing the database:

```yaml
services:
  app:
    image: ghcr.io/example/site:latest
    volumes:
      - nbb-cache:/app/data
    environment:
      NBB_CACHE_FILE: /app/data/nbb-cache.sqlite

volumes:
  nbb-cache:
```

Do not place the file in an ephemeral container layer if historical responses should survive redeployments.

### Multiple hosts

Do not share SQLite over an unreliable network filesystem. Use PostgreSQL, MySQL, or Redis when application instances run on separate hosts.

## PostgreSQL

Install the application-owned driver:

```sh
npm install pg
```

```ts
import { Pool } from "pg";
import { NBBStats, postgresDriver, SqlCache } from "nbb-stats";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

const cache = new SqlCache({
  dialect: "postgres",
  driver: postgresDriver(pool),
  tableName: "nbb_stats_cache",
});

const nbb = new NBBStats({ clubId: 57, cache });
```

The adapter accepts a `pg` Pool or Client with a compatible `query()` method.

The database role must be able to create the cache table on first use, unless the table has already been provisioned. NBB-Stats does not close the supplied pool:

```ts
await nbb.close();
await pool.end();
```

The application owns the second lifecycle call.

## MySQL

```sh
npm install mysql2
```

```ts
import mysql from "mysql2/promise";
import { mysqlDriver, NBBStats, SqlCache } from "nbb-stats";

const pool = mysql.createPool(process.env.DATABASE_URL!);

const cache = new SqlCache({
  dialect: "mysql",
  driver: mysqlDriver(pool),
});

const nbb = new NBBStats({ clubId: 57, cache });
```

The adapter accepts a `mysql2/promise` Pool or Connection with a compatible `execute()` method. The application owns and closes the pool.

## SQL schema

`SqlCache` creates one small table:

| Column | PostgreSQL | MySQL | Purpose |
| --- | --- | --- | --- |
| `cache_key` | `TEXT PRIMARY KEY` | `VARCHAR(255) PRIMARY KEY` | response, lock, or queue key |
| `cache_value` | `TEXT NOT NULL` | `LONGTEXT NOT NULL` | serialized envelope or coordinator value |
| `expires_at` | `BIGINT` | `BIGINT` | Unix epoch milliseconds, or `NULL` |

Custom table names must match `^[a-zA-Z_][a-zA-Z0-9_]*$`.

## Redis

Install the official client when NBB-Stats should create its own connection:

```sh
npm install redis
```

```ts
import { NBBStats, RedisCache } from "nbb-stats";

const cache = new RedisCache({
  url: process.env.REDIS_URL!,
  prefix: "nbb-stats",
});

const nbb = new NBBStats({ clubId: 57, cache });
```

The client connects lazily on the first cache operation.

### Existing Redis client

```ts
import { createClient } from "redis";
import { NBBStats, RedisCache } from "nbb-stats";

const client = createClient({ url: process.env.REDIS_URL });
await client.connect();

const cache = new RedisCache({
  client,
  prefix: "my-site:nbb",
});

const nbb = new NBBStats({ clubId: 57, cache });
```

When a client is supplied, `RedisCache.close()` does not quit it. The application owns that connection.

Redis compare-and-set and delete-if-owned operations use Lua scripts so locks and queue reservations remain atomic.

Use the same prefix across instances that need to share traffic coordination. Use a different prefix only to deliberately isolate an unrelated source or environment.

## Memory cache

```ts
import { MemoryCache, NBBStats } from "nbb-stats";

const nbb = new NBBStats({
  clubId: 57,
  cache: new MemoryCache(),
});
```

`MemoryCache` is useful for:

- deterministic tests;
- local examples with a short lifetime;
- a tool guaranteed to have exactly one process and no need to retain history.

It is a `Map` inside one process. It does not coordinate workers, containers, or subsequent executions. Do not use it for crawler-facing production routes.

## Custom backend

Implement the exported contract:

```ts
interface CacheBackend {
  get(key: string): Promise<string | undefined>;
  set(
    key: string,
    value: string,
    options?: { ttlMs?: number },
  ): Promise<void>;
  delete(key: string): Promise<void>;
  compareAndSet(
    key: string,
    expected: string | undefined,
    value: string,
    options?: { ttlMs?: number },
  ): Promise<boolean>;
  deleteIfValue(key: string, value: string): Promise<boolean>;
  close?(): Promise<void> | void;
}
```

### Atomicity requirements

`compareAndSet()` must atomically:

1. read the current non-expired value;
2. compare it with `expected`;
3. write the new value and expiry only when equal.

`expected === undefined` means “write only when no usable key exists.”

`deleteIfValue()` must atomically delete only when the stored value still equals the supplied token.

A naive read-then-write implementation is unsafe: two processes can reserve the same source request slot or both acquire a refresh lock.

## Backend health checklist

- All source-capable instances point at the same backend and namespace.
- Historical entries survive application deployments.
- The runtime can create or access the cache table/file.
- Database clocks are not used for TTL decisions; stored values use application epoch milliseconds.
- Redis eviction policy has enough memory for historical responses.
- SQLite's directory is writable and persisted.
- Application shutdown closes owned resources without closing shared pools too early.
