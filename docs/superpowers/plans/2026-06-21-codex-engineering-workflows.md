# Codex Engineering Workflows Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build, validate, and publicly publish a reusable repository containing six Codex engineering workflow skills, a project instruction template, and five task prompts.

**Architecture:** Keep each workflow as an independently discoverable skill with valid metadata, while the root template composes them into a project-wide engineering policy. Use the official skill initializer and validator, then perform repository-level structural and content checks before publishing.

**Tech Stack:** Markdown, YAML, Python-based Codex skill utilities, Git, GitHub CLI

---

### Task 1: Initialize Skill Packages

**Files:**
- Create: `skills/repo-onboarding/SKILL.md`
- Create: `skills/code-review/SKILL.md`
- Create: `skills/test-generator/SKILL.md`
- Create: `skills/rag-evaluator/SKILL.md`
- Create: `skills/agent-debugger/SKILL.md`
- Create: `skills/ci-failure-analyzer/SKILL.md`
- Create: `skills/*/agents/openai.yaml`

- [ ] **Step 1: Run the official initializer for each skill**

Run `init_skill.py <name> --path skills --interface display_name=... --interface short_description=... --interface default_prompt=...` for all six names.

Expected: six directories, each containing `SKILL.md` and `agents/openai.yaml`.

- [ ] **Step 2: Verify generated structure**

Run `Get-ChildItem skills -Recurse -File`.

Expected: exactly twelve generated skill package files before customization.

### Task 2: Implement Repository Understanding and Review Skills

**Files:**
- Modify: `skills/repo-onboarding/SKILL.md`
- Modify: `skills/repo-onboarding/agents/openai.yaml`
- Modify: `skills/code-review/SKILL.md`
- Modify: `skills/code-review/agents/openai.yaml`

- [ ] **Step 1: Write the repository onboarding workflow**

Include purpose, triggers, repository inspection order, project-model checklist, stop conditions, and output sections for summary, stack, structure, modules, commands, dependencies, risks, and next steps.

- [ ] **Step 2: Write the code review workflow**

Require findings-first output ordered by severity and grounded in file locations. Cover correctness, maintainability, testing, security, performance, compatibility, and explicit approval recommendations.

- [ ] **Step 3: Validate both skills**

Run `quick_validate.py` against both directories.

Expected: `Skill is valid!` twice.

### Task 3: Implement Testing and CI Skills

**Files:**
- Modify: `skills/test-generator/SKILL.md`
- Modify: `skills/test-generator/agents/openai.yaml`
- Modify: `skills/ci-failure-analyzer/SKILL.md`
- Modify: `skills/ci-failure-analyzer/agents/openai.yaml`

- [ ] **Step 1: Write the test generation workflow**

Require reading target code and existing tests first, behavior-focused cases, minimal mocking, relevant test execution, and reporting of uncovered risks.

- [ ] **Step 2: Write the CI failure workflow**

Require log inspection, first meaningful error extraction, root-cause classification, minimal repair, rerun instructions, and a ban on hiding failures or deleting tests.

- [ ] **Step 3: Validate both skills**

Run `quick_validate.py` against both directories.

Expected: `Skill is valid!` twice.

### Task 4: Implement AI System Evaluation Skills

**Files:**
- Modify: `skills/rag-evaluator/SKILL.md`
- Modify: `skills/rag-evaluator/agents/openai.yaml`
- Modify: `skills/agent-debugger/SKILL.md`
- Modify: `skills/agent-debugger/agents/openai.yaml`

- [ ] **Step 1: Write the RAG evaluation workflow**

Cover changed-component identification, datasets and baselines, Recall@K, Precision@K, MRR, NDCG, faithfulness, hallucination risk, citation correctness, latency, cost, failed cases, root causes, and merge risk.

- [ ] **Step 2: Write the agent debugging workflow**

Cover task understanding, planning, tool choice and arguments, memory, state transitions, retries, loop limits, error handling, traces, success criteria, and verification plans.

- [ ] **Step 3: Validate both skills**

Run `quick_validate.py` against both directories.

Expected: `Skill is valid!` twice.

### Task 5: Create the Project Policy and User Documentation

**Files:**
- Create: `README.md`
- Create: `AGENTS.template.md`

- [ ] **Step 1: Write the project policy template**

Add editable project fields and fixed engineering rules covering inspection, planning, small changes, API compatibility, testing, verification, secrets, RAG and agent precautions, forbidden behaviors, and final reporting.

- [ ] **Step 2: Write repository usage documentation**

Document cloning, copying `AGENTS.template.md`, copying or referencing skills, invoking each workflow, updating a project clone, and the repository's engineering principles.

- [ ] **Step 3: Check documentation links and commands**

Run `rg -n "codex-skills|AGENTS.template.md|SKILL.md" README.md AGENTS.template.md`.

Expected: all documented paths correspond to repository files or the documented target-project layout.

### Task 6: Create Reusable Prompt Templates

**Files:**
- Create: `prompts/use-in-new-project.md`
- Create: `prompts/code-review.md`
- Create: `prompts/generate-tests.md`
- Create: `prompts/rag-evaluation.md`
- Create: `prompts/agent-debug.md`

- [ ] **Step 1: Write all five prompts**

Each prompt must direct Codex to read `AGENTS.md`, reference the relevant skill path, constrain modification behavior, and request the workflow's stable output sections.

- [ ] **Step 2: Inspect prompt references**

Run `rg -n "AGENTS.md|codex-skills/.+/SKILL.md" prompts`.

Expected: every prompt references `AGENTS.md`; task prompts reference the matching skill.

### Task 7: Validate the Complete Repository

**Files:**
- Inspect: all repository files

- [ ] **Step 1: Run official validation for every skill**

Run `quick_validate.py` once for each directory under `skills/`.

Expected: all six report `Skill is valid!`.

- [ ] **Step 2: Scan for unfinished content and invalid names**

Run `rg -n "TBD|TODO|PLACEHOLDER|fill in" . -g '!docs/superpowers/**'` and verify skill directory names match their frontmatter names.

Expected: no accidental unfinished content; deliberate project customization markers use explicit bracketed field labels instead of unfinished-work terms.

- [ ] **Step 3: Review repository status and diff**

Run `git status --short`, `git diff --check`, and inspect `git diff --stat`.

Expected: only intended files, no whitespace errors.

### Task 8: Consolidate and Publish

**Files:**
- Stage: all intended repository files

- [ ] **Step 1: Verify GitHub prerequisites**

Run `gh --version`, `gh auth status`, and check whether the authenticated account already owns `codex-engineering-workflows`.

Expected: authenticated GitHub CLI and no conflicting repository, or a clearly identified existing repository requiring safe reuse.

- [ ] **Step 2: Consolidate the repository into the requested commit**

Use a soft reset to the root when necessary, stage the complete repository, and commit exactly:

```text
init codex engineering workflows
```

- [ ] **Step 3: Create and push the public repository**

Run `gh repo create codex-engineering-workflows --public --source . --remote origin --push`.

Expected: public GitHub repository created with `main` tracking `origin/main`.

- [ ] **Step 4: Verify publication**

Run `gh repo view --json nameWithOwner,url,visibility,defaultBranchRef` and `git status --short --branch`.

Expected: public visibility, `main` default branch, clean local worktree, and synchronized remote.
