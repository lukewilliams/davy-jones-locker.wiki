Each node reads, transforms or writes tables. Wire one node's output into
another's input and the second can read what the first made.

## The kinds

The Library and the canvas menu list them by category. These run now:

| Kind | Category | Runs | Does |
|---|---|---|---|
| [**DataIngest**](#dataingest) | Import | browser | reads a file into tables |
| [**SQLQuery**](#sqlquery) | Fetch | browser, or the server | a DuckDB SQL query, as a table |
| [**PythonScript**](#pythonscript) | Modify | the server | a Python script with pandas |
| [**JavaScript**](#javascript) | Modify | browser | a JavaScript function, in a sandbox |
| [**DataExport**](#dataexport) | Export | browser | writes a table to a file you download |

The others in the Library (3D Asset, HTTP Request, GeometryScript, HLSL,
Network Fuse, Debug, DXF Import, Subnet) are placeholders for now. You can
add and wire them, but running one says it "can't run yet".

## What every node has

In **Manage** (M):

- **ID**: how other nodes refer to this one, like `sqlnode1`. See
  [Tour of the Editor](Tour-of-the-Editor#the-canvas) for how naming changes it.
- **Name**: the label on the node.
- **Output Name** (DataIngest, SQLQuery, PythonScript, JavaScript): renames
  what other nodes read, from `<id>_data` to `<id>_<output name>`.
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
| GeoJSON | one table: a column per property, and the geometry as GeoJSON text |
| Parquet | one table. A GeoParquet file keeps its geometry's CRS |
| Excel (.xlsx) | a table per sheet. The first row is the column names; values, not formulas |
| SQLite | a table per table |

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
database's `public` schema. `db.public.orders` names a database table in full.
Server queries can only read: one `SELECT`, no files, and a time and memory
limit.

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
| CSV, TSV, JSON | one table |
| Parquet | one table. Geometry that came with its CRS (from a node the server runs, or a GeoParquet file) is written as GeoParquet, CRS included |
| GeoJSON | needs a `geometry` column (GeoJSON text) |
| Excel (.xlsx) | one table |
| SQLite | every table the input has |

The type comes from **File Type**, or else the **Filename**'s extension, or
else CSV. With several nodes wired in, **Input** says which to write: a
reference name, an ID, or `<name>.<table>` for one table of several (Alt+Down
lists them).

It downloads only when you run the DataExport node itself, not when it runs
because something downstream of it did. It passes its input on unchanged, so
you can keep wiring after it.

## The AI assistant

SQLQuery, PythonScript and JavaScript nodes have an **Assistant** field above
their code, when the server has one set up. Say what the code should do and
press Enter. It can see your inputs' columns and a few sample rows, so "total
amount by region, biggest first" is enough. It changes the code that's there,
so "now only 2024" works as a follow-up.

The answer replaces the node's code, with the model's note underneath and
**Undo**. Nothing runs until you run it. What it sends is in
[Where Your Data Goes](Where-Your-Data-Goes#the-ai-assistant).
