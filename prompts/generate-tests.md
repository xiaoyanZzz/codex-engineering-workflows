# Generate Focused Tests

Read `AGENTS.md` first, then use `codex-skills/test-generator/SKILL.md` for the target module specified by the user.

Read the implementation, callers, and existing tests before editing. Follow the repository's current test framework and style. Cover applicable normal, boundary, empty, invalid, exception, dependency-failure, permission, and regression scenarios. Prefer behavior assertions and avoid unnecessary mocking.

Run the narrowest relevant tests, then the broader affected suite. Change production code only when the user requested a fix and a failing regression test demonstrates the defect.

Report:

### Test Files Changed
### Covered Scenarios
### Uncovered Risks
### Test Commands and Results
### Implementation Changes
