# Zed Language Wiki

Zed is a general-purpose programming language in which a program's source code directly expresses its acyclic data dependency graph—enabling automatic deterministic multicore parallelization, pause-free Perceus memory management, static elimination of classic runtime bugs and security vulnerabilities, incremental DBSP execution, and interleaved checking with partial evaluation.

## Core Design Essays

- **[Motivations and Design Philosophy Behind Zed](Motivations-and-Design-Philosophy-Behind-Zed)** — Start here for a unified walkthrough of Zed's architecture: the 7-generator pure calculus, set-theoretic refinement types, failure-as-data, Perceus memory reuse, DBSP incrementality, the interleaved Check/PE compilation DAG, opt-in quantization and fast approximations, static security guarantees, and self-hosting.
- **[Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma)** — Deep dive into automatic parallelization and exact reference-counted memory management from removing mutable places.

## Repositories & Tools

- **[`zedlanguage/zed-impl`](https://github.com/zedlanguage/zed-impl)** — Public modular Rust bootstrap compiler, standalone `< 1 MB` native runtime (`zed-rt`), SSA Cranelift JIT/AOT backend, differential oracle, and scaling benchmarks.
- **[`zedlanguage/zed-dev-dag`](https://github.com/zedlanguage/zed-dev-dag)** — Standalone live interactive DAG progress viewer and agent skill powering Zed's implementation plan tracker.
