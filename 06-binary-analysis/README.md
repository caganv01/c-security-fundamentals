# 06 — Binary Analysis

Early exercises on binary file reading, fixed-width integers, and Windows Portable Executable (PE) concepts.

## Exercises

| Exercise | Purpose |
| --- | --- |
| [pe_analyzer.c](exercises/pe_analyzer.c) | Read 64 DOS-header bytes, check the MZ signature, and decode the little-endian PE header offset. |
| [pe-info.c](exercises/pe-info.c) | Store manually entered PE-like fields in a C struct. |

## Known limitations and review tasks

- `pe_analyzer.c` checks `argv < 2` instead of `argc < 2`. Correct this before running the analyzer; the existing check does not protect access to `argv[1]`.
- An MZ signature alone does not establish that a file is a valid PE executable.
- The analyzer does not validate the decoded offset against the file size, check the PE signature at that offset, or parse the full PE header.
- `pe-info.c` reads console input rather than executable metadata. Its input conversions are unchecked.
- `pe-info.c` prints its `uint32_t entryPoint` with `PRIu16`; review and use the matching `PRIu32` format.
- Translate original identifiers, comments, and messages into English during review.

Original source is preserved for a later learning session. Use the root [build instructions](../README.md#build-an-exercise). For the analyzer review, test missing arguments, a missing file, a short file, and both MZ and non-MZ inputs. Later, test out-of-range offsets and PE signatures when those checks are implemented.

Record actual commands, outputs, and explanations in `notes.md` using the [Turkish note template](../LEARNING-NOTE-TEMPLATE.md).

Next: pointers, file offsets, size checks, PE signatures, COFF headers, and section tables. ELF analysis remains a future topic.
