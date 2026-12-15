# Release v1.0 (15/12/2026)

| | |
|---|---|
| Version | 1.0.0 (`./sis --version` → `sis 1.0.0`) |
| Git tag | [`v1.0`](https://github.com/ataberkk24/sis-project/releases/tag/v1.0) on `main` |
| Release PR | #34 (`develop` → `main`, merge commit) |
| Docker image | [`ataberk24/sis-project-app:v1.0`](https://hub.docker.com/r/ataberk24/sis-project-app/tags) and `:latest` (digest `sha256:7dc9d3278cb7…`) |
| CI | green on `develop` and on the release branch |

## Release steps

1. `chore(release)` PR #33: version 1.0.0, `CHANGELOG.md`, README Docker Hub table
2. Release PR #34: `develop` → `main` with a merge commit (keeps the full history)
3. Annotated tag `v1.0` on `main` and GitHub release with notes
4. `./scripts/push.sh v1.0` from the `v1.0` tag: build → smoke test (`sis 1.0.0`) → push `v1.0` and `latest`
5. Check: image removed locally, pulled again from Docker Hub and run → `sis 1.0.0`

## Project in numbers

| | Required | Reached |
|---|---|---|
| Commits | 20+ | 47 on `main` |
| Issues | 8+ | 17 |
| Pull requests | 6+ | 17 |
| PR reviews | 5+ | 18 |
| Wiki edits | 10+ | 11 |
| Tests | 8–10+ | 52 |

## How to run the release

```bash
git clone --branch v1.0 https://github.com/ataberkk24/sis-project.git && cd sis-project
cp .env.example .env
./scripts/start.sh
./sis list
```
