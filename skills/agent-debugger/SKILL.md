---
name: agent-debugger
description: Use when an AI agent misunderstands a task, chooses the wrong tool, sends invalid arguments, misuses memory or state, repeats actions, retries poorly, hallucinates results, or fails to complete multi-step execution reliably.
---

# Agent Debugger

## Purpose

Locate the earliest evidence-backed failure in an agent trace and fix its cause without masking downstream symptoms.

## When to Use

Use for planning, tool-calling, memory, state, retry, loop, handoff, and success-detection failures. Obtain prompts, traces, tool inputs, outputs, and state transitions whenever possible.

## Workflow

1. Define the requested task, constraints, and observable success criterion.
2. Reconstruct the execution chronologically from raw evidence.
3. Find the first divergence between expected and actual behavior.
4. Classify it as task-understanding, planning, tool selection, tool arguments, result interpretation, memory, state, retry, loop control, error handling, or success-evaluation failure.
5. Distinguish deterministic defects from model variability and external-service failures.
6. Propose the smallest fix at the earliest faulty decision point.
7. Add trace-based regression cases and an evaluation plan.

## Checklist

- Requirement and constraints captured correctly
- Plan ordered, bounded, and updated after new evidence
- Tool exists, is appropriate, and receives valid parameters
- Tool errors and partial results remain visible
- Memory is relevant, current, scoped, and not hallucinated
- State transitions are valid, durable, and observable
- Retries have eligible errors, backoff, attempt limits, and idempotency
- Loops have progress detection, loop limits, and terminal states
- Success criterion checks the real task outcome
- Traces redact secrets while preserving diagnostic evidence

Do not infer hidden reasoning. Base conclusions on observable prompts, state, calls, results, and logs.

## Output Format

### Symptom and Expected Behavior
### Evidence Timeline
### First Divergence
### Root Cause
### Minimal Fix
### Prevention and Observability
### Evaluation Plan
### Remaining Risks
