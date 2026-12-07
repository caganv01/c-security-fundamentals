# C Security Fundamentals

A personal, ongoing learning repository for C programming, systems programming and security fundamentals.

The goal is to understand how software, memory, operating systems, network protocols and executable files work at a low level, through small exercises and documented experiments. This is a learning archive, not a production-ready security toolkit.

## Learning modules

| Module | Current content | Status |
| --- | --- | --- |
| [01 — C Fundamentals](01-c-fundamentals/) | Console input, variables, conditions, random values | In progress |
| [05 — Network Programming](05-network-programming/) | HTTP status codes and simulated port checks | Introductory exercises |
| [06 — Binary Analysis](06-binary-analysis/) | PE-related data structures, DOS header and PE offset | In progress |

See [ROADMAP.md](ROADMAP.md) for planned modules. New modules will be added as they are studied rather than published as empty directories.

## Repository conventions

- Each module has a README describing its scope, exercises and limitations.
- Add `notes.md` for technical learning notes, `examples/` for demonstrations, `exercises/` for practice and `labs/` for documented experiments as needed.
- Repository navigation is in English; detailed learning notes may be in Turkish. Existing exercise text is preserved.
- Source files are versioned; locally compiled binaries are excluded.
- Record what was implemented, observed and verified. Planned work is not presented as completed.

## Building an exercise

Install a C compiler such as GCC or Clang. Each current exercise is a standalone program. For example, from the repository root:

```sh
gcc -std=c11 -Wall -Wextra 01-c-fundamentals/exercises/ip-data.c -o ip-data.exe
```

Run the resulting executable with `./ip-data.exe` (or `.\ip-data.exe` in PowerShell). On Unix-like systems the output may instead be named `ip-data`.

These are early learning exercises; not all have been tested or validated. See the module READMEs for known limitations. Only use security experiments on systems and files you own or are authorized to examine.

## Status

Actively maintained as a personal learning archive when new topics are studied. No production security guarantees are provided.
