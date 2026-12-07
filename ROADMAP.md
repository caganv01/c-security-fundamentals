# Learning Roadmap

This roadmap records study goals, not claims of mastery. Check an item only after the concept has been explained, practiced and verified.

| Module | Study topics | Status |
| --- | --- | --- |
| 01 — C Fundamentals | Types, control flow, functions, arrays, input validation | In progress |
| 02 — Pointers and Memory | Addresses, pointers, stack, heap, allocation, lifetime | Planned |
| 03 — Data Structures | Structs, unions, linked lists, ownership | Planned |
| 04 — File Operations | Text and binary I/O, offsets, magic bytes, error handling | Planned |
| 05 — Network Programming | TCP/UDP, sockets, HTTP, byte order | Introductory exercises only |
| 06 — Binary Analysis | PE/ELF, headers, sections, bounds checking | In progress |
| 07 — System Programming | Processes, threads, system calls, permissions | Planned |
| 08 — Memory Security | Bounds, memory corruption, mitigations, safe local labs | Planned |
| 09 — Cryptography | Hashes, encryption, signatures, trusted libraries | Planned |
| 10 — Mini Projects | Small documented tools integrating studied concepts | Planned |

## Study workflow

1. Explain the concept and its underlying mechanism in your own words.
2. Write or review a minimal example.
3. Compile with warnings enabled and test normal and invalid inputs.
4. Document the result, limitations, references and remaining questions.
5. Revisit the exercise without relying on generated answers.

For each topic, use the following note structure where appropriate:

- Core concept
- Technical mechanism
- Practice
- Critical points
- Interview questions
- Self-test

## Next steps

- [ ] Review input validation and compiler warnings in the introductory exercises.
- [ ] Study pointers and memory lifetime.
- [ ] Correct the PE analyzer argument check (`argc` instead of `argv`) and test it with valid and invalid local files.
- [ ] Implement and test a small local TCP client after studying sockets.
