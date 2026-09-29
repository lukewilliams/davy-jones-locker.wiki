Davy Jones' Locker runs other people's SQL, Python and JavaScript. This page
explains what keeps that safe, what isn't done yet, and what's left to you as
the person running it.

To report a problem, use
[private vulnerability reporting](https://github.com/lukewilliams/davy-jones-locker/security/advisories/new),
not a public issue. [SECURITY.md](https://github.com/lukewilliams/davy-jones-locker/blob/main/SECURITY.md)
has what's in scope.

## Not done yet: sign-in

**The engine has no sign-in.** Anyone who can reach it can:

- run Python and SQL on it, and so read whatever the reader role can read in
  your database
- use its AI assistant, and so spend its LiteLLM key's budget

A Python script can reach the engine from inside the sandbox too, so every
endpoint is open to scripts as well.

Until sign-in exists, run the engine only where you trust everyone who can
reach it: your own machine, or a private network. Don't put it on the
internet, even behind an unguessable address.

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

In the Linux container, a run fails rather than go without a limit the system
refused. Run outside Docker (for development) and there's no container, and
on macOS and Windows some process limits can't be applied.

## Secrets

- They live in the engine's `.env`, which isn't committed. Never in the app:
  anything in a `VITE_*` variable ships to every browser.
- The LiteLLM key is used only by the engine. The browser never sees it, and
  the runner can't read it.
- The assistant's prompts and answers aren't logged, only their size and
  timing.

## What's left to you

- Keep the engine off the internet until sign-in exists.
- Change the development passwords in the `.env.example` files anywhere but
  your own machine.
- Keep `runner.env` free of anything secret.
- Give the reader role only the tables SQL nodes should see: whatever it can
  read, anyone who can reach the engine can read.
- Set a budget on the LiteLLM key the engine uses.
- The doc widget renders markdown's HTML as given: sanitise documents from
  sources you don't control before showing them.
- Keep up with releases: only the latest gets security fixes.
