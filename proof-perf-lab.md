# proof-perf-lab

## One-line pitch

A research platform for optimization experiments where every speedup is paired with an explicit correctness check.

## Why this project fits you

This is the cleanest fusion of your three strengths:

- research workflow
- performance engineering
- formal or semi-formal verification

It also gives you infrastructure you can reuse in later repos.

## Core question

How can we make optimization work more scientific by measuring both runtime improvement and semantic preservation?

## Initial scope

Focus on transformations that are realistic, measurable, and checkable:

- algebraic simplifications
- regex or parser micro-optimizations
- loop or traversal refactors
- caching and memoization changes
- deterministic parallelization of read-heavy workloads

## MVP

The MVP should support a single transformation pipeline:

1. run baseline implementation
2. run optimized implementation
3. compare outputs on shared inputs
4. compare runtime, memory, and scaling
5. generate a report

## Architecture

Suggested modules:

- `bench/`
  Benchmark harnesses and reproducible workloads.
- `transforms/`
  Pairs of baseline and optimized implementations.
- `oracles/`
  Correctness checks, golden outputs, property tests, or equivalence checkers.
- `reports/`
  Generated markdown or JSON summaries.
- `core/`
  Shared execution and metric collection utilities.

## Suggested tech

- Python for orchestration and reporting
- Rust later if you want a faster runner
- `pytest` for correctness checks
- `pytest-benchmark` or `time.perf_counter_ns` for metrics
- JSON result schema for repeatability

## Formal methods angle

The first version does not need full theorem proving. Start with layered guarantees:

1. golden tests
2. property-based tests
3. symbolic checks where possible
4. Lean-backed proofs for selected transformations later

## First benchmark candidates

- compare sequential vs parallel GitHub API or filesystem scans
- compare compiled vs repeatedly-built regex pipelines
- compare reference vs optimized parsers for structured logs

## Repo structure

```text
proof-perf-lab/
  README.md
  pyproject.toml
  proof_perf_lab/
    core/
    bench/
    transforms/
    oracles/
    reports/
  tests/
  experiments/
  docs/
```

## 3 milestones

Milestone 1:
- one transform
- one benchmark harness
- one correctness oracle

Milestone 2:
- multiple transform families
- automatic markdown report generation
- regression tracking across runs

Milestone 3:
- Lean-backed proofs for a subset of transforms
- publication-quality benchmark artifacts

## Strong README framing

Use a README structure like:

1. problem
2. methodology
3. benchmark setup
4. correctness model
5. first results
6. roadmap

## Why this can become a signature repo

It gives you a reusable identity:
"I don't just optimize code. I measure and justify the optimization."
