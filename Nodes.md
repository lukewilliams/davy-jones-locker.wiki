Each node reads, transforms or writes tables. Wire one node's output into
another's input and the second can read what the first made.

## The kinds

The Library and the canvas menu list them by category. These run now:

| Kind | Category | Runs | Does |
|---|---|---|---|
| [**DataIngest**](#dataingest) | Import | browser | reads a file, geo files included, into tables |
| [**SQLQuery**](#sqlquery) | Fetch | browser, or the server | a DuckDB SQL query, as a table |
| [**PythonScript**](#pythonscript) | Modify | the server | a Python script with pandas |
| [**JavaScript**](#javascript) | Modify | browser | a JavaScript function, in a sandbox |
| [**DataExport**](#dataexport) | Export | browser | writes a table (or a geo file) you download |
| [**Subnet**](#subnets) | Custom | wherever its nodes do | a graph of its own, run as one node |
| [**Loop**](#loops) | Custom | the browser, or the server when its nodes need it | a graph of its own, run once per row |

The others in the Library (3D Asset, HTTP Request, GeometryScript, HLSL,
Network Fuse, Debug, DXF Import) are placeholders. You can
add and wire them, but running one says they "have nothing to run them". An app can add
kinds of its own: in the browser
([SEAMONSTER README's "Defining node kinds"](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/README.md#defining-node-kinds)),
or in Python on the engine
([engine README's "The app's node kinds"](https://github.com/lukewilliams/davy-jones-locker/blob/main/davy-jones-locker/engine/README.md#the-apps-node-kinds)).

What a kind does is at the top of Manage when one is selected, and shows
when you hover its card in the Library.

## What every node has

In **Manage** (M):

- **ID**: how other nodes refer to this one, like `sqlnode1`. See
  [Tour of the Editor](Tour-of-the-Editor#the-canvas) for how naming changes it.
- **Name**: the label on the node.
- **Output Name** (DataIngest, SQLQuery, PythonScript, JavaScript): renames
  what other nodes read, from `<id>_data` to `<id>_<output name>`.
- **Input pins**, on its left: most kinds take any number of wires into one
  pin. Some have named pins as well, for inputs with a role; hover one to see
  what it's for. A **required** pin shows as a hollow red ring until
  something is wired into it, and until then the node won't run: its face
  and Manage say "Site: wire a node into this input first."
- **Auto Run**: on unless you turn it off. **Execute Graph** (Flowgraphs, G)
  runs every node with it on.
- **Run**: runs this node, and everything upstream of it first, in order.
- **Reset** (once it has run): back to not run, clearing its status and
  output.

## Statuses

A node shows its status top left, and the wires out of it take its colour.

| Status | Means |
|---|---|
| not run | nothing yet, or reset. Every node starts here when a graph is opened |
| running | running now. Runs queue, one at a time |
| completed | ran; its output is in the Data panel (D) |
| failed | didn't run; the Terminal (T) says why. Everything downstream fails too |
| stale | something that affects its output changed since it ran: its code, file or settings, a wire into it, or a node upstream. Run it again |

## Reading another node's output

Every node wired into this one is a table named by its **reference name**:
`<id>_data`, or `<id>_<output name>` if it has one. Hover an output pin to
see its name. For example, with `dataingest1` wired into a SQL node:

```sql
SELECT region, sum(amount) AS total
FROM dataingest1_data
GROUP BY region
```

A node sees only what's wired into it. Wire in whatever it needs.

### Workbooks and other files with several tables

An Excel workbook becomes a table per sheet, and a SQLite file a table per
table. Such a node is wired in as a group, not a table: name the table you
want as `<reference name>.<table>`. That's so even for a workbook with only
one sheet.

**Table names** are the sheet (or table) names, tidied into names code can
use: lower case, with each run of spaces and punctuation as one `_`.

| Sheet | Table |
|---|---|
| `Sheet1` | `sheet1` |
| `Q1 Sales` | `q1_sales` |
| `Costs (£)` | `costs` |
| `2024` | `_2024` (a name can't start with a digit) |
| `Sales` and `SALES` | `sales` and `sales1` (numbered once a name's taken) |
| `!!!` | `table` (nothing left) |

To see them, select the DataIngest node: Manage lists the first few under its
ID ("Downstream nodes reference this node's tables as …"). In the Data panel,
each sheet is a tab, and hovering one whose name was changed shows the name
to use.

**The same name everywhere**, with `dataingest1` holding a workbook with a
sheet called `Q1 Sales`:

| In | Write |
|---|---|
| SQL | `SELECT * FROM dataingest1_data.q1_sales` |
| Python | `dataingest1_data.q1_sales` (a DataFrame) |
| JavaScript | `dataingest1_data.q1_sales` (an array of rows) |
| DataExport's Input | `dataingest1_data.q1_sales`, or pick it with Alt+Down |

In SQL, `dataingest1_data` on its own isn't a table, so
`SELECT * FROM dataingest1_data` fails: name a sheet. You can join sheets
like any tables:

```sql
SELECT o.*, c.region
FROM dataingest1_data.orders AS o
JOIN dataingest1_data.customers AS c USING (customer_id)
```

With an Output Name, the start changes too: `sales_book` gives
`dataingest1_sales_book.q1_sales`. In Python, a sheet whose name is a Python
keyword (`Class`, say) needs `getattr(dataingest1_data, "class")`.

The names are set when the file is read. Rename a sheet and choose the file
again, and its table is renamed too, so update the code that names it.

## DataIngest

Choose a file under **File**. It's read straight away, in your browser, not
when the node runs:

| File Type | Becomes |
|---|---|
| CSV, TSV | one table |
| JSON | one table |
| GeoJSON | one table: a column per property, and the geometry |
| KML | a table per folder (one for a file without folders): each placemark's name, description and geometry |
| Shapefile (.zip) | a table per shapefile in the zip, with its CRS from the `.prj` |
| GeoPackage | a table per layer, each with its own CRS |
| FlatGeobuf | one table |
| Parquet | one table. A GeoParquet file's geometry keeps its CRS |
| Excel (.xlsx) | a table per sheet. The first row is the column names; values, not formulas |
| SQLite | a table per table |

A geo file's geometry is a column called `geometry`, with its CRS: see
[Geometry](#geometry). Holes, multi-part shapes and points are kept as they
are.

**File Type** starts as "From file name". Changing it reads the file again if
you chose it this session, or asks you for it again if not.

The tables are kept in your browser, so the node still has them next visit.
The file itself isn't kept: choose it again to pick up changes.

## SQLQuery

A DuckDB query, whose result is the node's table. Ctrl+Enter in the SQL box
runs it.

If every table the query names is wired in (or defined in it with `WITH`), it
runs in your browser. If any isn't, it runs on the server, reading that table
from the server's database, and Manage names the tables it's going there for.
See [Where Your Data Goes](Where-Your-Data-Goes#sql-decides-for-itself).

On the server, plain names look in the wired inputs first, then in the
database's `public` schema. `db.public.orders` names a database table in full,
and a table in any other schema needs its full name: `db.reporting.posts`.
Server queries can only read: one `SELECT`, no files, and a time and memory
limit.

DuckDB's spatial functions (`ST_Transform`, `ST_Buffer`, `ST_Area_Spheroid`
and the rest) work in both places, with the same results: see
[Geometry](#geometry).

## PythonScript

Runs on the server, so it needs one (the status bar is green). Each node
wired in is a pandas DataFrame named by its reference name. One with several
tables is an object with a DataFrame per table: `dataingest1_data.sheet1`.

The **last line**, if it's an expression, is the node's result:

```python
df = dataingest1_data
df[df["amount"] > 100].sort_values("amount")
```

- A DataFrame (or a Series, or an Arrow table) becomes the node's table.
- Anything else (a number, a dict, a list) is shown in the Data panel, and
  the node has no table.

`print()` goes to the Terminal, and so does the error if it fails, showing
your script's lines only. Ctrl+Enter in the editor saves and runs.

Geometry arrives as a geopandas GeoDataFrame, with its CRS, if the server
has geopandas; end with a GeoDataFrame and its geometry and CRS go on
downstream. Without geopandas, geometry is WKB bytes, and comes back as
bytes, not geometry.

Scripts can import only the libraries the server has installed: pandas, numpy
and pyarrow to start with. There's no `pip install`. Whoever runs the server
can add more (see [Running the Engine](Running-the-Engine#python-libraries)).
Scripts can't reach the internet.

## JavaScript

Runs in your browser, in a sandbox that can't see the page, its storage or
its cookies, so running a graph someone shared with you is safe. It never
runs on the server.

The code is the body of an async function. Each node wired in is an array of
row objects, named by its reference name (or an object of arrays for several
tables). Return an array of rows to make the node's table:

```js
return dataingest1_data
  .filter((row) => row.amount > 100)
  .map((row) => ({ ...row, amount_k: row.amount / 1000 }))
```

`console.log()` and `print()` go to the Terminal. `await sleep(2)` waits two
seconds. A run is stopped after 30 seconds.

## DataExport

Writes a node wired into it to a file, which your browser downloads:

| File Type | Notes |
|---|---|
| CSV, TSV, JSON | one table. Geometry is written as WKT, without its CRS |
| Parquet | one table. Geometry is written as GeoParquet, CRS included |
| GeoJSON | one table, in longitude and latitude: geometry in another CRS is transformed, and a column whose CRS isn't known is refused |
| KML | every table the input has, as folders; longitude and latitude, as GeoJSON |
| GeoPackage | every table, as layers, each keeping its CRS |
| Shapefile (.zip) | every table, a shapefile each, keeping its CRS; one geometry column of one kind (points, lines or polygons) per table |
| Excel (.xlsx) | one table. Geometry as WKT |
| SQLite | every table the input has. Geometry as WKT |

The type comes from **File Type**, or else the **Filename**'s extension, or
else CSV. With several nodes wired in, **Input** says which to write: a
reference name, an ID, or `<name>.<table>` for one table of several (Alt+Down
lists them).

It downloads only when you run the DataExport node itself, not when it runs
because something downstream of it did. It passes its input on unchanged, so
you can keep wiring after it.

## Geometry

A geometry column carries its CRS in its type: `GEOMETRY('EPSG:7855')`. It
keeps it through SQL (a column passed through keeps it, `ST_Transform` gives
its target's, and mixing two CRSs in one function is refused), between the
browser and the server, and into Python and files. Nothing assumes longitude
and latitude: a shapefile without a `.prj` has no CRS, and says so.

Coordinates are always x, y: longitude first, whatever the CRS's own axis
order. So `ST_Transform(geometry, 'EPSG:7855')` needs nothing more, and the
`_Spheroid` functions take longitude and latitude as they are.

The Data panel shows a geometry column's types and CRS in its header, and
each shape's type and area or length (`POLYGON · 1.75 ha`), with its WKT
when you hover it.

**Warnings.** A SQL node whose spatial SQL runs, but probably doesn't mean
what it says, gets a warning: in the Terminal, in amber, and as a `!` on the
node until it runs again.

| Warning | Means | Do |
|---|---|---|
| … works in degrees | `ST_Area`, `ST_Length`, `ST_Distance`, `ST_Buffer` and the like on longitude and latitude measure in degrees | use the `_Spheroid` function it names, or `ST_Transform` to a projected CRS in metres first |
| … changes datum: … only a null transformation | `ST_Transform` between two datums PROJ can only join by carrying the coordinates over unchanged (WGS 84 and GDA2020, say), so any real offset between them is lost. A GeoJSON or KML export from such a CRS too | fine if your data treats one as the other; otherwise transform from the data's own datum |
| … a PROJ string with no datum | the target names an ellipsoid but no datum (`+proj=tmerc … +ellps=GRS80`), so no datum shift is applied | name the target in WKT or PROJJSON, which carry their datum, or transform to that datum's geographic CRS first |
| … ST_FlipCoordinates … NaN | the `_Spheroid` functions take longitude first here, so flipped coordinates give NaN | drop `ST_FlipCoordinates` |
| … is projected | a `_Spheroid` function given a projected CRS | use `ST_Area` or `ST_Length` on it as it is, or transform to its geographic CRS first |

**Limits.** The ones you're most likely to meet (the
[SEAMONSTER README's "Limits of files"](https://github.com/lukewilliams/davy-jones-locker/blob/main/seamonster/README.md#limits-of-files)
lists them all):

- In browser SQL, use `EPSG:4326`, not `OGC:CRS84`: the browser's spatial
  functions fail on CRS84. GeoParquet's CRS84 is read as `EPSG:4326`.
- A GeoPackage needs GDAL's feature counts to be read; saving it again with
  QGIS or ogr2ogr adds them.
- KML reads back names and descriptions only, not other fields.
- KMZ and File Geodatabase aren't read. A shapefile must be zipped with its
  `.shx` and `.dbf`.
- GeoPackage export has no spatial index. Shapefiles hold one kind of
  geometry, with 10-character field names and 254-byte text.
- `ST_Transform(geometry, source, target)` returns geometry with no CRS: add
  `ST_SetCRS` if it goes on to another node. A target built per row, or a
  PROJ string, works only in that three-argument form.
- No datum grids: a transformation that needs one uses PROJ's grid-free
  choice, the same in the browser and on the server.
- The server reads no files in SQL: read them with DataIngest and wire them
  in.

## Subnets

A **Subnet** is a graph inside one node: build a step once (screen a site,
clean a table), then use it like any node.

- **Open it** by double-clicking it (or Enter, or **Open subnet** in Manage).
  Its graph fills the canvas, with a breadcrumb after the app's name
  (`Graph › Screening`). **Escape**, or a step of the breadcrumb, goes back
  up.
- **A new subnet** has one **Input** wired to one **Output**: it passes its
  input straight through until you change it. Inside a subnet, the Library
  and the canvas menu add Inputs and Outputs (under Subnet).
- **Each Input is an input pin** on the subnet node, and each **Output** an
  output, named by the node's ID, top to bottom. Wire a node into the pin,
  and inside, the Input puts it out: read it as `<input id>_data`
  (`site_data`). The topmost Output is the subnet's own output, read as
  `<subnet id>_<output id>` (`screening_result`); other Outputs get pins of
  their own, and `<subnet id>_<output id>` reads them too.
- **Renaming an Input or Output** renames its pin, and wires follow. Code
  that reads it by name inside isn't rewritten, so update that yourself.
- **Running:** a subnet runs its whole graph. Running a node inside runs
  just what it needs (the subnet's inputs first). An error says where it
  started: `Screening › Classify: …`. Open the subnet to see each node's
  status, Data and Terminal.
- **Share one** to use the same graph in several places: in Manage, give it
  a name and **Share**, then pick that name under **Graph** in another
  Subnet node. Editing a shared subnet changes every use. **Graph > Its
  own** gives a node its own copy instead.
- Runs on the server (scheduled runs of a saved graph) run subnets the same
  way.

What's open isn't saved: reopening the page shows the top of the graph.

## Loops

A **Loop** is a subnet run once per row: screen each site in a list, say. It
opens, shares and wires like a [subnet](#subnets), and:

- **Wire the table into its items pin.** Inside, the Input node `item` puts
  out one row each run; any other Input puts out the same table every run.
  A new Loop has `item` wired straight to an Output.
- **Each Output gathers every run's rows,** with `_key` and `_iteration` in
  front: `_key` is that row's value in **Key column** (or its row number),
  and `_iteration` counts runs from 1. Runs that fail add no rows.
- **`<loop id>_status`** says how each run went: a row per run, with its
  status (completed, failed or skipped), the error and where it started,
  how long it took, and how many rows each Output got.
- **When a run fails**, it carries on with the rest (and warns how many
  failed) or stops the loop. **Most runs** (1000) caps it: rows past that
  aren't run, and it says so.
- **While it runs,** the node counts: "Running… 37 / 500 · 2 failed".
- **Where it runs:** in your browser, one run at a time, unless something
  inside needs the server (Python, SQL over the server's tables). Then the
  server runs the whole loop, **Runs at once** at a time (Python still runs
  one at a time), and the node blinks its server dot.
- **Run a node inside** to try it on the first row.

Opened after a run, a loop shows its last run's nodes, or none when the
server ran it: `status` is where to look. Running it again runs every row
again.

## The AI assistant

SQLQuery, PythonScript and JavaScript nodes have an **Assistant** field above
their code, when the server has one set up. Say what the code should do and
press Enter. It can see your inputs' columns and a few sample rows, so "total
amount by region, biggest first" is enough. It changes the code that's there,
so "now only 2024" works as a follow-up.

The answer replaces the node's code, with the model's note underneath and
**Undo**. Nothing runs until you run it. What it sends is in
[Where Your Data Goes](Where-Your-Data-Goes#the-ai-assistant).
