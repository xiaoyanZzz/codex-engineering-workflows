---
name: code-review
description: Use when reviewing a pull request, git diff, generated code, suspicious module, security-sensitive change, or proposed patch for correctness, regressions, maintainability, test gaps, performance, security, and compatibility risks.
---

# Code Review

## Purpose

Find actionable defects before merge. Prioritize behavior and risk over style preferences.

## When to Use

Use for PR review, diff review, quality checks, security review, maintainability analysis, and regression-risk assessment. Do not modify code unless the user asks for fixes.

## Workflow

1. Read `AGENTS.md` and relevant repository instructions.
2. Establish the requirement and intended behavior.
3. Inspect the complete diff plus enough surrounding code to understand contracts and callers.
4. Check relevant tests, schemas, migrations, configuration, and public interfaces.
5. Trace normal, boundary, empty, invalid, permission, exception, and concurrency paths where relevant.
6. Confirm each finding is caused by the change and can be reproduced or reasoned from concrete evidence.
7. Report findings first, ordered by severity. Keep summaries secondary.

## Checklist

- Correctness, error handling, and preserved behavior
- Null, empty, invalid, boundary, and exception inputs
- Clear responsibilities, names, duplication, and necessary abstractions
- Missing regression, failure-path, integration, or migration tests
- Injection, authorization, secret exposure, unsafe deserialization, and sensitive logging
- Repeated I/O, inefficient queries, memory growth, and blocking operations
- Public API, schema, configuration, deployment, and client compatibility

Avoid speculative findings. If evidence is incomplete, label the concern as an open question.

## Output Format

### Findings

For each finding include severity (`High`, `Medium`, or `Low`), location, problem, impact, evidence, and suggested fix.

### Open Questions
### Missing Tests
### Security Notes
### Change Summary
### Final Recommendation

Choose `Approve`, `Approve with comments`, or `Request changes`. If there are no findings, say so clearly and mention residual test or verification gaps.
