Problems people have hit, and what fixed them. Not here?
[Open an issue](https://github.com/lukewilliams/davy-jones-locker/issues)
with what you did, what happened, and your OS and browser.

## In the editor

**The keys (T, L, D, M, G, Delete) do nothing.**
The window needs focus: click the canvas first. Keys are also ignored while
you're typing in a field, and with Ctrl, Cmd or Alt held.

**A node says "Backend not available."**
It runs on the server (a Python node, or SQL reading a table that isn't wired
in), and the app can't reach one. If you meant it to run in your browser,
check Manage: it names the tables it's looking for on the server. A typo in a
table name counts. See [Where Your Data Goes](Where-Your-Data-Goes#sql-decides-for-itself).

**"… nodes have nothing to run them."**
That kind is a placeholder: nothing runs it. [Nodes](Nodes#the-kinds) lists the kinds
that run.

**A node is Stale.**
Something that affects its output changed since it ran: its code, file or
settings, a wire into it, or a node upstream. Run it again.

**Every node is back to not run after reloading.**
That's by design: run state isn't kept, only the graph. Run it again, or use
Execute Graph (G) to run every node with Auto Run on.

**A node says "…: wire a node into this input first."**
That kind needs something in one of its named input pins (the hollow red
ring on its left). Wire a node into it. Hover the pin to see what it wants.

**A SQL node shows a `!`, and the Terminal an amber warning.**
Its spatial SQL ran, but probably doesn't mean what it says: measuring in
degrees, dropping a datum shift, a target with no datum, or flipped
coordinates. [Nodes](Nodes#geometry) says what each means and what to do.

**SQL fails with "stoi: no conversion".**
The browser's spatial functions can't use `OGC:CRS84`. Use `EPSG:4326`
instead: in Flow's longitude-first order they're the same coordinates.

**A GeoPackage won't read: "This GeoPackage has no feature counts".**
The browser reads a GeoPackage only with GDAL's feature counts in it. Save
it again with QGIS or `ogr2ogr`, which add them, and choose it again.

**A KML I exported comes back with only names and descriptions.**
The browser's KML reader skips each placemark's other fields
(ExtendedData). Export to GeoPackage or GeoParquet to keep every field.

**DataExport refuses a shapefile: "A shapefile holds one kind of geometry".**
A shapefile can hold points, lines or polygons, not a mix, and one geometry
column. Split them with SQL nodes first, or export to GeoPackage.

**DataExport refuses GeoJSON or KML: "The CRS of … isn't known".**
Both formats are longitude and latitude, so the geometry is transformed, and
that needs its CRS. Set it in SQL with `ST_SetCRS(geometry, 'EPSG:…')`.

**My Python library isn't there.**
Scripts can import only what the server has installed. Ask whoever runs it,
or see [Running the Engine](Running-the-Engine#python-libraries).

**Code that named a node stopped working after I renamed it.**
Wires follow a changed ID, but code doesn't. Update the reference name
(`<id>_data`) in the nodes downstream.

## Building an app

**"Unknown menu item type" when right-clicking.**
The menu's item types are registered when SEAMONSTER is imported, so a
bundler that treats SEAMONSTER as free of side effects drops them. Don't mark
it `sideEffects: false` in your bundler's settings. Two copies of SEAMONSTER
cause it too: each keeps its own registry (below). Right-click the canvas
after a build to check.

**Menus, the graph or panels act strangely after linking the packages from a folder.**
With `file:` dependencies, you can end up with two copies of Vue or of
SEAMONSTER. Add them to Vite's `resolve.dedupe`:

```js
resolve: {
  dedupe: ['vue', 'reka-ui', '@vue-flow/core', '@vue-flow/background', 'seamonster', 'davy-jones-locker'],
},
```

If your app has the Map panel, add `'leaflet'` too: it's an optional peer
that the Map widget imports, so a linked SEAMONSTER can otherwise bring a
second copy.

**My change to SEAMONSTER doesn't show in my app.**
Apps use each package's built `dist/`. Run `npm run build` in `seamonster/`,
then in `davy-jones-locker/app/`, then your app.

**"This query needs DuckDB's … extension, which isn't at …".**
Your app doesn't serve that extension (spatial, parquet, json, icu or
excel), or not at that address. See
[Running the Engine](Running-the-Engine#2-point-your-app-at-it): the
`davy-jones-locker-extensions` command fetches them all, and a missing file
should be a 404, not your app's page.

**The status bar stays blue with the engine running.**
The browser reaches the engine through your app's address, at
`/engines/<service>`, so something has to pass that on (see
[Running the Engine](Running-the-Engine#2-point-your-app-at-it)). Open
`/engines/engine/health` on your app's address: it should answer
`{"status": "ok", ...}`.

## The engine

**The engine won't start: "IS_LOCAL isn't true, so this engine counts as deployed…".**
A deployed engine needs sign-in. For local development, set `IS_LOCAL=true`
in the `.env` beside your compose file (or the environment, without Docker)
and start it again ([Running the Engine](Running-the-Engine#1-start-it));
anywhere else, set up [sign-in](Running-the-Engine#5-sign-in).

**The engine won't start: "IDENTITY=oidc needs …" or "Sign-in needs ALLOWED_USERS…".**
Sign-in's settings are incomplete: the message names what's missing. Outside
local development, `OIDC_DISCOVERY_URL` and `PUBLIC_URL` must be https.

**Opening the app goes to sign-in, then "Sign-in didn't work" or "didn't finish".**
- "started more than 10 minutes ago, or in another browser": try again from
  the app. If it keeps happening, the sign-in cookie isn't coming back: check
  `PUBLIC_URL` is the address the browser uses (its path too), and that a
  `PUBLIC_URL` starting `https` isn't being reached over plain http.
- "another issuer": `OIDC_DISCOVERY_URL` names a provider address for many
  tenants or organisations; use your own's.
- "The sign-in provider didn't accept this sign-in": the client secret is
  wrong, or the provider doesn't have `PUBLIC_URL/auth/callback` as the
  client's redirect address.

**"… isn't allowed to use this engine."**
`ALLOWED_USERS` doesn't name that address or any of its groups. The address
it matches is the `email` claim, or the claim `OIDC_EMAIL_CLAIM` names (a
provider with no `email`, such as some company directories, may need
`OIDC_EMAIL_CLAIM=preferred_username`). Its sign-out link lets you sign in as someone
else.

**The status bar stays blue, and the app doesn't go to sign-in.**
The app goes to sign-in at most once a minute, so a sign-in that keeps
failing can't loop. Reload the page; `f.Security.WhoAmI` in the Terminal
says whether you're signed in.

**Compose stops with "refers to undefined network outside-…".**
`NODE_NETWORK` must be exactly `none` or `open` (lower case): compose
builds the node worker's network name from it.

**My `.env` change had no effect.**
`docker compose restart` doesn't read `.env` again. Recreate the container:
`docker compose -f davy-jones-locker/compose.yaml up -d --force-recreate engine`.

**Saved graphs and stored files answer 503.**
There's no database, or the engine can't reach it. Set `DATABASE_URL` and
check the database is up. With engine-shared, uncomment the `shared` network
lines in `compose.yaml` so the engine can reach it.

**A SQL node fails: "This query reads db.…, but the engine has no query database…".**
The query names a table in `db`, and neither `QUERY_DATABASE_URL` nor
`DATABASE_URL` is set, so the engine has no database to read it from. Set
them in the engine's `.env` and recreate the engine
([Add a database](Running-the-Engine#3-add-a-database)), or wire the table in
as an input. A plain name such as `orders` that isn't an input fails with
DuckDB's own message, that `orders` does not exist.

**Postgres won't start: port 5432 is in use.**
Something else already has it, usually another Postgres. Set
`POSTGRES_PORT` in engine-shared's `.env` to a free port. The engine is
unaffected: it reaches Postgres over Docker's network, not that port.

**I changed the database passwords in `.env` and now nothing connects.**
The passwords are set only when the database is first made. Change them with
`ALTER ROLE`, or start over with
`docker compose -f davy-jones-locker/engine-shared/compose.yaml down -v`
(which deletes its data).

**A SQL node can't read my table.**
The reader role reads schema `public` only, and only tables it's been granted.
Tables made by the owner or the superuser are granted automatically; for
anyone else's, `GRANT SELECT ON <table> TO engine_reader`.

**The build fails building my app's engine on the framework's image.**
Compose needs the Buildx plugin: without it, it falls back to an older
builder that can't build one image on another this way. Install Buildx
(`docker buildx version` checks).

**Python runs fail one after another with a process or resource error.**
The runner needs an init as its first process (`init: true` in
`compose.yaml`), or exited processes pile up until they fill its process
limit. Keep it if you copied the compose file.

**The assistant answers with a 403 (`key_model_access_denied`).**
The LiteLLM key isn't allowed the model in `ASSIST_MODEL`. `GET /models` on
the proxy, with the key, lists the ones it is.

**The assistant field doesn't appear.**
It needs all three of `LITELLM_BASE_URL`, `LITELLM_API_KEY` and
`ASSIST_MODEL` set on the engine, and the app connected to it (green).

## Docker on Windows through WSL

If the Docker engine runs inside WSL and the `docker` CLI on Windows (over
`DOCKER_HOST=tcp://127.0.0.1:2375`):

- **Compose and Buildx** need installing as CLI plugins, in
  `%USERPROFILE%\.docker\cli-plugins`.
- **Bind mounts don't work**, since paths on Windows mean nothing to the
  engine in WSL. The images copy their files in instead, so the compose files
  work as they are.
- **`docker exec` shows no output** over TCP. Run it inside WSL instead.
- **Don't stop things by killing whatever holds a port.** On Windows,
  `wslrelay.exe` holds every port WSL forwards, and killing it cuts all of
  them off until WSL restarts. Stop containers through Docker.

## Running the engine without Docker

**A time's hour or date differs between the browser and the engine.** The
engine was started outside Docker without `TZ=UTC`, so it uses its machine's
time zone while the browser uses UTC. Start it with `TZ=UTC`
([Running it without Docker](Running-the-Engine#running-it-without-docker)).

**Python scripts aren't memory-limited on macOS.** macOS refuses the limit,
so the runner skips it. On Windows no process limits apply at all. That's
expected: outside Docker is for development only. In the Linux container
every limit applies, and a run fails rather than go without one.
