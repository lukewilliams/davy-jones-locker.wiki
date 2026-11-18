The editor is one window: a canvas you can pan and zoom, with panels docked
around its edges. The app's name is top left, and the server's status is
bottom left.

## The canvas

Drag empty canvas to pan, and scroll to zoom (from a quarter size to double).
The panels stay where they are while the canvas moves.

**Adding a node**, three ways:

- Right-click the canvas and choose one from **Nodes**. It lands where you
  clicked.
- Drag a card from the **Library** panel (L) onto the canvas.
- Drag a wire out of a node's output pin and drop it on empty canvas. The
  node categories open there, and the node you choose arrives already wired
  in.

**Wiring:** drag from an output pin (right side) to an input pin (left
side). Wires only go downstream: you can't wire a node back into anything it
depends on.

**Selecting:** click a node or a wire. One thing is selected at a time, and
clicking the canvas deselects it. The **Manage** panel shows the selected
node.

**Deleting:** press Delete or Backspace, or right-click and choose Delete. A
node takes its wires with it. **Clear graph** on the canvas's right-click
menu deletes everything on the canvas (inside a subnet, just the subnet's)
in one go. Ctrl+Z (Cmd+Z on a Mac) undoes deletions, most
recent first. Deleting is the only edit that can be undone, so take care
editing code.

**Subnets:** double-click a Subnet node to open its graph on the canvas;
the breadcrumb after the app's name, or Escape, comes back up. See
[Nodes](Nodes#subnets).

**Naming:** every node has an ID, like `sqlnode1`, which other nodes use to
read its output (see [Nodes](Nodes#reading-another-nodes-output)). Give a
node a Name in Manage and, as long as its ID is still the one it was given,
the ID follows the name: `Sales 2024` becomes `sales_2024`. After that the ID
stays put unless you edit it yourself. Wires follow a changed ID, but code in
other nodes that names the old one doesn't, so update that by hand.

## The panels

| Key | Panel | Where | What |
|---|---|---|---|
| T | **Terminal** | left | the selected node's output: what a script printed, or why it failed |
| L | **Library** | left | a card for every kind of node, by category, to drag onto the canvas. Hover a card to see what that kind does |
| G | **Flowgraphs** | left | **Execute Graph**: runs every node with Auto Run on |
| D | **Data** | bottom | the selected node's output table, 100 rows a page (a tab per table when it has several). A geometry column's header gives its types and CRS (`POLYGON · EPSG:7855`), and how many are invalid or empty; each cell its type and its area or length (`POLYGON · 1.75 ha`), with the shape as WKT when you hover it. Click a row to pick it (click again to let it go): a Map panel highlights its shapes |
| M | **Manage** | right | the selected node's properties, its code, and **Run** |

Only Manage is open to start with. The others wait as **rails**: their titles,
on the window's edge. Click a rail or a panel's title, or press its key, to
open or close it. If another panel covers it, the first click brings it to
the front instead.

Panels are **linked** to start with: they share the window, and each resizes
from the edge facing the canvas. Click a panel's link button (or press
Ctrl+Space while it's active) to **unlink** it. It then floats: drag its title
to move it, and any edge or corner to resize it. It remembers where it
floated, for next time.

Ctrl+Space with no panel active (click the canvas first) hides every panel,
to give the canvas the whole window. Press it again to bring them back.

Right-click a panel's title or rail for its menu. Right-click the canvas and
choose **Panels** to reach any of them.

An app can add panels of its own, or move these. One it may add is the
**Map** panel (P, usually on the right above Data): a map of the selected
node's geometry.

- Each geometry column of the node's output is drawn in longitude and
  latitude. A column with no CRS isn't drawn ("CRS unknown"): give it one in
  SQL with `ST_SetCRS`. A table of map layers (a `layer_id` column, and
  `data` holding GeoJSON) draws a layer per row, in each row's `style`.
- **Pin** keeps a node on the map while you select others. Pinned nodes are
  listed in the panel, each in its own colour; click one to select it, or ×
  to unpin it. Pins are kept with the graph.
- **Click a shape** to pick its row in Data, which turns to the row's page.
  Picking a row in Data highlights its shapes in yellow.
- The map fits what's drawn the first time; after that, **Fit** does.
- It draws the first 10,000 rows of a column, and says so when there are
  more. A node is drawn from its last run.

(The Terminal was called the Console before SEAMONSTER 0.2, and its key was C.)

## Terminal commands

The bottom of the **Terminal** is a command field: press **~** (or `` ` ``)
anywhere in the window to jump there, opening the Terminal if it's closed.
Type a command and press Enter: it shows on the right in blue, and what it
says under it. **f.Help** lists them all.

- `f.` commands run in your browser: `f.Theme = "LUXDARK"` changes the look
  (kept in this browser), `f.Security.DisconnectBackend` stops talking to
  the server until `f.Security.EnableBackend` (even after a reload),
  `f.Assistant.Disable` hides the AI assistant, `f.Terminal.Clear` empties
  the log, `f.Graph.Clear` clears the canvas as the menu's Clear graph does.
- `b.` commands run on the server: the AI assistant's settings
  (`b.LiteLLMURL`, `b.LiteLLMKey`, `b.Assistant.Model`,
  `b.Assistant.Enabled`), over the server's own. On a server that signs you
  in they're yours, saved on the server for next time. On one that signs no
  one in (local development) they're for everyone using it, until it
  restarts. `b.Settings.Reset` forgets them.
- **Typing:** as you type, the rest of the only match shows faintly: Tab or
  Enter takes it. When several match, a list opens above the field: arrows
  to move, Enter to pick, Right to go into a group (›) and Left back out. A
  setting with fixed values (themes) lists them after `=`. Values go in
  quotes (`"LUX"`), or are numbers, or true or false.
- **Up and Down** bring back earlier commands. A key you typed comes back
  without its value, and shows as •••• everywhere.
- **Escape** goes back to the canvas.

Settings you set are kept in this browser, where any script on the page
could read them: fine on your own machine, not on a shared one.

## The status bar

Bottom left says whether a server is there:

- **LIVE · connected to server** (green): the app's engine is reachable, so
  Python nodes, and SQL over the server's database, can run. **· LOCAL**
  after its address means the engine is running for local development: node
  kinds that run on it can reach the internet (and unless you signed in, it
  signs no one in). The Terminal says so too when it connects. Your email
  follows when the engine signed you in.
- **backend not available, client execution only** (blue): everything that
  can still runs in your browser. Nodes that need the server say so.

When its dot is blinking, something in your graph will send data to the
server. See [Where Your Data Goes](Where-Your-Data-Goes).

## Keys

The window needs focus for these, so click inside it first. They're ignored
while you're typing in a field, and single letters are ignored with Ctrl, Cmd
or Alt held.

| Key | Does |
|---|---|
| T, L, G, D, M | open, bring forward or close that panel (P for the Map panel, in an app that has one) |
| Ctrl+Space | unlink or re-link the active panel; with none active, hide or restore all panels |
| Space, held | drag to pan the canvas |
| Delete, Backspace | delete the selected node or wire |
| Enter | with a subnet selected: open it (see [Nodes](Nodes#subnets)) |
| Escape | inside a subnet: back up a level. In the command field: close its list, or go back to the canvas |
| ~ or ` | focus the Terminal's command field |
| Ctrl+Z / Cmd+Z | undo the last deletion |
| Ctrl+Enter | in a node's SQL or code: run it (Python and JavaScript save first) |
| Enter | in a field: commit it. In the Assistant field: send the request (Shift+Enter for a new line) |
| Alt+Down | in DataExport's Input field: choose from the nodes wired in |

## What's kept

An app built on DAVY JONES' LOCKER keeps your open graph in your browser as
you edit, with where you'd panned and zoomed to. Files you've read in with
DataIngest are kept too (as tables, not the original file). Another browser,
or a private window, starts empty.

What isn't kept is run state. When you open a graph, every node starts as not
run, with no output, until you run it again.
