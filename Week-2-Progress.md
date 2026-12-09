# Week 2 Progress (02/12 – 08/12)

**Milestone:** Week 2 - Docker & Bash Orchestration
*(work was done on 09/12 together with the week 2 check-in)*

## Completed

| Issue | Work | PR |
|---|---|---|
| #5 | `.env.example` and `scripts/common.sh` (logging, error trap, `.env` loading, docker helpers), `.shellcheckrc` | #21 |
| #6 | `start.sh`: private bridge network, named volume, PostgreSQL container, `pg_isready` wait | #22 |
| #7 | Multi-stage Dockerfile; `start.sh` builds the image and runs the application container | #23 |
| #8 | `stop.sh` (graceful stop, keeps data) and `status.sh` (read-only status) | #24 |
| #9 | First image on Docker Hub: `ataberk24/sis-project-app:v0.1` and `:latest` (public) | #25 |

## How `start.sh` works

1. `require_docker`, `load_env` (creates `.env` from `.env.example` on first run, mode 600)
2. create network `sis-net` if missing
3. create volume `sis-db-data` if missing
4. start `sis-db` (official `postgres` image) unless it is already running
5. wait with `pg_isready -h 127.0.0.1` until the database accepts connections
6. build `ataberk24/sis-project-app:latest` (cached)
7. run `sis-app` on `sis-net`; recreate it only when the image changed

Every step checks the current state first, so the script is **idempotent**.

## Decisions

- **No published database port.** Only containers on `sis-net` can reach PostgreSQL.
- **Credentials passed by name** (`-e POSTGRES_PASSWORD`) so they do not appear in
  the process list or in `docker inspect` arguments.
- **Volume mounted at `/var/lib/postgresql`.** `postgres:latest` is now PostgreSQL 19;
  since version 18 the image stores data in a versioned sub-directory of that path.
- **`pg_isready` over TCP (127.0.0.1)** instead of the Unix socket: during first
  initialisation the image runs a temporary server that only listens on the socket,
  so a socket check could report "ready" too early.
- **Application container stays running** (`sleep infinity` with `--init`); CLI commands
  will be executed in it with `docker exec`. libpq reads `PGHOST`, `PGDATABASE`,
  `PGUSER`, `PGPASSWORD`, so the app needs no config file.
- **Multi-stage image:** build tools stay in the build stage; the runtime image only
  contains `libpqxx` and the binary (~123 MB) and runs as a non-root user.
- **Graceful stop:** `docker stop --time 20` sends SIGTERM so PostgreSQL can shut down cleanly.

## Problems and solutions

- *`start.sh` recreated the application container on every run.* Each build got a new
  image ID because BuildKit's provenance attestation contains a timestamp.
  Fixed with `docker build --provenance=false` → cached builds keep the same ID.
- *shellcheck could not follow `source common.sh` when run from another directory.*
  Fixed with a script-relative `# shellcheck source=common.sh` directive and `.shellcheckrc`.
- *WSL stopped responding once.* Restarted WSL (`wsl --shutdown`) and Docker Desktop.

## Tests run

- `./scripts/start.sh` twice → second run changes nothing
- data survives `stop.sh` / container removal (named volume)
- `stop.sh` and `status.sh` with nothing running → no errors
- `DB_READY_TIMEOUT=0` → clear error and the last database log lines
- `shellcheck scripts/*.sh` → clean

## Next week

libpqxx database layer with transactions, `add/list/update/delete` commands and the
`./sis` wrapper, validation and logging, 10+ GoogleTest tests, GitHub Actions CI,
`reset.sh` / `push.sh`, README / INSTALL / MANUAL, release `v1.0`.
