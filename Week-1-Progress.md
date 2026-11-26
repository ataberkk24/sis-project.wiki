# Week 1 Progress (25/11 – 01/12)

**Milestone:** Week 1 - Setup & Planning

## Completed

- Development environment on Ubuntu (WSL2): g++ 15, CMake, libpqxx 7.10,
  GoogleTest, shellcheck, Docker Desktop with WSL integration
- Public GitHub repository with `main` and `develop`; `develop` is the default branch
- Ruleset that blocks direct pushes, force pushes and deletion on `main` and `develop`
- Labels, three weekly milestones and 17 planning issues
- Projects board with Todo / In Progress / Done columns
- Initial `README.md`, MIT `LICENSE`, `.gitignore`
- Pull request template with a self-review checklist, issue templates
- CMake build skeleton and CLI entry point (`sis-app --help`, `--version`) – PR #19
- `scripts/start.sh`, `scripts/stop.sh` skeletons (`set -euo pipefail`, traps) and
  a Dockerfile skeleton – PR #20
- Docker Hub account `ataberk24`

## Pull requests

| PR | Title | Issue |
|---|---|---|
| #18 | Repository structure and PR template | #1 |
| #19 | CMake skeleton and CLI entry point | #2 |
| #20 | start.sh, stop.sh and Dockerfile skeletons | #3 |

## Decisions

- **C++17** (spec requires C++11 or higher) with `-Wall -Wextra -Wpedantic`.
- **libpqxx through pkg-config** so the same CMake file works on Ubuntu, in Docker and in CI.
- **Ubuntu 24.04** as the Docker base image (same family as the CI runner).
- `postgres:latest` is PostgreSQL 18; its volume must be mounted at
  `/var/lib/postgresql` (not `/var/lib/postgresql/data`).

## Problems and solutions

- *GitHub CLI device login button stayed disabled* → used a classic personal access
  token with `repo`, `workflow`, `project`, `read:org`, `gist` scopes.
- *Docker command missing inside Ubuntu* → enabled WSL integration in Docker Desktop.

## Next week

PostgreSQL container, network and volume handling, `pg_isready` wait,
multi-stage Dockerfile, `stop.sh`/`status.sh`, `.env.example`, first Docker Hub image.
