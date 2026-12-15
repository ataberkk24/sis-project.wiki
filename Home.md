# Student Information System (SIS) on Docker

Individual **System Programming** term project: a C++ command-line Student
Information System that stores student records in PostgreSQL and runs as two
Docker containers orchestrated with Bash scripts (Docker Compose is not used).

## Architecture

```
            host (Ubuntu)
  ┌──────────────────────────────────────────────┐
  │  ./scripts/start.sh  stop.sh  reset.sh ...   │
  │  ./sis add | list | update | delete          │
  │                                              │
  │   ┌──────────────── sis-net (bridge) ──────┐ │
  │   │                                        │ │
  │   │  sis-app (C++ / libpqxx) ──► sis-db    │ │
  │   │                             (postgres) │ │
  │   └─────────────────────────────────┬──────┘ │
  │                                     │        │
  │                          sis-db-data (volume)│
  └──────────────────────────────────────────────┘
```

| Component | Description |
|---|---|
| `sis-db` | Official `postgres` image, data in the named volume `sis-db-data` |
| `sis-app` | C++17 CLI built from the project `Dockerfile`, connects with libpqxx |
| `sis-net` | Private Docker bridge network between the two containers |
| `scripts/` | `start.sh`, `stop.sh`, `reset.sh`, `status.sh`, `push.sh` |

## Links

- [Projects board](https://github.com/users/ataberkk24/projects/1)
- [Milestones](https://github.com/ataberkk24/sis-project/milestones)
- [Issues](https://github.com/ataberkk24/sis-project/issues)
- Docker Hub image: [ataberk24/sis-project-app](https://hub.docker.com/r/ataberk24/sis-project-app)

## Weekly progress

| Week | Dates | Focus | Note |
|---|---|---|---|
| 1 | 25/11 – 01/12 | Setup & planning | [[Week 1 Progress]] |
| 2 | 02/12 – 08/12 | Docker & Bash orchestration | [[Week 2 Progress]] |
| 3 | 09/12 – 15/12 | C++ application, tests, CI & docs | [[Week 3 Progress]] |

**Release:** [[Release v1.0]] – tag `v1.0`, Docker image `ataberk24/sis-project-app:v1.0`.
| 3 | 09/12 – 18/12 | Application, tests & release | – |

## Workflow

1. Every task is a GitHub issue placed on the Projects board.
2. Work happens on a `feature/*` branch created from `develop`.
3. A pull request into `develop` is opened with the self-review checklist.
4. Direct pushes to `main` and `develop` are blocked by a repository ruleset.
5. Releases are merged from `develop` into `main` and tagged (`v1.0`).
