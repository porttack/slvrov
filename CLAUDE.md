# slvrov (SLV ROV program site)

Jekyll site for the San Lorenzo Valley ROV program: event calendar, newsletter,
year view, middle school team page. Readers are students, parents and the
school community. The author is the classroom teacher.

Shared rules (voice, working rules, ports, keys, school filter) are in
`~/.claude/CLAUDE.md`. This file adds what is specific here. Read `README.md`
first: it has the file map, the sheet column schema, the event types and the
Apps Script menu. Do not repeat it here.

## Where this fits

This repo was `porttack/rov` (rov.porttack.com) until 2026-12-13, when it was
renamed `slvrov` (slvrov.porttack.com). The name `rov` is for a new repo that
holds ROV material common to every competition. The simulator has its own repo
(`slvusd/ros2lab`, becoming `rovsim`). Keep this repo to things that are the
SLV program's own: schedule, team pages, who we are.

Until the cutover is done, the address in `_config.yml`, `CNAME`, `README.md`
and `ms.md` is still `rov.porttack.com`. Change them together with the DNS and
`CNAME` swap, not before: a pushed `url:` that does not resolve breaks the
feed and canonical links.

## Rules for this site

- **Data first.** Events live in `assets/data/events.csv` (columns A to L, same
  as the Google Sheet). `USE_SHEET` is `false` in `assets/js/rov-common.js`.
  When it is `true`, sheet rows are added to the file's rows, so never list an
  event in both.
- **No build step, no npm.** Plain Jekyll on the `github-pages` gem, minima
  theme. Keep it that way so a push deploys.
- **Public pages.** Parents and the district see these. Dates, times and
  places are facts: do not guess one. If a detail is unknown, leave it blank
  and say so. Do not add student names or photos that are not already in the
  data.
- **Year view colors come from the Program column,** not the event type, except
  `noschool` and `scrimmage`/`competition`. Check the README table before
  adding a type.
- **The home page redirects `/` to `/year/`.** That is deliberate and
  temporary; the comment in `index.md` says how to undo it.
- **Print:** `ms.md` is a printed handout with its own print CSS. After
  editing it, print it to PDF with headless Chrome and check the page count.
- **Old links matter.** `/calendar/`, `/newsletter/` and `/year/` are in
  parents' emails. When the `rov` repo takes `rov.porttack.com`, it carries
  redirect pages to here. Do not rename these paths.
- **Apps Script** (`appscript/`) is pasted into the Sheet by hand; the repo
  copy is the record. `RovApi.gs` holds a token in the Sheet's own script
  properties, never in the repo.

## `sim/` is being retired

`sim/` is a published copy of the simulator (`nodes/rov_sim/web` in ros2lab,
marker file `sim/.published-from-ros2lab`). Do not edit it here: changes are
overwritten by `tools/publish_web.sh` in that repo. It goes away when
rovsim.porttack.com is live, with a redirect page for old `/sim/` links.

## Local

```
bundle exec jekyll serve --port 4010
```

Port 4010, not 4000 (the author often has a server of their own on 4000).
Stop only a server you started. The calendar pages read `events.csv` (or the
published sheet), so they work locally.
