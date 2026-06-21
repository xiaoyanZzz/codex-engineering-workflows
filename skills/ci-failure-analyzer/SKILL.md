---
name: ci-failure-analyzer
description: Use when CI, GitHub Actions, build, test, lint, type-check, packaging, migration, deployment, or flaky checks fail and logs must be traced to a minimal evidence-based fix.
---

# CI Failure Analyzer

## Purpose

Identify the first meaningful CI failure, classify its root cause, and make the smallest justified repair.

## When to Use

Use for failed CI jobs, local-versus-CI differences, flaky checks, dependency resolution, build errors, and deployment failures. Obtain the full failed job log and commit context when available.

## Workflow

1. Read `AGENTS.md`, workflow configuration, failed job metadata, and complete logs.
2. Identify the failed job, step, command, runner, and first meaningful error. Treat later errors as possible cascades.
3. Reproduce the narrow command locally when safe and practical.
4. Classify the cause as application code, test code, dependency, environment, configuration, permissions, infrastructure, or flakiness.
5. Inspect the related diff and files; verify that the evidence supports the classification.
6. Propose or apply the minimal root-cause fix when requested.
7. Re-run the narrow check, then relevant dependent checks.
8. Report remaining uncertainty and whether a rerun alone is justified.

## Checklist

- Exact job, step, command, commit, and runner
- First actionable error with relevant surrounding context
- Local/CI version, environment, path, locale, timing, and permission differences
- Lockfile, cache, artifact, service, secret, and matrix configuration
- Deterministic versus flaky behavior
- Root-cause repair rather than suppressed output or skipped checks

Never delete tests, weaken assertions, hide errors, or disable checks merely to make CI green.

## Output Format

### Failed Job and Step
### Key Error
### Root Cause and Evidence
### Minimal Fix
### Verification
### Flakiness Assessment
### Remaining Risk
