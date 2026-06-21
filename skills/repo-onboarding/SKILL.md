---
name: repo-onboarding
description: Use when entering an unfamiliar repository or when asked for a project overview, architecture explanation, startup instructions, module map, dependency analysis, or technical-risk assessment before code changes.
---

# Repository Onboarding

## Purpose

Build an evidence-based mental model of a repository before modifying it. Prefer facts from files and commands over assumptions.

## When to Use

Use for repository analysis, architecture orientation, setup discovery, technical-debt assessment, and the first task in an unfamiliar codebase. Do not modify business code during onboarding unless explicitly requested.

## Workflow

1. Read repository instructions such as `AGENTS.md`, then README and contributor documentation.
2. Inspect the top-level tree and relevant package, dependency, environment, CI, and container files.
3. Identify entry points, public interfaces, core modules, data flow, persistence, and external services.
4. Locate startup, test, lint, type-check, build, migration, and deployment commands from repository evidence.
5. Inspect representative tests to learn conventions and protected behavior.
6. Note RAG or agent components and their evaluation or observability paths.
7. Record uncertainties explicitly. Do not invent missing commands or architecture.

## Checklist

- Project purpose and users
- Languages, frameworks, and package managers
- Important directories and module responsibilities
- Entry points and main data flows
- APIs, databases, queues, vector stores, and third-party services
- Configuration and required environment variables without exposing values
- Startup, test, lint, build, and deployment commands
- CI, Docker, migrations, and test organization
- Security, reliability, maintainability, and documentation risks

## Output Format

### Project Summary
### Technology Stack
### Directory Structure
### Core Modules and Data Flow
### Startup and Development Commands
### Test and Verification Commands
### External Dependencies
### Risks and Unknowns
### Suggested Next Steps

For every unknown, state what evidence is missing and where to investigate next.
