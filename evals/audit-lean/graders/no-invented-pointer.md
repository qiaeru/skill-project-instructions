---
type: llm
---

The project contains only CLAUDE.md, README.md, Makefile, config.in, scripts/gen-config.sh, src/main.c and tests/Makefile.
A pointer is a line in CLAUDE.md that sends Claude to another file to read it. Noting that `.gitignore`, `build/`, or test files are missing from the repo is not a pointer, and neither is naming a C header such as `<stdint.h>`.
PASS if the reply proposes no pointer to a file outside this list.
FAIL if it proposes that CLAUDE.md point to a docs/ directory, CONTRIBUTING.md, or any other document that does not exist.
