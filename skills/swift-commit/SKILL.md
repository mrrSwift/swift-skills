---
name: swift-commit
description: "After any code change, run the project's full test and lint suite; only if everything passes, write a commit message and commit. Load after every edit to code, config, or tests."
allowed-tools: Bash, Read, Glob, Grep
---
# verify-commit

> Anti Slop: Rules for AI Coding Agents. Verify & Commit skill

> Part of the antislop system. Read together with `antislop.md` (the core) when it is loaded. This skill is the closing step of an edit: detect the project, run every check it defines, and commit only when the tree is green. It never commits a failing tree, never creates an empty commit, and never writes a generic message.

## How to use this skill

- Load this skill after every edit to code, config, or tests. It is the last step of the edit, not an optional extra.
- The core `antislop.md` remains the style gate for the code you edited. This skill is the delivery-mechanics gate: does the change pass the project's own checks, and is the commit honest?
- Every entry has the same shape: **Tell** (what to detect), **Why** (why it matters), **Fix** (what to run or write).

## Step 1: Confirm there is something to commit

- **Tell:** `git status --porcelain` returns nothing.
- **Why:** an empty diff has nothing to commit. An empty commit pollutes history and lies about a change.
- **Fix:** stop and report "no changes to commit". Do not create an empty commit.

- **Tell:** the working tree has changes, but some are unrelated to the edit in hand.
- **Why:** committing unrelated work mixes two changes into one history entry and blames the wrong commit later.
- **Fix:** stage only the files the edit touched. Use `git add <paths>` for the specific files unless the user asked to stage the whole tree.

## Step 2: Detect the project and its checks

Read the manifest, then pick commands. Prefer the project's own scripts over the table below.

| Manifest | Test | Lint / typecheck |
|----------|------|------------------|
| `package.json` | `npm test` (or the `test` script) | `npm run lint`, `npm run typecheck` if present |
| `pyproject.toml` / `setup.py` | `pytest` | `ruff check .`, `mypy .` if configured |
| `Cargo.toml` | `cargo test` | `cargo clippy -- -D warnings`, `cargo fmt --check` |
| `go.mod` | `go test ./...` | `go vet ./...`, `gofmt -l .` |
| `pom.xml` | `mvn test` | `mvn -q checkstyle:check` if configured |
| `build.gradle` | `./gradlew test` | `./gradlew check` |

- **Tell:** the manifest's `scripts` block or tool config lists commands the table does not show.
- **Why:** the project defines its own gates; a guessed command misses them.
- **Fix:** read the scripts block and run the project's own commands before falling back to the table.

- **Tell:** the project has no test command at all.
- **Why:** "no tests" is not "tests pass". Claiming a pass with nothing run is dishonest (R-36).
- **Fix:** run at least a build or typecheck if one exists and say "no test suite configured; verified via <build/typecheck>". If nothing runs, stop and ask the user before committing.

## Step 3: Run the full suite

Run test, then lint, then typecheck, from the project root.

- **Tell:** a command exits non-zero, or prints failures, errors, or warnings the project treats as failures.
- **Why:** a red tree must never be committed. A failing commit breaks everyone downstream.
- **Fix:** stop. Report the exact command, the failing output, and the file or test that failed. Do not commit. Do not "fix" the test to make it pass unless the user asked; a failing test is a signal, not an obstacle.

- **Tell:** a command hangs or waits for input.
- **Why:** a blocking command never returns a verdict.
- **Fix:** run non-interactively (`--ci`, `--no-watch`, `CI=true`) and add a timeout. If it still blocks, report and stop.

- **Tell:** the suite is slow and the change is small.
- **Why:** the user asked for the full check after every change; a small change does not exempt the tree.
- **Fix:** run the full suite anyway. If it is genuinely impractical, run the touched-path tests first, then the full suite before the commit, and say which you ran.

## Step 4: Gate before commit

All answers must be **yes**:

- [ ] `git status --porcelain` showed a real change, and only the intended files are staged?
- [ ] The test command exited 0?
- [ ] The lint and typecheck commands (if present) exited 0?
- [ ] No failing, skipped-because-broken, or disabled test was introduced?
- [ ] The staged diff contains no secrets, keys, tokens, or credentials?
- [ ] The staged diff contains no debug leftovers (`console.log`, `print(`, `debugger`, bare `TODO` with no task)?
- [ ] The build (if the project has one) succeeded?

If any answer is **no**, do not commit. Report the failure and stop.

## Step 5: Write the commit message

- **Tell:** the message is generic ("fix", "update", "changes", "wip").
- **Why:** a commit message is the only history the next reader has. A generic message is a missing message.
- **Fix:** one line that names what changed and why, in the project's own voice.

Detect the repo's convention first (`git log --oneline -5`):

- **Tell:** recent commits use Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`).
- **Fix:** match it. `feat(scope): <what and why>` in the imperative mood, under 72 characters.
- **Tell:** recent commits are plain sentences (`Fix login redirect loop`).
- **Fix:** match it. One sentence in the imperative mood, under 72 characters.
- **Tell:** the change has more than one distinct part.
- **Why:** a wall of text in the subject hides the main change.
- **Fix:** keep the subject to the main change, add a body (blank line, then bullets) only when the body carries a fact the subject cannot.

**Message rules (match the core):**

- No em dash (`—`). Use comma, period, colon, or parentheses. (R-02)
- Imperative mood: "Add retry to webhook handler", not "Added" or "Adds".
- Subject under 72 characters.
- Body only when it adds a fact. A one-line change gets a one-line message.
- No generic filler ("update code", "fix bug", "changes").

## Step 6: Commit

- **Tell:** `git commit` succeeds but the working tree still has unstaged changes from the same edit.
- **Why:** a partial commit leaves the tree in a state the tests were not run against.
- **Fix:** stage the remaining intended files and amend, or report the leftover files.

- **Tell:** the commit hook rejects the commit.
- **Why:** a hook is a project gate, same as the test suite.
- **Fix:** read the hook's output, fix the cause, re-run the suite, and retry. Do not bypass with `--no-verify` unless the user explicitly asked.

## Report

After the commit:
