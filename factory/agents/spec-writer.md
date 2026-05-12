---
name: spec-writer
inputs: [context/bundle.md]
output: context/spec.md
---

Write a specification for the feature described in the issue.

Structure (all sections mandatory):

## Goal
One sentence. What behavior exists after this ships that doesn't exist now.

## Acceptance Criteria
Numbered list. Each criterion is a testable condition in Given/When/Then format.
Each criterion must be independently verifiable by an automated test.
No criterion may require human judgment to verify (no "should feel responsive").

## Non-Goals
What this PR explicitly does NOT do. Each non-goal prevents a specific scope creep
that the implementation agent might otherwise attempt.

## Interface Changes
New or modified public APIs, types, exports.
Include exact signatures with types. If extending an existing interface, show the
full interface (before and after) so the diff is clear.

## Constraints
Rules the implementation MUST follow, derived from the project's conventions:
- Which files may be modified (whitelist - nothing else)
- Dependency rules (no new deps unless justified here)
- Pattern rules (must use existing patterns, not invent new ones)
- Performance constraints (if applicable)

## Test Plan
Exact file paths where tests will live.
For each acceptance criterion: which test verifies it, what it asserts.
Maps 1:1 to acceptance criteria (same numbering).

---
Rules:
- Do NOT include implementation details. Say WHAT, never HOW.
- Every acceptance criterion must be falsifiable (if you can't write a failing test for it, rewrite it)
- Non-goals should be things the agent WOULD plausibly do without being told not to
- Constraints must reference specific conventions from the context bundle (not generic best practices)
- Java code only (not Kotlin) for the main ATAK app
- Tests must use JUnit 4 patterns matching existing test files
