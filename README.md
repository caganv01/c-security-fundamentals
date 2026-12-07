# C Security Fundamentals

A continuous learning repository for C programming, systems programming, binary analysis, and cybersecurity fundamentals.

This archive grows through exercises, technical notes, and small experiments. Its purpose is to build an understanding of memory, operating systems, networking, and executable formats, and to make that learning process visible over time.

**Status:** In progress. Existing exercises are early learning work; their presence does not imply mastery or production readiness.

## Current modules

| Module | Existing work | Status |
| --- | --- | --- |
| [01 — C Fundamentals](01-c-fundamentals/) | Console input, variables, conditions, loops, random values | In progress |
| [05 — Network Programming](05-network-programming/) | HTTP status classification and simulated port checks | Introductory exercises; no socket communication yet |
| [06 — Binary Analysis](06-binary-analysis/) | PE-like structures, DOS header reading, PE header offset | In progress; known issues documented |

The numbering follows the full [learning roadmap](ROADMAP.md). New modules are created when study begins, so gaps in the current numbering are intentional.

## How this archive grows

When a C or systems concept is unclear during a larger project, study it here: explain it, write a small example, solve an exercise, and record the result. AI can help explain or review work; generated code alone is not evidence that a topic has been learned.

Each module uses this structure as content becomes available:

| Path | Purpose |
| --- | --- |
| `README.md` | Scope, exercise index, current limitations, next steps |
| `notes.md` | Technical learning notes in Turkish |
| `examples/` | Small demonstrations of a concept |
| `exercises/` | Practice problems and personal solutions |
| `labs/` | Documented security or systems experiments |

Use the Turkish [learning note template](LEARNING-NOTE-TEMPLATE.md) when writing notes. Create only the files and directories needed for actual work; do not add empty placeholders or invented progress.

## Language and source conventions

- READMEs, roadmap, and repository navigation: English.
- Technical learning notes: Turkish.
- New code, identifiers, comments, and console messages: English.
- Existing source files are preserved as learning history, including their original language and known mistakes. Translate and improve them during a documented review.
- Commit source code and relevant documentation; keep generated binaries and build directories local.
- Record what was implemented and verified, along with unresolved questions. Mark a roadmap item complete only after explaining and testing it.

## Build an exercise

Each current exercise is a standalone C program. With GCC installed, run these commands from the repository root.

PowerShell:

```powershell
New-Item -ItemType Directory -Force build | Out-Null
gcc -std=c11 -Wall -Wextra -Wpedantic 01-c-fundamentals/exercises/ip-data.c -o build/ip-data.exe
.\build\ip-data.exe
```

POSIX shell:

```sh
mkdir -p build
gcc -std=c11 -Wall -Wextra -Wpedantic 01-c-fundamentals/exercises/ip-data.c -o build/ip-data
./build/ip-data
```

Review the module README before compiling another exercise. Known source issues remain to be studied and corrected; there is no claim that all exercises build cleanly or pass runtime checks.

## License

A license has not been selected yet. No open-source license is granted by this repository at present.
