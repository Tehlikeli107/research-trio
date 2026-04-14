# Research Trio

This folder captures three flagship project directions that fit your profile:

1. `proof-perf-lab`
2. `gpu-proof-search`
3. `math-kernel-lab`

Each project is designed to sit at the intersection of:

- research-driven engineering
- performance optimization
- formal methods

## Recommended order

1. Start with `proof-perf-lab`
2. Use that infrastructure to evaluate ideas in `gpu-proof-search`
3. Consolidate smaller mathematical acceleration experiments into `math-kernel-lab`

## Why this order

`proof-perf-lab` gives you the measurement and correctness backbone. Once that exists, both theorem proving experiments and accelerated math kernels can be developed with stronger discipline: benchmark baselines, reproducible runs, and explicit correctness checks.

## Portfolio narrative

These three repos together tell a coherent story:

- `proof-perf-lab`: I study optimization with correctness guarantees.
- `gpu-proof-search`: I push formal methods systems toward high-performance search.
- `math-kernel-lab`: I build accelerated research kernels for discrete mathematics and algebra.

## Shared standards

Every repo should include:

- a short problem statement
- one reproducible benchmark
- one explicit correctness oracle
- one roadmap with 3 milestones
- one "negative result" section when an experiment fails

## First 30-day execution plan

Week 1:
- create public repo for `proof-perf-lab`
- implement one benchmarkable transformation
- add one equivalence checker

Week 2:
- build experiment runner and result schema
- publish one report comparing baseline vs optimized variants

Week 3:
- create `gpu-proof-search`
- add a CPU baseline for search or tactic expansion
- add a parallel candidate generator

Week 4:
- create `math-kernel-lab`
- migrate 2 to 3 small `gpu-*` or `graph-*` ideas into modules
- publish one consolidated benchmark note

## Success criteria

After one month, you should have:

- 3 clearly named repos
- 2 public benchmark reports
- 1 correctness story per repo
- a much clearer GitHub identity
