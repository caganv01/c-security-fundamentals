# 05 — Network Programming

Introductory C exercises using networking terminology. The current programs do not communicate over a network.

## Exercises

| Exercise | Purpose |
| --- | --- |
| [http-status-analyz.c](exercises/http-status-analyz.c) | Classify manually entered HTTP status codes with a switch statement. |
| [port-status.c](exercises/port-status.c) | Simulate open/closed port states using random values. |
| [port-tarama-simule.c](exercises/port-tarama-simule.c) | Print port numbers 20 through 30 with a loop. |

## Current limitations and review tasks

- No socket communication, real port scanning, or HTTP parsing is implemented.
- `port-status.c` seeds the random generator inside the loop. Review seed placement and repeated iterations.
- Console input conversions are unchecked; review invalid input and loop termination.
- Translate original identifiers, comments, and messages into English during review.

Original source is preserved for a later learning session. Use the root [build instructions](../README.md#build-an-exercise) and record observations in `notes.md` using the [Turkish note template](../LEARNING-NOTE-TEMPLATE.md).

Next: TCP/UDP, sockets, byte order, and a local client/server experiment.
