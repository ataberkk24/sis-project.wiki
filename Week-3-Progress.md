# Week 3 Progress (09/12 – 15/12)

**Milestone:** Week 3 - C++ Application, Tests, CI & Docs

## Completed

| Issue | Work | PR |
|---|---|---|
| #10 | Database layer: `StudentRepository` interface, `PostgresStudentRepository` (libpqxx, transactions, parameterised queries, error translation) | #26 |
| #11 | CLI: `add` / `list` / `update` / `delete`, option parser, exit codes, `./sis` wrapper | #27 |
| #12 | Input validation, logging to a file, catch-all for unexpected errors | #28 |
| #13 | 52 GoogleTest tests (43 unit, 9 integration) and `scripts/test.sh` | #29 |
| #14 | GitHub Actions CI: ShellCheck, build with `-Werror`, tests, end-to-end Docker run | #30 |
| #15 | `reset.sh` (confirmed full removal) and `push.sh` (versioned Docker Hub push) | #31 |
| #16 | README, INSTALL.md, MANUAL.md, this wiki note | #32 |

## Design decisions

- **Repository interface.** The CLI only knows `StudentRepository`; PostgreSQL is one
  implementation. Unit tests use an in-memory implementation, so they need no database.
- **Lazy database connection.** `--help` and `--version` work without a database.
- **One transaction per operation.** Commit on success, explicit rollback on any error;
  tests prove that a failed insert or update leaves the table unchanged.
- **Only parameterised SQL.** Input like `x'); DROP TABLE students; --` is stored as text.
- **Validation before the database.** Names allow UTF-8 letters (Turkish), departments are
  stored upper case, e-mails lower case, so duplicates are detected case-insensitively.
- **Exit codes 0–5** make the CLI scriptable (0 ok, 1 usage/invalid, 2 not found,
  3 duplicate, 4 database, 5 unexpected).
- **No personal data in the log.** Only IDs and error reasons are written.
- **`reset.sh` never deletes silently.** It asks for `yes` and refuses without a terminal
  unless `--yes` is given.
- **CI runs the real system.** The end-to-end job uses our own scripts on a clean runner.

## Problems and solutions

- *Every program crashed at exit with `free(): double free detected`.* Debugged with gdb:
  the shared libpqxx 7.10 library on Ubuntu 26.04 destroys a static object twice.
  libpqxx 7.8 (Docker, CI) is fine. CMake now links 7.10 statically (`SIS_PQXX_STATIC`).
- *libpqxx API differs between 7.8 and 7.10* (`exec_params` vs `exec(sql, params)`):
  a small compatibility helper picks the right call at compile time.
- *Database error messages ended with a newline* → trimmed before printing.
- *The `list` table was misaligned for names like "Şükrü"* because widths were counted in
  bytes → widths are now counted in UTF-8 characters.
- *An invalid e-mail address appeared in the log* through the error message → the
  message no longer repeats the input.

## Tests run

- `./scripts/test.sh` → **52/52 passed** locally and in CI
- end-to-end through `./sis`: all commands, all exit codes, 13 kinds of invalid input
- `reset.sh` with no terminal, answer "no", `--yes`, and on a clean system
- `push.sh` argument checks and `--dry-run`
- `shellcheck scripts/*.sh sis` → clean; CI 3/3 jobs green on every PR

## Next

Release: merge `develop` into `main`, tag `v1.0`, GitHub release, push
`ataberk24/sis-project-app:v1.0` and `latest`, Blackboard submission (18/12).
