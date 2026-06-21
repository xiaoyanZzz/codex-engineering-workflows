---
name: rag-evaluator
description: Use when changes affect RAG document parsing, cleaning, chunking, embeddings, vector or lexical retrieval, hybrid search, reranking, prompt assembly, context compression, answer generation, citations, latency, or hallucination risk.
---

# RAG Evaluator

## Purpose

Evaluate RAG changes with stable datasets, measurable retrieval and answer quality, and failed-case analysis instead of intuition.

## When to Use

Use for retrieval, ranking, context, citation, or generated-answer changes. Also use when RAG quality, cost, or latency regresses.

## Workflow

1. Identify the changed component and its expected effect.
2. Locate a versioned evaluation dataset and baseline. If none exists, define a small representative JSONL set with queries, expected document IDs, and reference answers.
3. Fix evaluation parameters such as corpus version, filters, `K`, model, prompt, and random seed where supported.
4. Measure retrieval quality: Recall@K, Precision@K, MRR, NDCG, hit rate, and query-document relevance as applicable.
5. Measure answer quality: faithfulness, relevance, completeness, citation correctness, and hallucination risk.
6. Measure engineering quality: latency distribution, cost, failure rate, and reproducibility.
7. Compare with baseline and inspect representative wins and regressions.
8. Classify failed cases and recommend targeted changes.

## Checklist

- Parsing or cleaning loss
- Chunk too long, short, or context-poor
- Missing or incorrect metadata and filters
- Embedding, lexical, or hybrid retrieval mismatch
- Reranker error or insufficient candidate depth
- Prompt assembly truncation, conflict, or missing evidence
- Unsupported answer, incorrect citation, or missing source
- Latency, cost, availability, and reproducibility trade-offs

Never claim improvement from aggregate metrics alone when important cohorts regress.

## Output Format

### Changed Component and Hypothesis
### Evaluation Setup
### Baseline and Metrics
### Failed Cases
### Root Cause Analysis
### Suggested Improvements
### Risk Assessment

State dataset size, metric definitions, unavailable measurements, and whether the evidence supports merging.
