---
name: testing
description: Plan, create, and run unit tests to verify engine262 implementation correctness.
---

## Available Test Suites

`npm test` or `npm run test` would invoke a series of comprehensive test suites:
  - `npm run test:test262` - Invoke https://github.com/tc39/test262, the Official ECMAScript Conformance Test Suite on engine262. Most comprehensive but slow. Test the whole suite for checkpoint or regression tests.
  - `npm run test:owned` - A small set of a few ECMA262 Host-specific tests cases like debugger statement, error stack trace messages etc.
  - `npm run test:json` - Invoke https://github.com/nst/JSONTestSuite, a comprehensive test suite for RFC 8259 compliant JSON parsers, on `JSON.parse()` implementation in engine262. Use it to verify changes made in the JSON parser.

## How to decide what tests to run

For changes made to the implementation in scope of ECMA262 spec of the JavaScript core language engine, then try to find related unit tests from the [test262](./test/test262/test262) folder, which is a Git submodule checkout of the https://github.com/tc39/test262 test suite repository. Read [testing-plan-guide.md](./test/test262/test262/docs/testing-plan-guide.md) on how to create a test plan for the changes. Guidance for running Test262 and explanations of how a test file must be interpreted by a test runner is in [INTERPRETING](test/test262/test262/INTERPRETING.md). Add new unit tests directly to the submodule folder.

## How to run individual tests

After making changes to the engine, before running any tests, make sure to build the engine using `npm run build:engine`.

Individual tests from the test262 test suite can be run by passing the test pattern to the `npm run test:test262` command.

To run the tests in non-interactive shell, execute `npx cross-env CI=1 npm run test:test262 -- [TEST-PATTERN] ...`.

Here's the full usage of the `npm run test:test262` command:

```
>npm run test:test262 -- -h

Usage: node test\test262\test262.mts [TEST-PATTERN] ...
Run test262 tests against engine262.

[TEST-PATTERN] supports glob syntax, and is interpreted relative to
the test262 "test" subdirectory or (if that fails for any pattern)
relative to the working directory. If no patterns are specified,
all tests are run.

Environment variables:
  TEST262 (unset)
    The test262 directory, which contains the "test" subdirectory.
    If empty, it defaults to the "test262" sibling of this file.
  NUM_WORKERS (unset)
    The count of child processes that should be created to run tests.
    If empty, it defaults to 32.

Options:
  --features / -f [feature]
    Only run tests that has the specified feature.
  --engine-features / -e [feature]
    Enable specified engine features during test execution.
  --update-slow [seconds]
    Append tests that take longer than the given time to the slow list file.
  --update-failed / -u
    Append failed tests to the failed list.
    If test in this list passes, it will be an error.
  --run-slow
    Run slow tests that are listed in the slow list file.
  --failed-only / -f
    Run only the tests that failed in the previous run.
    Listed in last-failed-list.
  --strict-only / --fast / --q
    Only run strict mode tests.
  --verbose / -v
    Print why tests are skipped or failed.
  --vv / -V
    Print why tests are skipped or failed, and also print passed tests.

Files:
  features
    Specifies handling of test262 features, notably which ones to skip.
  skip
    Includes patterns of test files to skip.
  slow
    Includes patterns of test files to skip in the absence of --run-slow-tests.
  failed
    Includes patterns of test files that are expected to fail.
  last-failed-list (Local file)
    The list of test files that failed in the last run.
  last-failed.log (Local file)
    The detailed log of test files that failed in the last run.
```

