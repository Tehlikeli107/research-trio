# gpu-proof-search

## One-line pitch

An experimental system for accelerating proof search and tactic exploration with parallel and GPU-assisted candidate generation.

## Why this project fits you

This sits directly on top of your Lean, theorem proving, and GPU interests. It is unusual enough to make your profile memorable, while still being grounded in real systems work.

## Core question

Which parts of proof search are actually parallelizable, and where can GPU-style acceleration help without breaking soundness?

## Important design principle

The system must preserve trust boundaries:

- search may be heuristic and parallel
- validation must remain trusted
- all winning candidates must be checked by the theorem prover

This framing is essential. You are accelerating candidate discovery, not replacing proof checking.

## MVP

Start with CPU parallel search before GPU kernels.

Phase 1:
- generate tactic candidates in parallel
- rank candidates
- validate accepted candidates with Lean

Phase 2:
- batch feature extraction for search states
- GPU-assisted scoring or ranking

Phase 3:
- adaptive search policies based on benchmark feedback

## Potential research directions

- parallel tactic enumeration
- batched state scoring
- retrieval-augmented tactic proposals
- proof-state similarity search
- cache reuse across nearby goals

## Architecture

Suggested components:

- `frontend/`
  Connects to Lean or LeanDojo-style environments.
- `search/`
  Candidate generation and scheduling.
- `ranking/`
  Heuristic or learned scoring.
- `validation/`
  Trusted proof checker interface.
- `benchmarks/`
  Standard theorem sets and difficulty tiers.

## Suggested tech

- Python for orchestration
- Lean integration through existing tooling
- CUDA or Triton later for batched scoring kernels
- SQLite or JSONL for result logs

## Formal methods angle

The trust model should be explicit:

- untrusted candidate generation
- trusted replay and validation
- benchmarked soundness and failure reports

That lets you innovate aggressively on search while keeping formal guarantees intact.

## First practical experiment

Pick one narrow task:

- a small theorem corpus
- a fixed tactic vocabulary
- a baseline sequential search
- a parallel variant with work stealing

Measure:

- solved theorems
- mean time to proof
- candidate throughput
- wasted candidate ratio

## Repo structure

```text
gpu-proof-search/
  README.md
  pyproject.toml
  gpu_proof_search/
    frontend/
    search/
    ranking/
    validation/
    benchmarks/
  tests/
  reports/
  docs/
```

## 3 milestones

Milestone 1:
- sequential baseline
- parallel CPU candidate generator
- reproducible benchmark report

Milestone 2:
- batched feature extraction
- learned or heuristic ranker
- search trace visualization

Milestone 3:
- GPU-assisted scoring
- larger benchmark suite
- comparison against existing prover backends

## Why this can become a signature repo

This is the kind of project that immediately tells people you are not doing routine app development. It says you work on the systems frontier of formal reasoning.
