# 5Ranger Quiz League

A small self-hosted quiz leaderboard for an Arma unit. One overall table for the
whole unit, plus a separate board for every section, a projector view that can
rotate through all of them, and a password-protected admin area.

Styled to match the unit site: near-black ground, olive bands, lime accents,
condensed uppercase headings.

One container, one SQLite file, no JavaScript build step.

## How the boards fit together

- Every member belongs to **at most one section**. Someone with no section shows
  on the overall board only.
- Every quiz belongs to **one section**, or is marked **unit-wide**.
- A **section board** counts that section's own quizzes *plus* every unit-wide
  quiz, and lists only that section's members.
- The **overall board** counts every quiz and lists everyone.

So a unit-wide quiz night feeds all six tables at once, while Infantry drill night
only moves Infantry and the overall table.

## ORBAT sync

Sections and members are pulled from the unit ORBAT rather than typed in.

Every real member on that page is a link to `/player/<discord-id>`, with rank and
name as the link text and the role right after it. **That Discord ID is what a
member is keyed on** — not their name. A promotion from `Cpl Preston` to
`Sgt Preston` is therefore a rename of one person, not a new person, and their
points come with them. Vacant slots have no link, so they are skipped.

Grouping comes from the nesting on the page, not from CSS classes, which are the
first thing a redesign changes. Each ORBAT group that has members in it becomes a
section board, named as short as it can be while staying unambiguous: `7 Platoon`
and `Company command` keep their own names, while the `1 Section` that exists in
both platoons becomes `7 Pl 1 Section` and `8 Pl 1 Section`.

Reserves, Retired and Staff Volunteers are skipped. Anyone from those lists who
turns up on a quiz night can be added by hand — members added that way have no
Discord ID and are never touched by the sync.

### When someone leaves

They are marked **inactive**: off every board, but every point they scored stays
in the database. They come back on their own if they reappear on the ORBAT, or
you can reactivate them from the roster page. Nothing is ever deleted.

### Running it

A nightly run at `ORBAT_SYNC_HOUR` (04:00 UTC by default) happens inside the app —
no cron, no second container. **Admin → ORBAT sync** shows a full preview of what
would change and only writes when you press the button.

To check the parser against the live page without touching the database:

```bash
docker compose run --rm quizpoints python -m app.orbat
```

That prints every member it can see, grouped by board. If the unit site is
redesigned and this comes back short or empty, that is the thing to run first.

### Two rails against a bad fetch

A scraper that silently reads "nobody is here" would wipe the leaderboards, so:

- If the page yields fewer than `ORBAT_MIN_MEMBERS` (15), the sync refuses
  outright. An error page or a redesign fails loudly instead of deactivating
  everyone.
- If a sync would deactivate more than `ORBAT_MAX_DEACTIVATION` (40%) of the
  roster in one go, it stops and shows you the list to confirm first.

Either way no scores are deleted — the worst case is members going inactive, and
that is reversible.

## Quick start

```bash
cp .env.example .env

# Put your admin password in .env, and a random SESSION_SECRET from:
python -c "import secrets; print(secrets.token_hex(32))"

docker compose up -d --build
```

The `.env` file next to `docker-compose.yml` holds the admin password and the
session secret. Compose passes it into the container with `env_file`, and running
locally without Docker reads the same file via `python-dotenv`. It is gitignored —
keep it that way, and never bake it into the image (`.dockerignore` excludes it).

Then open:

| URL | What it is |
| --- | --- |
| `/` | Overall standings, with a tab per section |
| `/s/infantry` | One section's board (slug follows the section name) |
| `/board` | Overall on the big screen |
| `/board/infantry` | One section on the big screen |
| `/board?rotate=1` | Cycles overall → each section → back, unattended |
| `/admin` | Quizzes and score entry |
| `/admin/roster` | Members and sections |
| `/export.csv` | Everything, with the per-quiz breakdown |
| `/export.csv?section=infantry` | Just that section |

On first run the sections come from the ORBAT (see above). With
`ORBAT_SYNC_ENABLED=0` the app instead creates Infantry, Armour, Aviation, Combat
Medical and CQMS so the admin area isn't empty, and you manage sections by hand.

## Running a quiz night

1. In **Admin → Add a quiz**, name it and pick its scope: a section, or unit-wide.
2. Click the quiz name to open its score sheet.
3. Type everyone's points — usually a `1` for the winner — and save once.

The score sheet lists only the people who can score: that section's members for a
section quiz, the whole roster for a unit-wide one. Leave a field blank for anyone
who didn't take part; blank shows as no entry, while `0` records an actual zero.
Re-opening a quiz shows the saved values, so fixing a mistake is editing a number
and saving again. Points can be decimals (`2.5` and `2,5` both work).

## Things that deliberately don't lose data

- **Deleting a section** does not delete scores. Its members become unassigned and
  its quizzes become unit-wide.
- **Moving someone between sections** never changes the overall table. Points stay
  attached to the quizzes they were earned on; only which section board shows the
  member changes.
- **Renaming a section** changes its public slug, so old links to `/s/old-name`
  stop resolving — they redirect to the overall board rather than 404.

## Configuration

Everything lives in `.env`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `ADMIN_PASSWORD` | *(required)* | Password for `/admin`. The app refuses to start without it. |
| `SESSION_SECRET` | *(required)* | Signs the session cookie. Changing it logs everyone out. |
| `SITE_TITLE` | `5Ranger Quiz League` | Starting league title. Seeds the database on first run only — after that the admin area owns it. |
| `BOARD_REFRESH_SECONDS` | `20` | How often a `/board` page reloads, and how long each board shows when rotating. |
| `COOKIE_SECURE` | `0` | Set to `1` when serving over HTTPS. |
| `DB_PATH` | `/data/quiz.db` | SQLite location inside the container. |
| `ORBAT_SYNC_ENABLED` | `1` | Turn the roster sync off entirely. |
| `ORBAT_URL` | `https://5ranger.cc/orbat` | Page to read the roster from. |
| `ORBAT_SYNC_HOUR` | `4` | Hour of the nightly run, UTC. |
| `ORBAT_MIN_MEMBERS` | `15` | Refuse the sync below this many parsed members. |
| `ORBAT_MAX_DEACTIVATION` | `0.4` | Confirm before deactivating more than this share. |

A real environment variable always beats the `.env` file, so Compose and your
shell can override anything without editing the file.

## Data and backups

Scores live in a SQLite file on the `quizdata` named volume, so `docker compose down`
keeps them (`docker compose down -v` does not).

```bash
docker compose exec quizpoints \
  python -c "import sqlite3; sqlite3.connect('/data/quiz.db').backup(sqlite3.connect('/data/backup.db'))"
docker compose cp quizpoints:/data/backup.db ./quiz-backup.db
```

## Upgrading from the single-board version

Just start the new image over the existing volume. On boot the app adds the
`sections` table, adds `section_id` to members and quizzes, and rebuilds the
quizzes table to drop the old "quiz names must be globally unique" constraint so
two sections can each run a "Week 1". Existing members become unassigned, existing
quizzes become unit-wide, and no scores are touched. The smoke test exercises this
path against a real v1 database.

## How it works

```
app/
  main.py        routes, auth, settings, CSV export, nightly scheduler
  db.py          schema, migration, scoped standings queries
  orbat.py       ORBAT fetch + parse (also runnable: python -m app.orbat)
  sync.py        plan/apply for the roster, and the safety rails
  templates/     Jinja2 pages
  static/        one stylesheet
```

Four tables: `sections`, `participants`, `quizzes`, and
`scores(quiz_id, participant_id, points)`, plus a small `settings` key/value table.
Scores are stored per quiz rather than as a running total, so correcting one week
never means recomputing anything else, and the same rows serve the section board,
the overall board and the CSV breakdown.

`db.standings(section_id)` is the one function that matters: pass `None` for the
whole unit, or a section id for that section's board. It returns the quizzes it
counted plus a ranked row per member, each carrying its per-quiz cells as well as
the total. Ties share a place (1, 2, 2, 4), broken alphabetically for display only.

### Restyling

The whole palette is a block of CSS custom properties at the top of
`static/style.css` — olive, lime, gold and the greys. Recolouring means editing
those variables and nothing else.

Headings use **Oswald** and body text **Barlow**, pulled from Google Fonts in
`templates/base.html`. If you'd rather not depend on Google — or the box has no
outbound internet — delete those three `<link>` tags; the fallback stack drops to
whatever condensed face the viewer's OS has (Arial Narrow, Roboto Condensed,
Liberation Sans Narrow, DejaVu Sans Condensed) and the layout is unchanged.

## Security notes

Built for a friendly unit league, not a hostile internet:

- one shared admin password, compared in constant time
- signed, HTTP-only session cookie, 12-hour lifetime
- login throttling: 8 failed attempts per IP in 5 minutes, then a cooldown
- runs as a non-root user in the container

No per-user accounts, no password reset, no audit log. If you expose it publicly,
put it behind a reverse proxy with HTTPS and set `COOKIE_SECURE=1`.

## Tests

```bash
python smoke_test.py
```

111 checks against a live app and against ORBAT fixtures: the v1 migration, auth
gating on every admin route, section scoping, unit-wide quizzes counting
everywhere, board rotation, CSV shape, and every data-preservation rule above.

The sync half covers a promotion keeping its points, a leaver going inactive
rather than vanishing, a returner coming back automatically, hand-added members
never being touched, two people who share a display name, an all-vacant section
creating no board, and both safety rails refusing to write. None of it touches
the network.

## Local development without Docker

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
DB_PATH=./quiz.db uvicorn app.main:app --reload   # reads .env for the password
```
