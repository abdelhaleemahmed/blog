---
title: "Open Orbit — one page for every patch I send and every project I build"
date: 2026-11-29
categories: ["software"]
tags: ["open-source", "github-actions", "github-pages", "python", "javascript", "svg", "redmine", "foreman", "craft-watch", "linux", "kernel"]
---

*How a public page now follows my upstream contributions (pull requests, issues, bug
reports and a Linux kernel patch, on three kinds of tracker and a mailing list) and my own projects (commits, releases and their files),
who acts next on each, and how it runs itself on GitHub Pages. Built in a day on the design
of craft-watch, adapted, and published at
[abdelhaleemahmed.github.io/open-orbit](https://abdelhaleemahmed.github.io/open-orbit/).*

2026-11-29

![The Open Orbit landing page: a headline over a starry map of lanes](images/01-landing.png)

## 1. The problem: work spread over many trackers

Over the last weeks I sent fixes to projects I use every day: the Foreman and its plugins,
the Foreman documentation, Wayfire and its plugins, Cairo-Dock, mhvtl, ltfs, ReaR, fog-proxmox,
and a few more. Some of that work lives on GitHub as pull requests and issues. Some lives on
the Foreman project's own Redmine as bug reports. One patch went to the Linux kernel itself,
by e-mail to its SCSI mailing list, where there is no tracker at all. And my own small tools — vmctl, mhvtl-console, bmr-console, slimv and others — have
their own commits and releases.

Each tracker shows its own part, and none of them answers the questions I actually ask:

- What did I send, where, and where does each one stand?
- **Who has to act next** — me, a reviewer, or a maintainer?
- Which of my own projects are moving, and is a download the real one?

My books stay local, so I wanted one small public page that answers those questions from
public records only, refreshes itself, and costs nothing to host.

## 2. The idea I borrowed: craft-watch

[craft-watch](https://github.com/overprivileged/craft-watch) (by *Overprivileged*, MIT
licence) watches the ArtCraft family of applications. Its author describes the apps as
changing "about every 2 minutes on average", and built the site to answer three questions:
"is the app still alive, should I update today, and is my download the real one?" It draws
every change of every app as a glowing lane on a starry map, collects its data with a
scheduled GitHub Actions run, and publishes a static page on GitHub Pages.

That is almost exactly the shape I needed, with a different subject: instead of one
organisation's apps, **one person's work**, inside other people's projects and in their own.

Before writing anything I cloned craft-watch, read it, and decided file by file what to copy
and what to write fresh:

| From craft-watch | In Open Orbit |
|---|---|
| The look: the starry stage, nebulae, glowing lanes, arcs, colours, panels | **Copied**, with its MIT notice in every file that copies from it |
| The safety rules: atomic writes, last good data kept when a source fails, a daily history file | **Kept**, rewritten |
| The page layout: landing, app page, journey, download checker | **Followed**, panel for panel |
| The collector (Node.js, GitHub only) | **Written fresh in Python's standard library**: three kinds of tracker, and Node is not on my workstation |
| What a lane is (an app) and what an arc is (a pull request in the app) | **Changed**: a lane is a project; an arc is one contribution |

## 3. What the page shows

The site has two halves, and a switch on every page moves between them:

- **Contributions** — what I sent to other projects. Today: **62 contributions to 20
  projects** (41 pull requests and 7 issues on GitHub, 13 bug reports on the Foreman Redmine,
  and one patch merged into the Linux kernel); 12 merged, 40 open, 10 closed.
- **My projects** — my own repositories. Today: **9 projects, 159 commits, 25 releases**.

### 3.1 The map

![The map: me at the core, one glowing lane per project, names and lights on the right](images/02-map.png)

I sit at the core on the left; each project is a lane that fans out to the right, in
craft-watch's colours. Time runs from left (the oldest contribution) to right (now). On each
lane:

- a dot is **a contribution, on the day I sent it**;
- a dotted arc that **lands on a white dot** was merged on that day;
- an arc that **runs on to "now"** is still open;
- an arc that **fades out below the lane** was closed without merging;
- a **red ring** marks the one that waits on me (ltfs #651, where changes were requested).

At the end of each lane: the project's name, how many contributions it has, and a light —
**red** when something there waits on me, **yellow** when it waits on the project,
**green** when nothing is open.

Contributions span years but most of mine are from the last weeks, so time is not drawn
evenly. craft-watch stretches its last 24 hours and 7 days over its 30-day window; Open
Orbit uses a **logarithmic scale of age**, so last week has room and 2021 still fits at the
left. Faint date ticks at the top keep the uneven scale honest.

The controls above the map:

| Control | What it does |
|---|---|
| **Now / 7 days in 30 s / 30 days in 30 s / All of it in 30 s** | Replays, as on craft-watch: a play-head sweeps left to right and each contribution appears when it happened. The windowed replays use a plain, even time scale and draw only what was active in the window. |
| **Active only** | Only what had any activity in the last 30 days — sent, updated, merged or closed. |
| **Collapse empty days** | Every day on which something happened becomes one equal column, whatever the gap; the real dates stay above, and each jump says how many days it skips ("16 d skipped"). |
| **+N more projects** | All 19 lanes instead of the 8 busiest. |
| **− / + / Reset**, mouse wheel, double-click, drag, two-finger pinch | Zoom up to 8× and move around. |

![Active only, with empty days collapsed: the last 30 days on one screen, every column with its real date](images/04-collapsed-active.png)

"Active only" with "Collapse empty days" is the view I use most: everything that moved in
the last 30 days, ten columns on one screen. When zoomed in, the dates along the top and
the project names on the right stay **pinned to the screen edges**, so you always know which
day and which project you are looking at.

The **My projects** half uses the same map with craft-watch's own marks: every commit is a
dot, every release a white dot with its version written above it.

![My projects: commits as dots, releases labelled with their versions](images/03-mine-map.png)

Its lights say how alive each project is: **green**, a commit in the last 30 days;
**yellow**, 31 to 180 days; **grey**, older (not a verdict — a finished tool needs no
commits); **red**, when someone else's issue or pull request waits on me, or a published
security advisory has no fixed release yet.

### 3.2 One project

![The project page for wayfire-plugins-extra](images/05-project.png)

Each project has a page laid out like craft-watch's app page, panel for panel, with the
questions changed:

| craft-watch asks | Open Orbit asks (contributions) | Open Orbit asks (my projects) |
|---|---|---|
| What's new this week | What's new: grouped New / Fixed / Faster / Languages / Other | The same, from commit messages, plus releases |
| *App* · version map | *Project* · contribution map | *Project* · version map |
| Is it getting better? | Is it moving? (merged, closed, open) | Is it moving? (commits in the last 12 weeks) |
| Should I update today? | **Who acts next here?** | **Is it alive?** |
| What do we see for my version? | What do we see for one contribution? | What do we see for one version? |
| Get the real one | Where it lives | Get the real one (release page, SHA-256 published) |
| Get alerts | Get alerts (for that tracker) | Get alerts (Watch → Releases, the releases feed) |

![The project page for vmctl: version map, "Is it alive?", one version up close](images/06-project-mine.png)

"What's new" speaks in **plain words**, with craft-watch's rules: a title is tidied by rule,
never rewritten by an AI. `fix(log): fill in the volume statistics compression ratios`
becomes "Fill in the volume statistics compression ratios (0012h, 0013h)." and lands in the
*Fixed* group.

The numbers along the bottom include craft-watch's **"Tagged AI co-author"**: the share of
the newest commits that carry a `Co-authored-by:` line naming an AI tool. My projects are
built with Claude Code and the commits say so — 82 of vmctl's 88 commits carry the tag — so
the number is a real one, read from the commits themselves.

### 3.3 The journey of one contribution

![The journey of Redmine #40057: reported, read, a fix sent, not merged yet; with the X-RAY open](images/07-journey.png)

The journey page follows one thing from idea to the end, in six steps, as craft-watch's
journey does. For a pull request: *I send a change → checked by people → tested by robots →
added to the project → linked to its report → in the project*. For a bug report: *I report a
bug → read by the team → a fix is sent → the fix is added → status now → closed*. Every step
is read from the record's own fields; a step the tracker says nothing about says "not
reported".

Links go both ways. Redmine #40057 names foreman #11409 in its "Pull request" field, so the
bug's journey shows "a fix is sent: foreman #11409", and the pull request's journey shows
"linked to its report: fixes Foreman #40057". The **X-RAY** opens the raw facts: the review
decision, how many checks passed (foreman #11409: 36 of 36), who merged it, and whether a
check failed, was retried and then passed — which draws craft-watch's red loop back from
the robots.

For **my projects**, a change is a commit, and the journey is craft-watch's own:
*I write a change → checked by people → tested by robots → added → **in a new version** → **on
your computer***. A commit counts as shipped in the first release published after it. vmctl's
newest commit came after v4.0.3, so its journey honestly says "waiting for the next version",
and the laptop at the end stays dark.

![The journey of a vmctl commit, and below it every change on a timeline](images/08-journey-mine.png)

Below the hero, **All contributions** (or **All changes**) has everything craft-watch's has:
filters kept in the address (so a view can be shared), a date range (today, yesterday, 7 or
30 days, a year, a specific day, a custom range), counters, a bar chart per active day, an
"as of" slider to step back in time, one timeline row per item — releases as stars — and a
day view. Click a row and the hero moves to it.

![One row per commit: written (white), first in a release (green), checks result (square), releases as stars](images/09-journey-rows.png)

### 3.4 A patch by e-mail: the Linux kernel

![The journey of the kernel patch: sent, reviewed, added by the SCSI maintainer, part of Linux](images/12-kernel-patch.png)

Not everything has a tracker. The Linux kernel takes its changes as patches sent by e-mail and
reviewed on a mailing list. Mine started with mhvtl-console: building and removing virtual tape
libraries in a loop, the host began refusing to create new ones, and only a reboot cleared it.
The cause was in the kernel, in the `ch` driver — the one that makes `/dev/sch0` for a tape
changer. It took a reference to every drive the changer reports and never dropped one, so a
removed library's drives could never be released.

The fix, *scsi: ch: Do not keep references to data transfer element devices*, went the usual
kernel way, and every step can be read in the mainline history:

| Step | When | Who |
|---|---|---|
| Sent to the linux-scsi mailing list (v2 on 29 Sep, to correct its `Fixes:` tag) | 22 Sep 2026 | me |
| Reviewed | the same day | Laurence Oberman (Red Hat) |
| Applied to the SCSI tree, as `27c0f718d3b3` | 6 Oct 2026 | Martin K. Petersen |
| Pulled into mainline in a batch of six SCSI fixes | 11 Oct 2026 | James Bottomley's pull, merged by Linus Torvalds |
| First in a release | 7.3-rc7, then **Linux 7.3** | marked for the stable kernels |

There is no tracker to ask about a mailing-list patch, so it is listed by hand in
`data/manual.json` — and it goes through the same checks as every collected record, so a
wrong field is refused (the hand-listed entries keep their last good version) instead of
reaching the page. It has its own kind, `patch`, on its
own "tracker", `mail`:

```json
{
  "id": "mail:linux/scsi#27c0f718d3b3",
  "tracker": "mail",
  "kind": "patch",
  "project": "Linux kernel / SCSI",
  "number": "27c0f718d3b3",
  "title": "scsi: ch: Do not keep references to data transfer element devices",
  "state": "merged",
  "merged_at": "2026-10-11T16:23:19Z",
  "review": "APPROVED",
  "approvals": 1,
  "merged_by": "Martin K. Petersen"
}
```

So the page calls it a patch, not a pull request, and refers to it by its commit hash, not a
`#number`; its link goes to the commit in mainline. Its journey reads *I send a patch → checked
by people → added by Martin K. Petersen → in the project*, and its project page explains the
mailing-list route and how to follow a thread on lore.kernel.org. Plain words had to learn one
thing: kernel subjects stack their prefixes (`scsi: ch:`), so up to three are removed, and the
title reads "Do not keep references to data transfer element devices."

### 3.5 Is my download the real one?

![The download checker recognising the real vmctl v4.0.3 wheel](images/10-check.png)

craft-watch's third question works for my projects too. On `check.html` you pick the file you
downloaded; the browser works out its **SHA-256 locally** (Web Crypto — nothing is uploaded)
and compares it with the SHA-256 GitHub publishes for every file of every release of my
projects. The real vmctl v4.0.3 wheel comes back **"The real file"**; any other file comes back
**"Not a file we know"** — never "fake", because a file the data does not know is only that.
The same page lists every release file with its SHA-256 and the commands to check by hand:

```sh
sha256sum vmctl-4.0.3-py3-none-any.whl
# 9d4f1678c3770b7e6aeed0708bda9f02b544f0d27908196e19f02ab3186a7816
```

### 3.6 On a phone

<img src="images/11-phone-map.png" alt="The map view on a phone: readable lane names at 'now', swiped sideways for history" width="300">

craft-watch shrinks its 1920×1080 map to the width of the phone, where nothing can be read.
Open Orbit keeps the map at the phone's height instead, opens it at "now" on the right, and
you **swipe sideways to go back in time**; the controls become one full-size row you can swipe
along, and two fingers pinch to zoom. The journey's hero and the project maps scroll sideways
at a readable size, and every page fits a 390-pixel screen — a check the tests now run on
every page.

## 4. Who acts next: the rule

The heart of the contributions half is one small function. Every contribution gets a
`waiting_on` (nobody, author, reviewers or maintainers) and the reason it used, from the
record's own fields:

| Situation | Waiting on | Reason shown |
|---|---|---|
| merged, or closed | nobody | merged / closed |
| a draft | me | still a draft |
| changes requested | me | changes requested |
| a **required** check failing | me | checks failing |
| conflicts with the target branch | me | conflicts with the target branch |
| approved (or has approvals) | maintainers | approved, waiting to be merged |
| otherwise | reviewers | waiting for a review |
| an open report on Redmine or Bugzilla | maintainers | its status, as the tracker writes it |

The word **required** came from the first real run. Four of my Foreman documentation pull
requests showed a red check, and the first version of the rule said "waiting on me: checks
failing". The failing check was `check-html`, a link checker that was getting **503** answers
from a website — and it fails on pull requests that were merged anyway. GitHub knows which
checks block a merge and says so in the pull request's `mergeStateStatus`: **UNSTABLE** means
"some checks fail, but none that are required". So the rule became:

```python
if r["checks"] in ("FAILURE", "ERROR") and r["merge_state"] != "UNSTABLE":
    return "author", "checks failing"
...
note = " (a check that is not required fails)" if r["checks"] in ("FAILURE", "ERROR") else ""
```

Those four now show "waiting for a review (a check that is not required fails)", which is
the truth. Only ltfs #651 waits on me, because changes were requested there.

## 5. The collector

The collector is a Python package with no dependencies outside the standard library. One
file per source, one record shape for everything, one run that publishes
`data/contributions.json`.

| Source | How it is asked | Needs |
|---|---|---|
| **GitHub** | One GraphQL search, `author:<login> is:pr`, then `is:issue`, across all repositories at once, with review decision, merge state, check runs and who merged | a token (Actions provides one) |
| **Redmine** (Foreman) | `GET /issues.json?author_id=<id>&status_id=*` — the "Pull request" custom field gives the links both ways | nothing: public |
| **Bugzilla** | `GET /rest/bug?id=...` for the listed bug numbers (searching by reporter needs an e-mail address) | nothing |
| **By hand** | `data/manual.json`, for work no tracker can be asked about — the kernel patch, sent to a mailing list | — |
| **My projects** | One GraphQL query for the repositories listed in `config.json` (`my_projects`): newest 100 commits with their check results, releases with every file's SHA-256, issues and pull requests others opened; plus published security advisories and the OpenSSF Scorecard score | the token |

Only the repositories I list appear under My projects — forks I made to send pull requests
stay under Contributions, where their work already shows. Repository names are checked
against a strict pattern before they go into the query, and a commit message is read only
to see whether it carries an AI co-author line; the message itself is not kept.

The safety rules are craft-watch's, written fresh:

- **Retries:** a server error (5xx) or a reply cut off half-way is tried again — four tries
  in all; anything else is an answer.
- **Atomic write:** the data file is written under a temporary name and renamed into place,
  so the page never reads half a file.
- **Last good data:** when one source fails, its items from the last good run are kept and
  marked stale — the page dims that lane and says since when.
- **Publish only with a quorum:** if fewer than half the sources answer, nothing is replaced.
- **History:** the first run of each day leaves one small summary file, committed to the
  repository.

A run takes a few seconds on my workstation, and 26 seconds on GitHub with the tests included.

## 6. Publishing: GitHub Actions and Pages

The code lives in my books repository, on its own branch, next to the book that will
explain it. Only the code folder is published, with `git subtree split`: it turns the
history of one folder into a history of its own, as if it had always been a separate
repository, so the book never leaves my machine:

```sh
git subtree split --prefix=books/contrib-watch/code   # prints the new history's last commit
git branch -f open-orbit-publish <that commit>
git push https://github.com/abdelhaleemahmed/open-orbit.git open-orbit-publish:refs/heads/main
```

On GitHub, three workflows do the rest:

| Workflow | When | What it may do |
|---|---|---|
| **Tests** | every push | read only: 24 unit tests |
| **Update data** | every 3 hours, at minute 23 | collect, keep the data as an artifact, commit the day's history file |
| **Deploy Pages** | after a successful update | write GitHub Pages: site + fresh data |

Minute 23 is deliberate: GitHub's documentation says scheduled runs can be delayed or even
dropped under load, and names the start of every hour as the busiest time. Even so, a schedule
is a wish, not a clock — craft-watch asks for a run every 15 minutes and its runs, when I
looked, came 5 to 9 hours apart. So every page says how old its data is ("Collected 2 h ago"),
and turns yellow when it is more than 30 hours old.

The daily history commit has a second job. GitHub turns off scheduled workflows in a public
repository after 60 days without activity; the bot's small daily commit is activity.

The deploy stays off until a repository variable says otherwise, and the first run took
under a minute from push to live page:

```sh
gh api -X POST repos/abdelhaleemahmed/open-orbit/pages -f build_type=workflow
gh variable set PAGES_ENABLED --body true -R abdelhaleemahmed/open-orbit
gh workflow run update.yml -R abdelhaleemahmed/open-orbit
```

## 7. Things worth knowing, found along the way

**A glow filter on a straight line draws nothing.** The journey's green track between the
reached steps never showed — and craft-watch's doesn't either. The line had a blur filter
whose area is measured, by default, as a share of the shape's bounding box; a horizontal line's
box has **zero height**, so the filter's area is zero and the browser draws nothing at all. The
fix is one attribute — measure the filter over the whole picture:

```js
el('filter', { id: 'bloom', filterUnits: 'userSpaceOnUse', x: 0, y: 0, width: 1920, height: 1080 })
```

**An `<a>` inside an SVG must be made in the SVG namespace.** The lane names were invisible at
first because the links around them were created with `document.createElement('a')` — an
HTML link, which an SVG does not draw. `document.createElementNS('http://www.w3.org/2000/svg', 'a')`
fixed it.

**Twelve pull requests sent within minutes are one dot.** On a timeline they stack exactly.
On the project maps, items from the same day now share that day's column evenly, in the order
they were sent: each one shows, and each stays under its real date.

**Security by default, as craft-watch does it.** A Content-Security-Policy that allows only the
site's own scripts and data; every text from a tracker written with `textContent`, never as
HTML; a link taken from the data used only if it is `https`.

**Tests that test something.** 24 unit tests run with the network replaced by recorded
replies in each tracker's own shape. To make sure they would notice a broken rule, I broke
three rules on purpose — and the tests failed each time. A browser smoke test opens every page
in Chromium and checks 23 things: every contribution drawn, replays hiding the future, zoom,
pinned labels, the download checker's hashing, and that no page is wider than a phone.

## 8. Run your own

The code is MIT, and everything personal sits in one file:

```json
{
  "owner": {"github": "your-login", "name": "Your Name"},
  "redmine": [{"name": "Foreman", "base": "https://projects.theforeman.org", "user_id": 12345}],
  "bugzilla": [{"name": "kernel", "base": "https://bugzilla.kernel.org", "ids": []}],
  "manual": "data/manual.json",
  "my_projects": ["your-tool", "another-tool"]
}
```

```sh
git clone https://github.com/abdelhaleemahmed/open-orbit && cd open-orbit
# edit collector/config.json
GITHUB_TOKEN=$(gh auth token) python3 -m collector   # writes data/contributions.json
python3 tools/serve.py                               # http://127.0.0.1:4321/
python3 -m unittest discover -s tests -t .
```

To publish: push it as your own repository, set *Settings → Pages → Source* to *GitHub
Actions*, add the variable `PAGES_ENABLED` = `true`, and run *Update data* once.

## 9. What's next

- The Bugzilla part is built and tested against the kernel's Bugzilla, waiting for a first report there.
- A book that explains every file of it, written locally, chapter by chapter, from the
  finished code.

## Credits and links

- Open Orbit: [abdelhaleemahmed.github.io/open-orbit](https://abdelhaleemahmed.github.io/open-orbit/) ·
  code: [github.com/abdelhaleemahmed/open-orbit](https://github.com/abdelhaleemahmed/open-orbit) (MIT)
- craft-watch by Overprivileged: [github.com/overprivileged/craft-watch](https://github.com/overprivileged/craft-watch)
  (MIT) — the look, the page layout, the journey and the download checker come from it, and
  every file that copies from it says so.
- Built with Claude Code, and the commits say so.
