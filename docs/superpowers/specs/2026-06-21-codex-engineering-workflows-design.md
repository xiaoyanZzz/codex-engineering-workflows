# Codex Engineering Workflows Design

## Goal

Create a public, reusable GitHub repository that standardizes how Codex understands repositories, reviews code, generates tests, evaluates RAG systems, debugs agents, and analyzes CI failures.

The repository will be cloned or copied into new projects. Its rules must encourage small changes, relevant tests, explicit verification, risk review, and clear task summaries.

## Repository Layout

```text
codex-engineering-workflows/
|-- README.md
|-- AGENTS.template.md
|-- skills/
|   |-- repo-onboarding/
|   |-- code-review/
|   |-- test-generator/
|   |-- rag-evaluator/
|   |-- agent-debugger/
|   `-- ci-failure-analyzer/
|-- prompts/
`-- docs/superpowers/specs/
```

Each directory under `skills/` will contain a valid `SKILL.md` and `agents/openai.yaml`. The root README and prompt templates are user documentation, while each skill remains self-contained and free of redundant auxiliary documentation.

## Skill Design

Every `SKILL.md` will use YAML frontmatter with a lowercase hyphenated name and a trigger-focused description beginning with `Use when`. Each body will contain:

- Purpose and core principle
- Trigger conditions and exclusions
- A concrete workflow
- A practical checklist
- A stable output format
- Common failure modes where useful

The skills will preserve the requested specialist coverage:

- RAG evaluation: Recall@K, Precision@K, MRR, NDCG, faithfulness, hallucination risk, latency, cost, and failed-case analysis.
- Agent debugging: task understanding, planning, tool calling, parameters, memory, state, retries, loop limits, error handling, observability, and success criteria.
- Code review: findings-first review of correctness, maintainability, testing, security, performance, and compatibility.
- Test generation: normal, boundary, empty, invalid, exception, external-failure, and regression cases.
- CI analysis: first meaningful error, root-cause category, minimal fix, verification, and remaining risk.
- Repository onboarding: purpose, stack, structure, entry points, commands, dependencies, risks, and project-specific rules.

## Project Template

`AGENTS.template.md` will be copied to a target project as `AGENTS.md`. It will include editable placeholders for project purpose, stack, startup, testing, architecture, and external services. Fixed rules will prohibit unrelated rewrites, hidden errors, deleted tests used to mask failures, unexplained public API changes, and committed secrets.

## Prompt Templates

The `prompts/` directory will provide ready-to-use prompts for onboarding a project, reviewing a diff, generating tests, evaluating RAG changes, and debugging agent behavior. Each prompt will direct Codex to read `AGENTS.md` and the relevant skill before acting.

## Validation

All six skills will be checked with the official skill validation script. Additional repository checks will verify:

- Required files exist.
- YAML frontmatter is valid and names match directory names.
- `agents/openai.yaml` metadata references the correct skill.
- No placeholder text or malformed Markdown fences remain.
- Git status and diff contain only intended repository files.

Because these are process-documentation skills, realistic usage prompts will also be reviewed against each workflow to confirm that trigger descriptions and required outputs are unambiguous.

## Publishing

The repository will live at `D:\项目\codex-engineering-workflows`, separate from the existing `langgraph` project. After validation, its work will be consolidated into the requested commit:

```text
init codex engineering workflows
```

GitHub CLI authentication will be verified, a public repository named `codex-engineering-workflows` will be created under the authenticated account, and `main` will be pushed to `origin`. Existing repositories with the same name will not be overwritten without explicit confirmation.
