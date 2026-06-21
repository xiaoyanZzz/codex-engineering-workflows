# Codex Engineering Workflows

Reusable Codex workflows for disciplined AI-assisted software engineering.

This repository standardizes six recurring tasks:

- Repository onboarding
- Code review
- Test generation
- RAG evaluation
- Agent debugging
- CI failure analysis

The governing workflow is simple: understand the repository, plan the smallest reasonable change, add or update tests, run verification, review risks, and summarize evidence.

## Repository Structure

```text
codex-engineering-workflows/
|-- AGENTS.template.md
|-- skills/
|   |-- repo-onboarding/
|   |-- code-review/
|   |-- test-generator/
|   |-- rag-evaluator/
|   |-- agent-debugger/
|   `-- ci-failure-analyzer/
|-- prompts/
`-- docs/superpowers/
```

Each directory under `skills/` is a self-contained Codex Skill with a valid `SKILL.md` and `agents/openai.yaml`.

## Use in a New Project

Clone this repository next to the target project:

```powershell
git clone https://github.com/<github-user>/codex-engineering-workflows.git
```

Copy the project policy and skills into the target repository:

```powershell
Copy-Item .\codex-engineering-workflows\AGENTS.template.md .\your-project\AGENTS.md
Copy-Item .\codex-engineering-workflows\skills .\your-project\codex-skills -Recurse
```

Edit the bracketed fields in `AGENTS.md` to match the project. Then give Codex the contents of `prompts/use-in-new-project.md`, or ask it to read `AGENTS.md` and `codex-skills/` before changing business code.

## Keep a Project Copy Updated

Pull the workflow repository, then replace the project's copied skills after reviewing upstream changes:

```powershell
git -C .\codex-engineering-workflows pull --ff-only
Remove-Item .\your-project\codex-skills -Recurse
Copy-Item .\codex-engineering-workflows\skills .\your-project\codex-skills -Recurse
```

Keep the project's customized `AGENTS.md`; compare it with `AGENTS.template.md` instead of overwriting it.

## Common Invocations

- Understand a repository: `Use codex-skills/repo-onboarding/SKILL.md to analyze this repository. Do not modify code.`
- Review changes: `Use codex-skills/code-review/SKILL.md to review the current git diff.`
- Add tests: `Use codex-skills/test-generator/SKILL.md to test the target module.`
- Evaluate RAG: `Use codex-skills/rag-evaluator/SKILL.md to evaluate the retrieval and answer changes.`
- Debug an agent: `Use codex-skills/agent-debugger/SKILL.md to analyze this execution trace.`
- Diagnose CI: `Use codex-skills/ci-failure-analyzer/SKILL.md to analyze the failed job logs.`

Ready-to-use versions are available in `prompts/`.

## Engineering Principles

AI-generated code should be governed by repository instructions, focused workflows, tests, evaluation, code review, and CI. These files are guardrails, not substitutes for project-specific evidence or engineering judgment.

Never commit secrets, suppress failures, delete tests to make checks pass, or make unrelated large rewrites without explicit approval.
