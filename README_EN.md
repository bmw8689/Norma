# Multi-Level Normalization: Layered Reasoning Methods for Long Context

> Author: Chen Weihua (陈伟华)
> A layered reasoning methodology for large-model long-context handling: instead of endlessly enlarging the context window, mimic the human brain's "small working memory + large memory warehouse + on-demand retrieval" — fast first, precise later, compute layer by layer, unify everything.

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/deed.en)

English | [中文](./README.md)

## Table of Contents

- [Background & Motivation](#background--motivation)
- [Core Idea: Multi-Level Normalization](#core-idea-multi-level-normalization)
- [Method 1: Gist Compression](#method-1-gist-compression)
- [Method 2: Detective-Style Layered Correlation](#method-2-detective-style-layered-correlation)
- [Comparison](#comparison)
- [Use Cases](#use-cases)
- [Design Notes & Risks](#design-notes--risks)
- [License](#license)

## Background & Motivation

Today's LLMs handle long text by constantly enlarging the context window and feeding everything into the model at once. The human brain does not work this way:

- Working memory (what you are thinking about right now) is tiny; you can only focus on one thing at a time.
- Vast experience and knowledge live in a long-term memory warehouse and are retrieved on demand — never all activated simultaneously.
- The brain relies on retrieval, association, and selection, not on computing everything in parallel.

This repository presents two long-context methods built on the **Multi-Level Normalization** principle: achieve high-quality reasoning within a small context, cut token cost, and reduce attention dilution.

## Core Idea: Multi-Level Normalization

The **Chen Weihua (陈伟华) Multi-Level Normalization** principles:

- **Small bytes set the direction**: a compact compressed summary (small bytes) quickly sets the direction and frames the reasoning before it drifts.
- **Large bytes supply the detail**: raw long content stays in the warehouse; details are pulled only when needed.
- **Fast first, precise later**: scan the global skeleton quickly first, then dig into details layer by layer.
- **Layered computation**: global → per-item → correlation → summary.
- **Unify everything**: long documents, conversation history, multi-event material all go through the same layered pipeline.

Mapped to an Agent memory architecture:

```
Long-term memory warehouse (large bytes, raw content)
        ↓ retrieve on demand
Compression center (small bytes, extract gist, set direction)
        ↓
Working memory (small context, current step only)
        ↓
LLM reasoning (one thing at a time)
```

## Method 1: Gist Compression

### Flow

```
Raw long context (very long)
        ↓
[Compression Center]
  1. Extract the core goal
  2. Keep key facts, constraints, conditions
  3. Drop filler, repetition, irrelevant detail
  4. Compress into a short gist (small context)
        ↓
Small context fed to the LLM
        ↓
LLM reasons, decides, outputs
```

### What the Compression Center does

1. **Goal first**: what is the task? Never lose it.
2. **Key facts**: conditions, parameters, limits, known results.
3. **Causal chain**: what leads to what; the important logic links.
4. **Remove redundancy**: repeated phrasing, irrelevant background, wordiness.

The compressed text keeps only what the LLM must know to reason.

### Two compression modes

- **Generic compression**: summarize the whole text regardless of the current question. Fast and reusable, but may keep irrelevant content.
- **Query-aware compression**: look at the current question first and extract only what relates to it. Fewer tokens, more accurate.

### Strengths

- **Saves tokens**: shorter input, lower inference cost.
- **Less attention dilution**: the model is not distracted by irrelevant content.
- **Breaks the context-window limit**: very long documents become processable.
- **More stable long tasks**: no drift as the conversation grows.

## Method 2: Detective-Style Layered Correlation

Like investigating a case: build the global skeleton first, investigate each event separately, find the links between events, run multiple reasoning passes, then summarize.

### Four layers

**Layer 1: Global normalization (build the global structure first)**

A coarse first pass, no deep detail. The LLM only:

- extracts the list of independent events;
- builds the timeline;
- marks the people / entities involved;
- draws the global skeleton.

Output: event list + timeline + entity list. This is the small bytes that set direction.

**Layer 2: Split events, investigate each one separately**

Each event is pulled out and sent to the model on its own, extracting fixed fields:

- Time
- Location
- People / entities
- What happened
- Key facts, evidence, constraints
- Suspicious points, contradictions

One event at a time — no mixing, so information does not contaminate itself.

**Layer 3: Find the correlations**

The extracted key points of every event go to the model for a dedicated correlation pass:

- Which events follow each other in time;
- Which people recur;
- Causality and echoes;
- Contradictions and conflicting clues.

**Layer 4: Final summary reasoning**

Per-event conclusions + correlations are merged into one final reasoning pass to produce the conclusion.

### Mapping to Multi-Level Normalization

- **Fast first**: Layer 1 scans globally for the skeleton, no detail obsession.
- **Precise later**: then dig into each event's detail.
- **Small bytes set direction**: global skeleton and event list.
- **Large bytes supply detail**: per-event details retrieved on demand.
- **Layered computation**: global → per-event → correlation → summary.
- **Unify everything**: all long multi-event material follows the same detective pipeline.

## Comparison

| Dimension | Method 1: Gist Compression | Method 2: Detective-Style Correlation |
| --- | --- | --- |
| Idea | Compress to a gist, one pass | Multiple passes, investigate then link |
| Strength | Fast, token-cheap | Surfaces hidden cross-event links |
| Weakness | May miss cross-event correlations | Multiple LLM calls, higher compute cost |
| Best for | Single documents, quick summaries | Multi-event analysis, causal chains, clues |

## Use Cases

- **Method 1**: single-document summarization, quick long-chat review, routine long-text Q&A, cost-sensitive batch processing.
- **Method 2**: multi-case / multi-event analysis, complex conversation history, multi-step task review, causal-chain reasoning, clue linking.

## Design Notes & Risks

Compression risks two failures:

1. **Losing key information**: over-compression deletes a critical condition and breaks reasoning.
2. **Distortion**: the gist drifts from the original meaning.

Mitigations:

- Layered compression: coarse first, then precise; never compress to the bottom in one shot.
- Facts, numbers, constraints are force-preserved.
- Validate after compression: check that key elements survived.
- In Method 2, keep the global scan shallow — do not burn compute on Layer 1.
- Split events cleanly; one event per unit, no overlap.
- Run correlation as a separate pass, not mixed with per-event analysis.
- The final summary takes conclusions only; do not re-read the raw text.

## License

This repository contains original concepts by Chen Weihua (陈伟华), released under [CC BY-NC 4.0 (Attribution-NonCommercial)](https://creativecommons.org/licenses/by-nc/4.0/deed.en).

- Allowed: non-commercial reading, citation, and study; credit "Chen Weihua (陈伟华)" when citing.
- Not allowed: commercial use, commercial adaptation, commercial redistribution without separate authorization.
- Commercial use requires separate written authorization from the author.

> Multi-Level Normalization, Gist Compression, and Detective-Style Layered Correlation are original concepts of Chen Weihua (陈伟华). Please credit the source when referencing.
