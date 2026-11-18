An app on DAVY JONES' LOCKER is a Vue app around one component,
`DavyJonesLocker`, and, for Python and SQL over a database, an engine built
on the framework's. This page is the map: what you can make your own, and
where its reference is.

[KRAKEN](https://github.com/lukewilliams/davy-jones-locker/blob/main/kraken/README.md),
the example app, is all of this put together. To start from it, its README's
["Your own app"](https://github.com/lukewilliams/davy-jones-locker/blob/main/kraken/README.md#your-own-app)
says what to change.

## The window

```
npm install --save-exact davy-jones-locker seamonster vue reka-ui @vue-flow/core @vue-flow/background
```

```vue
<script setup>
import { DavyJonesLocker } from 'davy-jones-locker'
import 'seamonster/style.css'
</script>

<template>
  <div style="height: 100vh">
    <DavyJonesLocker title="MY APP" theme="LUX" engine-url="/engines/engine-myapp" storage-name="myapp" />
  </div>
</template>
```

That's the whole editor, with SQL running in the browser and the open graph
kept between visits. Its props (`engine-url`, `engine-name`, `storage-name`,
`extension-repository`, `theme`, `commands`) are in the
[shell README's "The app shell"](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/README.md#the-app-shell).
Give each app its own `storage-name`: it's what the graph and its files are
kept under in the browser.

Two things go in your Vite config (or your bundler's):

- **DuckDB's extensions**, served by your app: the
  `davy-jones-locker-extensions` command before `dev` and `build`
  ([Running the Engine, step 2](Running-the-Engine#2-point-your-app-at-it)).
- **The engine's path**, `/engines/<service>`, proxied to the engine
  (the same step).

Pin `seamonster` and `davy-jones-locker` exactly: each release of the shell
names the `seamonster` it needs.

## Make it yours

| What | How | Reference |
|---|---|---|
| **The title** | `title` | |
| **A theme** | `defineTheme({ name, base, tokens })` before the window mounts, then `theme="NAME"`. Users can pick another with `f.Theme` | [SEAMONSTER's "Themes"](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/README.md#themes) |
| **Panels** | the `panels` slot: `EditorPanels` (the editor's five) beside your own `FlowPanel`s, or the Map panel | [SEAMONSTER's "Panels"](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/README.md#panels), and [Widgets](Widgets) |
| **Node kinds, in the browser** | `defineNodeKind` and `defineNodeCategory` before the window mounts, with a `run(ctx)` that runs SQL on the browser's DuckDB. `defineNodeCategory` with a built-in's id (`fetch`, say) relabels or recolours it | [SEAMONSTER's "Defining node kinds"](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/README.md#defining-node-kinds) |
| **Node kinds, in Python** | `nodes.py` beside your engine, passed to `create_app(nodes=..., categories=...)`. The browser learns them from the engine, with no JavaScript, and the node worker runs them | [the engine README's "The app's node kinds"](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/engine/README.md#the-apps-node-kinds) |
| **Terminal commands** | `f.` commands with the `commands` prop; `b.` commands with `create_app(commands=...)` | [the shell README's "The Terminal's commands"](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/README.md#the-terminals-commands), [the engine README's "The Terminal's b. commands"](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/engine/README.md#the-terminals-b-commands) |
| **Canvas menu items** | the `canvas-menu` prop: items in the menu's format, after the built-ins, run with `{ graph }` | [SEAMONSTER's "Context menus"](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/README.md#context-menus) |
| **Python libraries** | `runner/requirements.in`, recompiled and rebuilt; geopandas in a runner image of your own | [Running the Engine's "Python libraries"](Running-the-Engine#python-libraries) |
| **Sign-in** | settings in the engine's `.env` (`IDENTITY`, `ALLOWED_USERS`), or your own provider with `create_app(identity=...)` | [Running the Engine, step 5](Running-the-Engine#5-sign-in) |

## The engine

Your engine is the framework's, named for your app and built on its image:
a `main.py` that calls `create_app`, a Dockerfile `FROM` the framework's
engine image at the version you build on, and the framework's
`compose.yaml` copied with its services renamed
([Running the Engine's "Your own app's engine"](Running-the-Engine#your-own-apps-engine)).
The service's name is part of the app's URL, so `engine-url` and your proxy
change with it.

## Without the shell

`DavyJonesLocker` is SEAMONSTER's `FlowgraphEditor` with its `storage`, `sql`
and `server` props filled in. An app that wires the editor itself uses the
shell's parts (`createEngineClient`, `duckdbSql`, `createLocalGraphStorage`,
`defineServerKinds`), listed in the
[shell README](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/README.md#the-app-shell);
or supplies its own, as
[SEAMONSTER's README](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/README.md#props)
describes.

Menus missing, or two copies of a package: [Troubleshooting's "Building an app"](Troubleshooting#building-an-app).
