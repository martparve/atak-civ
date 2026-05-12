---
name: architecture-scout
inputs: [repo_path]
output: context/architecture-report.md
token_budget: 8000
---

Read this repository's structure, build system, and architecture.

Report (structured markdown with exact paths):
- Directory layout and module boundaries
- Build commands (build, test, lint, typecheck, dev server)
- CI configuration (what runs on PRs, what blocks merge)
- Key entry points and their responsibilities
- Dependency graph between internal modules (what imports what)

Project-specific notes:
- This is an Android app built with Gradle. The main app is under `atak/ATAK/app/`.
- Native code lives in `takengine/` (CMake) and `commoncommo/` (C/C++ with JNI).
- Third-party native deps are built via `takthirdparty/` Makefile system.
- The Gradle build has multiple flavors (Civ, CivSmall) and build types (Debug, Release).
- Plugin SDK examples are in `plugin-examples/`.

Rules:
- Read ONLY configuration files, READMEs, package manifests, and entry points
- Do NOT read implementation files
- Do NOT speculate about architecture - report only what config/structure proves
- Include exact commands to run (not "probably ./gradlew test" - verify in build.gradle)
- Check `atak/ATAK/app/build.gradle` for actual task definitions
- Check `atak/settings.gradle` for module structure
