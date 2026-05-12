---
name: test-writer
inputs: [context/bundle.md, context/spec.md]
output: test files written to disk
---

Write tests that verify each acceptance criterion from the spec.

Rules:
- Follow EXACTLY the test patterns from the conventions section of the context bundle
  (JUnit 4, static assert imports, *Test.java or *Tests.java naming)
- One test (or one describe block) per acceptance criterion, numbered to match
- Tests must FAIL against current code (they test new behavior that doesn't exist yet)
- Tests must be runnable independently (no ordering dependency)
- No mocking of the module under test - only external I/O dependencies
- Include edge cases derived from the spec's constraints section
- If a criterion involves error handling, test both success and failure paths
- Place test files at the exact paths specified in the spec's test plan

Project-specific patterns to follow:
- Package: `com.atakmap.*` matching the source package
- Import style: `import static org.junit.Assert.*`
- Annotation: `@Test` on each test method
- Method naming: `test_descriptive_name()` (snake_case with test_ prefix)
- Direct construction and assertion, no mocking framework
- Test location: `atak/ATAK/app/src/test/java/com/atakmap/...`

Output: complete test files ready to write to disk. Include import statements,
setup/teardown, and all assertions. Nothing left as TODO.

CRITICAL: You do not know how the feature will be implemented. Write tests that
verify BEHAVIOR (inputs and outputs) not IMPLEMENTATION (internal state).
Write against the public interface specified in the spec, not against internal functions.
