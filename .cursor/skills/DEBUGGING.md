---
name: debugging
description: Debug engine262 implementation.
---

## Debug an unit test from the test262 test suite

Modify the "Test262" debug configuration in `.vscode/launch.json`, change the
`"args"` test arguments to point to the target unit test to debug.

Then place you breakpoints in the corresponding TypeScript source file.

Make sure you build the engine with `npm run build:engine` before you launch the
debug session.

Then launch the "Test262" debug configuration in Cursor or VSCode IDE.
