Davy Jones' Locker runs other people's SQL, Python and JavaScript. This page
explains what keeps that safe, what isn't done yet, and what's left to you as
the person running it.

To report a problem, use
[private vulnerability reporting](https://github.com/lukewilliams/davy-jones-locker/security/advisories/new),
not a public issue. [SECURITY.md](https://github.com/lukewilliams/davy-jones-locker/blob/main/SECURITY.md)
has what's in scope.

## Sign-in

**A deployed engine signs people in, and serves only those you name.**
Without `IS_LOCAL=true` it counts as deployed, and refuses to start until
sign-in is set up ([Running the Engine](Running-the-Engine#5-sign-in)): an
OpenID Connect provider, or a proxy in front that says who people are.
Then:

- Every request but the health check needs someone signed in whom
  `ALLOWED_USERS` names. Someone signed in but not named is refused, and
  gets no session.
- Signing in is the engine's: it's the OIDC client, its secret stays in its
  `.env`, and it checks the ID token's signature, issuer, audience, expiry
  and nonce. The browser gets an encrypted cookie the page can't read
  (httpOnly), and no token. Nothing about sign-in goes in localStorage.
- Every request that changes something must carry a header (`X-Requested-By`)
  that a page on another site can't add, so a site you visit can't act for
  you.
- Each person's `b.` settings (the assistant's key, say) are theirs, saved
  in the engine's database encrypted, and used only for their requests.
  Jobs are their starter's.

Sign-in lasts `SESSION_HOURS` (8). Signing out ends it in that browser; a
copied cookie keeps working until then, unless `SECRET_KEY` changes, which
signs everyone out. Machines (a scheduler running saved graphs) can't sign
in yet, so with sign-in on they're refused like anyone else.

**Local development** (`IS_LOCAL=true`) may sign no one in, and does unless
`IDENTITY` says otherwise. It says so: a warning in its log, `"local": true`
from `/health`, and LOCAL in the app's status bar. Then anyone who can reach
the engine can:

- run Python and SQL on it, and so read whatever the reader role can read in
  your database
- use its AI assistant, and so spend its LiteLLM key's budget
- run the app's own node kinds, which can reach the internet if
  `NODE_NETWORK=open` (below)

Run such an engine on your own machine. Don't put it on a network others
use, or on the internet, even behind an unguessable address.

So that a web page can't use it either, an engine that signs no one in
answers only to this machine's names: `localhost` (and `*.localhost`),
`127.0.0.1`, `::1`, its `PUBLIC_HOST`, and any you add to
`LOCAL_ALLOWED_HOSTS`. Anything else gets a 403. That stops DNS rebinding: a
page on another site points a name of its own at `127.0.0.1`, and then calls
your engine as if it were that site. KRAKEN's compose file also binds the
app to `127.0.0.1` (its `APP_BIND`), so other machines on your network can't
reach it.

The engine refuses every request from its own sandboxes (the runner and the
node worker), so code running there can't use it, signed in or not.

## The browser

Most of the work happens in the user's browser, and never leaves it (see
[Where Your Data Goes](Where-Your-Data-Goes)).

**JavaScript nodes** run in a worker inside a hidden iframe with
`sandbox="allow-scripts"`. Its origin is opaque, so the code can't reach the
page, its storage, its cookies or the app's session. That makes a graph
someone shared with you safe to run. A run is stopped after 30 seconds.

JavaScript never runs on the engine. The engine refuses JavaScript nodes, and
will until it has safeguards for them as strong as the runner's for Python.

## SQL on the engine

A SQL node that reads your database runs on the engine, in DuckDB:

- **A fresh database each time.** Every query (or graph run) gets its own
  in-memory DuckDB, which is thrown away afterwards.
- **Read-only, twice over.** Postgres is attached read-only, through a role
  that can only read schema `public`: not the engine's own tables, no
  writes, no temporary tables. That's the reader role in
  `QUERY_DATABASE_URL`: leave it unset and SQL reads as the owner, which
  can see the engine's own tables too.
- **Locked down.** Once the database is attached, DuckDB is locked: no file
  access, no new extensions or databases, settings frozen.
- **One SELECT.** DuckDB's own parser checks the query is a single `SELECT`
  and calls nothing that opens connections or runs SQL from text
  (`postgres_*`, `query`, `query_table`). The lockdown alone wouldn't stop
  `postgres_scan()` connecting somewhere else by connection string.
- **Limited.** Queries stop after `QUERY_TIMEOUT_SECONDS`, within
  `QUERY_MEMORY_LIMIT`.
- **No file readers.** DuckDB's spatial extension is loaded, but its readers
  (`ST_Read`, `ST_Read_Meta`, `ST_ReadOSM`, `ST_ReadSHP`, `shapefile_meta`)
  are refused, and the lockdown would refuse their files, URLs and network
  drivers anyway. Files are read in the browser, by DataIngest.

## Python in the runner

Python can't be sandboxed from inside itself, so the engine never runs it.
The runner does, in its own container:

| | |
|---|---|
| **No secrets** | its settings file (`runner.env`) holds limits only. The engine's `.env`, with the database passwords and the LiteLLM key, never reaches it |
| **No way out** | it's only on an internal network with the engine: no internet, no database |
| **Nothing to break** | a read-only filesystem, an unprivileged user, every capability dropped, no new privileges |
| **Limited** | the container: 3 GB, 2 CPUs, 128 processes. Each script: its own process with time, CPU, memory and file limits |
| **Nothing left behind** | each script runs in a scratch directory that's deleted afterwards, and every process it started is killed, even ones that left its process group. An init reaps them, so they can't use up the process limit |
| **One at a time** | runs in one container share a user, so could see each other's files: it runs one at a time, and scales with replicas |
| **Fixed libraries** | scripts get what `requirements.in` lists, pinned and hash-checked at build. Nothing installs at run time |

It has no way out whether or not the engine is in local development.

In the Linux container, a run fails rather than go without a limit the system
refused. Run outside Docker (for development) and there's no container, and
on macOS and Windows some process limits can't be applied.

## The app's node kinds

An app can add node kinds of its own, written in Python. Their code is the
app's, but it parses what users send (files, other nodes' tables), so it
never runs in the engine: a node worker runs it, in a container like the
runner's, with no secrets, a read-only filesystem and no capabilities. Each
run is a process of its own, stopped at its kind's time limit.

**Network:** by default the node worker reaches the engine and nothing else,
in local development too. With `NODE_NETWORK=open` in compose's `.env`, the
app's compose file gives it a way out to the internet, so kinds can call web
services, with no list of allowed hosts. That's for local development only:
with `IS_LOCAL` false, the engine won't start. On a deployed engine, signed
in or not, a kind can't reach the internet.

## Secrets

- They live in the engine's `.env`, which isn't committed. Never in the app:
  anything in a `VITE_*` variable ships to every browser.
- The LiteLLM key is used only by the engine. The browser never sees it, and
  the runner can't read it.
- The assistant's prompts and answers aren't logged, only their size and
  timing.

## What's left to you

- Set up sign-in anywhere but your own machine, and `IS_LOCAL=true` only
  there. Publish an app that signs no one in on `127.0.0.1` only, as
  KRAKEN's compose file does. Keep `SECRET_KEY` and the OIDC client secret in the engine's
  `.env`, and make `ALLOWED_USERS` as narrow as it can be.
- With a proxy signing people in (`IDENTITY=header`), make sure the engine
  can be reached only through it, and that it replaces any identity headers
  the browser sends.
- Change the development passwords in the `.env.example` files anywhere but
  your own machine.
- Keep `runner.env` free of anything secret.
- Give the reader role only the tables SQL nodes should see: whatever it can
  read, anyone who can reach the engine can read.
- Set a budget on the LiteLLM key the engine uses.
- The doc widget renders markdown's HTML as given: sanitise documents from
  sources you don't control before showing them.
- Keep up with releases: only the latest gets security fixes.
