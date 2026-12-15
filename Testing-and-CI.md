# Testing and CI

## Test suites (GoogleTest + CTest)

| Suite | Tests | Needs database | What it checks |
|---|---|---|---|
| `ValidatorTest` | 22 | no | names (incl. Turkish letters), length in characters, department and e-mail rules, normalisation |
| `OptionParserTest` | 7 | no | `--key value`, `--key=value`, unknown / repeated / missing options |
| `CliTest` | 11 | no | every command against an in-memory repository, all exit codes |
| `LoggerTest` | 3 | no | line format, append mode, disabled logger |
| `PostgresRepositoryTest` + `PostgresConnectionTest` | 8 + 1 | yes | CRUD, duplicates, rollback, partial update, SQL injection, unreachable server |

Integration tests create their own schema `sis_test` for every test, so real data is
never touched. Without `PGHOST` they are skipped.

## Running

```bash
./scripts/test.sh               # all tests, temporary PostgreSQL on 127.0.0.1:55432
./scripts/test.sh --unit-only   # unit tests only
```

## CI pipeline (`.github/workflows/ci.yml`)

```
push / pull request
   ├── ShellCheck ──────────────┐
   └── Build and test ──────────┤   (PostgreSQL service container, -Werror, 52 tests)
                                └── Docker end-to-end
                                      start.sh → status.sh → CRUD via ./sis
                                      → start.sh again (idempotent)
                                      → stop/start keeps data → push.sh --dry-run
                                      → reset.sh --yes
```

Runs on pushes to `main`, `develop`, `feature/**` and on pull requests. The badge in the
README shows the state of `develop`.
