# Zed Language Wiki

Zed is a general-purpose programming language in which a program's source code directly expresses its acyclic data dependency graph—enabling automatic deterministic multicore parallelization, pause-free Perceus memory management, static elimination of classic runtime bugs and security vulnerabilities, incremental DBSP execution, and unified compile-time partial evaluation.

## Language Specification & Reference Documentation

- **[Zed Language Specification & Architecture (`design/`)](https://github.com/zedlanguage/zed/tree/main/design)** — Complete 7-part, 32-chapter authoritative language specification and compiler/runtime documentation in the main repository (covering philosophy and power gallery, lexical & PEG surface grammar, 7-generator core semantics, set-theoretic types/domains/refinements, facets/units/linear algebra/AD/verification, Perceus memory management, unified reactivity & staging, inverse-Futamura live evolution, tooling, and self-hosting architecture).

## Core Design & Engineering Essays

- **[Motivations and Design Philosophy Behind Zed](Motivations-and-Design-Philosophy-Behind-Zed)** — Start here for a unified walkthrough of Zed's architecture: the 7-generator pure calculus, set-theoretic refinement types, failure-as-data, Perceus memory reuse, DBSP incrementality, compile-time staging, opt-in quantization and fast approximations, static security guarantees, and self-hosting.
- **[Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma)** — Deep dive into automatic parallelization and exact reference-counted memory management from removing mutable places.
- **[Engineering Zed](Engineering-Zed)** — How Zed is being built: the 5-layer strictly acyclic 22-crate workspace DAG, compilation pipeline, ten nested architectural rings (`R0`–`R9`), live DAG tracking via `make-no-mistakes`, verification discipline, and "Zed-esque Rust" engineering standards.

## Repositories & Tools

- **[`zedlanguage/zed`](https://github.com/zedlanguage/zed)** — Public modular Rust bootstrap compiler, complete language specification ([`design/`](https://github.com/zedlanguage/zed/tree/main/design)), standalone `< 1 MB` native runtime (`zed-rt`), SSA Cranelift JIT/AOT backend, Lean 4 certificate proofs, differential oracle, and hardware-PMU scaling benchmarks.
- **[`zedlanguage/libzed`](https://github.com/zedlanguage/libzed)** — Standard library of the Zed programming language *(placeholder repository — scheduled to be built out alongside the compiler bootstrap)*.
- **[`zedlanguage/make-no-mistakes`](https://github.com/zedlanguage/make-no-mistakes)** — Standalone live interactive DAG progress viewer and agent skill powering Zed's implementation plan tracker.
