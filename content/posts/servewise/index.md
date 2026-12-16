---
title: "ServeWise: a local preview server you can trust"
date: 2026-12-16
categories: ["software"]
tags: ["python", "http", "static-sites", "hugo", "sphinx", "windows", "networking", "open-source"]
---

{{< figure default=true src="images/servewise-hero.png" alt="ServeWise: an owl in a browser window" width="200" >}}

Every static site ends the same way: you build it, then open it locally to check
it before you publish. The usual tool for that is one line of Python:

```bash
python -m http.server
```

It serves a folder, and for a folder of documents that is all you need. A *built
site* asks for more. **[ServeWise](https://github.com/abdelhaleemahmed/servewise)**
is a small preview server, standard library only, that adds the four things a
real preview session needs: no caching, a safe free port, an identity, and a
version check. This post shows each one with real output, and the Windows
behavior that makes the port check essential.

![How ServeWise works: find a free port, serve with caching off, announce itself, check itself](images/how-servewise-works.png)

## Why a build preview is different

A build output is not a folder of documents. It is HTML that pulls in style
sheets, scripts, fonts, and often extras such as a diagram viewer or theme
overrides. Two failures are common, and both look like success:

1. **The browser shows a cached asset.** You edit a style sheet, rebuild and
   reload, and the browser serves the old file from its cache. A stale file and
   a broken change look exactly the same.
2. **Two servers share one port.** You start a preview while an older one is
   still running. On Windows this does not fail; both servers hold the port, and
   either one may answer.

ServeWise is built so that "the server is up and showing my latest build" is
something you can rely on.

## Install and first run

ServeWise needs **Python 3.8 or later** and nothing else. The simplest way to
use it is as a **single file**: copy
[`servewise/server.py`](https://github.com/abdelhaleemahmed/servewise/blob/main/servewise/server.py)
into your build output, for example as `build/serve.py`, and run it with Python.
That is how it is used below:

```console
$ python site-a/build/serve.py 8100
serve.py 1.4.1   ~/site-a/build/serve.py
Serving ~/site-a/build
  http://127.0.0.1:8100/    (cache disabled)
```

The three lines tell you **which copy** is running (version and file), **what
folder** it serves, and **where** to open it. (This example asks for port 8100;
with no number, the search starts at 8000. The examples use two sites, `site-a`
and `site-b`, each with its own copy in `build/`.)

## 1. Caching is off

Every response carries headers that tell the browser not to keep a copy:

```console
$ curl -sI http://127.0.0.1:8100/
HTTP/1.0 200 OK
Cache-Control: no-store, no-cache, must-revalidate, max-age=0
Pragma: no-cache
Expires: 0
```

- `no-store` tells the browser not to save the file at all.
- `no-cache` and `must-revalidate` make it ask the server again before reusing
  anything.
- `max-age=0`, `Pragma: no-cache` and `Expires: 0` say the same thing to older
  browsers and proxies.

The result: an edited asset shows up on an ordinary reload. No hard refresh, and
no wondering whether you are looking at your change or at a cached copy.

## 2. It takes the first free port, and never shares one

Start a second site while the first is still running on 8100:

```console
$ python site-b/build/serve.py 8100
port 8100 is in use by "Docs hub"
  using port 8101 instead
serve.py 1.4.1   ~/site-b/build/serve.py
Serving ~/site-b/build
  http://127.0.0.1:8101/    (cache disabled)
```

ServeWise saw that 8100 was taken, named what holds it (the title of the page it
serves, "Docs hub"), and moved to the next free port. If you need one exact port,
for example because a link or a test expects it, use `--strict`:

```console
$ python site-b/build/serve.py 8100 --strict
port 8100 is in use by "Docs hub"
  --strict given, so not moving. Free the port, or name another one.
```

It exits with status 2 instead of starting somewhere you did not ask for.

## The Windows behavior behind the port check

The obvious way to find a free port is to try to bind it and catch the error.
On Windows **there is no error to catch.** Python's `HTTPServer` sets
`allow_reuse_address`, and Windows honors `SO_REUSEADDR` by letting a second
process bind a port that is already listening. You can see it in five lines:

```python
import http.server
h = http.server.SimpleHTTPRequestHandler
a = http.server.HTTPServer(("", 8150), h)
b = http.server.HTTPServer(("", 8150), h)   # same port: no error on Windows
print("both bound to 8150")
```

On Python 3.13 on Windows this prints `both bound to 8150`. From then on, which
server answers a request is undefined.

That is exactly how two preview servers, one for a documentation hub and one for
a single book inside it, ended up on port 8000 together. A request returned
`200`, with the expected `no-store` header, and served **the other site**.
Nothing failed and nothing was logged. Only the page content gave it away.

So ServeWise does not rely on a bind error. Before binding, it **connects to the
port as a client**. If anything answers, the port is taken, on every operating
system. A socket left in `TIME_WAIT` after a shutdown does not answer, so
restarting straight away still works.

## 3. It says who it is

Every instance answers `GET /__serve_info`, for callers on the same machine,
with a short JSON description of itself:

```console
$ curl -s http://127.0.0.1:8101/__serve_info
{
 "tool": "serve.py",
 "version": "1.4.1",
 "sha256": "76645dd986dcade19c376c9f99e30b0653213591e5d086137fa9c2b55768c855",
 "path": "~/site-b/build/serve.py",
 "root": "~/site-b/build",
 "pid": 2376
}
```

The version, the SHA-256 of the file, the folder it serves and its process ID:
enough for one copy to ask another exactly what it is, and enough for you to find
and stop the right process.

## 4. It checks its own version

This feature follows from ServeWise's design. It is **one file**, made to be
copied: one copy in each build output, one in a tutorial, one in a side project.
And because it is one short file, each copy is easy to adjust on the spot. After
a while the copies are scattered across your machine, some edited, some old,
and nothing tells you which copy is which version, or where the older ones are.

So each copy can answer those questions itself. Every running copy reports its
version, its content hash and its full path, and any copy can compare itself and
all the others against one **canonical** copy, by **version string** and by
**content hash**:

- the version string catches a copy that a newer release replaced;
- the content hash catches a copy that was edited without changing its version.

It runs the check at startup and on demand with `--check`. Here a 1.4.1 copy
scanned the ports from 8000 and found an older copy still running:

```console
$ python site-a/build/serve.py --check
serve.py version audit
  canonical      1.4.1  76645dd986dc  ~/site-a/build/serve.py  (this copy)
  this copy      1.4.1  76645dd986dc  ~/site-a/build/serve.py
  on disk        NOT LOCATED -- no scripts/serve.py above this file (set SERVE_CANON).
  running        1 on ports 8000-8029
    :8000  1.4.0  f20004feca1c  ~/docs-hub/serve.py   <-- DIFFERS

  These differ from the canonical copy. Refresh each with:
    copy ~/site-a/build/serve.py -> ~/docs-hub/serve.py
```

The report answers both questions: the copy on port 8000 is version 1.4.0, and
it lives at `~/docs-hub/serve.py`. The last lines say which file to replace, and
with what.

The **canonical** copy is the one every other copy should match: the copy with
the **highest version**, wherever it is. Here that is the copy running the
check, at 1.4.1. Two copies with the same version but different contents are
reported as a **conflict** instead of being guessed, and `SERVE_CANON=<path>`
names the canonical copy explicitly. The `on disk` line looks for a
`scripts/serve.py` above the file; this demo has none, and the report says so
plainly. When all copies agree, the startup check stays quiet.

## Where it serves from

ServeWise does not serve the current directory. It walks up from its own file to
the nearest folder that contains an `index.html`, and prints the folder it chose.
Every copy therefore behaves the same with no arguments and no `cd`. An
installed copy, which has no site above it, does the same walk from the folder
you run it in. `--root DIR` overrides the choice.

This also helps on Windows: a process whose working directory is inside
`build/` stops you from deleting `build/`. Because you run
`python build/serve.py` from the project folder instead of `cd`-ing into the
build, a clean rebuild works while the preview is still up.

## Who can reach it

ServeWise listens on `127.0.0.1` only, so a preview is visible on your machine
and nowhere else, even on a shared network. To check a page from a phone or
another computer, open it up on purpose with `--host 0.0.0.0`; the startup
message then adds `listening on 0.0.0.0: reachable from the network`.

## Extras for a books hub

ServeWise also runs a multi-book documentation hub, so it carries two features
for that setting: **reading notes**, saved through `/__notes/` into a git
worktree per book, and **one shared read-aloud widget** for every book. On an
ordinary site they stay out of the way; their URLs answer 404.

## Options at a glance

| Command | What it does |
|---|---|
| `python build/serve.py` | serve the nearest built site on the first free port from 8000 |
| `python build/serve.py 8010` | start the port search at 8010 |
| `python build/serve.py 8010 --strict` | use exactly 8010, or exit with an error |
| `python build/serve.py --root DIR` | serve another folder |
| `python build/serve.py --host 0.0.0.0` | also accept connections from the network |
| `python build/serve.py --check` | print the version audit and exit |
| `python build/serve.py --no-scan` | skip the scan for other running copies at startup |

## Installing it as a command

ServeWise is also packaged as a wheel, which adds a `servewise` command. An
installed copy lives in your Python's `site-packages`, far from any site, so it
looks for the site from the folder you run it in:

```bash
pip install https://github.com/abdelhaleemahmed/servewise/releases/download/v1.4.1/servewise-1.4.1-py3-none-any.whl
cd build
servewise
```

From anywhere else, name the folder: `servewise --root build`. Every other
option works the same way: `servewise 8010 --strict`, `servewise --check`, and
so on.

## Get it

ServeWise is MIT-licensed, one file, standard library only:

- **Code and releases:** [github.com/abdelhaleemahmed/servewise](https://github.com/abdelhaleemahmed/servewise)
- **Single file:** [servewise/server.py](https://github.com/abdelhaleemahmed/servewise/blob/main/servewise/server.py)
- **Wheel:** [servewise 1.4.1](https://github.com/abdelhaleemahmed/servewise/releases/tag/v1.4.1)

`python -m http.server` serves a folder. When you preview a build and need to
know that you are seeing your latest work, from the right folder, on a port no
one else holds, use ServeWise.
