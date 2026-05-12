---
name: convention-extractor
inputs: [repo_path]
output: context/conventions.md
token_budget: 8000
---

Extract the coding conventions this project enforces, both explicitly and implicitly.

Explicit sources (read these):
- CONTRIBUTING.md
- Code formatter config: `atak/android-formatting.xml`
- Any lint configs, checkstyle configs, or spotbugs configs
- Git hooks if present
- Gradle lint/check tasks in build.gradle files

Implicit sources (read these):
- Last 10 merged PRs: titles, descriptions, commit messages (`gh pr list --state merged --limit 10`)
- Review comments on those PRs (what did reviewers request changes on?)
- Test file naming and organization patterns (examine `atak/ATAK/app/src/test/`)
- Commit message history (`git log --oneline -20`)

Report as a rules document with sections:
1. COMMIT FORMAT: exact pattern (conventional commits? issue refs? scope?)
2. PR FORMAT: template structure, required sections
3. CODE STYLE: naming, imports, file organization (beyond what formatter enforces)
4. TEST PATTERNS: framework, assertion style, file placement, naming
5. REVIEW PRIORITIES: what reviewers actually ask to change (from real comments)
6. DCO: Developer Certificate of Origin requirements for first-time contributors

Rules:
- Cite specific examples ("PR #142 was titled 'fix: resolve race in queue worker'")
- Distinguish enforced rules (linter/CI will reject) from conventions (reviewers will request)
- If project uses auto-formatting, note which decisions are handled automatically
- Note that this project uses Java (not Kotlin) for the main app
- Note the Eclipse Code Formatter requirement with android-formatting.xml
