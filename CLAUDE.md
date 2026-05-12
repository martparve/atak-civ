# ATAK-CIV - Claude Code Configuration

## Project Overview

Android Tactical Assault Kit - Civilian Edition (ATAK-CIV). Large Android app (2175+ Java source files) with native C/C++ components. Managed by TAK Product Center / US DoD. Public domain (US Federal) with GPLv3 license.

Current version: 5.5.1.10

## Repository Structure

```
atak/ATAK/app/src/main/java/   - Main Android application (Java)
atak/ATAK/app/src/test/         - Unit tests (JUnit 4, ~25 test files)
atak/ATAK/app/src/androidTest/  - Android instrumentation tests
takkernel/                      - Core engine library (shared, port, engine modules)
takengine/                      - Native C/C++ engine (CMake build)
commoncommo/                    - Communications library (C/C++ with JNI)
takcot/                         - Cursor-on-Target protocol definitions (XSD)
takthirdparty/                  - Third-party native dependency build system
plugin-examples/                - Plugin SDK examples (helloworld, cotinjector, etc.)
atak-gradle-takdev/             - Gradle plugin for ATAK plugin development
```

## Build System

- Gradle-based Android project
- NDK r12b for native code, CMake 3.14.7+ for libtakengine
- Conan for C/C++ package management

### Key Gradle Tasks

```bash
./gradlew assembleCivDebug          # Build debug APK
./gradlew assembleCivRelease        # Build release APK
./gradlew installCivDebug           # Build + install to device
./gradlew installCivRelease         # Build + install to device
./gradlew -Pcoverage createCivDebugJacocoTestReport   # Run tests with coverage
```

Build must be run from `atak/` directory (that's where settings.gradle lives).

### Prerequisites

Native dependencies must be built first via takthirdparty (Linux only confirmed). See BUILDING.md for full prebuild steps including GDAL, ASSIMP, STL Soft, tinygltf, and Conan package publishing.

## Code Style

- Eclipse Code Formatter with `atak/android-formatting.xml`
- Java (not Kotlin) for the main app
- Package root: `com.atakmap`

## Test Patterns

- JUnit 4 (`org.junit.Test`, `org.junit.Assert.*`)
- Test class naming: `*Tests.java` or `*Test.java`
- Test location: mirrors source tree under `src/test/java/com/atakmap/`
- Static imports for assertions (`import static org.junit.Assert.*`)
- Direct construction and assertion, no mocking framework in existing tests

## Contributing

- Branch from master: `git checkout -b your-descriptive-branch-name origin/master`
- DCO required (add name/email to CONTRIBUTORS.md on first contribution)
- Commit style: descriptive imperative messages (no strict conventional commits format)
- PR submitted via GitHub pull request
- CI runs on PRs

## MVP Factory

This project uses the MVP Factory workflow for systematic feature contributions. See `factory/` directory.

### Factory Directory Layout

```
factory/
  agents/               # Role definitions (human-authored, reusable)
  context/              # Generated per-feature context (agentic output)
  validation/           # Deterministic validation output (no LLM)
```

### Factory Stages

1. **Project Selection** (Stage 0) - human decision, done
2. **Codebase Onboarding** (Stage 1) - 3 parallel sub-agents produce context bundle
3. **Spec Formalization** (Stage 2) - spec-writer agent, then human gate
4. **Test Compilation** (Stage 3) - test-writer agent, then red-phase verification
5. **Implementation** (Stage 4) - implementer agent with retry loop (max 3 attempts)
6. **Validation** (Stage 5) - deterministic, no LLM
7. **PR Preparation** (Stage 6) - PR writer agent, then human gate

### Running the Factory

Each stage is invoked manually. Stages have human gates at spec review and PR review.

```bash
# Stage 1: Run onboarding agents (3 parallel sub-agents)
# Stage 2: Run spec-writer, then review spec.md
# Stage 3: Run test-writer, verify red phase
# Stage 4: Run implementer (up to 3 fresh attempts)
# Stage 5: Run validation checks
# Stage 6: Run PR writer, review, submit
```

Context flows one direction. If a downstream stage fails, fix the upstream artifact.
