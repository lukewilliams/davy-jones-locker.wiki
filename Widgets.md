Besides the flowgraph editor, SEAMONSTER has widgets you can use in any Vue 3
app, with or without the editor. Each is its own entry in the `seamonster`
package, so an app pulls in only what it imports, and each has a README with
its reference.

```js
import { SheetTable, fromLongRows } from 'seamonster/sheet'
import 'seamonster/style.css'   // once, in the app: every widget's CSS
```

| Import | What | Needs, beyond Vue | Reference |
|---|---|---|---|
| `seamonster/panels` | the editor's docked panels over any content of yours (a map, a scene): rails, floating, Ctrl+Space | `reka-ui` | [panels](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/widgets/panels/README.md) |
| `seamonster/menu` | context menus described as data, opened on right-click or long-press | `reka-ui` | [menu](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/widgets/menu/README.md) |
| `seamonster/controls` | control panels (selects, checkbox groups) built from data, with rules that disable options | `reka-ui` | [controls](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/widgets/controls/README.md) |
| `seamonster/doc` | markdown documents, tagged and styled | `marked` | [doc](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/widgets/doc/README.md) |
| `seamonster/scene` | a 3D scene of glTF models, with orbit, zoom and pan | `three`, `@tresjs/core`, `@tresjs/cientos` | [scene](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/widgets/scene/README.md) |
| `seamonster/sheet` | a spreadsheet-style table of query results | nothing | [sheet](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/widgets/sheet/README.md) |
| `seamonster/spatial` | a basemap with data layers, drawn by Leaflet (`/leaflet`) or deck.gl (`/deck`) with the same `layers` | `leaflet`, or `@deck.gl/core`, `@deck.gl/layers` and `@deck.gl/geo-layers`; `shpjs` for shapefiles | [spatial](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/widgets/spatial/README.md) |

The libraries in "Needs" are optional peer dependencies: install the ones
for the widgets you use. controls, doc, scene and spatial have a `fromRows`,
and sheet a `fromLongRows`, that turns a query's rows into what the widget
takes.

## What stays in your app

The widgets draw what they're given. Fetching, filtering, ordering and
loading states are your app's.

- **doc doesn't sanitise.** It renders markdown as HTML, `<script>`
  included. That's safe only while every document comes from a source you
  control; otherwise sanitise the bodies first (its README's "Security").
- **scene** needs a line in your Vite config if your own templates use
  `Tres*` tags, and `three` deduplicated (its README's "Required Vite
  config").
- **A linked copy** (`file:`) of SEAMONSTER needs Vite's `resolve.dedupe`,
  with the widgets' libraries too (`leaflet`, `three`...): two copies of one
  library break it ([Troubleshooting](Troubleshooting#building-an-app)).

## In the editor

The editor is built from `panels` and `menu`, and an app adds its own panels
to it through `FlowgraphEditor`'s `panels` slot (or `DavyJonesLocker`'s).
One comes ready-made: **the Map panel** (`MapPanel`, from
`seamonster/spatial/leaflet`), which draws the selected node's geometry, and
pinned nodes beside it, and picks rows in Data when you click a feature.
It needs `leaflet` and its CSS:

```vue
<script setup>
import { DavyJonesLocker } from 'davy-jones-locker'
import { EditorPanels } from 'seamonster'
import { MapPanel } from 'seamonster/spatial/leaflet'
import 'leaflet/dist/leaflet.css'
</script>

<template>
  <DavyJonesLocker title="MY APP" engine-url="/engines/engine-myapp">
    <template #panels>
      <EditorPanels />
      <MapPanel dock="right" aboveBottom />
    </template>
  </DavyJonesLocker>
</template>
```

Filling the slot replaces the editor's panels, so keep `EditorPanels` in it.
The Map panel's key is P; the
[spatial README's "The Map panel"](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/widgets/spatial/README.md#the-map-panel)
has what it draws and its props.
