---
name: test-generator
description: Use when adding or improving unit, integration, regression, edge-case, failure-path, or coverage-focused tests for existing code while preserving the repository's test framework and conventions.
---

# Test Generator

## Purpose

Protect important behavior and prevent regressions, rather than pursuing coverage numbers alone.

## When to Use

Use when asked to generate tests, improve coverage, reproduce a defect, or protect a risky branch. Use a debugging workflow first when the failure cause is unknown.

## Workflow

1. Read `AGENTS.md`, the target module, its callers, and nearby tests.
2. Identify public behavior, invariants, risky branches, external boundaries, and the bug being prevented.
3. Match the existing framework, naming, fixtures, helpers, and test location.
4. Add the smallest behavior-focused cases. Prefer real code; mock only unstable or external boundaries.
5. Run the narrowest relevant test command and confirm new tests fail for the expected reason before implementing a requested fix.
6. Make only the minimal implementation change when fixes are in scope.
7. Re-run targeted tests, then the broader relevant suite.
8. Report anything that could not be tested and why.

## Checklist

- Normal input and expected output
- Boundary and empty input
- Invalid input and validation errors
- Exception and dependency-failure paths
- Permissions or authorization when applicable
- Regression case tied to the reported defect
- Independence from execution order, clock, network, and shared mutable state
- Assertions on behavior rather than private implementation details

Do not weaken assertions, delete failing tests, or over-mock to obtain a passing result.

## Output Format

### Test Files Changed
### Covered Scenarios
### Uncovered Risks
### Test Commands
### Test Results
### Implementation Changes

Omit `Implementation Changes` when only tests were requested.
