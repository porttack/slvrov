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

The address is slvrov.porttack.com (`CNAME`, `_config.yml` `url:`, README and
`ms.md`). `url:` matters: the home page redirect and the feed build absolute
links from it, so a stale `url:` sends visitors to a domain that no longer
points here.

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

## How the class runs (`studio/`, `sprints.md`)

Pages about how the SLV class runs came from the old ROV Robotics pathway on 2026-12-13: `/studio/` (the class and the
team, how the studio works, why the class runs this way, daily and sprint rhythm, per-sprint deliverables, the status
report, the signoff sheet, independent contractors) and `/sprints/` (the sprint calendar). The lesson cards and the
general pages stay on rov.porttack.com. The dates and grading details are the author's and have not been checked
since the schedule changed; do not "fix" them. The Google Docs links are in `_data/links.yml`. The pages have no
licence footer here (on learn they said original material, CC BY-NC-SA 4.0): the author has not decided.

## The simulator moved

The simulator was copied into `sim/` here. It now lives in its own repo and site,
`porttack/rovsim` (rovsim.porttack.com). `sim/` holds four small pages (`index.html`,
`help.html`, `slides.html`, `handout.html`) that forward old links to
rovsim.porttack.com/app/, keeping the `?` options and `#`. Students were given
addresses like `/sim/?mission=ranger2027beta&...`, so do not delete them.

## Privacy

`privacy.md` (`/privacy/`, linked in the footer) says what this site loads and stores: FullCalendar from cdn.jsdelivr.net on
the Calendar page, two display choices saved in localStorage by the Year page (`rov-year-hidden`, `rov-year-rows`), no
cookies, forms or analytics. **Change that page first** before turning `USE_SHEET` on in `assets/js/rov-common.js` (that
makes the browser fetch a Google Sheet), or adding a form, analytics, a video embed or a new outside host. Written from an
audit on 2026-12-13; the FERPA and children's wording is a legal claim copied from learn, and the author owns it.

## Local

```
bundle exec jekyll serve --port 4010
```

Port 4010, not 4000 (the author often has a server of their own on 4000).
Stop only a server you started. The calendar pages read `events.csv` (or the
published sheet), so they work locally.
