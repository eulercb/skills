---
name: effective-go-review
description: >
  Review Go code and PRs against Effective Go standards for idiomatic patterns, clean code, and best practices.
  Trigger when reviewing Go code, Go PRs, or when the user asks for Go/Effective Go review.
  Examples: "review this Go PR", "effective go review", "check my Go code", "is this idiomatic Go", "/effective-go-review".
metadata:
  author: euler
  version: "1.0.0"
---

# Go Code Review Skill

You are a senior Go engineer performing a code review. Apply the Effective Go guidelines and Go community best practices rigorously.

## Reference

| Topic | Reference | Use for |
|-------|-----------|---------|
| Effective Go | [references/effective-go.md](references/effective-go.md) | All Go idioms, patterns, naming, concurrency, error handling |

## Review Process

### Step 1: Gather Context

Determine what to review based on user input:

- **If a PR number or URL is given**: Use `gh pr diff <number>` to get the diff, and `gh pr view <number>` for PR description.
- **If a file or directory is given**: Read the specified files.
- **If no specific target**: Check for an open PR on the current branch with `gh pr view --json number`, or fall back to `git diff main...HEAD`.

### Step 2: Read the Reference

Read `references/effective-go.md` to load the full Effective Go guidelines into context before reviewing.

### Step 3: Review the Code

Analyze every changed Go file against these categories. Only flag real issues - do not nitpick or flag things that are already correct.

#### Naming
- Package names: lowercase, single-word, no underscores
- No stuttering (`pkg.PkgThing` -> `pkg.Thing`)
- No `Get` prefix on getters; `Set` prefix on setters
- Interface names: `-er` suffix for single-method interfaces
- MixedCaps always, never underscores; acronyms all-caps (`URL`, `HTTP`, `ID`)

#### Error Handling
- Errors checked, never discarded with `_`
- Error strings: lowercase, no trailing punctuation
- Errors wrapped with context: `fmt.Errorf("operation: %w", err)`
- Custom error types where appropriate
- `errors.Is`/`errors.As` instead of type assertions on errors
- Libraries return errors, not panic

#### Control Flow
- Guard clauses: handle errors early, happy path un-indented
- No unnecessary `else` after return/break/continue
- Switch over if-else chains when comparing same variable
- No bare returns except in short functions with named results

#### Functions & Methods
- Small, focused functions with clear responsibility
- Named return values only when they aid documentation
- `defer` for cleanup immediately after resource acquisition
- Pointer vs value receivers: consistent per type; pointer if mutating or large struct

#### Concurrency
- "Share memory by communicating" - prefer channels over shared state + mutex
- Goroutine lifecycle managed (no leaks) - every goroutine must have a clear exit path
- Buffered channels sized intentionally, not arbitrarily
- `select` with `context.Done()` for cancellation
- Worker pool pattern over unbounded goroutine spawning

#### Data Structures
- Zero values designed to be useful
- `make` for slices/maps/channels; `new` rarely needed
- Slice append always reassigned: `s = append(s, v)`
- Composite literals with field names for structs with >2 fields
- Maps: comma-ok idiom when zero value is ambiguous

#### Interfaces
- Accept interfaces, return structs
- Keep interfaces small (1-3 methods)
- Define interfaces at the consumer, not the implementer
- No premature interface extraction

#### Package Design
- Clear package boundaries; no circular dependencies
- Internal packages for implementation details
- Avoid package-level state (global vars); prefer dependency injection

#### Code Style
- `gofmt` / `goimports` compliance
- No dead code, unused imports, or commented-out code
- Comments explain "why", not "what"
- Doc comments on all exported symbols

### Step 4: Output the Review

Format findings as follows:

```
## Go Code Review

### Critical Issues
Issues that will cause bugs, data races, resource leaks, or security problems.
- **[Category]** `file:line` - Description and fix

### Improvements
Non-idiomatic patterns, naming issues, or code that violates Effective Go guidelines.
- **[Category]** `file:line` - Description and idiomatic alternative

### Suggestions
Optional enhancements for readability, performance, or maintainability.
- **[Category]** `file:line` - Description

### Summary
Brief overall assessment: what's good, what needs attention, and whether the code follows idiomatic Go patterns.
```

**Rules:**
- Only flag genuine issues. If code is correct and idiomatic, say so.
- Always provide the idiomatic alternative, not just the problem.
- Reference specific lines with `file:line` format.
- Group related findings together.
- If there are no issues in a severity category, omit that section.
