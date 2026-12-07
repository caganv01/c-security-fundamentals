# Learning Roadmap

This roadmap records study goals, not claims of mastery. Existing exercises show where work has started. Create a module directory only when there is real content to add.

## Modules

| Directory | Study topics | Current status |
| --- | --- | --- |
| [01-c-fundamentals](01-c-fundamentals/) | Types, variables, control flow, functions, arrays, input validation | In progress |
| `02-pointers-and-memory` | Addresses, pointers, stack, heap, malloc/free, lifetime | Planned |
| `03-data-structures` | Structs, unions, linked lists, ownership | Planned |
| `04-file-operations` | Text and binary I/O, file offsets, magic bytes, error handling | Planned |
| [05-network-programming](05-network-programming/) | Sockets, TCP, UDP, HTTP, byte order | Introductory simulations only |
| [06-binary-analysis](06-binary-analysis/) | PE and ELF formats, headers, sections, bounds checking | Early PE exercises |
| `07-system-programming` | Processes, threads, system calls, operating system internals | Planned |
| `08-memory-security` | Buffer bounds, memory corruption, mitigations, local labs | Planned |
| `09-cryptography` | Hashes, encryption, signatures, established libraries | Planned |
| `10-mini-projects` | Small security tools applying studied concepts | Planned |

## Study workflow

1. Identify the concept that needs explanation.
2. Explain its mechanism in your own words using Turkish notes.
3. Write or review a minimal example with English code and comments.
4. Solve a related exercise and compile with warnings enabled.
5. Test normal inputs, boundary cases, and invalid inputs as appropriate.
6. Record observations, limitations, references, and remaining questions.
7. Revisit the exercise independently before marking the topic complete.

Use [LEARNING-NOTE-TEMPLATE.md](LEARNING-NOTE-TEMPLATE.md) as a starting point for a module's `notes.md`. Add `examples/`, `exercises/`, and `labs/` only when they contain work.

## Immediate review

- [ ] Review the current C exercises: explain each variable, branch, and loop.
- [ ] Check input conversion results and document invalid-input behavior.
- [ ] Translate existing identifiers, comments, and console messages into English while reviewing the code.
- [ ] Review the random seed placement in `port-status.c`.
- [ ] Correct the argument check in `pe_analyzer.c` (`argc` instead of `argv`) and test missing arguments, missing files, short files, and MZ/non-MZ inputs.
- [ ] Review the `entryPoint` output format in `pe-info.c` against its `uint32_t` type.
- [ ] Save actual compiler commands, results, and explanations in the relevant learning notes.

## Following milestones

- [ ] Study pointers and memory lifetime before extending the binary parser.
- [ ] Practice binary file offsets and size validation before reading further PE fields.
- [ ] Validate the PE signature and header bounds before adding section parsing.
- [ ] Study sockets, then implement and test a local TCP client/server exercise.
- [ ] Build a small documented tool using concepts already studied.

No milestone is marked complete solely because generated code or documentation exists.
