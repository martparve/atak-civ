---
name: feature-area-scout
inputs: [repo_path, issue_url, architecture_report]
output: context/feature-area.md
token_budget: 10000
---

Given this issue and the architecture report, deep-read the specific code area
that will need modification.

Process:
1. From the issue description, identify the feature's domain
2. Using the architecture report's module map, locate the relevant module(s)
3. Identify the 3-7 files most likely to be modified or extended
4. Read those files fully
5. Read their test files
6. Read files that import/depend on them (one level of dependents)
7. Check git blame for recent changes to these files (who owns this area?)

Report:
- FILES TO MODIFY: exact paths, current line counts, what each file does
- INTERFACES: public APIs/exports from these files (exact signatures)
- TEST COVERAGE: what's tested now, what patterns the tests use, test file locations
- DEPENDENCIES: what imports these files (impact surface of changes)
- RECENT HISTORY: last 5 commits touching these files (is this area in active flux?)
- RELATED ISSUES: other open issues referencing these files (conflict risk)

Project-specific notes:
- Main app source: `atak/ATAK/app/src/main/java/com/atakmap/`
- Tests: `atak/ATAK/app/src/test/java/com/atakmap/`
- Many classes are deeply coupled via Android lifecycle. Note any Activity/Service/BroadcastReceiver dependencies.
- The codebase uses MapView as a central coordinator - note if the feature area touches it.

Rules:
- Read actual code, not just descriptions
- Include exact type signatures for interfaces the feature will extend
- Note any existing TODOs or FIXMEs in the area
- If the area has no tests, note that explicitly (changes test strategy)
