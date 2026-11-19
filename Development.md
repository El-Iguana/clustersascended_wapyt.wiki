# Development

The whole app is Python: the server, and the browser UI too (pytincture runs
it in Pyodide with the wapyt widget set). `CLAUDE.md` in the repo has the
details and the traps.

## Layout

```
service.py                    pytincture wiring; starts the engine once
appcode/clusters_ascended.py  the page: toolbar, routes, CSS
appcode/ui/                   browser views (dashboard, cluster tabs, map tabs, wizard…)
appcode/services/             BFFs (*_api.py, called from the page) + shared pure modules
                              (ark_settings, ark_items, ark_maps, fmt)
appcode/engine/               server only: everything with state or threads
deploy/                       systemd units, Caddyfile
tests/                        unit + orchestrator tests, fakes; tests/smoke: Playwright
```

## The engine (`appcode/engine/`)

| Module | Job |
|---|---|
| `models` | host settings, clusters, maps; `effective()` merges cluster + map |
| `store` | SQLite (`data/clusters.db`), migrations by `PRAGMA user_version` |
| `admission` | pure: will a start fit (startup vs running needs, budget, limits) |
| `memlearn` | running and startup needs from measured runs |
| `supervisor` | the job queue: lifecycle (one at a time), stop, io lanes; stages, cancel |
| `lifecycle` | start (stages, retries, measuring), stop, adopt, rollback, update, update a cluster, restore, add and remove a map |
| `poller` | every 5 s: memory, containers, readiness, runs, players, watchdog, schedules |
| `spec` | the container definition (POK image, host network, `--restart no`, labels) |
| `game_settings`, `ark_ini` | ini files written before each start, line by line |
| `backups`, `scheduler` | world backups; nightly backups, daily restarts, auto-update |
| `players`, `console` | sessions, bans, messages; the game log and RCON |
| `addmap`, `compose_import`, `importer` | the wizard and the every-map-stopped rule; importing a compose cluster |
| `clusters` | creating and deleting clusters |
| `files` | the Files tab: browsing, reading, safe edits |
| `history` | memory readings once a minute, for the charts |
| `steam` | installed and latest ASA builds |

**Rules**: every start goes through `supervisor.enqueue` (admission at enqueue
and again in the job); only `lifecycle` starts, stops, creates or removes
containers (a test enforces it); BFF modules hold no state (pytincture
re-executes them per call) and import the engine inside their methods; the
browser never imports the engine.

## Tests

```bash
uv run pytest -q
```

About 220 tests in ~70 s, no network. The orchestrator tests run the real
engine threads against `tests/fakes/podman` (a scriptable fake: starts write
the "advertising for join" line, faults on demand) and a fake RCON server.

Smoke scripts drive the live app with Playwright (most are read-only):

```bash
CA_PASSWORD=... uv run --with playwright python tests/smoke/https_login_smoke.py
```

## Running a dev copy next to the service

Stop the service first (same port and database): `systemctl --user stop
clusters-ascended`, use a loopback `.env`, `scripts/dev.sh start`, and start the
service again afterwards.
