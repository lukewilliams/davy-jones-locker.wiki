The browser runs everything it can. The engine is for the rest: Python
nodes, SQL over your own database, and the AI assistant. It's two
containers:

- **the engine** (FastAPI): the API the browser talks to. It holds your
  settings and secrets.
- **the runner**: the sandbox Python scripts run in. It holds no secrets and
  can reach nothing but the engine.

and a third once your app has node kinds of its own: **the node worker**,
which runs them (the engine README's "The app's node kinds").

Every setting is in the
[engine README](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/engine/README.md)
and the `.env.example` files. This page walks through setting it up.

> **Local development signs no one in.** With `IS_LOCAL=true` and no sign-in
> set up, anyone who can reach the engine can use it, including the
> assistant's budget (and with `NODE_NETWORK=open`, your node kinds can
> reach the internet): run it on your own machine only. Anywhere else, set up [sign-in](#5-sign-in) first;
> the engine won't start without it. See the [Security Model](Security-Model).

## 1. Start it

You need Docker with Compose and Buildx. From a clone of the repo:

```
cp davy-jones-locker/.env.example davy-jones-locker/.env
cp davy-jones-locker/engine/.env.example davy-jones-locker/engine/.env
cp davy-jones-locker/engine/runner.env.example davy-jones-locker/engine/runner.env
docker compose -f davy-jones-locker/compose.yaml up -d --build
```

The first file is compose's own. It holds `IS_LOCAL=true`, which compose
passes to the engine: without it the engine counts as deployed, and refuses
to start until [sign-in](#5-sign-in) is set up. (Running the engine without
Docker, set `IS_LOCAL=true` in the environment.) It also holds
`NODE_NETWORK=none`: the node worker reaches the engine and nothing else.
Set it to `open` if your node kinds call web services; that's for local
development only, and the engine won't start with it otherwise. Each must be
exactly one of its two values; anything else stops compose with "undefined
network outside-…" or the engine with a message saying why.

Check it answers:

```
curl http://localhost:9001/health
```

It answers `{"status": "ok", "local": true, ...}`, and logs a warning that
it's in local development. As it is, it runs Python nodes; the next steps
add a database for SQL and the AI assistant.

After editing `.env`, recreate the engine so it reads the file again
(`restart` doesn't):

```
docker compose -f davy-jones-locker/compose.yaml up -d --force-recreate engine
```

## 2. Point your app at it

The browser reaches the engine through your app's own address, at
`/engines/<service>` (`/engines/engine` with the compose file as it is), so
there's no cross-origin setup. Give the app shell that path:

```vue
<DavyJonesLocker engine-url="/engines/engine" engine-name="The engine" ... />
```

and have whatever serves your app pass that path on to the engine, without
the prefix. With Vite, in development:

```js
server: {
  proxy: {
    '/engines/engine': {
      target: 'http://localhost:9001',
      rewrite: (path) => path.replace(/^\/engines\/engine/, ''),
    },
  },
},
```

With nginx in front of a built app:

```nginx
location /engines/engine/ {
    proxy_pass http://localhost:9001/;   # the trailing / drops the prefix
    client_max_body_size 200m;           # match MAX_UPLOAD_MB
    proxy_read_timeout 120s;             # longer than RUN_TIMEOUT_SECONDS
}
```

The status bar, bottom left, turns green ("LIVE · connected to server … ·
LOCAL") once the app can reach it.

**Serve DuckDB's extensions** too, from your app: Parquet (and every table
from the engine), JSON, Excel, time zones, geo files and spatial SQL need
them. The browser's DuckDB loads them from your app, not from DuckDB's
servers (a query's own requests elsewhere are stopped only by your page's
Content-Security-Policy). The shell's package has a command that fetches them into a folder
(35 MB, 9 MB gzipped); with Vite, run it before `dev` and `build` in your
app's `package.json`:

```json
"scripts": {
  "extensions": "davy-jones-locker-extensions public/duckdb-extensions",
  "predev": "npm run extensions",
  "prebuild": "npm run extensions"
}
```

and leave `public/duckdb-extensions/` out of git (in the app folder's
`.gitignore`; from the repository root's, `**/public/duckdb-extensions/`,
since a pattern with a slash in the middle matches only beside its own
`.gitignore`). Serve the `.gz` copies if
your server can, and a missing file as a 404 rather than your app's page
(the [shell README's "DuckDB's extensions"](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/README.md#duckdbs-extensions)
has an nginx block). Without them, CSV and plain SQL work, and anything else
says which extension it needs and where it looked.

## 3. Add a database

With a database, SQL nodes can read your tables, and the engine keeps its own
records (saved graphs, stored files, runs). It's Postgres, used through two
roles:

| Role | Setting | Used for | Can |
|---|---|---|---|
| owner (`engine`) | `DATABASE_URL` | the engine's own tables, in schema `flow` | own the database |
| reader (`engine_reader`) | `QUERY_DATABASE_URL` | SQL nodes | read schema `public`, and nothing else |

SQL nodes read through the reader. Without `QUERY_DATABASE_URL` they'd use the
owner, which can also read the engine's own tables, so set both.
Without either, there's no database to read: a query naming `db` fails,
saying the engine has no query database.

**For development**, engine-shared runs a Postgres with both roles made:

```
cp davy-jones-locker/engine-shared/.env.example davy-jones-locker/engine-shared/.env
docker compose -f davy-jones-locker/engine-shared/compose.yaml up -d --wait
```

Then uncomment the `shared` lines in `davy-jones-locker/compose.yaml` (two
of them: the engine's network, and the network at the bottom), and the two
URLs in the engine's `.env`, and recreate the engine.

It's its own compose project, so stopping the engine leaves the database and
its data alone. If port 5432 is already taken on your machine, set
`POSTGRES_PORT` in its `.env`.

**Your own Postgres:** run
[engine-roles.sql](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/engine-shared/postgres/engine-roles.sql)
against it as a superuser (the `psql` command is at the top of the file) to
make the same database and roles, then set the two URLs.

**Your data** goes in the database's `public` schema. A SQL node then reads it
by name: `SELECT * FROM orders`, or `db.public.orders` in full. Tables made
by the owner or the superuser are readable by the reader automatically; for
anyone else's, `GRANT SELECT ON <table> TO engine_reader`. Data in another
schema is read by its full name, `db.reporting.posts`, once the reader has
`USAGE` on the schema and `SELECT` on its tables.

## 4. Set up the AI assistant

The assistant goes through a [LiteLLM](https://docs.litellm.ai/) proxy, so it
can use any model the proxy offers. In the engine's `.env`:

```
LITELLM_BASE_URL=https://litellm.example.internal
LITELLM_API_KEY=sk-...
ASSIST_MODEL=<a model the proxy offers>
```

It's off until all three are set. `GET /models` on the proxy, with the key,
lists the models the key may use. The key stays on the engine: the browser
never sees it, and scripts in the runner can't read it.

`ASSIST_SAMPLE_ROWS` (default 3) is how many rows of each input the model is
sent as examples. Set it to 0 to send only column names and types.

If the proxy runs on the Docker host itself, the engine reaches it as
`host.docker.internal`, which needs this on the engine's service:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

## 5. Sign in

Anywhere but your own machine, the engine signs people in, and serves only
those you name. Pick a provider with `IDENTITY` in the engine's `.env`:

- **`oidc`**: any OpenID Connect provider, hosted or your own. Register the
  engine there as a web application (a confidential client) whose redirect
  address is your engine's public address plus `/auth/callback`.
- **`header`**: a proxy in front of the engine signs people in and tells the
  engine who they are in headers.

For OIDC:

```
IDENTITY=oidc
ALLOWED_USERS=*@example.com
PUBLIC_URL=https://myapp.example.com/engines/engine
SECRET_KEY=<48 random characters>
OIDC_DISCOVERY_URL=https://<your provider>/.well-known/openid-configuration
OIDC_CLIENT_ID=<the engine's client ID there>
OIDC_CLIENT_SECRET=<its secret>
```

- `ALLOWED_USERS` is who may use it: email patterns (`*@example.com`, or one
  address) and groups (`group:<id>`), comma-separated.
- `PUBLIC_URL` is where browsers reach the engine: your app's address plus
  `/engines/<service>`.
- `SECRET_KEY` encrypts the sign-in cookie and everyone's saved `b.`
  settings. Make one with
  `python -c "import secrets; print(secrets.token_urlsafe(48))"`, and keep
  it: changing it signs everyone out and loses their saved settings.

Opening the app then goes to your provider to sign in, and comes back. The
status bar shows your email after the server's address, and
`f.Security.SignOut` in the Terminal signs you out. Someone `ALLOWED_USERS`
doesn't name sees "isn't allowed to use this engine". Each person's `b.`
settings are their own, kept in the engine's database.

For a proxy (`IDENTITY=header`), the engine README's "Sign-in" has the header
names and how the engine knows the headers came from your proxy (a shared
secret, or its address). The proxy must replace any of those headers a
browser sends.

**To try it on your own machine**, engine-shared's identity-mock is a
provider that signs in whoever you say you are:

```
docker compose -f davy-jones-locker/engine-shared/compose.yaml --profile identity up -d --build --wait
```

then, with `IS_LOCAL=true` still set:

```
IDENTITY=oidc
ALLOWED_USERS=*@example.com
PUBLIC_URL=http://localhost:8080/engines/engine
SECRET_KEY=<48 random characters>
OIDC_DISCOVERY_URL=http://identity-mock:3000/.well-known/openid-configuration
OIDC_CLIENT_ID=engine-dev
OIDC_CLIENT_SECRET=engine-dev-secret
```

(the engine joins the `shared` network, as for the database). Recreate the
engine (`docker compose ... up -d --force-recreate engine`) after changing
`.env`.

## Python libraries

Scripts can import pandas, numpy and pyarrow, and nothing else, until you add
more. Nothing is installed while a script runs. To add a library:

1. Add it, with its version, to `davy-jones-locker/engine/runner/requirements.in`.
2. Recompile the pinned, hashed list (the command is at the top of that file;
   it needs [uv](https://docs.astral.sh/uv/)).
3. Rebuild both images: the runner installs it, and the engine tells the
   assistant it's there.
   ```
   docker compose -f davy-jones-locker/compose.yaml up -d --build
   ```

**Geo libraries.** Where the runner has geopandas, a Python node's inputs
with geometry are GeoDataFrames with their CRS, and a GeoDataFrame it
returns keeps its geometry and CRS downstream. The framework's runner
doesn't include it: your app adds geopandas (with shapely, pyproj and
pyogrio) in a runner image built on the framework's, with a
`requirements.txt` of its own, and copies its `requirements.in` into the
engine's image with `RUNNER_PACKAGES_FILE` naming it, so the assistant knows
too. The engine README's "Python and geometry" has the Dockerfile.

## Limits

The defaults are in the `.env.example` files. The ones you're most likely to
change:

| Setting | File | Default | |
|---|---|---|---|
| `QUERY_TIMEOUT_SECONDS` | `.env` | 60 | how long a server SQL query may run |
| `QUERY_MEMORY_LIMIT` | `.env` | 1GB | memory for a server SQL query |
| `MAX_UPLOAD_MB` | `.env` | 200 | the largest input the browser may send |
| `RUN_TIMEOUT_SECONDS` | both | 60 | how long a Python script may run (keep the two in step) |
| `RUN_MEMORY_MB` | `runner.env` | 1536 | memory for a Python script |

The runner container's own limits (3 GB, 2 CPUs, 128 processes) are in
`compose.yaml`. It runs one script at a time; for more at once, add replicas
rather than raising `RUN_CONCURRENCY`, since runs in one container could read
each other's scratch files.

Never put credentials in `runner.env`: scripts run beside it.

## Your own app's engine

To name the engine for your app, or add to it, build on the framework's:

```python
# main.py
from davy_jones_locker import create_app

app = create_app(title="engine-myapp")
```

```dockerfile
FROM ghcr.io/lukewilliams/davy-jones-locker-engine:0.5.0
COPY main.py ./
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "3000"]
```

The framework's images are published for each release, tagged with its
version: `ghcr.io/lukewilliams/davy-jones-locker-engine`, `-runner` (the
Python sandbox) and `-node-worker`. Name the version you build on; there's no
`latest`. Or build them yourself from `davy-jones-locker/engine/`, as
`compose.yaml` does.

Copy `compose.yaml` into your app and rename its services
(`engine-myapp`, `engine-myapp-runner`). The service name is part of the
app's URL (`/engines/engine-myapp`), so change `engine-url` and your proxy to
match. The engine README has the details.

## Running it without Docker

For working on the engine itself, [CONTRIBUTING.md](https://github.com/lukewilliams/davy-jones-locker/blob/main/CONTRIBUTING.md#setting-up)
runs both halves with uvicorn. There's no container around the runner then,
and on macOS and Windows some of its limits don't apply, so use it for
development only.

Start the engine with `TZ=UTC`, as CONTRIBUTING.md's command does. Without
it, the engine takes its machine's time zone, so a `TIMESTAMPTZ`'s date parts
and casts (`hour()`, `::DATE`) can differ from the browser's, which runs in
UTC as the engine's image does.
