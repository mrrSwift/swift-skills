---
name: swift-test
description: Generates unit tests for a given source file or module, matching the repository's existing test framework and style. Use when the user says "write tests for X", "generate tests", "add test coverage", "تست بنویس", "برای این فایل تست بساز".
---

# Test Generator (Swift)

Given a source file, produce tests that **match the repo's existing test style** — not generic boilerplate.

## When to invoke
- "write tests for `src/foo.ts`", "add tests for this module"
- After adding a new function/class
- "تست بنویس برای ...", "برای این ماژول تست بساز"

## Discovery (mandatory)

Before writing a single line, detect the repo's test conventions:

1. **Framework** — look for one of:
   - JS/TS: `jest.config.*`, `vitest.config.*`, `*.test.ts`, `*.spec.ts`, `__tests__/`
   - Python: `pytest.ini`, `conftest.py`, `tests/`, `test_*.py`
   - Go: `*_test.go`
   - Rust: `#[cfg(test)]`, `tests/`
   - Swift: `XCTest`, `Swift Testing` (`import Testing`), `*Tests.swift`
   - Ruby: `spec/`, `test/`, `RSpec`, `Minitest`
2. **Location** — co-located (`foo.test.ts` next to `foo.ts`) or mirrored (`tests/foo.test.ts`)? Follow the repo.
3. **Style samples** — read **2–3 existing test files** and mirror them: import style, naming (`describe`/`it`, `test_` prefix, `func testX`), assertion style, fixture pattern.
4. **Helpers available** — `test-utils.ts`, `factories/`, `fixtures/`, `mocks/`, `conftest.py` fixtures, `MockedProvider`, etc.
5. **Mocking library** — `jest.mock`, `vi.mock`, `sinon`, `unittest.mock`, `gomock`, `mockall`, `Mockolo`.
6. **Run command** — from `package.json` / `Makefile` / CI.

If framework can't be determined, **ask the user** before generating.

## Workflow

1. **Read the target file** completely. List its public surface:
   - exported functions
   - exported classes + public methods
   - exported constants/types that carry behavior
2. **Identify test cases per export:**

   | Category | Examples |
   |----------|----------|
   | Happy path | valid input → expected output |
   | Edge cases | empty input, zero, max value, unicode, whitespace |
   | Error paths | invalid input throws / returns error |
   | Boundary | off-by-one, size limits |
   | Async | resolve, reject, timeout, cancellation |
   | State | mutation, idempotency, ordering |

3. **Generate one `describe`/suite per export**, one `it`/`test` per case. Test **behavior**, not implementation. Do not test private internals.

4. **Name tests as sentences** matching repo style, e.g. `it('returns 400 when email is missing')` or `func testParseEmail_invalidFormat_throws()`.

5. **Use existing factories/fixtures** — don't inline giant objects if `makeUser()` exists.

6. **Run the tests** (`<test command> <new-file>`) and fix until green. If failures reveal a **real bug in source** (not the test), stop and report — don't silently change source.

## Style rules

- **Mirror, don't impose.** If the repo uses `describe`/`it`, don't switch to `test()`. If it uses `assert_eq!`, don't write `expect`.
- **No over-mocking.** Mock only external boundaries (network, DB, clock, filesystem). Never mock the unit under test.
- **One logical assertion per test** where possible.
- **Arrange / Act / Assert** — visually separate with blank lines.
- **Deterministic.** No `Date.now()`, no real network, no random without seed. Use fake timers / injected clock.
- **Fast.** If a test needs DB, use the repo's existing test DB fixture.
- **Snapshots** — only if the repo already uses them. Don't introduce snapshot tests unprompted.

## Output

- New test file(s) at the repo's conventional location.
- If the source file had no tests at all, **also** add a minimal smoke test for every export.
- Print a one-line summary: `Generated N tests for <file> (M passing, K skipped, J TODO)`.

## Finish

Report:
1. Path of the new test file(s)
2. Number of tests generated
3. Run result (`PASS` / `FAIL` + first failure)
4. Any **untestable** code you noticed (e.g. hardcoded `new Date()`), with a 1-line suggestion