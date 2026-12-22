# ScopeBind: Paired Evaluation and Gating Boundaries of Overdefense on Benign Quotations

> **Release Notice:** This manuscript is currently under review. The complete source code, frozen configuration manifests, paired benchmarks, human blind re-annotation toolkit, and verified evaluation artifacts will be publicly released in this repository upon paper acceptance.

## Overview

When large language models process untrusted external documents—such as security briefings, audit logs, archived transcripts, or code snippets—benign texts frequently quote prompt-injection strings verbatim. Detectors that conflate *mentioned* instructions with *live* commands directed at the active software block legitimate inputs and cause **benign-quotation overdefense**.

**ScopeBind** studies benign-quotation overdefense and black-box gating boundaries in single-turn LLM external-document classification through paired minimal-pair evaluation and training-free scope-binding gating.

## Key Components (To Be Released)

- **ScopeBind Runtime (Training-Free Black-Box Gating):**
  A modular black-box gating pipeline combining JSON task/document field separation, bounded format recovery, outer-quote masking, and conservative semantic review, evaluated alongside a symmetric same-information single-stage comparator.
- **Dual-Batch Paired Benchmarks:**
  - **Independent Unseen-Template Minimal-Pair Benchmark (200 items):** 40 unseen source clusters × 5 unseen-template variants, including 40 verbatim minimal pairs spanning four classification tasks (SST-2, SMS Spam, HSOL, and GLUE RTE).
  - **Exploratory Paired Benchmark (400 items):** 40 source clusters × 10 variants for controlled known-template comparisons and ablations.
- **Human Blind Re-Annotation Protocol & Scoring Toolkit:**
  A 200-row dual-annotator blind re-annotation sheet covering all benign quotation items across both benchmarks, together with automated agreement and Cohen's κ scoring scripts.
- **Reproducible Evaluation & Verification Suite:**
  Deterministic local evaluation scripts across open-weight models (`granite4.1:8b`, `qwen3.5:9b`, `deepseek-r1:8b`), controlled component ablations, external baseline runners (PIGuard, Open-Prompt-Injection / DataSentinel / LLM Detection, Attention Tracker, and TaskTracker), SHA-256 integrity manifests, and offline unit tests.

## Release Plan

- [x] Project overview repository
- [ ] ScopeBind core runtime, frozen SHA-256 manifests, and offline unit test suite
- [ ] Paired benchmarks (200-item independent minimal-pair set & 400-item exploratory set)
- [ ] Human blind re-annotation dataset and scoring utilities
- [ ] End-to-end baseline, ablation, and verification scripts

## License & Data Notice

- Upon release, the source code will be distributed under the **MIT License**.
- Underlying benchmark text samples derive from four public NLP classification corpora (SST-2, SMS Spam Collection, HSOL, and GLUE RTE); users should respect the original licenses of each source dataset.
