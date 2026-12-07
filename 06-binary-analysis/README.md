# 06 — Binary Analysis

Early exercises on binary file reading, fixed-width integers and Windows Portable Executable (PE) concepts.

| Exercise | Purpose |
| --- | --- |
| [pe_analyzer.c](exercises/pe_analyzer.c) | Read a DOS header, check the MZ signature and decode the little-endian PE header offset. |
| [pe-info.c](exercises/pe-info.c) | Store manually entered PE-like fields in a C struct. |

## Known limitations

- `pe_analyzer.c` contains an incorrect argument check (`argv < 2` instead of `argc < 2`). Correct this before compiling or running it.
- The analyzer does not verify the PE signature at the decoded offset or parse the full PE header.
- `pe-info.c` uses console input rather than reading executable metadata.
- These examples are not validated parsers; use only local, authorized files for future tests.

Next: safe offset and size checks, PE signatures, COFF headers and section tables.
