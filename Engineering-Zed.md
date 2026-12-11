# Engineering Zed

This page describes how the **Zed** compiler, runtime, standard library, and verification toolchain are architected, ordered, verified, and engineered across [`zedlanguage/zed`](https://github.com/zedlanguage/zed) and its companion repositories.

Zed is built from day one following a principled, specification-first engineering discipline: a strictly acyclic Rust bootstrap compiler written in **"Zed-esque Rust"**—pure value-to-value dataflow passes over flat owning arenas with compact `Copy` IDs—ordered and tracked mechanically through the **`make-no-mistakes` (MNM)** planning-DAG methodology so that every crate is independently verified today and translates cleanly 1-to-1 into pure Zed during the Ring `R8` self-hosting bootstrap.

## Contents

1. [Overall Architecture and Compilation Pipeline](#1-overall-architecture-and-compilation-pipeline)
2. [Workspace Architecture (5-Layer Strictly Acyclic DAG)](#2-workspace-architecture-5-layer-strictly-acyclic-dag)
3. [Principled Build Order: Ten Nested Rings (`R0`–`R9`) and `make-no-mistakes`](#3-principled-build-order-ten-nested-rings-r0r9-and-make-no-mistakes)
4. [Verification Discipline, Hardware-PMU Scaling, and Off-DAG Cross-Review](#4-verification-discipline-hardware-pmu-scaling-and-off-dag-cross-review)
5. ["Zed-esque Rust" Engineering Standards](#5-zed-esque-rust-engineering-standards)
6. [Pure-Zed Self-Hosting and Multi-Target Ecosystem](#6-pure-zed-self-hosting-and-multi-target-ecosystem)

---

## 1. Overall Architecture and Compilation Pipeline

Every Zed program flows through a deterministic, acyclic pipeline backed by one canonical intermediate representation (`ZIR`):

```text
Source (.zed)
  -> zed-syntax   (PEG-verified lexer, Pratt arena parser, 110-col CanonFmt)
  -> zed-resolve  (lexical scopes, acyclic unit DAG, capability grants, @hash)
  -> zed-check <-> zed-stage
                  (interleaved bidirectional set-theoretic typing, O(n log n)
                   domains, narrowing, PerceusResource/idempotentWrite effects,
                   ChangeStratum reactivity, and compile-time mix staging)
  -> zed-zir      (canonical RVSDG IR, alpha-invariant BLAKE3 hashes,
                   post-spec tree-shaking, dominator contification, Perceus RC)
  -> zed-opt      (28 algebraic laws, Weld fusion, loop/init hoisting, e-graph
                   saturation, balanced-tree reductions, certificate emission)
  -> zed-verify   (tiny-TCB certificate checker + Lean 4 --trust=0 proofs)
  -> zed-codegen  (multi-tier @intrinsic dispatch, 6-tier IntervalSet/LUT,
                   Cranelift JIT/AOT + LLD, MLIR/LLVM, Wasm, CUDA/Vulkan GPU)
  -> zed-rt       (standalone < 1 MB exact RC runtime, work-stealing scheduler,
                   ZEDRLOG3 Merkle replay, capability-gated Linux PMU port)
```

Three architectural boundaries are enforced mechanically across the workspace:

1. **Standalone Runtime Isolation (`zed-rt`)**: `zed-rt` has **zero dependencies on any compiler crate**. Compiled AOT executables link only `zed-rt`, produce stripped binaries under `1 MB`, contain zero compiler symbols, and assert exact `live_objects() == 0` teardown.
2. **Independent Tiny-TCB Certificate Verification (`zed-verify` + Lean 4)**: `zed-verify` depends only on Layer-0 foundation primitives and `zed-zir`—it is mechanically forbidden by `xtask check-dag` from depending on `zed-opt`, `zed-check`, `zed-domains`, or `zed-stage`. Algebraic rewrites, fusion plans, `TraceOrderCert` acyclicity proofs, and arithmetic certificates are validated independently by `zed-verify`, with core soundness theorems machine-checked in Lean 4 (`lean --trust=0 -DwarningAsError=true`) under [`verify/lean/ZedVerify.lean`](https://github.com/zedlanguage/zed/blob/main/verify/lean/ZedVerify.lean).
3. **4-Way (and Multi-Target) Differential Oracle**: End-to-end programs are validated for bit-identical equivalence across four core execution modes:
   - `zed-kernel` (the small trusted 7-generator definitional evaluator: `fam`, `reindex`, `discard`, `fold`, `fix`, `gen`, `port`),
   - Pre-PE Cranelift JIT,
   - Post-PE Cranelift JIT, and
   - Standalone stripped AOT ELF executables (`< 1 MB`, `0` compiler symbols, `live_objects() == 0`),
   extended to 5-way parity on WebAssembly (`wasmtime` + V8 `node`) and 6-tier parity on MLIR/LLVM + live CUDA and Vulkan/SPIR-V GPUs.

---

## 2. Workspace Architecture (5-Layer Strictly Acyclic DAG)

Every crate dependency flows strictly downward across 22 workspace crates, verified mechanically on every change by `cargo run -p xtask -- check-dag`:

| Layer | Crates | Role |
|---|---|---|
| **Layer 0** | `zed-span`, `zed-intern`, `zed-hash`, `zed-num`, `zed-diag`, `zed-ds` | Zero/minimal-dep foundation: `Copy` spans & `SymId` interner, framed BLAKE3 content addressing, exact `Int`/`Rat`/`CanonF64`, 4-part structured diagnostics & complete offline rule catalog, flat arenas & graph algorithms. |
| **Layer 1** | `zed-syntax`, `zed-kernel`, `zed-domains`, `zed-zir` | PEG lexer, arena AST & 110-col `CanonFmt`; trusted 7-generator kernel evaluator; exact `O(n log n)` intervals, congruences & UTVPI relational domains; canonical RVSDG ZIR, tree-shaking, contification & Perceus RC planner. |
| **Layer 2** | `zed-types`, `zed-resolve`, `zed-check` | Hash-consed set-theoretic type arena & facet/unit lattice; lexical & acyclic multi-unit resolver with capability grants & `@hash` pins; local bidirectional checker, `PerceusResource`/`idempotentWrite` inference & AST-to-ZIR elaborator. |
| **Layer 3** | `zed-stage`, `zed-opt`, `zed-verify` | Interleaved `mix` partial evaluation & `ChangeStratum` reactivity planner; certificate-emitting algebraic/fusion/hoist/e-graph optimizer; independent zero-shared-code verifier. |
| **Layer 4** | `zed-rt`, `zed-codegen`, `zed-driver`, `zedc` | Standalone minimal RC runtime (zero compiler deps); multi-tier Cranelift/MLIR/LLVM/Wasm/GPU codegen & LLD linking; incremental `CompileDag` driver, inverse-Futamura live-eval/live-patch engine & prelude linker; full `zedc` CLI (`fmt`, `check`, `run`, `build`, `test`, `bench`, `doc`, `lsp`, `mcp`, `repl`, `explain`, `spec`, `context`, `diff`, `check-exe`). |
| **Tooling** | `zed-benchkit`, `xtask` | Strict `O(n log n)` 1x-vs-8x hardware-PMU scaling harness (`<= 9.0x` preferred / `< 10.5x` hard ceiling); typed Rust workspace DAG & hygiene CLI. |

### Repository & Ecosystem Layout

[`zedlanguage/zed`](https://github.com/zedlanguage/zed) is self-contained:

- [`design/`](https://github.com/zedlanguage/zed/blob/main/design/README.md) — Authoritative 7-part, 32-chapter specification plus [`ZED_AUTHORING_PROMPT.md`](https://github.com/zedlanguage/zed/blob/main/design/ZED_AUTHORING_PROMPT.md).
- [`docs/plan_dag.md`](https://github.com/zedlanguage/zed/blob/main/docs/plan_dag.md) — Live milestone DAG covering all 10 rings, 76 macro goals, and 381 fine-grained module sub-tasks.
- [`RUST_STANDARDS.md`](https://github.com/zedlanguage/zed/blob/main/RUST_STANDARDS.md) — Mandatory coding, ownership, complexity, coverage, and lint standards.
- [`verify/lean/`](https://github.com/zedlanguage/zed/tree/main/verify/lean) — Machine-checked Lean 4 (`--trust=0`) soundness proofs for `zed-verify`.
- [`zed/`](https://github.com/zedlanguage/zed/tree/main/zed) — PEG grammars (`grammar/`), embedded prelude (`prelude/`), 31-program falsification corpus (`corpus/`), pure-Zed self-hosting compiler (`selfhost/`), pure-Zed native backends (`backend/{x64_full,arm64_full,wasm_full,gpu_full}/`), ecosystem libraries (`lib/`), and tooling (`tooling/`).
- [`docs/site/`](https://github.com/zedlanguage/zed/tree/main/docs/site) — Interactive breadth-first documentation site with live Wasm-backed reactive playgrounds and visualizers.
- [`editors/textmate/`](https://github.com/zedlanguage/zed/tree/main/editors/textmate) — GitHub-Linguist-ready TextMate grammar (`zed.tmLanguage.json`).

Companion repositories in the `zedlanguage` organization:

- **[`zedlanguage/make-no-mistakes`](https://github.com/zedlanguage/make-no-mistakes)** — Standalone planning-DAG methodology and live interactive visualizer (`http://127.0.0.1:4317`) governing `docs/plan_dag.md`.
- **[`zedlanguage/libzed`](https://github.com/zedlanguage/libzed)** — 8-domain pure-Zed standard library (`core`, `math`, `algo`, `text`, `sys`, `proto`, `codec`, `vfs`) with full unit and hardware-PMU benchmark suites.
- **[`zedlanguage/zed-benchmarks`](https://github.com/zedlanguage/zed-benchmarks)** — Cross-language benchmark suite comparing native Zed against C, C++, Rust, Go, Java, Julia, and Python across 8 multi-domain workloads.

---

## 3. Principled Build Order: Ten Nested Rings (`R0`–`R9`) and `make-no-mistakes`

Zed is designed and implemented bottom-up in **10 strictly nested architectural rings** (`R0` through `R9`), managed with the **`make-no-mistakes` (MNM)** planning-DAG discipline. Every outer ring strictly extends all inner rings without invalidating earlier invariants or bypassing lower layers (`P13` Layer Monotonicity).

The entire plan lives in one version-controlled Markdown DAG ([`docs/plan_dag.md`](https://github.com/zedlanguage/zed/blob/main/docs/plan_dag.md): **76 macro goals** and **381 module sub-tasks**). On every build, `cargo run -p xtask -- check-dag` mechanically verifies that:

- Both the macro DAG and all 76 internal module sub-DAGs are **strictly acyclic**,
- Every `Level` equals exact longest-path depth from the roots,
- Every `Needs` edge set is **transitively reduced** (zero redundant edges),
- No dependency skips an intermediate architectural ring (`ring(B) <= ring(A) + 1`), and
- Every milestone moves strictly through verified state transitions (`Pending` -> `Active` -> `Verifying` -> `Done`, with out-of-scope hardware targets cleanly marked `Deferred`).

| Ring | Scope | Key Deliverables | Status |
|---|---|---|---|
| **R0** | Foundation & Kernel | 5-layer workspace DAG, `zed-span`, `zed-intern`, `zed-hash`, `zed-num`, `zed-diag`, `zed-ds`, PEG grammar & parser, 7-generator `zed-kernel`, `zed-benchkit`, `xtask`. | Complete |
| **R1** | Core Pure Language & Native JIT/AOT | Exact interval/congruence/UTVPI relational domains, hash-consed set-theoretic types, RVSDG `zed-zir` + Perceus RC planner, bidirectional checker, interleaved PE foundation, `< 1 MB` `zed-rt`, Cranelift JIT/AOT + LLD, 4-way differential oracle. | Complete |
| **R2** | Data Modeling, Match & Modules | Structural structs, width subtyping, `with` updates, UFCS & overloads, algebraic unions & exhaustive narrowing `match`, acyclic units with capability grants & `@hash` pinning, Zed prelude, contified tail calls. | Complete |
| **R3** | Collections, Joins & Multicore Parallelism | Persistent vectors, ropes, `Map`/`Set`, PAM weight-balanced augmented trees, prefix scans, 3-region relational joins, canonical balanced-tree & compensated float folds, 28 algebraic laws + Weld fusion, sealed `zed-verify` + Lean 4 `--trust=0`, heartbeat work-stealing scheduler. | Complete |
| **R4** | Generations, Loops, Recursion & Reuse | Acyclic DAG generations & loops (`initial`, `::frames[-k]`, `while`/`until`/`break`), `.patch`/`.splice`, wavefront skewing, regular recursive `mu`-types, `TerminationCert`, Perceus reuse, Value-Hole TRMC, Frame Callables, iterative `DropQueue`, recursive deforestation. | Complete |
| **R5** | Streams, Waves, Ports & DBSP | Capability ports (`stdio`, `fs`, `clock`, `process`, `net`, structured logging) & test doubles, lossless binary/text codecs, Z-set deltas, `z^-1` delay & wave scheduler, DBSP incremental operators, `@memoized` fact-address cache, 27 core corpus + 20 Power Gallery programs. | Complete |
| **R6** | Facets, Units, Linear Algebra & Proofs | Physical units & user facets, taint/capability/ordering & opt-in quantization/precision-tradeoff facets (strict IEEE `f64` default), `@cryptosafe` hardware DIT/DOIT, tensors & linear algebra, symbolic/AD differentiation, `@ensure`/`@invariant` discharge ladder, FPTaylor static error-bound proofs, `zed.proof --replay-only`. | Complete |
| **R7** | Staging, E-Graph, SIMD & C FFI | Cross-compiler optimization survey, memoized `mix` partial evaluation, certificate-emitting congruence-closure e-graph, Dual-Strategy Lowering & CPU SIMD, symmetric `O(N)` DAG-preserving C FFI, embedded bijective PEG user grammars (all 31 corpus programs). | Complete |
| **R8** | `libzed` Core & Self-Hosting Bootstrap | 8-domain `libzed` standard library + capability-gated `Pmu` port, 1-to-1 pure-Zed port of all finalized compiler crates (`zed/selfhost/`), real native `stage1 -> stage2 == stage3` hermetic fixpoint, Wheeler DDC & TCB audit. | Active |
| **R9** | Tooling, Extra Targets, Polish & Benchmarks | Inverse-Futamura live-evolving runtime, incremental `zedc lsp`/`mcp`/REPL/debugger/ZedDoc, Wasm32/WasmGC/SIMD128, MLIR/LLVM + live CUDA/Vulkan multi-block GPU/DLPack/Ozaki II, pure-Zed native backends, EOP workflows, `DotAssign` canonicalization, `@intrinsic`/`IntervalSet`/LUT lowering, verification-hardening CLI, and 8-language `zed-benchmarks`. | Active |

*(Active hardware targets for the current milestone are multicore CPUs with pthreads, WebAssembly, MLIR/LLVM, and CUDA/Vulkan GPUs; FPU-less MCU, HDL synthesis, and distributed cluster execution are cleanly marked `Deferred` in `docs/plan_dag.md`.)*

### Live DAG Tracking with `make-no-mistakes`

Progress across all 10 rings and their 76 internal sub-DAGs is visualized and validated live using [`make-no-mistakes`](https://github.com/zedlanguage/make-no-mistakes):

```bash
node ../make-no-mistakes/src/server.ts --repo . --plan docs/plan_dag.md --port 4317
```

Opening `http://127.0.0.1:4317` renders the interactive layered DAG, highlights the ready frontier, surfaces critical paths and dependencies, and validates graph structure in real time.

---

## 4. Verification Discipline, Hardware-PMU Scaling, and Off-DAG Cross-Review

Every verified wave must satisfy a comprehensive, automated quality bar before landing on `main`:

- **Static & Formal Checks**:
  - `cargo fmt --all -- --check`
  - `cargo run -p xtask -- check-dag`
  - `cargo clippy --workspace --all-targets --all-features -- -D warnings`
  - `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --all-features`
  - `lean --trust=0 -DwarningAsError=true verify/lean/ZedVerify.lean`
- **Tests, Mutation Checking & `>= 95.0%` Coverage**:
  - Zero failed and zero `#[ignore]`d unit, integration, and doc tests, plus executable Zed documentation checks (`zedc doc --test --document-private --strict-links --dot-assign`).
  - Consolidated `--all-features` `llvm-cov` coverage requiring **`>= 95.0%` unrounded per-file** across regions, functions, and lines.
  - Boundary and formal-spec mutation testing (`zedc test --mutate`), adversarial boundary/fault probing (`--distrust`, `--hostile`, `--fault-all`), and the 31-program falsification corpus + `zed-evals` zero-shot learnability harness.
- **4-Way (and Multi-Target) Differential Parity**:
  - Bit-identical outputs across `zed-kernel`, Pre-PE JIT, Post-PE JIT, and stripped AOT ELF (`< 1 MB`, `0` compiler symbols, `0` RPATHs, `live_objects() == 0`), plus 5-way Wasm (`wasmtime`/`node`) and 6-tier MLIR/LLVM/CUDA/Vulkan GPU parity.
- **Hardware-PMU `1x -> 8x` Dual-Metric Scaling (`zed-benchkit` & `zedc bench --require-pmu`)**:
  - Every compiler pass, runtime primitive, and pure-Zed standard-library algorithm runs at `1x` vs `8x` input scale under pinned Linux `perf_event_open` hardware counters (`ZED_BENCH_REQUIRE_PMU=1`, `--profile bench-test -- --test-threads=1`, rejecting counter multiplexing fail-closed) measuring both `RetiredInstructions` and heap-allocated bytes:
    - `O(n)` / `O(n log n)`: `<= 9.0x` preferred, `< 10.5x` hard ceiling,
    - `O(log n)`: `<= 2.0x`,
    - `O(1)`: `<= 1.5x` with `BytesExpectation::ExpectZero` (`0 -> 0 B`).
  - All fixture setup and teardown execute strictly outside measured closures, and every scaling suite includes mandatory negative controls (`WorkLimitExceeded`, `UnexpectedAllocation`, `SublinearLimitExceeded`, guarded with `black_box`) proving every check can genuinely fail.

### Off-DAG Pipelined `N-1` Independent Cross-Review

Deep adversarial cross-reviews run **off-DAG, pipelined one ring behind active implementation**: as soon as Ring `R(k)` clears its own correctness, coverage, differential parity, and hardware-PMU scaling gates, implementation advances immediately into `R(k+1)` while independent blind reviewers audit every crate, pure-Zed module, test, and benchmark in `R(k)`.

- Every finding is independently evaluated and reproduced against actual source, `design/`, and `RUST_STANDARDS.md`—no claim is accepted at face value.
- Confirmed defects are back-patched concurrently with forward work, verified across all downstream suites and hardware-PMU benchmarks, and re-reviewed in blind confirmatory rounds until all reviewers reach unanimous `VERDICT: READY`.
- **Mandatory Audit Regression Rule**: Whenever a review uncovers a confirmed defect, that proves the existing tests or benchmarks missed it. Every confirmed fix therefore adds a dedicated, non-vacuous regression unit test and/or hardware-PMU scaling benchmark reproducing that exact defect class.

---

## 5. "Zed-esque Rust" Engineering Standards

All bootstrap code adheres to [`RUST_STANDARDS.md`](https://github.com/zedlanguage/zed/blob/main/RUST_STANDARDS.md), engineered simultaneously for fast, auditable Rust today and clean 1-to-1 translation into pure Zed:

- **Flat Owning Arenas & `Copy` IDs**: Compiler graphs, ASTs, types, domains, and ZIR nodes live in flat owning arenas indexed by compact `Copy` `u32` handles. Zero borrow-checker `.clone()`, `Rc`, `Arc`, `RefCell`, `Cell`, `Mutex`, `RwLock`, `thread_local!`, or `OnceLock` workarounds in compiler crates; tree and graph traversals use explicit heap-backed iterative worklists so arbitrarily deep inputs never overflow the native call stack.
- **Pure Value-to-Value Dataflow Passes**: Every compiler pass takes immutable references to upstream arenas and returns a deterministic output value plus structured diagnostics (`DiagBag`), with zero hidden global state.
- **Strict `O(n log n)` Ceiling & Deterministic Structural Refusal**: Default worst-case complexity ceiling of `O(n log n)` across compiler and runtime passes. Zero silent behavior-changing timeouts or heuristic cutoffs—any construct outside the tractable polynomial fragment yields a deterministic structural refusal diagnostic with a verified repair menu.
- **Strict Lints & Minimal `unsafe` Surface**: Workspace-wide `unsafe_code = "forbid"`, `unwrap_used = "deny"`, `expect_used = "deny"`, `panic = "deny"`, `allow_attributes = "deny"`, and zero interior-mutability exemptions. Narrow `#[expect(unsafe_code, reason = "...")]` blocks with explicit `// SAFETY:` proofs are restricted strictly to low-level runtime memory/PMU management (`zed-rt`) and native machine-code boundaries (`zed-codegen`).
- **Modular Size & Formatting Discipline**: Production `.rs` and `.zed` files stay at or below 500 lines and production functions at or below 80 lines, with canonical 110-column formatting (`cargo fmt` for Rust; non-configurable `zedc fmt` for Zed).
- **Fast Incremental Builds**: `opt-level = 0` in `dev`, LLD linking, shared content-addressed Rust build caching, modular crate boundaries, and zero `dylib` workarounds.

---

## 6. Pure-Zed Self-Hosting and Multi-Target Ecosystem

Because every Rust bootstrap crate follows the "Zed-esque Rust" flat-arena discipline, self-hosting (`R8`) is a direct, mechanical 1-to-1 translation rather than a rewrite:

1. **Finalized-Rust-First Porting**: Each pure-Zed compiler mirror under `zed/selfhost/` is synchronized mechanically against its finalized, `>= 95%`-covered, hardware-PMU-benchmarked, and cross-reviewed Rust counterpart, verified for exact Rust-vs-Zed differential parity and `< 1 MB` 4-way AOT execution.
2. **Real Native Bootstrap & Diverse Double-Compiling (DDC)**: The standalone pure-Zed `stage1` driver compiles `stage2`, `stage2` compiles `stage3` under hermetic `PATH=/nonexistent` invariance, and `stage2` and `stage3` must match byte for byte—paired with Wheeler Diverse Double-Compiling and structured `scope`/`premises` TCB reporting.
3. **Retiring the Bootstrap Host**: Once the self-hosted fixpoint and full 3-repository ecosystem (`zed`, `libzed`, `zed-benchmarks`) pass every parity, documentation, and pinned cross-language benchmark check, the self-hosted Zed compiler becomes the sole canonical implementation.
