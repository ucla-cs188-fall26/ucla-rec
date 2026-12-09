<p align="center"><img src="docs/logo.png" alt="UCLA REC" width="420"></p>

# UCLA REC

## How to run

### Before you start

1. Copy `sources.example.json` to `sources.json`.
2. In `sources.json`, replace each `PASTE-THE-CONNECT2-LINK-...` with the real Connect2 link for that facility. This file holds your Connect2 key, so do not share or commit it.
3. Put the pool calendar PDF in this folder and name it exactly `pool-schedule.pdf`.

### With Docker (easiest)

Install Docker Desktop, then in this folder:

```powershell
docker compose up --build
```

| What | Where |
|---|---|
| The mobile app, in a browser | http://localhost:8081 |
| The API and its interactive docs | http://localhost:8000 and http://localhost:8000/docs |
| The older web dashboard | http://localhost:8000 |

The first start takes a few minutes: the app installs its packages and the scraper opens a
browser. After that the scraper refreshes everything every 5 minutes.

**Try it without a real UCLA email.** The demo account is on by default. In the app, sign in
with `demo.bruin@g.ucla.edu` and the code `123456` (the app shows the code on screen, and no
email is sent). Each demo sign-in adds a few sample student reports so the community view has
something in it. Anyone who can reach the API can use this login, so before you put the service
on a public address, turn it off: `$env:REC_DEMO="0"; docker compose up -d`.

| Task | Command |
|---|---|
| Run in the background | `docker compose up -d` |
| See what the scraper is doing | `docker compose logs scraper --tail 60` |
| See the app's log | `docker compose logs app --tail 60` |
| Stop | `docker compose down` |
| Start from a blank database | `docker compose down -v` (this also deletes community reports) |
| After changing app code | `docker compose restart app` |
| After changing API or scraper code | `docker compose up --build` |

- **New pool PDF:** replace `pool-schedule.pdf`. The next pass picks it up, with no rebuild.
- **Changed `sources.json`:** also picked up on the next pass.
- **Refresh interval:** set `SCRAPE_EVERY_SECONDS`, for example `$env:SCRAPE_EVERY_SECONDS=600; docker compose up -d`.
- **Real sign-in emails:** add `REC_SMTP_HOST`, `REC_SMTP_PORT`, `REC_SMTP_USER`, `REC_SMTP_PASSWORD` and `REC_SMTP_FROM` to the `api` service in `docker-compose.yml`. Without them, codes are printed in the API log.

### On your phone (Expo Go)

Install Expo Go and put the phone on the same Wi-Fi as the computer. Find the computer's Wi-Fi
address (`ipconfig`, the IPv4 address, such as `192.168.1.20`), then:

```powershell
$env:HOST_IP="192.168.1.20"; docker compose up -d app
docker compose logs app --tail 30
```

Scan the QR code in the log. The phone finds the API on the same address, port 8000. If Windows
asks, allow Docker through the firewall for ports 8081 and 8000. To point the app at a different
server, set `EXPO_PUBLIC_API_URL`, for example `https://rec.example.edu`.

### Without Docker (Windows PowerShell)

You need Python 3.11 or newer, Node 22, and Microsoft Edge or Chrome.

```powershell
# One-time setup
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev,scrape]"
pip install tzdata
cd mobile; npm install; cd ..
```

Then, in three PowerShell windows (activate the `.venv` in the first two):

```powershell
# Window 1: the API
uvicorn --factory rec_api.main:create_app_from_env

# Window 2: fetch the data (repeat whenever you want fresh numbers)
rec-run --config sources.json --browser-channel msedge

# Window 3: the app
cd mobile; npx expo start --web
```

Use `--browser-channel chrome` if you do not use Edge. To scrape just one source, add `--only`
with its id, for example `--only pool-calendar`.

### If something looks wrong

Each scraper source prints `"ok": true` or an `error`. The usual ones:

| Message | What to do |
|---|---|
| `cannot read the pool calendar PDF` | The PDF is missing or misnamed. It must be `pool-schedule.pdf`, next to `sources.json`. Windows can hide a double `.pdf.pdf`. |
| `the events grid did not fill in` | The reservation page did not load. Try again, or run once with a visible Edge or Chrome. |
| `connection refused` | The API is not running yet. |
| `0 events found` | The scraper saves what it saw in `debug-<id>.html`. Send me that file. |
| The app shows "Can't reach the UCLA Rec service" | The API is not running, or the app is looking at the wrong address (see `EXPO_PUBLIC_API_URL`). |
| Counts say "out of date" | The scraper has not run recently. Check `docker compose logs scraper`. |

To run the tests: `pytest`.

## Project structure

The project is **API first**. A FastAPI service (Python, SQLite) owns the data. The scraper and
the app are both just clients of it, so anything the app shows can also be read, or fed, over HTTP.

```
 UCLA sources                    This project                                   Clients
 ------------                    ------------                                   -------
 Connect2 counts (Wooden, BFit) ─┐
 Browse Events page (7 days)    ─┼─> scraper ──POST /v1/ingest──> API (FastAPI) ──GET /v1/...──> mobile app
 Pool calendar PDF              ─┘   (rec_scrapers)               + normalizers  + SQLite        web dashboard
                                                                  (rec_normalizers)
```

```
.
├── src/
│   ├── rec_api/            The API: FastAPI app, SQLite models, sign-in, reports
│   │   ├── main.py         All the routes (create_app)
│   │   ├── schemas.py      Request and response shapes
│   │   ├── db.py           Tables: facilities, snapshots, events, reports, sessions
│   │   ├── reports.py      How community reports are combined
│   │   ├── mailer.py       Sign-in code email (prints to the log without SMTP)
│   │   ├── config.py       Settings, read from REC_* environment variables
│   │   └── web/            The older plain web dashboard, served at /
│   ├── rec_normalizers/    Turn raw pages into clean records (no network, easy to test)
│   │   ├── connect2.py     Connect2 counts page  -> zones, counts, percent full
│   │   ├── vems_events.py  Browse Events grid    -> events and closures
│   │   ├── pool_schedule.py  Pool calendar PDF   -> pool hours, activities, closures
│   │   └── detect.py       Works out which kind of page it was given
│   └── rec_scrapers/       Fetch the raw pages and send them to the API
│       ├── run.py          `rec-run`: one pass over every source in sources.json
│       ├── events.py       Playwright browser for the events grid
│       ├── connect2.py     Connect2 fetch
│       └── pdf.py          Reads the pool PDF into positioned words
├── mobile/                 The mobile app (Expo, React Native, TypeScript)
│   ├── app/                Screens, one file per route (expo-router)
│   ├── src/                API client, store, formatting, UI components, theme
│   ├── design/             ucla-mobile.tokens.json: the design system the theme reads
│   ├── assets/             App icon, favicon, splash and the UCLA REC logo files (assets/brand/)
│   └── scripts/make_icons.py  Regenerates all of those from the wordmark
├── tests/                  Unit and API tests (pytest)
├── docs/                   API.md (full API reference) and logo.png
├── sources.json            Your settings: facilities, venue codes, links (not shared)
├── pool-schedule.pdf       The pool calendar PDF; replace it each month
├── Dockerfile              Two images: `api` and `scraper`
└── docker-compose.yml      Three services: `api`, `scraper`, `app`
```

### The API

It is a FastAPI app, so it also serves interactive docs at `/docs` and a machine-readable schema
at `/openapi.json`. The main routes (all under `/v1`):

| Route | What it does |
|---|---|
| `POST /ingest` | One entry point for everything the scraper sends. Works out whether the page is a counts page, an events page or the pool PDF, and stores the cleaned result. |
| `GET /facilities`, `GET /facilities/{id}` | The places. |
| `GET /activity`, `GET /facilities/{id}/activity` | Official counts per area, plus the community-reported level. |
| `GET /facilities/{id}/activity/history` | Counts through one day, for the zone chart. |
| `GET /events` | Events, closures and pool hours, filtered by day, facility, kind or venue. |
| `POST /auth/code`, `POST /auth/verify` | UCLA-email sign-in: ask for a code, then exchange it for a token. |
| `POST /facilities/{id}/reports` | A signed-in user reports Light, Moderate or Busy. |

Everything else (error format, every parameter) is in `docs/API.md`.

## What the project does

UCLA REC shows how busy campus recreation spaces are right now, what is closed or reserved, and
what is on, in one place, in a phone app.

It pulls from three public UCLA sources and puts them behind one API:

| Data | Where it comes from |
|---|---|
| How busy each area is | The Connect2 counts pages (Wooden Center, BFit) |
| Events, closures and hours | `reserve.recreation.ucla.edu/BrowseEvents.aspx`, the next 7 days |
| Pool calendar | The monthly pool schedule PDF, saved as `pool-schedule.pdf` |

A scraper refreshes this every 5 minutes. On top of the official counts, verified UCLA users can
post a quick crowd report (Light, Moderate or Busy). Each report counts for 45 minutes, and reports
are stored without the person's email. Counts that UCLA has not updated recently are shown as out
of date instead of being presented as current.

### The logo

The logo is the words UCLA REC in Jost bold italic (the design system's display face) with a small
gold rule, in white on UCLA blue. It is not an official UCLA mark. The icons, favicon and splash are
all made from it by `mobile/scripts/make_icons.py` (`pip install pillow`, then run it from `mobile/`
after `npm install`). Ready-made copies are in `mobile/assets/brand/`.

### Known gaps

- BFit and Hitch have no venue codes yet, so they show no events.
- Events for Drake, IM Field, the Student Activities Center, Pauley and Wooden West show up as unassigned until a facility claims them.
- Phone alerts are not built. The notification screens only save your choices.
- The demo login is on by default. Turn it off with `REC_DEMO=0` before the API is public.
