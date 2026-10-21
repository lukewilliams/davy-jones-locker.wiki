Your data stays in your browser unless a node needs the server, and the
editor tells you when one does.

## The rule of thumb

**If it's not blinking, it's on your computer.** A node with a blinking dot,
top right, runs on the server: running it sends whatever is wired into it
there. The status bar's dot, bottom left, blinks while any node in the graph
would do that.

| Status bar | Means |
|---|---|
| green, blinking | a server is connected, and something in this graph will send it data when run |
| green, steady | a server is connected, but every node in this graph runs in your browser |
| blue | no server: everything runs in your browser, and nodes that need the server say so |

The **AI assistant** is the exception. It doesn't blink, but using it
definitely sends things off your computer: see [below](#the-ai-assistant).

## What runs where

| Node | Where | What leaves your browser |
|---|---|---|
| **DataIngest** | your browser | nothing. The file is read in your browser and kept there as tables; the file itself isn't kept |
| **SQLQuery**, reading only what's wired in | your browser | nothing |
| **SQLQuery**, reading a table nothing wired in supplies | the server | every table wired into it, in full |
| **PythonScript** | the server | every table wired into it, in full |
| **JavaScript** | your browser, in a sandbox | nothing. It never runs on the server |
| **DataExport** | your browser | nothing. The file downloads to your computer |

A node that runs on the server sends only what's wired into *it*. But running
a node runs everything upstream of it first, so a Python node downstream of
your file's DataIngest sends that file's tables (after whatever the nodes in
between did to them).

### SQL decides for itself

There's no switch between "the database" and "my inputs". When you edit a
query, the editor reads which tables it names. If every one is wired in (or
defined in the query itself, with `WITH`), it runs in your browser. If any
isn't, the editor assumes it's a table in the server's database, and the
query runs there. Manage names the tables it's going to the server for, and
the node starts blinking.

So a typo can move a query to the server: `SELECT * FROM sqlnode1_dta` isn't
an input, so the editor looks for it on the server. Check Manage if a node
starts blinking when you didn't expect it to.

## The AI assistant

SQLQuery, PythonScript and JavaScript nodes have an **Assistant** field in
Manage, when the server has one set up. It sends the server, and the server
sends the model:

- what you typed
- the node's kind and the code in it now
- for each input: its name, its columns and their types, its row count, and
  its first few rows (3 unless the server is set up otherwise, each value cut
  to 200 characters)
- for SQL: the names of the server database's tables and columns (not their
  rows)

The field names the model before you use it. The model's answer only fills
in the node's code: nothing runs until you run it.

To get what's upstream to describe, the assistant runs it first (in the
usual places, by the rules above), without changing anything's status.

## On the server

What the server does with your data (see the [Security Model](Security-Model)):

- It uses it for the one run it came with, in memory, and doesn't keep it.
- Python runs in a separate sandbox that can't reach the network or the
  server's credentials, and everything it made is deleted afterwards.
- Node kinds an app adds (beyond the built-in ones) run in a worker of their
  own, without the server's credentials. While the server is in local
  development mode (LOCAL in the status bar), they can reach the internet,
  so a kind that calls a web service can send that service what you give
  it: its settings and what's wired into it. Python nodes can't.
- The assistant's key stays on the server. Your requests and the model's
  answers aren't logged, only their size and how long they took.

Whoever runs the server can see what reaches it. Use a server you'd trust with
the data you're sending.
