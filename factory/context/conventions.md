# ATAK-CIV Coding Conventions

Extracted from explicit configuration, CONTRIBUTING.md, PR history, test files, and build configuration.

---

## 1. COMMIT FORMAT

**No strict conventional commits format.** The project recommends descriptive imperative messages but does not enforce a template or prefix scheme.

From CONTRIBUTING.md:
> `git commit -am 'Add some new feature or fix some issue'`

The upstream repo's own commit history uses version-tagged messages:
- `Commit for 5.5.1.10`
- `Merge branch 'upstream/5.5.1.8'`

These are bulk release commits, not developer-style commits. External contributors (the only PRs on the repo) use free-form titles like:
- PR #7: `i18n: Add Simplified Chinese (zh-CN) string resources`
- PR #2: `i18n: updated zh-TW translations and unified terminology`
- PR #8: `Add Czech localization strings and update contributors list`
- PR #9: `Ru localization`

**Rules:**
- Imperative mood preferred ("Add", "Fix", "Update", not "Added", "Fixed")
- No required issue reference in commit message (but PR #7 body links to related issue)
- No required scope prefix, though `i18n:` prefix appears in localization PRs
- No sign-off line (`Signed-off-by`) required in commits; the DCO is handled via CONTRIBUTORS.md instead

**Convention (not enforced):** Reference related GitHub issues in the PR body, not in the commit message.

---

## 2. PR FORMAT

**No PR template file exists** in the repository (no `.github/PULL_REQUEST_TEMPLATE.md`).

Observed PR structures from the 4 open PRs:

**Minimal (PR #9):** Free-form paragraph explaining the change, what was tested, and why.

**Structured (PR #7):** Sections with headers:
- Summary
- Changes (bulleted list)
- Files Updated
- Reason
- Related Issue (link)

**Structured (PR #2):** Sections with headers:
- Summary
- Changes
- Files Updated
- Reason
- Related Issue

**Convention (from observed PRs):**
- Describe what the change does
- Explain why it is needed
- Mention how it was tested (built, launched, verified UI)
- Link related issues if any exist
- Keep title short and descriptive

**Maintainer behavior:** Upstream maintainer (`bisgroves`) reviews PRs and merges them into internal upstream. Changes are not merged via GitHub; they are incorporated upstream and released as version drops. PR #8 comment: "Will bring this change in upstream." PR #2 comment: "These changes have been incorporated upstream as part of ATAK 5.6."

---

## 3. CODE STYLE

### Language
- **Java** for the main application and tests. Not Kotlin. Kotlin stdlib is a dependency but the app source is Java.
- **C/C++** for native engine components (`takengine/`, `commoncommo/`)
- Java source level and compiler compliance: **Java 10** (from `android-formatting.xml`)

### Auto-formatter (enforced)
The project uses the **Eclipse Code Formatter** plugin for Android Studio with the configuration at `atak/android-formatting.xml`. This is the primary code style enforcement mechanism.

Key settings handled automatically by the formatter:
- **Indentation:** 4 spaces (no tabs). `tabulation.char = space`, `tabulation.size = 4`
- **Line length:** 100 characters (`lineSplit = 100`)
- **Braces:** End-of-line (K&R style) for all constructs (methods, types, blocks, switches, enums, lambdas, anonymous classes)
- **Continuation indent:** 8 spaces (2 x tab size)
- **Blank lines:** 1 blank line after imports, after package, between type declarations, before methods, between import groups
- **No joined wrapped lines:** `join_wrapped_lines = false`
- **Wrap before binary/conditional operators:** `wrap_before_binary_operator = true`, `wrap_before_conditional_operator = true`
- **Compact else-if:** `compact_else_if = true`
- **else/catch/finally on same line:** `insert_new_line_before_else_in_if_statement = do not insert`, `insert_new_line_before_catch_in_try_statement = do not insert`
- **Annotations on separate lines** for types, methods, fields, parameters, enum constants, local variables
- **Javadoc formatting:** enabled, clears blank lines, indents root tags and parameter descriptions
- **Formatter on/off tags:** `@formatter:off` / `@formatter:on` (disabled by default: `use_on_off_tags = false`)
- **Newline at end of file:** inserted

### Naming conventions (observed from source)
- **Classes:** PascalCase (`ATAKActivity`, `CotPoint`, `MapViewMocker`, `ShapeDetailHandler`)
- **Methods:** camelCase (`getLengthString`, `toItemMetadata`, `addContact`)
- **Constants:** UPPER_SNAKE_CASE (`DEFAULT_CONTACT_ID`, `DEFAULT_VERIFY_TIMEOUT_MS`)
- **Package root:** `com.atakmap` for ATAK app, `gov.tak.api` / `gov.tak.platform` for TAK kernel
- **No file headers required:** Source files do not use copyright headers or license boilerplate (observed in `ATAKActivity.java`, test files)

### Import ordering
- No explicit import ordering rule in the formatter config beyond `blank_lines_between_import_groups = 1`
- Observed pattern: Android/framework imports first, then project imports, then JUnit/test imports, then java.* imports. But this is not strictly enforced.
- Static imports used freely (`import static org.junit.Assert.*`)

### Lint configuration (enforced in build)
From `atak/ATAK/app/build.gradle`:
```
lintOptions {
    checkReleaseBuilds true
    abortOnError true
    disable "AppCompatCustomView", "AppCompatResource", "CoarseFineLocation",
            "AppLinkUrlError", "PermissionImpliesUnsupportedChromeOsHardware"
}
```
- Lint runs on release builds and **aborts on error** - this is an enforced gate
- Five specific lint checks are disabled

### No checkstyle, SpotBugs, PMD, or EditorConfig
No static analysis tools beyond Android Lint are configured.

---

## 4. TEST PATTERNS

### Framework
- **JUnit 4** (`org.junit.Test`, `org.junit.Assert.*`)
- **Mockito 5.x** (`org.mockito.Mockito`, `MockitoJUnitRunner.Silent.class`) for tests that need Android framework mocking
- **No Robolectric** in use
- **JaCoCo** for coverage, invoked with `-Pcoverage` flag: `gradlew -Pcoverage createCivDebugJacocoTestReport`

### File naming
Mixed convention - both `*Test.java` and `*Tests.java` exist:
- **Singular:** `MathUtilsTest.java`, `ContactsTest.java`, `AlphaBetaFilterTest.java`, `ShapeDetailHandlerTest.java` (majority)
- **Plural:** `CotPointTests.java`, `ATAKUtilitiesTests.java`, `ImportUtilsTests.java` (minority)
- **Helper/support files** do not use Test suffix: `MapViewMocker.java`, `ExpectsGlobeEventListener.java`, `TestLocationProvider.java`

**Convention:** Prefer `*Test.java` (singular). The plural form appears in older files.

### File placement
Tests mirror the source tree:
- Source: `src/main/java/com/atakmap/android/math/MathUtils.java`
- Test: `src/test/java/com/atakmap/android/math/MathUtilsTest.java`

Unit tests go in `src/test/`, instrumentation tests in `src/androidTest/`.

### Test method naming
Three styles observed:
1. **camelCase describing behavior** (most common): `addContact_IgnoresContact_WhenContactHasAlreadyBeenAdded`, `removeContact_CorrectlyRemovesContact`
2. **snake_case describing behavior:** `test_valid_constructed_point`, `test_build_xml`
3. **Simple method name:** `getRows`, `simpleTest`, `toItemMetadata`

The `methodName_Behavior_Condition` pattern from `ContactsTest.java` is the most thorough and appears in newer tests.

### Assertion styles (all observed)
- `assertEquals(message, expected, actual)` - with message string
- `assertEquals(expected, actual, delta)` - for doubles
- `assertThat(message, value, is(expected))` - Hamcrest matchers
- `Assert.assertEquals(...)` - fully qualified
- `assertTrue(...)`, `assertFalse(...)`, `assertNotNull(...)`, `assertNull(...)`
- Static imports (`import static org.junit.Assert.*`) preferred but not mandatory

### Test structure
- `@Before` / `@After` for setup/teardown (seen in `ContactsTest`)
- `@RunWith(MockitoJUnitRunner.Silent.class)` for tests using Mockito
- Shared mock setup via `MapViewMocker` helper class
- No parameterized tests observed
- No test suites or categories
- Tests are relatively small (single method under test per test class is common for detail handler tests)

### Coverage
- 25 test files in `src/test/`, covering a small fraction of the 2175+ source files
- Coverage is opt-in via `-Pcoverage` Gradle property, not enforced by default
- No minimum coverage threshold configured

---

## 5. REVIEW PRIORITIES

Limited review data available (only 4 open PRs on the upstream repo, no merged PRs visible via GitHub API). The repo is primarily maintained internally by TAK Product Center. Community contributions are incorporated upstream rather than merged on GitHub.

### Observed review feedback

**PR #2 (zh-TW localization):** Inline review comments focused on translation accuracy - a community reviewer suggested a different Chinese term for "logging" (suggesting the translation be changed from one term to another). This indicates **localization accuracy** is reviewed.

**PR #9 (Russian localization):** Community comment questioned why the `strings.xml` had more lines than the original. The contributor explained it was based on a newer upstream version (5.7.0.3). This indicates reviewers check for **consistency with the source version**.

**PR #8 (Czech localization):** Maintainer comment was simply "Thank you. Will bring this change in upstream." - indicating that **if the contribution is clean and tested, acceptance is straightforward**.

### Inferred review priorities (from CONTRIBUTING.md and observed behavior)
1. **Does it build?** Contributors are expected to verify with `gradlew installCivDebug` and `installCivRelease`
2. **Has it been tested?** PR descriptions mention "built locally", "validated UI text rendering"
3. **DCO compliance** - first-time contributors must add themselves to CONTRIBUTORS.md
4. **Code formatting** - must use the Eclipse Code Formatter with `android-formatting.xml`
5. **No breaking changes to existing functionality** (implied by the conservative upstream merge process)

---

## 6. DCO (Developer Certificate of Origin)

**Required for all first-time contributors.** From CONTRIBUTING.md:

> Before submitting a pull request to this repository for the first time, you'll need to sign a Developer Certificate of Origin (DCO). To read and agree to the DCO, you'll add your name and email address to CONTRIBUTORS.md.

### Process
1. Read the [DCO 1.1](https://developercertificate.org/)
2. Add a line to `CONTRIBUTORS.md` under the "Signed-off-by" section with format: `- YYYY-MM-DD Name email@example.com`
3. Include this change in your PR

### Existing entries in CONTRIBUTORS.md
```
- 2021-10-29 Matt B w20682@motorolasolutions.com
- 2022-01-11 Yuvraaj Kelkar uv@crave.io
```

### Additional notes
- Anonymous or pseudonymous contributions are allowed, but an email address must be provided
- This is a US Department of Defense public repository
- License: GPLv3
- Contributions are voluntary and waive future pay claims against the US Federal Government
- The DCO is implemented via the CONTRIBUTORS.md file, not via `Signed-off-by` trailer in git commits

---

## Summary: Enforced vs. Convention

| Rule | Enforced (CI/tooling) | Convention (reviewer) |
|---|---|---|
| Eclipse Code Formatter (android-formatting.xml) | Yes (manual setup required) | - |
| Android Lint (abortOnError) | Yes (release builds) | - |
| JaCoCo coverage | No (opt-in with `-Pcoverage`) | - |
| Commit message format | No | Imperative mood, descriptive |
| PR template | No | Include what/why/how-tested |
| DCO in CONTRIBUTORS.md | Yes (reviewer checks) | - |
| Test naming `*Test.java` | No | Preferred over `*Tests.java` |
| JUnit 4 + Mockito | No | Standard, do not mix JUnit 5 |
| Java (not Kotlin) | No | Strongly established |
| 4-space indent, 100-char line | Yes (formatter) | - |
| K&R braces | Yes (formatter) | - |
