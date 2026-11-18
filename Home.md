Davy Jones' Locker is a data wrangling platform for building data apps around
**flowgraphs**: node graphs where each node reads, transforms or writes a
table. Everything that is able to runs in your browser, on DuckDB-wasm. Python, and
SQL over your own database, run on a small, locked-down server engine.

It's two products, each built on the one before:

| | What | Package |
|---|---|---|
| **SEAMONSTER** | the UI library: the flowgraph editor for Vue 3, its panels and menus, and some data widgets | [`seamonster`](https://www.npmjs.com/package/seamonster) on npm |
| **DAVY JONES' LOCKER** | the app framework on SEAMONSTER: a browser shell that runs SQL in the browser and keeps your graph, and a Python engine for what the browser can't do | [`davy-jones-locker`](https://www.npmjs.com/package/davy-jones-locker) on npm (the shell) and [PyPI](https://pypi.org/project/davy-jones-locker/) (the engine) |

## Where to start

**You're building graphs in an app someone else set up:**

1. [Tour of the Editor](Tour-of-the-Editor): the canvas, the panels and
   their keys.
2. [Where Your Data Goes](Where-Your-Data-Goes): what stays on your computer
   and what doesn't. Read this one.
3. [Nodes](Nodes): what each kind of node does.

**You're building an app:** start with the
[README's Getting started](https://github.com/lukewilliams/davy-jones-locker#getting-started),
then [Building an App](Building-an-App) for what you can make your own,
[Widgets](Widgets) for SEAMONSTER's other widgets, and
[Running the Engine](Running-the-Engine) for Python and database SQL.
[KRAKEN](https://github.com/lukewilliams/davy-jones-locker/blob/main/kraken/README.md),
the example app, is a whole app set up the way yours would be.

**You're running an engine:** read the [Security Model](Security-Model)
first. Anywhere but your own machine, the engine signs people in
([Running the Engine](Running-the-Engine#5-sign-in)); it won't start
otherwise.

**Something's not working:** [Troubleshooting](Troubleshooting).

## This wiki and the READMEs

The wiki explains how to use things and why they work as they do. The
reference (every prop, endpoint and setting) lives in the READMEs, which
ship with each release and so always match the code:

- [SEAMONSTER](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/README.md):
  the editor, its props, themes, panels and how nodes run
- [DAVY JONES' LOCKER](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/README.md):
  the app shell
- [The engine](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/engine/README.md):
  its API, settings and safeguards
- [engine-shared](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/engine-shared/README.md):
  a Postgres for development

This is an early release (0.x): things change between minor versions, and
the wiki describes the latest release.
