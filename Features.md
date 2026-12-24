## Overview

**Zed** is a general-purpose, pure-Zed self-hosted dataflow programming language built on one foundational premise: **forbidding the ability to read the "current" value of a mutable place turns every program into an explicit, acyclic value-dependency DAG**. Every binding has one precise origin and identity that never changes, every pure subgraph is referentially transparent, all memory management is implicit, and every program has one exact mathematical semantics across interpreters, multicore CPUs, GPUs, WebAssembly, C libraries, and beyond.

This guide opens with a topical index of Zed's **Key Features** — each linking directly to a detailed subsection below — followed by the complete architectural deep dives covering universal partial evaluation, zero-aliasing Perceus memory, automatic DP/wavefront parallelization, polynomial Lean 4–backed verification, set-theoretic types, numerics, units, AD, hardware targets, and the 3-binary (`zedc` / `zedi` / `zedsh`) toolchain.

---

## Key Features

### Memory Safety, Purity & Concurrency

* [**Guaranteed memory safety**](https://github.com/ZedPL/zedc/wiki/Features#guaranteed-memory-safety): Lean 4–proven memory safety with no cantankerous borrow checker, no garbage collector, and no `malloc`/`free`.
* [**Extremely memory efficient**](https://github.com/ZedPL/zedc/wiki/Features#extremely-memory-efficient): frees memory the instant it is no longer needed, mutates uniquely owned structures in place, and elides intermediate heap allocations by fusing producers and consumers directly in CPU registers.
* [**Automatically parallelizes all code**](https://github.com/ZedPL/zedc/wiki/Features#automatically-parallelizes-all-code): generates race-free code that optimally parallelizes across all available cores, whether CPUs, GPUs, or beyond (FPGAs/HDL and future clusters).
* [**Bit-identical determinism across core counts**](https://github.com/ZedPL/zedc/wiki/Features#bit-identical-determinism-across-core-counts): guarantees bit-for-bit identical output whether run on 1 core or 64, including canonical balanced-tree floating-point reductions.
* [**Speculative parallel execution with instant cancellation**](https://github.com/ZedPL/zedc/wiki/Features#speculative-parallel-execution-with-instant-cancellation): runs short-circuit booleans (`&&&`/`|||`) and collection searches (`.any`/`.all`/`.find`) concurrently and cancels losing work the instant an earlier witness decides the outcome.
* [**Built-in spreadsheet-style incrementality**](https://github.com/ZedPL/zedc/wiki/Features#built-in-spreadsheet-style-incrementality): compiles `@memoized` queries into incremental DBSP differential dataflow graphs that recompute only the affected $O(|\Delta|)$ dirty slice with early cutoff.
* [**Persistent value semantics with O(1) structural sharing**](https://github.com/ZedPL/zedc/wiki/Features#persistent-value-semantics-with-o1-structural-sharing): compares mathematical values rather than pointers, sharing multi-gigabyte collections across tasks in $O(1)$ with copy-on-write safety and zero defensive copies.
* [**Deterministic resource cleanup without try/finally**](https://github.com/ZedPL/zedc/wiki/Features#deterministic-resource-cleanup-without-tryfinally): closes files, sockets, GPU handles, and transactions automatically at exact last use with idempotent latches and compile-time `mustConsume` protocol checks.
* [**Zero-cost time-travel debugging and deterministic replay**](https://github.com/ZedPL/zedc/wiki/Features#zero-cost-time-travel-debugging-and-deterministic-replay): exposes every loop's full state history (`::frames`) at `0 B` cost unless read, alongside bit-exact external port replay and live hot-swap reconciliation.

### Performance & Automatic Optimization

* [**Beats gcc -O3 without unsafe or -ffast-math**](https://github.com/ZedPL/zedc/wiki/Features#beats-gcc--o3-without-unsafe-or--ffast-math): outperforms `gcc -O3 -march=native -flto` on pinned hardware-PMU benchmarks under strict IEEE-754 semantics with zero manual memory management.
* [**Naive recursion compiled into optimal DP and parallel wavefronts**](https://github.com/ZedPL/zedc/wiki/Features#naive-recursion-compiled-into-optimal-dp-and-parallel-wavefronts): automatically lowers exponential recursive Fibonacci or Levenshtein edit distance into $O(\log n)$ matrix exponentiation, $O(1)$-space register loops, or multicore tiled SIMD wavefronts.
* [**Universal partial evaluation replacing macros, constexpr, and #ifdef**](https://github.com/ZedPL/zedc/wiki/Features#universal-partial-evaluation-replacing-macros-constexpr-and-ifdef): evaluates any pure function at compile time over values or abstract domains, tree-shaking unselected OS/ISA platform guards to `0 B` with zero `#ifdef` bit-rot.
* [**Automatic loop vectorization, hoisting, and algebraic parallelization**](https://github.com/ZedPL/zedc/wiki/Features#automatic-loop-vectorization-hoisting-and-algebraic-parallelization): hoists loop-invariant reductions ($O(N^2) \to O(N)$), eliminates hot integer modulo via branchless wraparound SIMD, lowers finite-state loops to $O(\log n)$ prefix scans, and scalar-replaces nested records.
* [**Zero-copy layout and swizzle transformations**](https://github.com/ZedPL/zedc/wiki/Features#zero-copy-layout-and-swizzle-transformations): expresses matrix transposes, NHWC↔NCHW flips, AoS↔SoA transforms, and bank-conflict-free GF(2) XOR swizzles as `#hint` combinators copying `0 B`.
* [**Fast, low-RAM self-hosted compilation and tiny binaries**](https://github.com/ZedPL/zedc/wiki/Features#fast-low-ram-self-hosted-compilation-and-tiny-binaries): self-compiles in seconds at a fraction of LLVM's memory footprint, guarantees deterministic `jobs=1 == jobs=N` parallel builds, and emits stripped executables down to `536 B`–`< 1 MB`.
* [**Statically checked Big-O complexity contracts and PMU scaling gates**](https://github.com/ZedPL/zedc/wiki/Features#statically-checked-big-o-complexity-contracts-and-pmu-scaling-gates): verifies `@cost(O(...))` complexity contracts statically and catches asymptotic or allocation regressions mechanically with hardware-PMU `1× → 8×` scaling assertions.

### Type System, Verification & Security

* [**Deterministic polynomial static verification backed by Lean 4**](https://github.com/ZedPL/zedc/wiki/Features#deterministic-polynomial-static-verification-backed-by-lean-4): proves bounds, overflow, division-by-zero, exhaustiveness, relational offsets, and loop invariants in predictable $O(n \log n)$ time with zero SMT timeouts, backed by `2,241+` zero-trust Lean 4 kernel theorems.
* [**Explicit, unignorable failure handling with zero null or exceptions**](https://github.com/ZedPL/zedc/wiki/Features#explicit-unignorable-failure-handling-with-zero-null-or-exceptions): surfaces fallible outcomes as typed failure atoms (`#outOfBounds`, `#notFound`, `#lost`) handled in one `else` clause with explicit `@sentinel` discipline and zero silent `-1` sentinels.
* [**Set-theoretic types and one unified mapping law**](https://github.com/ZedPL/zedc/wiki/Features#set-theoretic-types-and-one-unified-mapping-law): unifies functions, arrays, strings, maps, tensors, and $O(1)$ bijective maps (`K <-> V`) with full unions, intersections, complements, refinements, and zero-tag spare-bit atom packing.
* [**Structural algebraic traits without global coherence hazards**](https://github.com/ZedPL/zedc/wiki/Features#structural-algebraic-traits-without-global-coherence-hazards): passes law-checked algebraic interfaces (`Monoid`, `CommRing`, `Field`) as ordinary values with zero orphan-rule conflicts or unsound floating-point instances.
* [**Compiler-verified constant-time cryptography**](https://github.com/ZedPL/zedc/wiki/Features#compiler-verified-constant-time-cryptography): proves end-to-end across all callees under `@cryptosafe` that no branch, memory address, or variable-time instruction depends on secrets, lowering to branchless selects, hardware DIT, and automatic return wiping.
* [**End-to-end taint tracking and capability-based security**](https://github.com/ZedPL/zedc/wiki/Features#end-to-end-taint-tracking-and-capability-based-security): blocks untrusted data from reaching SQL, template, regex, or process sinks without an explicit `@sanitizer` (`0 B` runtime cost) and eliminates ambient OS authority via manifest port grants.
* [**Compile-time idempotency verification for safe retries**](https://github.com/ZedPL/zedc/wiki/Features#compile-time-idempotency-verification-for-safe-retries): tracks genuine write idempotency (`1 == 2`) across calls so `retry` and `hedge` work safely while statically rejecting unsafe retries of non-idempotent writes.
* [**Nanosecond monotonic timers and immutable cryptographic Random**](https://github.com/ZedPL/zedc/wiki/Features#nanosecond-monotonic-timers-and-immutable-cryptographic-random): pairs low-overhead OS-native nanosecond timers with value-threaded `Random.from_seed` (splittable Xoshiro256++) and `Random.system` (ChaCha20 CSPRNG with NIST SP 800-90B entropy health monitoring).

### Math, Numerics & Scientific Computing

* [**Zero-cost compile-time physical units and affine temperatures**](https://github.com/ZedPL/zedc/wiki/Features#zero-cost-compile-time-physical-units-and-affine-temperatures): enforces full dimensional analysis across `948` SI, IEC, affine (`°C` vs. `K`), quantity-kind, and logarithmic units at compile time and erases to `0 B` at runtime.
* [**First-class automatic differentiation and symbolic calculus**](https://github.com/ZedPL/zedc/wiki/Features#first-class-automatic-differentiation-and-symbolic-calculus): builds forward/reverse AD (`grad`, `jvp`, `vjp`, `hvp` with Revolve checkpointing) and symbolic differentiation, integration, simplification, and SAT minimization directly into the language with automatic unit propagation.
* [**Native N-D tensors and all four Hurwitz division algebras**](https://github.com/ZedPL/zedc/wiki/Features#native-n-d-tensors-and-all-four-hurwitz-division-algebras): provides $k$-dimensional tensors `[T; d1, ..., dk]` with per-axis units alongside exact `real`, `complex`, `quat`, and `oct` algebras honoring non-commutativity and non-associativity.
* [**Exact unbounded numbers, strict IEEE-754 floats, and 15 AI/GPU formats**](https://github.com/ZedPL/zedc/wiki/Features#exact-unbounded-numbers-strict-ieee-754-floats-and-15-aigpu-formats): combines overflow-free `int`/`rat` and strictly bit-identical `<= 0.5 ULP` IEEE floats with `f128` down to `f4e2m1`/`bf16`/`fp8`/`e8m0`, sub-byte integers (`i1..=i128`, `t1_58`), Taylor-proved `@approx`, and Ozaki II `fp64` emulation.
* [**Automatic algebraic property discovery**](https://github.com/ZedPL/zedc/wiki/Features#automatic-algebraic-property-discovery): derives associativity, commutativity, idempotence, distributivity, injectivity, and monotonicity automatically per operator and carrier to license parallel trees, scans, and fixpoints safely.

### Targets, Cross-Compilation & Interop

* [**Zero-SDK any-to-any cross-compilation across OSes and ISAs**](https://github.com/ZedPL/zedc/wiki/Features#zero-sdk-any-to-any-cross-compilation-across-oses-and-isas): builds binaries for any Linux, macOS, Windows, or WASI target from any host with built-in ELF64, Mach-O 64 (ad-hoc signed, zero Xcode required), PE32+, and Wasm linkers.
* [**Native GPU, WebAssembly, FPGA/HDL, and microcontroller backends**](https://github.com/ZedPL/zedc/wiki/Features#native-gpu-webassembly-fpgahdl-and-microcontroller-backends): targets CUDA PTX, Vulkan/WebGPU SPIR-V, and Wasm32/WASI, plus pure-Zed SystemVerilog/FIRRTL HDL and Cortex-M/RV32IMAC/AVR8 MCU backend packages, with partitioned `#cluster` execution on the roadmap.
* [**Safe C FFI isolation and symmetric C library export**](https://github.com/ZedPL/zedc/wiki/Features#safe-c-ffi-isolation-and-symmetric-c-library-export): exports C11/C++11 libraries (`--c-library`) with single-arena DAG marshaling and isolates untrusted C `@foreign` libraries in Landlock/seccomp child processes surfacing crashes cleanly as `#lost`.
* [**Declarative lossless bidirectional binary and text codecs**](https://github.com/ZedPL/zedc/wiki/Features#declarative-lossless-bidirectional-binary-and-text-codecs): compiles one `struct ... grammar` specification via partial evaluation into both a zero-allocation native parser and serializer guaranteed to round-trip losslessly.

### Toolchain, Shell & AI-Ready Developer Experience

* [**Unified compiler, interpreter/JIT, and shell toolchain**](https://github.com/ZedPL/zedc/wiki/Features#unified-compiler-interpreterjit-and-shell-toolchain): ships multi-call `zedc`, `zedi`, and `zedsh` binaries for AOT builds, instant scripting/REPL, and safe structured `|` pipelines with portable Unix-structured Windows paths (`/c/...`) across 16 install channels.
* [**Built-in LSP-backed MCP server with one-command AI harness install**](https://github.com/ZedPL/zedc/wiki/Features#built-in-lsp-backed-mcp-server-with-one-command-ai-harness-install): bundles a 20-tool semantic MCP server and embedded language specification installed across all AI agent harnesses via `zedc mcp install`, letting LLMs write verified Zed code with zero pre-training data.
* [**Incremental RP-DAG LSP, VS Code extension, HTML API docs, and typed AST search**](https://github.com/ZedPL/zedc/wiki/Features#incremental-rp-dag-lsp-vs-code-extension-html-api-docs-and-typed-ast-search): delivers zero-recompute dirty-cone LSP updates, clickable `[symbol]`/`[param]` hyperlinks in both IDE and generated HTML API docs (`zedc doc`), `OptFallback` optimization telemetry, and whole-codebase `${var:kind}` AST search.
* [**Built-in adversarial testing, VOPR fault simulation, and concolic fuzzing**](https://github.com/ZedPL/zedc/wiki/Features#built-in-adversarial-testing-vopr-fault-simulation-and-concolic-fuzzing): integrates deterministic property testing, mutation auditing (`--mutate`), VOPR fault simulation (`zedc sim`), Quartz multi-core profiling (`zedc profile`), and pure-Zed SMT fuzzing directly into `zedc`.
* [**Hermetic trusting-trust-resistant pure-Zed self-hosting**](https://github.com/ZedPL/zedc/wiki/Features#hermetic-trusting-trust-resistant-pure-zed-self-hosting): compiles itself with zero Rust to a byte-identical three-stage fixpoint verified by Wheeler Diverse Double-Compiling (DDC) with 4-way semantic parity across interpreter, JIT, optimized JIT, and AOT native binaries.

---

## Feature Deep Dives

### Guaranteed Memory Safety

Zed achieves Rust-grade memory safety — zero use-after-free, zero double-free, zero null dereferences, zero data races, and zero buffer overflows — without lifetime annotations, borrow-checker fights, garbage-collector pauses, or manual `malloc`/`free`. Because every value is immutable once created and references only previously constructed values, the value heap satisfies **construction-rank acyclicity** ($\text{rank}(\text{child}) < \text{rank}(\text{parent})$): heap reference cycles are mathematically unconstructible, so exact Perceus reference counting is sound and complete without a cycle collector or tracing GC. Deeply nested teardowns run via a zero-allocation intrusive `DropQueue` in $O(1)$ call-stack space (OOM-safe), whole-program stack bounds are certified post-link via Tarjan SCC frame-depth analysis (`@stack`), and the proof kernel, representation/ownership verifiers, and core memory rewrites are machine-checked in Lean 4 (`--trust=0`, zero `sorry`, zero custom axioms).

### Extremely Memory Efficient

Because value aliasing is impossible in Zed, the compiler has complete knowledge of every value's origin, lifetime, and consumer set — letting it go far beyond tracing collectors and conventional reference counting:

- **Zero-RAM producer-consumer fusion & consumer hoisting:** Multi-stage `.where`/`.map`/`flatMap`/`group`/`><` chains, recursive list/tree producers (`RecDeforest`), chained TRMC stages, DBSP stream chains, and inter-procedural collection pipelines (`consume(produce(xs))` and 2-input zipped producers) fuse across function boundaries so elements stream through CPU registers at **`0 B` intermediate heap allocation**.
- **Perceus `RC == 1` in-place mutation & residual-shell reuse:** Whenever a value must materialize, any array `.push`/`.set`, record `with { ... }`, map insert, or recursive tree rebuild at `rc == 1` mutates **in place at C speed**. Outcome-conditioned argument restitution avoids speculative `Dup`s on fallible updates (`xs.set(i, v) else #outOfBounds -> xs`), residual-shell `DismantleTake` moves fields out of dying structs at `rc == 1`, and `REFCOUNT_FRAME` allocates non-escaping closures directly on the stack with `0` RC ops.
- **Compact unboxed layouts:** Inline `SmallString`/`SmallBytes` (`0..=14 B` / `20 B` in registers), spare-value atom packing (`u8`), flat unboxed `FlatI64`/`FlatF64`/`FlatMap`, non-atomic local RC via `SharePlan`, and `EXIT-nofree` match or undercut C's `1.9–2.2 MiB` runtime RSS (with the self-hosted compiler using `183 MB` peak RSS vs. `2.57 GB` for `rustc`/LLVM — `14×` less RAM).

### Automatically Parallelizes All Code

Because Zed programs form explicit, acyclic value-dependency DAGs with zero shared mutable places, **data races are structurally impossible**. The compiler automatically extracts parallelism across independent branches, `for`/`fam` comprehensions, associative folds (`><`), finite-state prefix scans, semiring recurrences, monotone `fix` cones, and $d$-dimensional dynamic-programming wavefronts — scheduling work onto CPUs via the quantum-gated `HeartbeatScheduler` (scaling up to `14.7×` / `92%` efficiency on 16 physical cores with zero locks, mutexes, or `async`/`await` function coloring), onto GPUs via NESL/Futhark segmented flattening (CUDA PTX / Vulkan SPIR-V), and **beyond** — into pure-Zed FPGA/HDL dataflow pipelines (`SystemVerilog`/`FIRRTL` SDF FIFOs and systolic stencils) and planned CALM-barrier `#cluster` workers. Below the calibrated work quantum (or under `--single-core`), parallel constructs collapse cleanly to serial SIMD with zero thread-pool overhead.

### Bit-Identical Determinism Across Core Counts

Every pure Zed program produces **bit-for-bit identical output** whether executed on 1 core, 16 cores, 64 cores, WebAssembly, or a GPU. Associative integer/rational folds reassociate freely because exact arithmetic is associative; IEEE-754 floating-point reductions are never reassociated unsafely and instead sum along a canonical balanced reduction tree with boundary-only NaN canonicalization (`0x7ff8_0000_0000_0000`) and `<= 0.5 ULP` correctly-rounded elementary functions (`elem_cr`). Parallel builds are equally deterministic: `zedc build -j 1` and `zedc build -j N` emit byte-identical SHA-256 executables.

### Speculative Parallel Execution with Instant Cancellation

Parallel short-circuit booleans (`p(x) &&& q(x)` and `p(x) ||| q(x)`) evaluate both operands concurrently and **immediately cancel the losing sibling** the moment either branch decides the result. Likewise, collection predicates and searches (`.any`, `.all`, `.none`, `.find`, and `(for i in n.. { i }).where(is_prime).first`) use cost-gated parallel temporal short-circuiting: chunks speculate across cores and cancel all higher-index work the instant an earlier witness matches, while preserving exact left-to-right sequential semantics.

### Built-In Spreadsheet-Style Incrementality

Annotating any derived query, view, or aggregation with **`@memoized`** compiles it automatically into an incremental **DBSP** (Database Stream Processor) Z-set dataflow graph. Editing a single input row propagates only the affected $O(|\Delta|)$ downstream dirty cone — handling both monotone joins/filters and non-monotone aggregations/deletions via integer weights — and cuts off propagation early whenever an intermediate aggregate value does not change (`20.9×` speedup on unchanged deltas, plus `FusedPushPull` streaming fusion and arrangement CSE).

### Persistent Value Semantics with O(1) Structural Sharing

In Zed, `==` always compares mathematical value (never pointer address, traversal `order`, or physical `#hint` facets like `layout` and `names`). Passing multi-gigabyte arrays, maps, or snapshots across functions, reactive waves, or parallel workers shares immutable structure in **$O(1)$** with automatic copy-on-write safety, persistent count-annotated join-trees (PAM / FingerTree) for sparse `splice` waves, and **zero defensive copies**.

### Deterministic Resource Cleanup Without Try/Finally

File descriptors, sockets, temporary spill files, database transactions, FFI handles, and GPU buffers participate in Zed's universal **`PerceusResource`** protocol (`ResourceSpec(R, Cfg, E)`). Every resource closes deterministically in **DAG consumer postorder** the exact instant its final reference reaches `rc == 0` (so a statement is guaranteed to close before its parent database connection, even when shared across nested views or closures). Built-in idempotent `close_once` latches eliminate double-close bugs, `onError` hooks roll back without breaking sibling owners, and linear `with mustConsume(by: [commit, rollback])` facets statically enforce protocol state transitions without lifetime sigils.

### Zero-Cost Time-Travel Debugging and Deterministic Replay

Every generation loop models a TLA+ state machine (`initial` = `Init`, primed `x'` = `Next`) and exposes its complete state history as an ordinary indexed array **`run::frames[t].field`**. Retention-window analysis tracks the exact lookback depth `k` actually read: when `::frames` is unread, retention collapses to **`0 B` overhead**; when lookback `k` is read, Zed maintains an exact `(k + 1)`-slot ring buffer. Paired with recorded external port logs, Zed supports bit-exact deterministic replay of production bugs and provenance-coned live function hot-swap reconciliation without memory leaks.

### Beats gcc -O3 Without Unsafe or -ffast-math

Because zero aliasing gives the optimizer complete freedom to deforest pipelines, scalarize loop records, hoist invariant reductions, specialize `RC == 1` in-place updates, and eliminate bounds/overflow checks statically, pure-Zed AOT binaries beat `gcc -O3 -march=native -flto` on **7 of 8** pinned Core-0 hardware-PMU benchmark workloads (`0.748×` wall / `0.744×` cycle geometric mean — `1.34×` faster overall, including `1.98×` on `binary_trees`, `1.74×` on `mandelbrot`, `1.34×` on `spectral_norm`, `1.24×` on `nbody`, and `0.00 B/op` heap beating Google/Wolaz protobuf) under strict IEEE-754 arithmetic, zero `unsafe` blocks, and zero manual memory management. See [Performance Architecture (§9)](#9-performance-architecture-the-5-layer-speed-engine) for the full 5-layer breakdown.

### Naive Recursion Compiled into Optimal DP and Parallel Wavefronts

Write textbook exponential recursive definitions — naive `fib(n)`, eager or early-equal 2D Levenshtein `lev(i, j)`, 3D LCS, or 4D skewed hypergrid recurrences — and the compiler proves dependence vectors fail-closed and rewrites them automatically: 1D constant-coefficient linear recurrences ($L \le 4$) lower to $O(\log n)$ companion-matrix binary exponentiation (even on 100+-digit `BigInt`), 1D bounded-lag recurrences lower to $O(1)$-space rolling register `Theta` loops, and $d$-D recurrences ($d \ge 2$) synthesize a certified separating hyperplane normal $\mathbf{n}$ and unimodular integer shear $U \in GL_d(\mathbb{Z})$ to run as tiled SIMD multicore wavefronts using only $O(N^{d-1})$ frontier memory. See [§3](#3-automatic-vectorization-and-parallelization-of-recurrences-dp-and-general-loops).

### Universal Partial Evaluation Replacing Macros, Constexpr, and #ifdef

One unified Partial Evaluation engine (`mix(p, s)`) replaces `constexpr`/`const fn`, `#ifdef`/`#[cfg]`, proc-macros, templates/`const generics`, parser generators, and `no_std` forks. Any pure function executes at build time ($`\mathbf{S}_0`$) over concrete values or abstract domain sets under deterministic `StageLimits`. Compile-time folding of `target_os()`, `target_isa()`, and `TargetSpec` guards type-checks every platform branch on every host while **erasing 100% of unselected OS/ISA branches, strings, and adapters to `0 B` per binary**, and `S0` specialization automatically strips unused runtime subsystems. See [§1](#1-universal-partial-evaluation-one-mechanism-replacing-ten).

### Automatic Loop Vectorization, Hoisting, and Algebraic Parallelization

`zed-opt` automatically hoists loop-invariant exact-integer reductions out of nested loops (`nested_licm`, collapsing $O(N^2) \to O(N)$), strength-reduces hot unit-stride `j mod u` into zero-`idiv` branchless wraparound SIMD (`iv_mod_sr`), lifts finite-state loops (such as CSV/JSON lexers) into $O(\log n)$-span Blelloch prefix scans, converts closed/selective semiring recurrences into Tarjan-SCC Bellman closure or Knuth–Dijkstra fixpoints, scalar-replaces multi-level nested loop records (`118.59×` Physika integrator speedup), lowers `a * b + c` to fused AVX2+FMA `vfmadd213sd` / ARM64 `fmadd`, and applies Pettis–Hansen PGO layout alongside Rideau–Leroy `regalloc_verify`.

### Zero-Copy Layout and Swizzle Transformations

In Zed, physical memory layout is a `#hint` facet strictly separated from logical meaning and equality. Matrix transposes, NHWC↔NCHW flips (`a as (r -> c -> x) into (c -> r -> x)`), AoS↔SoA transformations, cache tiling, and CuTe-style hierarchical `layout(...)` / bank-conflict-free GF(2) XOR `swizzle(...)` combinators (`coalesce`, `compose`, `zippedDivide`, `tile`, `distribute`) update index descriptors with **`0 B` data copied**, and scatter (`group(...).count`) vs. gather histograms lower to the exact same kernel normal form.

### Fast, Low-RAM Self-Hosted Compilation and Tiny Binaries

The pure-Zed self-hosted compiler compiles standalone compute programs in ~`20 ms` at `4.9 MB` RSS, completes hermetic **`stage2 -> stage3` self-compilation in `7.57s`** (`2.96×` faster and `5.00×` smaller at **`4.53 MB`** stripped vs. the retired Cranelift-Speed bootstrap, at `183 MB` peak RSS), caches units globally in a bounded-LRU build cache (`$ZED_CACHE_DIR`) with `.zedi` interface-hash early cutoff, and emits standalone stripped user executables down to **`536 B`–`568 B`** (static-syscall `x86_64-linux` ELF when `S0` folds `main`) and `< 1 MB` general ceiling with zero compiler symbols and zero host RPATHs.

### Statically Checked Big-O Complexity Contracts and PMU Scaling Gates

Adding `@cost(#required);` mandates statically verified asymptotic upper bounds (`@cost(O(n log n))`) on every function in a unit (enforced across the self-hosted compiler itself), requiring an explicit `reason:` whenever complexity exceeds $O(n \log n)$. At runtime, `zed-benchkit` pairs Core-0 hardware performance counters (`RetiredInstructions`, `cycles`, branch/cache misses) with exact heap-byte accounting (`CountingAllocator`) in `1× → 8×` scaling assertions (`ExpectZero` / `MustAllocate`) and negative controls to catch accidental quadratic or allocation regressions mechanically.

### Deterministic Polynomial Static Verification Backed by Lean 4

Every core abstract domain in `zed-domains` (12 domains including `IntervalSet`, Stirling congruences, `DiffGraph`, **PLDI-2025 Labeled Union-Find `x = y + c`**, UTVPI octagons, HC4 nonlinear, and Bourdoncle WTO) runs in **provably polynomial time (targeting $O(n \log n)$)** with zero wall-clock timeouts and zero online NP-complete SMT. Propositions flow through a 9-rung verification ladder (`@invariant`, `@measure`, `@refines(by:)`, `S0`-erased `lemma(p)`, LCF `proof { }`, BLAKE3-pinned `--replay-only` `zed.proof`), independently replayed by an isolated verification kernel backed by **`2,241+` zero-trust Lean 4 theorems** (`lean --trust=0 -DwarningAsError=true`, `0` `sorry`, `0` custom axioms), guarded by pure-Zed `kernel_gate` and cache-bypassing `proof_audit`. See [§4](#4-polynomial-on-log-n-static-verification-certifiable-facts-and-the-9-rung-ladder).

### Explicit, Unignorable Failure Handling with Zero Null or Exceptions

Zed has no `null`, no uncaught exceptions, and no silent `-1` error sentinels. Fallible operations return lightweight typed failure atoms (`int | #outOfBounds | #divByZero | #notFound | #lost`) that stay in the static type until handled in **one explicit `else` clause** (`else #outOfBounds -> ...`, `else { #a -> x, #b -> y }`; bare `else val` and chained `else ... else ...` are rejected at parse). Disjoint domain-atom rewrites (`else #notFound -> #userNotFound`) compile with zero warnings; intentional in-domain defaults require explicit **`@sentinel`** (`else #outOfBounds -> @sentinel -1` or double-ended conditional forms; unannotated swallowers emit `W_SILENT_SENTINEL`). Bounded `byte_at`/`char_at` narrow to statically total lookups with zero runtime check.

### Set-Theoretic Types and One Unified Mapping Law

Types denote sets of values across pairwise-disjoint carriers with full Boolean connectives (unions `A | B`, intersections `A & B`, complements `int & !0`, differences `T \ #notFound`), predicate/interval refinements (`int[0..<32, 92, 127..=159]`), zero-tag spare-value atom packing (`int[0..<100] | #unknown` fits in `u8`), contractive `mu` recursive types with automatic `.fold`/`.map`, and **one unified two-bound mapping law (`L .. U -> V`)** governing functions, arrays, strings, maps, tensors, and $O(1)$ co-indexed **bijective maps (`K <-> V`, `m.inv`)**. See [§5](#5-set-theoretic-type-system-inference-morphisms-and-surface-ergonomics).

### Structural Algebraic Traits Without Global Coherence Hazards

Rather than global type-class tables or orphan rules, Zed expresses algebraic traits as structural `interface` theories carrying machine-checked `law` members (`Semigroup`, `Monoid`, `CommRing`, `Field`, `OrderedMap`). Models are ordinary values passed explicitly, operator syntax (`+`, `*`, `/`, `0`, `1`) elaborates cleanly inside theory-parameterized functions, unsound instances (such as `Field` over `f64` or `inv(0) = 0`) are rejected statically, and caller proofs cache against the interface's BLAKE3 content address so swapping implementations reuses all proofs instantly.

### Compiler-Verified Constant-Time Cryptography

Marking a function or secret with **`@cryptosafe(#secret)`** verifies context-sensitively across every transitive callee that no control-flow branch, memory address, allocation size, trap, or non-DIT instruction depends on secret bits. Secret `if`/`match` lowers automatically to branchless `ctselect`/`cmov`/`csel`, comparisons/lookups run full scans, secret loops pad to public bounds, secret-indexed lookups and non-constant `div`/`mod` are rejected statically with exact constant-time repairs, a post-emit machine-code verifier audits the final instructions, AArch64 enables `PSTATE.DIT` (x86-64 probes Intel `DOIT`), and locked trampoline stacks plus `zed_wipe` zeroize every secret register, stack slot, and buffer on return (`mlock`, `MADV_DONTDUMP`, `MADV_WIPEONFORK`).

### End-to-End Taint Tracking and Capability-Based Security

Total RVSDG information-flow taint tracking (`#clean < #untrusted`, plus custom `#pii`, `#secret`) propagates taint through operands, branch conditions, lookup keys, collection lengths/domains, and failure atoms at **`0 B` runtime cost**. Security sinks (SQL, templates, regexes, `spawn` paths — which never invoke a shell) statically require `with taint(#clean)`, lowered only through auditable `@sanitizer` functions. Modules have **zero ambient OS authority**: ports (`MainArgs`, `Files`, `Net`, `Clock`, `Process`) must be explicitly granted in `zed.manifest` and verified against the post-PE live call graph.

### Compile-Time Idempotency Verification for Safe Retries

External port writes track **`@idempotentWrite`** (`1 == 2`, never confusing `0 == 1`) and compose it soundly across call graphs. Resilience combinators such as `retry`, `repeat`, and `hedge` statically require `@idempotentWrite` — allowing safe automatic retries on `#transientOnly` failures (`#busy`, `#refused`, `#unreachable`, `#lost`, `#timeout`) while statically rejecting unsafe retries of non-idempotent writes such as ledger debits or append-only logs (`E_EOP_NON_IDEMPOTENT_COMBINATOR`).

### Nanosecond Monotonic Timers and Immutable Cryptographic Random

Alongside wall-clock timestamps, Zed ships a low-overhead **nanosecond monotonic timer** specialized at `S0` per OS (`0 B` unselected OS adapters: Linux vDSO `CLOCK_MONOTONIC`, macOS `CLOCK_UPTIME_RAW`, Windows 128-bit QPC, WASI `clock_time_get`) for low-jitter latency measurement and `EINTR`-safe deadlines. Randomness is modeled as an **immutable value-threaded `Random` object** returning `(next_rng, sample)`: `Random.from_seed(seed)` gives a deterministic, `split()`-capable **Xoshiro256++** PRNG (`PortCaps = []`, bit-identical across parallel workers), while `Random.system` runs a **ChaCha20 CSPRNG** backed by OS entropy with continuous **NIST SP 800-90B** Repetition Count & Adaptive Proportion health monitoring and fail-closed `#insufficientEntropy` / `#entropyHealthFailed` / `#nonCryptoRng` errors.

### Zero-Cost Compile-Time Physical Units and Affine Temperatures

Physical units form a finite-dimensional vector space over $\mathbb{Q}$ (`948` collision-free SI, IEC, and information units with full Unicode/ASCII parity and rational powers like `m^(3/2)`), verified completely at compile time and erased to **`0 B`** at runtime. Quantity kinds separate torque (`N m #torque`) from energy (`J`), affine point units enforce exact temperature algebra (`°C - °C -> K`, `°C + K -> °C`, rejecting `°C + °C`), cross-unit comparisons (`7 bit < 1 B`) stay exact without lossy rounding, and `log`/`exp` propagate logarithmic units soundly. See [§7.2](#72-physical-units-zero-runtime-cost).

### First-Class Automatic Differentiation and Symbolic Calculus

Any pure function's hash-consed IR (`::zir`) is directly differentiable and transformable inside the language: forward-mode `jvp`, reverse-mode `vjp` and `grad`/`gradient` (with linear tape or Revolve binomial checkpointing), and $O(\text{work})$ forward-over-reverse `hvp`, alongside symbolic `derivative`, `simplify`, `expand`, `collect`, self-certified `integral`, and Boolean/SAT `nnf`/`anf`/`dnf`/`cnf`/`minimize`/`sat`/`valid`/`modelCount`. Physical units propagate functorially through every derivative, gradient, and integral, and non-differentiable kinks fail cleanly with `#notDifferentiable(at: site)`. See [§7.3](#73-first-class-symbolic-algebra-and-automatic-differentiation-over-zir).

### Native N-D Tensors and All Four Hurwitz Division Algebras

Zed includes native $k$-dimensional tensors `[T; d1, ..., dk]` with static dimension checking (affine sizes decided automatically; nonlinear sizes become proof obligations; zero implicit broadcasting), named axes for slicing (`m[region: "west"]`) and joins, per-axis physical units, built-in `matmul` contraction, and all four normed Hurwitz division algebras — `real` ($\mathbb{R}$), `complex` ($\mathbb{C}$), `quat` ($\mathbb{H}$), and `oct` ($\mathbb{O}$) — with exact carrier laws (non-commutative `quat`, non-associative `oct`, 3D/7D `cross`).

### Exact Unbounded Numbers, Strict IEEE-754 Floats, and 15 AI/GPU Formats

Unbounded `int` (with exact kept-power arithmetic like `2^10000`) and exact reduced `rat` never silently overflow, while Euclidean `div`/`mod` guarantees $0 \le x \bmod m < m$. Floating point defaults to strict bit-identical IEEE 754-2019 (zero `-ffast-math`) with branch-free **boundary-only NaN canonicalization** and `<= 0.5 ULP` `elem_cr` elementary math. ML and HPC workloads get all **15 float formats** (`f128`, `f64`, `f32`, `tf32`, `f16`, `bf16`, `f8e5m2`/`fnuz`, `f8e4m3`/`fn`/`fnuz`, `f6e3m2`, `f6e2m3`, `f4e2m1`, plus `e8m0` MX shared scales), sub-byte integers (`i1..=i128`, `u1..=u128`, balanced ternary `t1_58`), statically `FPTaylor`-proved `@approx` budgets, and hardware-verified **Ozaki II** `fp64` emulation (up to `83×` on NVIDIA Blackwell). See [§7.1](#71-exact-vs-strict-ieee-754-precision-lattice-approx-fixed-and-quant).

### Automatic Algebraic Property Discovery

Zed tracks algebraic laws (`associative`, `commutative`, `idempotent`, `identity(e)`, `zero(z)`, `selective`, `injective`, `surjective`, `inverse(g)`, `monotone`, `leftDistributesOver`, `rightDistributesOver`, `reflexive`, `symmetric`, `transitive`, `total`) **automatically and carrier-aware per function arrow** (e.g., `+` is associative on `int`/`rat` and refuted on `f64`; `*` is associative on `quat` and non-associative on `oct`). Only proof-grade evidence licenses parallel trees, unordered reductions, prefix scans, Knuth–Dijkstra fixpoints, or CALM coordination-free cones — never property tests. See [§8](#8-algebraic-property-tracking-on-morphisms).

### Zero-SDK Any-to-Any Cross-Compilation Across OSes and ISAs

Cross-compilation across different ISAs and operating systems is built directly into `zedc` out of the box with **zero external cross-compilers, binutils, or platform SDKs** — any OS/ISA combination can build a binary for any other OS/ISA combination. Notably, **neither Xcode nor Xcode Command Line Tools are needed to build `x86_64-macos` or `aarch64-macos` binaries (on macOS or when cross-compiling from Linux or Windows)** because `zedc` ships its own pure-Zed Mach-O 64 linker (`macho64_link`) with chained fixups and built-in SHA-256 ad-hoc `LC_CODE_SIGNATURE` signing, alongside built-in pure-Zed ELF64, PE32+/COFF, and WebAssembly/WASI linkers (zero Visual Studio or Windows SDK needed either). Verified across **9/9 Cross-OS × Cross-ISA CI** targets. See [§10](#10-supported-backends-isas-hardware-accelerators-and-7-compilation-targets).

### Native GPU, WebAssembly, FPGA/HDL, and Microcontroller Backends

Beyond multicore CPUs (`x86_64`, `aarch64`, `riscv64`), Zed compiles directly to **WebAssembly** (structured WAMI lowering with zero Relooper overhead, `wasm32-wasip1`, WasmGC, SIMD128) and **GPUs** (CUDA PTX for NVIDIA Hopper/Blackwell, validated Vulkan & WebGPU SPIR-V, AMD ROCm/AMDGPU, Apple Metal, DLPack v1.0 zero-copy interop). Pure-Zed backend packages also implement **FPGA/HDL RTL codegen** (`zed/backend/hdl_full/`: SystemVerilog & FIRRTL with backward bit-width propagation, Bluespec guarded rules, SDF FIFOs, and systolic stencils) and **microcontroller codegen** (`zed/backend/mcu_full/`: ARM Cortex-M, RISC-V RV32IMAC, AVR8 with `@preallocated` and FPU-less `Fixed`), with partitioned CALM-barrier **`#cluster`** execution on the roadmap (currently failing closed with structured `TargetBlocker` diagnostics).

### Safe C FFI Isolation and Symmetric C Library Export

Zed exports clean C11/C++11 libraries via **`--c-library`** (`@export("c")`) with generated `_Static_assert`-checked headers, sealed local-symbol object boundaries, and `O(N)` single-arena DAG marshaling freed in `O(1)`. Inbound C **`@foreign`** libraries support ownership facets (`consumes`, `release`, `keeps`, `held`, `dropsHeld`), binary `.init_array` static-constructor bans, and optional **Landlock/seccomp child-process isolation (`isolate: true`)** so a `SIGSEGV`, `SIGABRT`, or OOM inside an untrusted C library kills only the child worker and surfaces cleanly to Zed as `#lost` (`#signal` / `#exit`) without corrupting the host process.

### Declarative Lossless Bidirectional Binary and Text Codecs

Write a wire protocol or binary/text file format once as a `struct ... grammar` declaration (with explicit `endian`, `bits`, `length`, `terminated`, and `tagged` facets), and universal partial evaluation (`S0` Futamura 1st projection) compiles both a **zero-allocation native parser and serializer** guaranteed to round-trip losslessly — eliminating manual bit-twiddling, buffer overflows, `protoc`-style build steps, and parser/serializer drift.

### Unified Compiler, Interpreter/JIT, and Shell Toolchain

Every signed **`zedpl`** release ships three unified multi-call binaries across **16 cross-platform install channels** (Homebrew, Scoop, WinGet, Chocolatey, Omarchy/Arch `.pkg.tar.zst`, COPR, `.deb`/`.rpm`, Nix Flake, npm, PyPI, mise/asdf, Docker/GHCR, `curl`/`PowerShell`, GitHub Actions `setup-zed`, VS Code Marketplace, and GitHub Releases):
- **`zedc`:** AOT compiler, static checker, formatter, tester, benchmarker, doc compiler, profiler, LSP, and MCP server.
- **`zedi`** (*"Jedi"*): instant `.zed` script runner (`#!/usr/bin/env zedi`), inline expression evaluator (`zedi -e`), stdin runner, and interactive REPL with pure interpreter (`--interp`) and fast native JIT.
- **`zedsh`:** Interactive & scripting shell (`-l` `/etc/shells` login support, `zedsh -c`, `#!/usr/bin/env zedsh`) with single-stream `|` pipelines, explicit `with prop: val` routing (`with stderr: #drop | #merge | m.stderr | fs["e.log"] | => errVar`, `with bytes: true`, `with exit: #capture`), zero Bash word-splitting footguns, and portable **Unix-structured Windows paths** (`/c/Users/...` ↔ `\\?\C:\Users\...`, `//srv/sh/...` ↔ `\\?\UNC\srv\sh\...`). See [§11](#11-three-binaries-zedc-zedi-zedsh-and-16-cross-platform-installation-channels).

### Built-In LSP-Backed MCP Server with One-Command AI Harness Install

Because Zed is a new language with little or no LLM pre-training data, `zedc` ships a native **Model Context Protocol (`2024-11-05`) server (`zedc mcp`)** bundling the complete authoring specification, grammar, style guide, CLI docs, `400` diagnostic explanations, and **20 live semantic tools** (7 core compiler tools + 13 live `lsp_*` tools including `lsp_ast_match`). Running **`zedc mcp install`** automatically detects installed AI harnesses on Linux, macOS, and Windows (Claude Code, OpenAI Codex CLI, Gemini CLI, Google Antigravity, Cursor, Windsurf, VS Code, Cline, Roo Code, OpenCode, Claude Desktop) and wires the `zed` MCP server cleanly in seconds.

### Incremental RP-DAG LSP, VS Code Extension, HTML API Docs, and Typed AST Search

`zedc lsp` runs a native **RP-DAG incremental file watcher + dirty-cone AST splicer** (zero recomputation on unchanged files, minimal transitive dirty-cone recomputation with export-signature early cutoff and outline-first body skipping), paired with the official VS Code / Open VSX extension (`zedpl.zed-language-server`) showing inferred failure-atom inlays (`↑ #atom`), hover types/units/taints, typed holes (`?`), and **clickable `[symbol]` / `[param]` hyperlinks in doc comments** (F12 goto-definition + identical hover tooltips). **`zedc doc --out`** compiles standalone searchable HTML API docs (shipped alongside the live browser playground on `zedpl.org`) with the exact same `[symbol]`/`[param]` hyperlinks and `--strict-links` verification, **`zedc opt-audit`** exposes all 11 typed `OptFallback` decline classes with zero silent degradation, and **`zedc query --ast-match`** provides $O(N \log N)$ whole-codebase structural search using conflict-free `${var:kind}` metavariables and `where` constraints.

### Built-In Adversarial Testing, VOPR Fault Simulation, and Concolic Fuzzing

`zedc test` integrates deterministic BLAKE3-seeded property testing, mutation testing (`--mutate`), exhaustive fault injection (`--fault-all`), port/capability auditing (`zedc ports`), branch & failure-exit coverage (`zedc cover`), a built-in **VOPR deterministic fault-injection simulator** (`zedc sim` with torn-write WAL VFS double, zero-leak oracle, and 1-minimal trace shrinking), the **Quartz multi-core critical-path profiler** (`zedc profile` outputting Chrome Trace JSON), and pure-Zed concolic SMT fuzzing (`libzed.fuzz_smt` + `libzed.smt`, zero external Z3 dependency).

### Hermetic Trusting-Trust-Resistant Pure-Zed Self-Hosting

The Rust bootstrap compiler has been retired and archived at `v0.9.0`. Zed is **100% pure-Zed self-hosted**: compiling `zed/selfhost/` produces a bit-for-bit identical three-stage hermetic fixpoint (`sha256(stage3.o) == sha256(stage4.o)` under `env -i PATH=/nonexistent ZED_S1_VERIFY_LIVE_ZERO=1`), verified against Trusting-Trust backdoors via **Wheeler Diverse Double-Compiling (DDC)**, and continuously cross-checked across 4 independent execution tiers (`interpreter == Pre-PE JIT == Post-PE JIT == stripped AOT ELF` with `live_objects() == 0`).

---

## 1. Universal Partial Evaluation (One Mechanism Replacing Ten)
Traditional languages maintain separate, incompatible sub-languages for static type checking, runtime validation, `constexpr`/`const fn`, `#ifdef`/`#[cfg]`, templates/`const generics`, macros/parser generators (`protoc`, `yacc`), `no_std` runtime forks, and reactive caches. Zed replaces all of them with **one universal Partial Evaluation (PE) engine** (`mix(p, s)`) generalized along two axes (see [Partial Evaluation](Partial-Evaluation) for deep before/after comparisons):

1. **Domain PE (Abstract Early Inputs):** Early inputs need not be concrete constants; they can be abstract domain sets (`int[1..=65535]`, `x mod 4 == 0`, `units("m/s")`, `taint(#untrusted)`). Partially evaluating a safety check against abstract domains *is* static typechecking: proved checks erase (`#divByZero` / `#outOfBounds` vanish), refuted checks emit concrete counterexamples, and uncertain checks remain explicit runtime failure atoms.
2. **Five-Tier Variability Lattice (`ChangeStratum`):** Every ZIR node sits on a totally ordered stability spectrum:

```math
\mathbf{S}_0 \;\text{(Build-Time)} \;<\; \mathbf{I}_1 \;\text{(Startup)} \;<\; \mathbf{L}_d \;\text{(Loop-Invariant)} \;<\; \mathbf{W}_D \;\text{(Reactive Wave)} \;<\; \mathbf{H}_\infty \;\text{(Hot / Port / Secret)}
```

- **Any pure function runs at $`\mathbf{S}_0`$** under explicit deterministic resource caps (`StageLimits(W, M)`, defaulting to $10^8$ steps / $`64\text{ MiB}`$) — no `const fn` subset. Call-site polyvariant specialization projects arguments onto a relevance mask (`SpecMask`), deduplicates identical residual specializations by BLAKE3 content hash (`CanonicalSpecHash`), and applies **Jones's "The Trick"** to tabulate small finite domains into `.rodata` LUTs.
- **Cross-Platform Guard Tree-Shaking (`target_os()`, `target_isa()`, `TargetSpec`), `< 1 MB` slim runtime, & `568 B` pure-Zed native ELF64 `build`:** Platform configuration is exposed through ordinary typed $`\mathbf{S}_0`$ target guards — `target_os()`, `target_isa()`, and `TargetSpec` (`os`, `arch`, `cores`, `threads_allowed`, `freestanding`, `has_fpu`, `has_pmu`). Every OS/ISA branch is parsed and type-checked on every host build (zero `#ifdef`/`#[cfg]` bit-rot); compile-time $`\mathbf{S}_0`$ folding via `GuardSelect` + interprocedural IR tree-shaking **erases 100% of unselected OS/ISA branches, string literals, and platform adapters to `0 B` per binary**, dropping unused runtime subsystems (`pthreads`, work-stealing, `BigInt`, DBSP, PMU) cleanly. Passing `--single-core`, `--no-threads`, `--freestanding`, or targeting `wasm32-wasi` automatically downgrades reference counting from atomic to non-atomic and keeps stripped standalone executables strictly `< 1 MB` without a separate `no_std` fork — and pure-Zed **`zedc_full` native ELF64 `build`** emits standalone `x86_64-linux` executables down to **`536 B`–`568 B`** (`0` `PT_INTERP`, `0` `DT_NEEDED`, direct Linux syscalls when $`\mathbf{S}_0`$ PE folds `main` to constant output).
- **Futamura 1st-projection codecs & tables:** Declarative bijective `struct ... grammar` codecs, format strings, HTTP/gRPC routers, and static maps are pure Zed interpreters that `mix` specializes at $`\mathbf{S}_0`$ into straight-line native byte loads/stores with zero external code generators or proc-macros.

<pre><code><i>// 1. Cross-platform S0 guard tree-shaking: all OS/ISA arms type-check on every host;</i>
<i>//    S0 folding erases 100% of unselected branches, strings, &amp; adapters to 0 B/binary.</i>
page_size() -&gt; <b>int</b> = <b>match</b> target_os() {
  <b>#macos</b> -&gt; <b>if</b> target_isa() == <b>#aarch64</b> <b>then</b> 16384 <b>else</b> 4096,
  <b>#linux</b> -&gt; 4096,
  <b>#windows</b> -&gt; 4096,
  <b>#wasi</b> -&gt; 65536,
};

<i>// 2. Declarative lossless binary codec: both parser and serializer specialize at S0</i>
<i>//    into zero-allocation native loads/stores.</i>
<b>struct</b> GgufHeader <b>grammar</b> {
  bytes(0x47, 0x47, 0x55, 0x46)
  version: <b>u32</b> <b>with</b> endian(<b>#little</b>)
  tensor_count: <b>u64</b> <b>with</b> endian(<b>#little</b>)
  kv_count: <b>u64</b> <b>with</b> endian(<b>#little</b>)
}

<i>// 3. Unified static/dynamic checking via Domain PE:</i>
<i>//    dividing by `int[1..]` erases `#divByZero`; unrefined `int` keeps it explicit.</i>
safe_ratio(a: <b>int</b>, b: <b>int</b>) -&gt; <b>int</b> = a <b>div</b> b <b>else</b> <b>#divByZero</b> -&gt; 0;
fast_ratio(a: <b>int</b>, b: <b>int</b>[1..]) -&gt; <b>int</b> = a <b>div</b> b;  <i>// zero runtime check emitted</i></code></pre>

## 2. Implicit Memory Management, Zero-RAM Streaming, and Behavioral Semantics
Because Zed programs express *what* values depend on rather than *where* bytes live in memory, the compiler owns physical representation, allocation, reuse, concurrency, and incremental recomputation automatically:

### 2.1 Zero-RAM Producer-Consumer Fusion & Consumer Hoisting
Modern RAM access is orders of magnitude slower than CPU registers. In Zed, all memory management is implicit — there is no `malloc`/`free`, no garbage-collector pause, no lifetime/borrow-checker sigil clutter, and no manual iterator/stream plumbing (`IntoIterator`, `.collect()`). Whenever a producer builds a collection and passes it to a consumer (whether inside one function, across recursive functions, across DBSP streams, or across separate collection-producing/consuming functions), the optimizer **fuses the pipeline or hoists the consumer directly inside the producer** so each element is consumed in a register the moment it is produced, without storing the intermediate collection in RAM:

- **Vertical & horizontal Weld loop/builder fusion:** Multi-stage `.where`/`.map`/`flatMap`/`group`/`><` (`fold`) and counted `Theta` chains collapse into a single loop with zero intermediate arrays; multiple consumers reading one producer (`(sum(xs), max(xs), count(xs))`) undergo **horizontal fusion** into a single memory pass with all accumulators live in registers.
- **Cross-function deforestation & 2-input zipped producer hoisting:** Recursive list/tree producers feeding fold consumers (`RecDeforest`), chained Value-Hole TRMC stages (`TrmcStageFuse`), DBSP push-pull stream chains (`FusedPushPull`), and inter-procedural collection producer $\to$ consumer calls (`consume(produce(xs))`, `.where`/`.map`/`>< (+)` pipelines, `f3(f2(f1(xs)))`, and **2-input zipped producers** `consume(zip_produce(xs, ys))`) hoist and fuse across function boundaries when the intermediate collection does not escape — streaming elements directly in CPU registers with **`0 B` intermediate heap allocation** (and rolling back atomically if a candidate cannot fuse, guaranteeing zero code bloat).
- **Perceus exact reference counting with `RC == 1` in-place mutation & residual-shell reuse:** Whenever a value *must* be materialized, Zed uses deterministic, pause-free Perceus RC. Any array `.push`/`.set`, record `with { ... }`, map insert, or recursive tree rebuild whose reference count is `1` mutates **in place at C speed** (reusing matching dead shells via verified `reuse_tokens`, `DismantleTake`, `OutcomeDisjointRestitution`, and `Tuple2Slab` recycling), while static `SharePlan` analysis eliminates atomic RMW instructions on thread-local values.

### 2.2 Value-Identity Semantics, Zero Defensive Copies, & Layout-Abstract Remapping
- **Deep value equality & $O(1)$ structural sharing:** `==` always compares mathematical value (never pointer identity, ignoring collection traversal `order` and `#hint` facets such as `layout` and `names`). Passing a multi-gigabyte array, map, or document snapshot to another function or parallel task shares structure in $O(1)$ with copy-on-write safety and zero defensive copies.
- **Scatter–gather unification:** Scattering into buckets (`words.group(w -> w.len).count`) and gathering per key (`for n in 0..=maxLen { words.where(w -> w.len == n).count }`) lower to the **same kernel normal form**, letting the planner choose the fastest execution strategy automatically.
- **Zero-copy dimension remapping:** Transposing a matrix or switching NHWC $\leftrightarrow$ NCHW (`a as (r -> c -> x) into (c -> r -> x)`) updates its `layout(...)` `#hint` descriptor with **zero data copy**; AoS $`\leftrightarrow`$ SoA, cache blocking, and bank-conflict-free GF(2) XOR swizzles happen invisibly underneath invariant logical keypaths.

### 2.3 Deterministic Concurrency, Speculative Cancellation, Time Travel, & Reactive Incrementality
- **Zero data races & bit-identical `1-core == N-core` determinism:** Acyclic DDG semantics make data races impossible. Independent branches and parallel reductions (`><`) yield bit-identical outputs at any core count — including canonical balanced-tree compensated floating-point sums.
- **Speculative parallel booleans (`&&&` / `|||`), cost-gated parallel quantifiers, & automatic cancellation:** `p(x) &&& q(x)` evaluates `p(x)` and `q(x)` concurrently and **immediately cancels the losing sibling** the moment either returns `false`. Collection predicates and searches (`.any`, `.all`, `.none`, `.find`) use cost-gated parallel temporal short-circuiting matching exact left-to-right sequential order.
- **Idiomatic `.where`, `.whereMap`, and `for ... where match` comprehensions:** Canonical collection filtering uses `.where(pred)` (enforced statically via `W_DEPRECATED_FILTER`), `.whereMap(f)` combines filtering and projection by skipping `#none` arms in one zero-overhead pass, and `for x in xs where match { #ok(n) -> n }` fuses pattern matching with collection filtering while warning statically (`W_WHERE_MATCH_EMPTY`) when no arm can match.
- **Non-empty chunks & explicit single-`else` failure bubbling:** `.chunkBy(...)` guarantees statically non-empty chunks, while loose failure atoms bubble cleanly until handled in one explicit `else` clause — disjoint domain-atom rewrites (`else #notFound -> #userNotFound`) require zero annotation, whereas intentional in-domain defaults require explicit `@sentinel` (`x = xs[i] else #outOfBounds -> @sentinel -1`).
- **Zero-cost-when-unread time travel (`::frames`) & deterministic port replay:** Every generation loop exposes its full state history as an ordinary indexed array `run::frames[t].field` — retained **only when demanded** (`0 B` overhead when unread!). External port logs enable bit-exact deterministic replay, time-travel debugging, and live hot-swap evolution (`Continue` / `Replay`).
- **Spreadsheet-style incrementality (`@memoized` / DBSP) with early cutoff:** Annotating a derived query `@memoized` compiles it into an incremental DBSP Z-set dataflow graph that propagates only the $O(|\Delta|)$ dirty cone and cuts off early whenever intermediate aggregates remain unchanged.

<pre><code><i>// 1. Cross-function producer -&gt; consumer: `.where`/`.map` pipelines and 2-input zipped</i>
<i>//    producers fuse into `&gt;&lt; (+)` consumers in CPU registers (0 B intermediate heap RAM).</i>
active_scores(xs: [<b>int</b>], cutoff: <b>int</b>) -&gt; [<b>int</b>] =
  xs.where(x -&gt; x &gt;= cutoff).map(x -&gt; x * 2).orderedValues;

zip_products(xs: [<b>int</b>], ys: [<b>int</b>]) -&gt; [<b>int</b>] =
  <b>for</b> i <b>in</b> 0..&lt;min(xs.len, ys.len) {
    xi = xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0;
    yi = ys[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0;
    xi * yi
  };

sum_all(ys: [<b>int</b>]) -&gt; <b>int</b> = ys &gt;&lt; (+) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> 0;

<i>// 0 B intermediate heap allocation across both fused pipelines</i>
fused_total(xs: [<b>int</b>], ys: [<b>int</b>]) -&gt; <b>int</b> =
  sum_all(active_scores(xs, 10)) + sum_all(zip_products(xs, ys));

<i>// 2. Perceus RC == 1 in-place mutation: non-aliasing fallback keeps `xs` uniquely owned</i>
<i>//    (`RC == 1`) so `.set` updates the backing buffer in O(1) with zero array copies.</i>
set_in_place(xs: [<b>int</b>], idx: <b>int</b>, val: <b>int</b>) -&gt; [<b>int</b>] =
  xs.set(idx, val) <b>else</b> <b>#outOfBounds</b> -&gt; [];

<i>// 3. Speculative parallel search &amp; parallel short-circuiting boolean (auto-cancels loser)</i>
both_ok(a: Data, b: Data) -&gt; <b>bool</b> = heavy_check(a) &amp;&amp;&amp; heavy_check(b);
first_prime_from(n: <b>int</b>) -&gt; <b>int</b> | <b>#notFound</b> = (<b>for</b> i <b>in</b> n.. { i }).where(is_prime).first;

<i>// 4. Time-travel undo over ::frames (retained ONLY because ::frames is read)</i>
sim = <b>loop</b> t {
  <b>while</b> t &lt; edits.len &amp;&amp; !closed;
  <b>initial</b> .doc = empty_doc;
  .doc' = doc.patch(edits[t] <b>else</b> <b>#outOfBounds</b> -&gt; noop_edit);
};
prev_doc = sim::frames[sim::len - 2].doc <b>else</b> <b>#outOfBounds</b> -&gt; empty_doc;

<i>// 5. Spreadsheet-style DBSP incremental query with dirty-cone early cutoff</i>
<b><i>@memoized</i></b>
region_margin = sales
  .join(costs, on: <b>#sku</b>)
  .group(((s, c)) -&gt; s.region)
  .map(rows -&gt; rows.map(((s, c)) -&gt; margin(s, c)) &gt;&lt; (+));</code></pre>

## 3. Automatic Vectorization and Parallelization of Recurrences, DP, and General Loops
Because Zed's dataflow graph exposes exact value dependencies with zero hidden aliasing, the compiler recognizes and lowers **both array-builder recurrences and naive recursive functions** — as well as general nested loops — into asymptotically optimal, vectorized, and parallelized code with **bit-identical `1-core == N-core` determinism**.

### 3.1 Naive Recursion Automatically Lowered to DP & Wavefronts
Pure top-level recursive functions whose self-calls shift $d \ge 1$ integer indices by constant affine offsets (while forwarding invariant parameters unchanged) are automatically analyzed and rewritten fail-closed into loops, preserving exact semantics on every input (including negative coordinates and arbitrary-precision `BigInt`):

| Recursive Shape Detected | Automatic Lowering | Time & Space |
| --- | --- | --- |
| **1D constant-coefficient linear ($`L \le 4`$)** — e.g., naive `fib(n)` | Exact companion-matrix binary exponentiation | $O(L^3 \log n)$ time, $O(1)$ space (works for 100+-digit `BigInt`!) |
| **1D general bounded-lag ($`L \le 8`$)** — e.g., nonlinear `f(n - 1) + f(n - 2) + n` | Rolling $L$-register `Theta` loop (`0 B` heap) | $O(n)$ time, $O(1)$ registers |
| **$d$-D bounded-lag ($`d \ge 2`$)** — e.g., eager or early-equal recursive Levenshtein `lev(i, j)`, 2D/3D LCS, 4D hypergrid DP, skewed `f(i - 1, j) + f(i - 1, j + 1)` | Certified integer separating hyperplane normal $\mathbf{n}$ ($`\mathbf{n} \cdot \mathbf{d}_k \ge 1`$) + unimodular integer shear $`U \in GL_d(\mathbb{Z})`$ ($`\det U = \pm 1`$) $\to$ tiled $d$-D affine wavefront with $O(\text{frontier})$ ring buffer | $`O(\prod N_r)`$ time, $O(N^{d-1})$ frontier memory (no exponential blowup!) |

### 3.2 Array-Builder Recurrences & General $d$-D Affine Wavefront Engine
Recurrences written declaratively as indexed array builders (`f[i in 2..=n] = ...`, `d[i][j] = ...`) share the exact same affine wavefront machinery:

- **Exact unimodular skewing & SIMD strip synthesis:** Given dependence vectors $`\{\mathbf{d}_k\}`$, the planner computes a minimal integer hyperplane normal $\mathbf{n}$, a verified unimodular skew pair $(U, U^{-1})$ satisfying $`U \cdot U^{-1} = I_d`$ and $`U \mathbf{d}_k \ge 0`$, and an intra-hyperplane SIMD step vector $`\mathbf{v} \in \ker(\mathbf{n}) \cap \mathbb{Z}^d \setminus \{\mathbf{0}\}`$ minimizing linear memory stride. Because $\mathbf{n} \cdot \mathbf{v} = 0$ while $`\mathbf{n} \cdot \mathbf{d}_k \ge 1`$, the $W$ cells $\mathbf{p}, \mathbf{p} + \mathbf{v}, \dots, \mathbf{p} + (W-1)\mathbf{v}$ are provably data-race-free and execute as a single SIMD strip.
- **2D fast-loop pingpong/2x-skew, 1D stack-loop & register-pinning:** Tight 1D/2D dynamic-programming loops (such as Levenshtein edit distance) lower directly to stack-resident pingpong / 2x-skewed ring buffers with register-pinned recurrences and `min`-reassociation, beating `gcc -O3` with zero heap allocation.
- **Quantum-gated multicore dispatch & `S0` serial collapse:** Above the calibrated work quantum (`65,536` cells) on multicore targets, all tiles on the same hyperplane wave $w = \mathbf{n} \cdot \mathbf{t}$ execute in parallel across cores via `HeartbeatScheduler` with an $O(\text{frontier})$ ring buffer (`O(min(m, n))` in 2D, `O(N^2)` in 3D). Below the quantum — or whenever `--single-core` / `--no-threads` is set at $`\mathbf{S}_0`$ — the loop collapses directly to L1-resident serial SIMD with zero thread-pool spawn or synchronization overhead.

### 3.3 General Nested-Loop Auto-Vectorization, LICM, Mod-SR, Scans & Fixpoints
Beyond explicit recurrences, `opt` automatically transforms general loops, folds, and fixpoints:

- **Nested-loop invariant reduction hoisting & unit-stride modulo strength reduction:** In nested loops like `for i in 0..<N { for j in 0..<N { a[i] += j mod u }; a[i] += r }`, `nested_licm` proves the inner exact-integer sum independent of `i` (guarding against 0-trip `#divByZero` traps and refusing unannotated floats) and hoists it out of the outer loop — reducing $O(N^2)$ to $O(N)$. Even when the inner loop *depends* on `i` (e.g., `(i + j) mod u`), `iv_mod_sr` replaces `j mod u` with a single pre-header remainder plus a branchless wraparound counter, eliminating every hardware `idiv` inside the hot loop and unlocking native SIMD vectorization and multicore outer-loop chunking.
- **Closed parallel/fixpoint synthesis catalog:**
  - Associative `fold` / `><` (including canonical balanced-tree compensated `f64` sums) $\to$ $O(\log n)$-span balanced tree reduction.
  - Finite-state loops (`state[i] = step(state[i - 1], ch[i])`, e.g., CSV/JSON lexers) $\to$ $O(\log n)$-span parallel Blelloch prefix scan over state-transition tables.
  - Affine/semiring recurrences $`\mathbf{x}_i = A_i \mathbf{x}_{i-1} + \mathbf{b}_i`$ $\to$ parallel semiring matrix prefix scan ($`O(\log n)`$ span).
  - Matching left/right folds (Third Homomorphism Theorem / AUX-homsynth) $\to$ synthesized parallel list homomorphism.
  - Monotone relational `fix` $\to$ semi-naive delta fixpoints; closed-semiring graph closure $\to$ Tarjan-SCC block-triangular Bellman closure; selective + superior semirings (shortest paths, Viterbi) $\to$ $O((V + E) \log V)$ Knuth–Dijkstra best-first fixpoint; unbalanced tree folds $\to$ $O(\log^2 n)$-span rake-compress contraction; CALM-monotone subgraphs $\to$ coordination-free parallel execution; exact `int`/`rat` discrete convolutions $\to$ exact $O(n \log n)$ NTT + CRT.

<pre><code><i>// 1. Naive recursive Fibonacci -&gt; automatically lowered to O(log n) matrix squaring</i>
<i>//    (exact arbitrary-precision BigInt, zero exponential recursion).</i>
fib(n: <b>int</b>) -&gt; <b>int</b> = <b>if</b> n &lt;= 1 { n } <b>else</b> { fib(n - 1) + fib(n - 2) };

<i>// 2. Naive recursive Levenshtein -&gt; automatically lowered to tiled 2D affine wavefront</i>
<i>//    with O(min(m, n)) frontier ring, SIMD anti-diagonal strips, and multicore tiles.</i>
lev(i: <b>int</b>, j: <b>int</b>, a: [<b>int</b>], b: [<b>int</b>]) -&gt; <b>int</b> =
  <b>if</b> i &lt;= 0 { j }
  <b>else</b> <b>if</b> j &lt;= 0 { i }
  <b>else</b> {
    ca = a[i - 1] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> -1;
    cb = b[j - 1] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> -2;
    <b>if</b> ca == cb { lev(i - 1, j - 1, a, b) } <b>else</b> {
      d1 = lev(i - 1, j, a, b);
      d2 = lev(i, j - 1, a, b);
      d3 = lev(i - 1, j - 1, a, b);
      1 + min(min(d1, d2), d3)
    }
  };

<i>// 3. Array-builder recurrence -&gt; identical 1D scalar ring or d-D affine wavefront lowering.</i>
fib_builder(n: <b>int</b>[0..=16384]) -&gt; <b>int</b> {
  f[i <b>in</b> 2..=n] = f[i - 1] + f[i - 2] <b>with</b> f[0] = 0, f[1] = 1;
  f[n] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0
}

<i>// 4. Nested loop: invariant reduction hoisted O(N^2) -&gt; O(N), `j mod u` strength-reduced</i>
<i>//    to zero-idiv wraparound SIMD, and outer independent updates auto-vectorized/parallel.</i>
nested_sum(n: <b>int</b>[1..=10000], u: <b>int</b>[1..], r: <b>int</b>[0..&lt;10000]) -&gt; <b>int</b> {
  a = <b>for</b> i <b>in</b> 0..&lt;n {
    inner = <b>loop</b> j {
      <b>initial</b> acc = 0;
      <b>while</b> j &lt; n;
      acc' = acc + (j <b>mod</b> u);
      acc'
    };
    inner + r
  };
  a[r] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0
}</code></pre>

## 4. Polynomial $O(n \log n)$ Static Verification, Certifiable Facts, and the 9-Rung Ladder
Every core domain and constraint solver in `domains` runs in **provably polynomial time (targeting $`O(n \log n)`$)** with **zero wall-clock timeouts, zero heuristic iteration caps, and zero online NP-complete SMT**. Acceptance, rejection, and `DomainRefusal` (with concrete counterexamples and repair menus) are strictly invariant to declaration order, variable naming, and CPU speed.

### 4.1 What the Checker Certifies Automatically (12 Abstract Domains)

| Domain / Solver | Representation & Complexity | Certified Facts & Examples |
| --- | --- | --- |
| **Set-Theoretic Types** | Hash-consed canonical DNF + `CarrierMask` | Subtyping, disjointness, exhaustiveness, dead-arm pruning |
| **Integer Intervals & `IntervalSet`** | Exact unbounded `IntInterval` + sorted disjoint interval unions | `0 <= i && i < n`, `cp is int[0..<32, 92, 127..=159]`, machine-word fit (`i64`/`u8`), zero-check elision |
| **Congruences & Stirling Residues** | $x \equiv r \pmod m$ (`CRT`, Granger reduced product) + falling-factorial Stirling expansion | `n mod 2 == 0`, `(x^3 - x) mod 6 == 0`, `(x mod 2 == 1) => (x^2 mod 8 == 1)`, shift/mask strength reduction |
| **Finite Sets** | Canonical sorted `FiniteSet<T>` | Atom/literal membership, `match` coverage, exhaustive `CheckedExhaustive` proofs |
| **IEEE Float Classes** | `FloatInterval` in IEEE `totalOrder` + `may_be_nan` | `f64[finite]`, `f64[nonNaN]`, non-subnormal proofs gating hardware DAZ/FTZ instructions |
| **Reduced Rationals** | `rat[num a..=b, den c..=d]` (`den >= 1`) | Exact positive/bounded rational proofs without rounding drift |
| **Lengths & Cardinalities** | Integer intervals over `.len`, `::card` | Non-empty collection proofs (`xs::len >= 1`), array bounds elision |
| **Grammar Refinements** | `Utf8String matching grammar { ... }` | Nominal grammar identity and recorded implications (e.g., `UnitText`, `Ident`) |
| **Sparse Difference Graph (`DiffGraph`) & Labeled Union-Find** | $x - y \le c$, $O((V + E) \log V)$ + **PLDI-2025 Labeled Union-Find (`x = y + c`)** | Array bounds `i < n`, slice ordering `lo <= hi`, transitive offset equalities `x = y + c` (mechanized in Lean 4), negative-cycle UNSAT witnesses |
| **UTVPI Octagons (`UtvpiSolver`)** | $\pm x \pm y \le c$, doubled-graph $O((V + E) \log V)$ | Tight integer parity ($`2x \le 2k + 1 \implies x \le k`$), `a + b <= 49`, exact odd-cycle detection |
| **Acyclic / Triangular Linear** | Multi-variable linear equalities/inequalities over `int`/`rat` | Exact topological propagation; dense cyclic cores emit deterministic `CoupledDenseSystem` refusal |
| **HC4 Nonlinear + Nelson–Oppen + WTO** | 1-pass HC4 hull revision + union-find equality sharing + 2-phase Bourdoncle WTO fixpoint | `x * x < 100` $\implies$ `int[-9..=9]`, closed-form contracting recurrences (`y' = 3*y div 4 + x`), backward preimages for `@ensure`, symbolic `@cost(O(...))` upper bounds |

- **Exact Constraint Introspection (`::constraints`):** Compile-time expressions can inspect any value's checked constraint cell (`x::min`, `x::max`, `x::range`, `x::residue`, `x::minLen`, `x::maxLen`, `x::constraints.entails(...)`).
- **Closed `@ensure` Elimination:** `@ensure` never inserts silent runtime checks; it discharges `#invalid` via store entailment, `S0` PE, parameter domains, precondition hoisting, or port parse-schema absorption — or rejects naming the exact stopping operation.
- **Deterministic Structural Refusals:** Leaving the tractable core returns one of six named `RefusalKind` diagnostics (`NonLinearTerm`, `CoupledDenseSystem`, `ModulusOverflow`, `UnboundedSplit`, `VarOutOfBounds`, `InvalidConstraint`) with actionable repairs (intermediate bound, `@exact`, or opt-in Rung-8 `proof { }`).

### 4.2 Spec-Fixed 9-Rung Verification Ladder, Isolated Verifier, and Lean 4 Audit
Propositions (`law`), loop invariants (`@invariant`), termination measures (`@measure`), algebraic properties, and `@equivalent` switches all flow through one deterministic 9-rung ladder over the grade lattice $`\texttt{Axiom} \gt \texttt{CheckedExhaustive} \mid \texttt{Proved(cert)} \gt \texttt{Bounded} \gt \texttt{Obligated} \gt \texttt{Unknown}`$ (with orthogonal `Assumed(site)` waivers):

1. **Rung 1 — Exhaustive Evaluation & Parametric Naturality:** Enumerates finite/listed domains via PE; polymorphic fixed-shape laws discharge in one index-instance evaluation via parametric naturality.
2. **Rung 2 — Tractable Domains, Polynomials, Stirling Residues & Canonical Operator Normal Forms:** Sparse polynomial/bilinear reasoning (proving `y * w + x < h * w`), factor-preserving equality (`(1+x)^4096 == (1+x)^2048 * (1+x)^2048` without expanding), Stirling congruences, lattice/tropical/GF(2)-ANF/coprime-exponent normal forms, bounded one-unfolding, and one round of proved-law instantiation.
3. **Rung 3 — Weakly Term-Acyclic AC E-Graph:** Saturates under the 28-law catalog and proved non-growing laws with flattened sorted AC multisets (zero step limits, guaranteed termination).
4. **Rung 4 — Automatic Induction:** Structural induction on recursive types, Park fixpoint induction on `fix`, Hoare loop induction on `@invariant`, functional induction along `@measure` descent, and automatic monoid accumulator generalization.
5. **Rung 5 — Ordered Decision-List Bypass ($`O(n \log n)`$) & Non-Explosive Case Split:** Splits only when branch-join precision is lost; halts before exponential blowup, handing open splits to explicit `#cases`.
6. **Rung 6 — Explicit Bounded Model Checking:** Runs only on user-written finite bounds (never hidden cutoffs).
7. **Rung 7 — Content-Addressed Property Testing:** Deterministically seeded by BLAKE3 hash with $O(n \log n)$ halving shrinkers (below proof grade; never licenses optimizations).
8. **Rung 8 — LCF `Proof` Kernel, `@refines(by:)` + `S0`-Erased `lemma(p)`, Reflection (`#reflect`), & `--replay-only` `zed.proof`:** Checks 10-constructor `Proof` terms (`#eval`, `#domain(LinearCert)`, `#rewrite`, `#chain`, `#cases`, `#induction`, `#use`, `#implies`, `#reflect`, `#assume`), LCF tactics (`using`, `byInduction`, `byStrongInduction`, `bySimp`, `byCases`), **`@refines(by:)`** refinement witnesses, **`S0`-erased `lemma(p)`** declarations (`0 B` emitted into runtime binaries), and user `@decides(Theory)` reflected normalizers. Non-trivial witnesses serialize into BLAKE3-pinned `zed.proof` files; imported packages and `--replay-only` builds verify strictly by cold replay with all proof search disabled.
9. **Rung 9 — Auditable Waivers (`@assume`):** Recorded alongside achieved grade; rejected under `zedc build --strict` and always overridden by any refutation.

**Sealed Trusted Computing Base (`verify` + Lean 4):** Zed's pure-Zed `verify` package sits isolated with **zero dependency** on `domains`, `check`, `opt`, `stage`, or `codegen`. It independently replays 3-opcode Farkas / Gomory–Chvátal `LinearCert`s (`Premise`, `NegatedGoal`, `Combine`), exact-integer `BilinearCert`s, `FPTaylor` error-bound proofs, 10-constructor `Proof`s, and ZIR BLAKE3 hash chains in $O(|\text{cert}|)$ time. Its core replay rules, optimization laws (including Rideau–Leroy `regalloc_verify`, boundary-only NaN canonicalization `F64NanCanonSinkSound`, PLDI-2025 Labeled Union-Find `x = y + c`, post-link `@stack` SCC certification, `OutcomeDisjointRestitution`, `SentinelRestitutionSound`, `StrByteCharTotalitySound`, `SmallBytesRegPack`, `BiMapInvolutionSubtype`, `NestedRecordThetaSroa`, `CodecGrammarZeroAlloc`, and `SelfhostFixpointWheeler`), and `MOp` machine-code verifier are machine-checked in Lean 4 (`verify/lean/ZedVerify.lean`, **`2,241+` verified kernel theorems**, `0` `sorry`, `0` custom axioms under `lean --trust=0 -DwarningAsError=true`; see [Verification](Verification)). Pure-Zed anti-cheating **`kernel_gate`**, cache-bypassing transitive trust auditor **`proof_audit`**, post-link `@stack` SCC certification, and binary FFI `.init_array` static-constructor bans seal the trust boundary.

**Three Monotonic Build Tiers (`zedc build`, `--strict`, `--total`) & TLA+ State-Machine Checking:**
- `--strict` rejects unproven `#bug` sites, `@assume` waivers, non-isolated foreign libraries, and unbounded memory values; `--total` additionally requires termination proofs on every loop/recursion.
- Generation loops directly model TLA+ state machines (`initial` = `Init`, primed `x'` = `Next`, `::frames` = behavior trace, `@invariant(p)` = $\square P$, monotone `fix` = explicit-state model checking with first-class replayable counterexample traces).
- `@cost(#required);` mandates checked `@cost(O(...))` bounds on every function in a unit, requiring an explicit `reason:` whenever complexity exceeds $O(n \log n)$.

<pre><code><b><i>@cost</i></b>(<b>#required</b>);

<i>// Proved automatically by Rung 2 (Stirling falling-factorial residue test)</i>
law cube_mod_six(x: <b>int</b>) = (x * x * x - x) <b>mod</b> 6 == 0;

<i>// Proved automatically by Rung 2 (bilinear premise product)</i>
law stride_in_bounds(y: <b>int</b>[0..], x: <b>int</b>[0..], h: <b>int</b>[1..], w: <b>int</b>[1..]) =
  (y &lt; h &amp;&amp; x &lt; w).implies(y * w + x &lt; h * w);

<i>// Checked @cost upper bound + Hoare loop @invariant (Rung 4) + single-origin `.acc'`</i>
<b><i>@cost</i></b>(O(xs::len))
sum_nonneg(xs: [<b>int</b>[0..]]) -&gt; <b>int</b>[0..] {
  run = <b>loop</b> i {
    <b>initial</b> .acc = 0;
    <b>while</b> i &lt; xs.len;
    <b><i>@invariant</i></b>(acc &gt;= 0);
    v = xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0;
    .acc' = acc + v;
  };
  run.acc'
}</code></pre>

## 5. Set-Theoretic Type System, Inference, Morphisms, and Surface Ergonomics
### 5.1 Kinded Semantic Subtyping & Disjoint Carriers
Types denote sets of values partitioned across pairwise-disjoint carriers (`()`, `bool`, `int`, `rat`, distinct float formats, `Utf8String`/`Bytes`, `#_` atoms, tuples `(..)`, open structural records `{..}`, arrays `[T]`, sets `Set(T)`, and general morphisms `L .. U -> V`). Subtyping is strictly semantic:

```math
S <: T \iff \text{is\_empty}(S \mathbin{\&} !T)
```

- **Full Boolean type connectives:** Unions (`A | B`), intersections (`A & B`), kind-local complements (`int & !0`), and differences (`T \ #notFound`).
- **Bracket & predicate refinements:** Transparent refinements (`(x: int where x >= 0 && x < 10)`) are identical to `int[0..<10]`; multi-interval integer unions (`int[0..<32, 92, 127..=159]`) coalesce eagerly into canonical `IntervalSet`s tested via `x is T` or `x in s` (lowered across 5 native tiers down to branchless bitmasks).
- **Spare-value atom packing:** A union of a bounded integer domain and failure/tag atoms (`int[0..<100] | #unknown | #bad`) packs tag atoms into unused bit patterns with zero separate tag word (fitting in a single `u8`).
- **Regular contractive recursive types (`mu`) with automatic `.fold`/`.map`:** Value-position recursive unions automatically gain structurally terminating `.fold(alg)` catamorphisms and `.map(Param: f)` functors that deforest intermediate trees.
- **No `enum` keyword:** Named atom unions (`type Color = #red | #green | #blue;`) mark family atoms as data (distinct from inline loose failure atoms like `int | #notFound`), providing `Color::values`, `with order(#declared)`, string round-tripping (`Utf8String(c)` / `Color(s)`), and exact exhaustive `match`.

### 5.2 Unified Two-Bound Morphisms & Bijective Maps (`<->`)
One single variance law governs functions, arrays, tensors, strings, maps, sets, and records:

```math
(L_1 .. U_1 \to V_1) <: (L_2 .. U_2 \to V_2) \iff L_2 <: L_1 \;\land\; U_1 <: U_2 \;\land\; V_1 <: V_2
```

- **Guarantee `L` vs. Permission `U`:** Callable functions `(P) -> R` carry open permission `U = _` (classical contravariant parameter / covariant return subtyping); observable data morphisms `L .. U -> V` bound `U` so `::domain`, `::card`, and `.inv` remain exact. Indexing `m[k]` is total (`V`, zero runtime check) when `k <: L`, a compile error when `k` is disjoint from `U`, `V | #outOfBounds` on contiguous intervals (`[T]`, `Utf8String`), and `V | #notFound` otherwise.
- **Auto-total constant maps & zero-alloc `S0` folding:** Indexing a constant map whose domain covers the key's refined type (or inside a `k in m` flow-narrowed branch) proves totality at compile time — erasing `#notFound` handlers completely and folding static lookups at $`\mathbf{S}_0`$ with zero runtime heap allocation.
- **Application $\equiv$ indexing:** Because `U <: _`, any exact array or map passes directly wherever a callable function is expected.
- **Declarative remapping, algebraic folds/scans (`><`, `.scan`, `.foldl`), & named-axis joins:** Multi-level morphisms support `as ... into ...` remapping, `><` parallel reductions (`tree`, `compensated`, `unordered`), `.scan(init, f)` prefix scans (`#canonicalTree` / `#parallel` / `#sequential`), `.foldl(init, f)` left folds, named-level slicing `m[region: "west"]`, and automatic joins on shared level names (`&&` inner, `||` outer, `&& ?` left, `&& !` anti-join).
- **First-class bijective maps (`K <-> V`, `K <->? V`, `m.inv`):** Declares invertible mappings enforcing bijectivity at compile time on static displays (`CheckedExhaustive`) and dynamically on `<->?` fallible construction. Both key and value indices are co-indexed synchronously on every mutation; `m.inv` returns the inverse in $O(1)$, and unused `.inv` emits `W_BIMAP_INV_UNUSED`.

### 5.3 Bidirectional Inference, `DotAssign` Blocks, Single-Origin `acc'`, and Syntax Highlights
- **Exact literal singletons & path-sensitive narrowing:** Literals infer singleton domains (`x = 42` $\to$ `int[42..=42]`), collapsing at explicit ascriptions and widening at loop heads and unannotated module exports. `if`, `match`, `is`, `else #atom ->`, `&&`, `||`, and compound guards narrow both types and relational intervals automatically. Typed holes (`?`) print expected types and matching in-scope bindings (`zedc query --holes --json`).
- **Default-local `DotAssign` blocks (Four Block Forms):** Inside `{ ... }`, bare `x = e;` is always block-local; leading `.x = e;` exposes a structural record field (Form 2 `{ .a = 1; .b = 2; }` $\to$ `{ a: int, b: int }`, Form 3 bare tail expression returns a value). `local` is used only on unit-private top-level declarations and private struct fields.
- **Single-origin loop generations (`acc` vs. `acc'`):** Inside a loop body, `acc` *always* means the value entering the current iteration, and `acc'` *always* means the updated value for the next iteration (DAG-scheduled after `acc' = ...` computes). Ending a Form 3 loop with `acc'` returns the final updated value; Form 2 loops may also dot-expose `.acc'` and read `loop { ... }.acc'` on exit.
- **Uniform syntax, explicit `@sentinel` discipline, disjoint domain-atom rewrites, & statically total `byte_at`/`char_at`:** Zero implicit numeric conversions, zero null, zero exceptions. Fallible expressions handle errors in **one single `else` clause** (`else { #a -> x, #b -> y }`, `else (#a | #b) -> x`, `_ -> ...`); bare `else val` (`E_SYN_BARE_ELSE`) and chained `else ... else ...` (`E_SYNTAX_CHAINED_ELSE`) are rejected at parse. Disjoint domain-atom rewrites compile with zero warnings, while in-domain defaults require explicit **`@sentinel`** (`@sentinel -1`, parenthesized `@sentinel (a + b)`, or double-ended conditional forms). Bounded `s.byte_at(i)` and constant-literal `s.char_at(i)` narrow to statically total lookups with zero runtime check. Also features **`with prop: val` pipe syntax** for single-stream `|` shell pipelines, UFCS (`x.f(a)`), canonical punning (`x:`), named & default parameters, partial currying via `...`, infix calls via `~name~`, and parenthesized operator patterns `(0..=9)` / `(-1 | 10)`.

<pre><code><i>// Predicate `where` refinements &amp; coalesced IntervalSet test (branchless bitmask / range)</i>
<b>type</b> EvenByte = (b: <b>int</b>[0..=255] <b>where</b> b <b>mod</b> 2 == 0);
<b>type</b> EscapeCp = <b>int</b>[0..&lt;32, 92, 127..=159, 8234..=8238];
needs_escape(cp: <b>int</b>) -&gt; <b>bool</b> = cp <b>is</b> EscapeCp;

<i>// Single-`else` multi-arm failure handling (`_` catches remaining atoms cleanly;</i>
<i>// bare `else` and chained `else ... else ...` are rejected at parse)</i>
compute_rate(divisors: [<b>int</b>], slot: <b>int</b>) -&gt; <b>int</b> | <b>#outOfBounds</b> | <b>#divByZero</b> {
  d = divisors[slot];
  120 <b>div</b> d
}
rate_or_code(divisors: [<b>int</b>], slot: <b>int</b>, stale: <b>bool</b>) -&gt; <b>int</b> {
  raw = <b>if</b> stale <b>then</b> <b>#staleSlot</b> <b>else</b> compute_rate(divisors, slot);
  raw <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> -1, <b>#divByZero</b> -&gt; <b><i>@sentinel</i></b> 0, _ -&gt; <b><i>@sentinel</i></b> -2
}
<i>// Disjoint domain-atom rewrite (zero annotation) &amp; double-ended @sentinel form</i>
find_user(users: <b>Utf8String</b> -&gt; <b>int</b>, uid: <b>Utf8String</b>) -&gt; <b>int</b> | <b>#userNotFound</b> =
  users[uid] <b>else</b> <b>#notFound</b> -&gt; <b>#userNotFound</b>;
clamped_at(xs: [<b>int</b>], i: <b>int</b>) -&gt; <b>int</b> =
  xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b>if</b> i &lt; 0 <b>then</b> <b><i>@sentinel</i></b> -1 <b>else</b> <b><i>@sentinel</i></b> 999999;

<i>// First-class bijective map (`K &lt;-&gt; V`) with O(1) `.inv` &amp; algebraic parallel reduction (`&gt;&lt;`)</i>
<b>type</b> JoinKind = <b>#inner</b> | <b>#left</b> | <b>#right</b> | <b>#outer</b>;
JOIN_CODE: JoinKind &lt;-&gt; <b>int</b>[0..=3] = { <b>#inner</b> &lt;-&gt; 0, <b>#left</b> &lt;-&gt; 1, <b>#right</b> &lt;-&gt; 2, <b>#outer</b> &lt;-&gt; 3 };
decode_join(code: <b>int</b>[0..=3]) -&gt; JoinKind = JOIN_CODE.inv[code];
word_lines(words: [<b>Utf8String</b>]) -&gt; [<b>Utf8String</b>] {
  counts = words.group(w -&gt; w.lower).map(g -&gt; g.count);
  (counts <b>as</b> (w -&gt; n) <b>into</b> ((n, w) -&gt; "${w}: ${n}")).orderedValues
}</code></pre>

*(See [Language Guide](Language-Guide) for full Form 2 dot-exposed vs. Form 3 trailing loop readouts, pure `inst*.method()` desugaring, `BiMap`, `struct ... grammar`, and packed imports.)*

## 6. Facets, Algebraic Theories, Information-Flow Taints, `mustConsume`, and `@cryptosafe`
### 6.1 One Unified `Facet(E, V)` Algebra (`@` and `with`)
Physical units, information-flow taints, numerical precision, collection ordering, tensor layouts, algebraic laws, cost bounds, and linear resource tracking are all instances of **one compile-time `Facet(E, V)` / `Lattice(E)` mechanism** (`25` prelude facets + `35` `LANG_FACTS` language-defined facts plus `@intrinsic`, and user-defined total facets). `@name(args)` (prefix) and `with name(args)` (postfix) are two spellings of the exact same attachment; `x::name` reads metadata facts without invoking functions, while `x.name` accesses fields or calls functions (UFCS).

- **Three power-bounded kinds:** `#semantic` (`units`, `taint`, `inexact`, `precision`, `order`, `mustConsume`), `#evidence` (carries a `holds: (E, V) -> bool` concretization whose soundness laws must reach proof grade: `associative`, `commutative`, `idempotent`, `injective`, custom user `parity`), and `#hint` (never alters semantics or equality: `layout`, `names`, `cost`, `@target`).
- **Dead-branch exclusion & strict removal (`without`):** No facet, taint, precision downgrade, or capability requirement from a `GuardSelect`-pruned dead branch ever leaks out. Only `units`, `names`, and `order` allow explicit `without name(args)`; `taint`, `inexact`, `precision`, and `mustConsume` can never be silently stripped.

### 6.2 Algebraic Theories (Traits Without Global Coherence Hazards)
- A **theory** is a structural `interface` carrying `law` members (e.g., `Semigroup(T)`, `Monoid(T)`, `CommRing(T)`, `Field(T)`, `OrderedMap(K, V)`) and optional `@erased` specification predicates.
- **Models are ordinary values** passed explicitly as arguments; law obligations discharge at proof grade when ascribed.
- **Interface-pinned proof caching:** Caller proofs in `zed.proof` key against the **interface/theory content address**, never the concrete provider implementation.

### 6.3 Information-Flow Taint, Capabilities, and Linear `mustConsume`
- **Total RVSDG taint noninterference (`#clean < #untrusted`, plus custom `#pii`, `#secret`):** Joins taints from all operands, `if`/`match` selectors, lookup keys, collection domain taints, and failure atoms; sinks require `with taint(#clean)`; only `@sanitizer` lowers taint (`0 B` runtime cost).
- **Structural capabilities & zero ambient authority:** Ports (`MainArgs`, `Files`, `Net`, `Clock`, `Process`) cannot be reached by bare global names; every post-PE live call graph is checked statically against `zed.manifest` grants.
- **Linear `mustConsume` without borrow-checker sigils:** Enforces single consumption across explicit consumer transitions (`commit`, `rollback`) with fallible/abort cleanup support.

### 6.4 `@cryptosafe(#secret)`: End-to-End Constant-Time Execution & Return Wiping
`@cryptosafe(#secret)` verifies context-sensitively across all transitive callees that branches, memory addresses/allocation sizes, non-DIT instruction operands, and traps/port calls are **100% independent of secrets** — lowering secret branches to `ctselect`/`cmov`/`csel`, full-scanning lookups, padding secret loops to public bounds, auditing emitted machine code, enabling `PSTATE.DIT` / Intel `DOIT`, and zeroizing every secret register, locked trampoline stack slot, and heap buffer on return.

### 6.5 Low-Overhead Nanosecond Monotonic Timer & Immutable Value-Threaded `Random`
- **Nanosecond Monotonic Timer & Wall Clock (`Clock` port):** Specialized at `S0` per OS (`0 B` unselected adapters): Linux vDSO `CLOCK_MONOTONIC`, macOS `CLOCK_UPTIME_RAW`, Windows 128-bit QPC, and WASI `clock_time_get`.
- **Immutable Value-Threaded `Random`:** `Random.from_seed(seed)` (splittable **Xoshiro256++**, `PortCaps = []`, deterministic across parallel tasks) and `Random.system` (**ChaCha20 CSPRNG** with continuous **NIST SP 800-90B** RCT/APT entropy health monitoring and fail-closed `#insufficientEntropy` / `#entropyHealthFailed` / `#nonCryptoRng` errors).

<pre><code><i>// Structural algebraic theory (interface + law) with explicit model value</i>
interface Monoid(T) {
  zero: T,
  combine: (T, T) -&gt; T,
  law assoc(a: T, b: T, c: T) = combine(combine(a, b), c) == combine(a, combine(b, c)),
}

<i>// Taint noninterference + auditable @sanitizer boundary</i>
<b><i>@sanitizer</i></b>
sanitize_param(raw: <b>Utf8String</b> <b>with</b> <b>taint</b>(<b>#untrusted</b>)) -&gt; <b>Utf8String</b> <b>with</b> <b>taint</b>(<b>#clean</b>) =
  <b>if</b> raw.len == 0 <b>then</b> "none" <b>else</b> "safe_${raw.trim}";

<i>// Linear mustConsume resource protocol (zero move/lifetime sigils)</i>
<b>type</b> OpenTx = TxHandle <b>with</b> mustConsume(
  by: [commit, rollback],
  <b>else</b>: "commit or rollback tx",
);

<i>// End-to-end constant-time comparison with automatic ctselect &amp; return wiping</i>
<b><i>@cryptosafe</i></b>(<b>#secret</b>)
ct_mac_equal(expected: <b>Bytes</b> <b>with</b> <b>taint</b>(<b>#secret</b>), actual: <b>Bytes</b>) -&gt; <b>bool</b> =
  expected == actual;</code></pre>

## 7. Exact Numerics, 15 GPU/CPU Float Formats, Physical Units, and Symbolic/AD Calculus
### 7.1 Exact vs. Strict IEEE 754, Precision Lattice, `@approx`, `Fixed`, and `Quant`
- **Unbounded `int` (with exact kept powers $`s \cdot \prod q_i^{e_i}`$) & exact `rat`:** Machine widths (`i8`–`i128`, `u8`–`u128`) are ordinary domain aliases (`u8 = int[0..=255]`). Exact kept-power arithmetic computes huge powers (`2^10000`) in linear time over coprime bases; Euclidean `div`/`mod` guarantees $`0 \le x \bmod m \lt m`$.
- **Strict IEEE 754-2019 default with boundary-only NaN canonicalization & `<= 0.5 ULP` `elem_cr` (zero `-ffast-math`):** Bit-identical across `#cpu`, `#wasm`, `#gpu`, and `#mcu`, keeping inner arithmetic loops branch-free while canonicalizing NaN bit-identically (`0x7ff8_0000_0000_0000`) at all 11 observation/boxing boundaries (proved in Lean 4 `F64NanCanonSinkSound`, with `--debug-nan-origin` tracing). `int(x)` requires proven integrality; explicit rounding defaults to IEEE ties-to-even; `allocate(total, weights, places: k)` performs exact largest-remainder conservation.
- **Precision-contamination lattice (`#exact < #ieee < #approx < #quantized`):** Tracks rounding provenance and warns on `==` or map keys over `inexact()` floats.
- **Lexical `@approx` + `FPTaylor` verification:** Unlocks hardware `RSQRTPS`/`rcp.approx`, Remez minimax polynomials, 256-entry SIMD activation LUTs, CORDIC, or `Fixed(intBits:, fracBits:)`, statically proved inside `verify` via first-order symbolic Taylor sensitivity bounds (`FPTaylor`).
- **Complete 15-format GPU/CPU float & sub-byte integer spectrum:** `f128`, `f64`, `f32`, `tf32`, `f16`, `bf16`, `f8e5m2`, `f8e5m2fnuz`, `f8e4m3`, `f8e4m3fn`, `f8e4m3fnuz`, `f6e3m2`, `f6e2m3`, `f4e2m1`, plus `e8m0` OCP MX v1.0 shared block scales; `i1..=i128`, `u1..=u128`, balanced ternary `t1_58`, and `Quant(elem:, scale:)` — with deterministic CPU/GPU emulation fallbacks and hardware-verified **Ozaki II** `fp64` emulation (up to 83× on NVIDIA Blackwell).
- **Four Hurwitz normed division algebras & N-D tensors:** `real` ($`\mathbb{R}`$), `complex` ($`\mathbb{C}`$), `quat` ($`\mathbb{H}`$, supporting both `quat(re, [i, j, k])` and `quat(w, x, y, z)`), and `oct` ($`\mathbb{O}`$, supporting both `oct(re, [e1..e7])` and `oct(e0..e7)`) with exact carrier laws, generalized $k$-level tensors `[T; d1, ..., dk]`, per-axis units, and hierarchical `layout(...)` + GF(2) `swizzle(...)` `#hint` combinators.

### 7.2 Physical Units (Zero Runtime Cost)
Physical units form a finite-dimensional vector space over $\mathbb{Q}$ (`units("kg m/s^2")`, rational powers `m^(3/2)`, 948 collision-free SI/IEC/information spellings with full Unicode & ASCII parity, completely erased at $`\mathbf{S}_0`$):

- **Quantity kinds:** Distinguish dimensionally identical concepts (`N m #torque` vs `J`, `Gy` vs `Sv`, `Bq` vs `Hz`).
- **Affine point units:** `°C` (offset $`273.15\text{ K}`$) obeys exact affine algebra (`°C - °C -> K`, `°C + K -> °C`; `°C + °C`, `2 * °C`, and `°C > K` are compile errors).
- **Exact cross-unit comparisons & logarithmic units:** `7 with units("bit") < 1 with units("B")` compares exact scaled values without lossy rounding; `log`/`exp` carry invariant logarithmic units.
- **$O(d \log d)$ shortest-form printing:** Diagnostics print canonical base form paired with shortest single-alias form (`kg m^2/s^2 (J)`, `8388608 B (8 MiB)`).

### 7.3 First-Class Symbolic Algebra and Automatic Differentiation over `::zir`
Any pure lambda's hash-consed IR (`((x: f64) -> ...)::zir`) is directly transformable by proof-checked symbolic and AD operators, with **functorial dimensional-unit propagation** across every derivative, gradient, integral, JVP, VJP, and HVP:

- **Symbolic CAS:** `derivative` / `diff`, `simplify` (floats require explicit `laws: #reals`), `expand`, `collect`, self-certified `integral` (with Risch `#notElementary` / `#notInCarrier` diagnostics), and Boolean/bit-word `nnf`, `anf`, `dnf`, `cnf`, `minimize` (Espresso), `sat`, `valid`, `equivalent`, `modelCount`.
- **Automatic differentiation (`grad`, `jvp`, `vjp`, `hvp`):** `jvp` (forward mode), `vjp` and `grad` / `gradient` (reverse mode via `jvp` $\to$ PE unzip $\to$ linear transpose, using linear tape or **Revolve binomial checkpointing**), and $O(\text{work}(f))$ forward-over-reverse `hvp`. Non-differentiable kinks fail cleanly with `#notDifferentiable(at: site)`.

<pre><code><i>// 15-float (`f4e2m1`..`f128`, `bf16`, `e8m0`) &amp; sub-byte integer (`i4`, `t1_58`) carriers</i>
<b>struct</b> QuantTile { w_fp4: [<b>f4e2m1</b>; 32], scale: <b>e8m0</b>, bias: <b>bf16</b>, mask: <b>u4</b>, tern: <b>t1_58</b> }

<i>// Affine point unit algebra (`degC` / `°C`) + exact cross-unit comparison</i>
dt: <b>f64</b> <b>with</b> <b>units</b>("K") = (25.0 <b>with</b> <b>units</b>("degC")) - (20.0 <b>with</b> <b>units</b>("degC"));    <i>// 5.0 K</i>
warmed: <b>f64</b> <b>with</b> <b>units</b>("degC") =
  (20.0 <b>with</b> <b>units</b>("degC")) + (5.0 <b>with</b> <b>units</b>("K"));  <i>// 25.0 degC</i>
fits: <b>bool</b> = (7 <b>with</b> <b>units</b>("bit")) &lt; (1 <b>with</b> <b>units</b>("B"));  <i>// true (exact!)</i>

<i>// Symbolic calculus &amp; built-in AD (`grad`, `jvp`, `vjp`, `hvp`) with SI unit propagation</i>
pos(t: <b>f64</b> <b>with</b> <b>units</b>("s")) -&gt; <b>f64</b> <b>with</b> <b>units</b>("m") =
  0.5 * (9.81 <b>with</b> <b>units</b>("m s^-2")) * t * t;

vel = derivative(pos);              <i>// (f64 with units("s")) -&gt; f64 with units("m s^-1")</i>
acc = derivative(vel);              <i>// (f64 with units("s")) -&gt; f64 with units("m s^-2")</i>
v3 = vel(3000.0 <b>with</b> <b>units</b>("ms"));  <i>// lossless rescaling ms -&gt; s; evaluates to 29.43 m s^-1</i>

cubic(x: <b>f64</b>) -&gt; <b>f64</b> = x * x * x - 3.0 * x;
slope_at_2 = grad(cubic, 2.0);               <i>// reverse-mode scalar derivative -&gt; 9.0</i>
(y_fwd, dy_fwd) = jvp(cubic, 2.0, 1.0);      <i>// forward-mode primal + tangent  -&gt; (2.0, 9.0)</i>
(y_rev, pullback) = vjp(cubic, 2.0);         <i>// reverse-mode primal + pullback</i>
curv_at_2 = hvp(cubic, 2.0, 1.0);            <i>// O(work) Hessian-vector product -&gt; 12.0</i>

<i>// Multi-axis reverse-mode gradient with heterogeneous per-axis physical units: (N, W)</i>
energy(x: <b>f64</b> <b>with</b> <b>units</b>("m"), t: <b>f64</b> <b>with</b> <b>units</b>("s")) -&gt; <b>f64</b> <b>with</b> <b>units</b>("J") =
  (10.0 <b>with</b> <b>units</b>("N")) * x + (5.0 <b>with</b> <b>units</b>("W")) * t;
(fx, power) = gradient(energy, 2.0 <b>with</b> <b>units</b>("m"), 3.0 <b>with</b> <b>units</b>("s"));</code></pre>

## 8. Algebraic Property Tracking on Morphisms
Zed tracks algebraic properties **per function arrow** (carrier-aware: `+` is associative on `int`/`rat` and refuted on `f64`; `*` is associative on `quat` and non-associative on `oct`) — **automatically and demand-driven** without requiring manual `@associative` annotations:

| Tracked Properties | Automatic Derivation & Checking | Compiler Optimization Unlocked |
| --- | --- | --- |
| `associative`, `commutative`, `idempotent`, `identity(e)`, `zero(z)`, `selective` | Rung 2 canonical normal forms (lattice, tropical, GF(2) ANF, Stirling mod-poly), selection rule, carrier transport, $O(N^2)$ clique check, $O(N^2 \log N)$ Light's test w/ Hopcroft refinement | Parallel tree reduction (`><`), unordered combine-as-arrives (`commutative`), deduplication (`idempotent`), empty-collection fold identity, zero short-circuiting (disabled on `#secret`), Knuth–Dijkstra (`selective` + superior) |
| `injective`, `surjective`, `inverse(g)` | Strict tonicity (`↑s`/`↓s`) $\implies$ `injective`, witness-catalog bijections, exhaustive display verification | Collision-free remaps & reindexing (`as ... into ...`), bijective `<->` / `.inv`, compiler-chosen AoS $`\leftrightarrow`$ SoA / tiled / swizzled layout remapping |
| `monotone(↑s \| ↑ \| const \| ↓ \| ↓s)`, `inflationary` | Structural interval/sign analysis over total arrows | Semi-naive delta `fix`, CALM coordination-free parallel cones, backward preimage bisection, sorted-order preservation through remaps |
| `leftDistributesOver`, `rightDistributesOver` | Algebraic normalizers + proved laws | Semiring matrix prefix scans, Tarjan-SCC Bellman closure, bilinear contraction factorization |
| `reflexive`, `symmetric`, `transitive`, `total` | Order/equivalence law discharge | Deterministic sorting, canonical set/map keys, `match` decision lists |
| `idempotentWrite` (`@idempotentWrite`) | Checked effect/port facet | Safely gates `retry`, `repeat`, and `hedge` resilience combinators on ports (rejecting non-idempotent retries with `E_EOP_NON_IDEMPOTENT_COMBINATOR`) |

**Strict Soundness Split:** Only proof-grade evidence (`Axiom`, `CheckedExhaustive`, `Proved(cert)`) licenses typing conclusions and dynamic scheduling freedoms; property tests (`Bounded`/`Obligated`) never license optimizations, and `@assume` is rejected under `--strict`.

## 9. Performance Architecture (The 5-Layer Speed Engine)
Zed is engineered from first principles to match or beat `-O3` C on single-core workloads while scaling cleanly across multicore CPUs and GPUs — without manual memory management, unsafe pointers, or `-ffast-math`. Every performance mechanism sits in one of five cooperating layers, and every algebraic or fusion rewrite emits a BLAKE3 `RewriteCertificate` verified independently by `verify`:

| Layer | Core Principle | Implemented Mechanisms |
| --- | --- | --- |
| **1. Eliminate Work Before Runtime ($`\mathbf{S}_0`$ PE)** | The fastest instruction is the one never emitted | Full-language $`\mathbf{S}_0`$ constant folding; polyvariant `mix` specialization deduplicated by `CanonicalSpecHash`; Jones's `.rodata` LUTs; **`S0` cross-platform guard tree-shaking** (`target_os()` / `target_isa()` / `TargetSpec` erasing 100% of unselected OS/ISA branches, strings, and platform adapters to `0 B` per binary); pure-Zed `zedc_full` native ELF64 `build` down to **`536 B`–`568 B`** standalone `x86_64-linux` executables (`< 1 MB` general stripped ceiling); zero-cost `S0` erasure of units, taints, `@refines(by:)` + `lemma(p)` proofs, `names`, and `layout`; Futamura 1st-projection `struct ... grammar` codecs; single **global bounded-LRU build cache** (`$ZED_CACHE_DIR`, `zedc cache`) with `.zedi` interface-hash early cutoff. |
| **2. Eliminate RAM Traffic (Registers & Reuse)** | Keep data in registers and L1; never allocate what can stream | **Vertical & horizontal Weld fusion** (`Appender`/`Merger`/`DictMerger`/`VecMerger`); **cross-function recursive/TRMC deforestation** (`RecDeforest`, `TrmcStageFuse`) & **cross-function collection producer-consumer hoisting** (`cross_fn_fuse`: `.where`/`.map`/`>< (+)` pipelines and 2-input zipped producers in registers with `0 B` intermediate heap RAM); **DBSP push-pull stream fusion** (`FusedPushPull`) + arrangement CSE; **Perceus `RC == 1` in-place mutation** + residual-shell reuse + 24B `NichedPairNode` / 56B `Tuple2Slab`; static `SharePlan` non-atomic local RC; **14-byte inline SSO `Word`** (`SmallString`/`SmallBytes` `0..=14` B in 112-bit register lanes, `0` allocs); **SIMD tag-window `FlatMap` (`87.5%` load, zero tombstones) & radix-16 persistent `PMapBTree`**; spare-value atom packing (`u8`); unboxed register SSA; multi-state `for`-loop register unpacking (`theta_unpack_state`); flat-record direct field loads; zero-copy `layout(...)` + GF(2) XOR-swizzled cache blocking; $O(\text{frontier})$ ring buffers for $d$-D DP. |
| **3. Eliminate Algorithmic & Loop Overhead** | Lower asymptotic complexity and strip hot-loop checks | **28-law algebraic catalog** + $O(V + E)$ linear canonicalizer + **flattened sorted $O(m \log m)$ AC-multiset e-graph** + Schwartz–Zippel $O(n)$ refutation; naive recursion $\to O(\log n)$ companion-matrix squaring / $O(n)$ scalar rings / $d$-D affine wavefronts; nested-loop invariant reduction hoisting ($`O(N^2) \to O(N)`$); zero-`idiv` unit-stride modulo wraparound (`iv_mod_sr`) & loop-invariant `FastDiv` multiply-shift hoisting; 3-region boundary-unswitched branchless tiling; single-branch unsigned bounds checks (`UInt(idx) < UInt(len)` — never disabled); `domains` + **PLDI-2025 Labeled Union-Find (`x = y + c`)**-proved bounds/overflow/`#divByZero` check elision; 5-tier `IntervalSet` bitmask lowering; $O(1)$-stack tail-call & mutual-SCC contification (`contify_scc`); small helper/leaf inlining + projection folding; finite-closure defunctionalization; finger-tree rope concatenation/slicing rewrites; Blelloch FSM scans, Tarjan-SCC Bellman closure, Knuth–Dijkstra fixpoints, exact $O(n \log n)$ NTT+CRT convolution. |
| **4. Maximize Hardware Throughput (SIMD, Multicore, GPU)** | Saturate vector lanes, cores, and tensor engines deterministically | Intra-hyperplane $d$-D SIMD strips ($`\mathbf{v} \in \ker(\mathbf{n})`$); EVL predicated-tail vectorization; SLP & loop auto-vectorization; direct AVX2+FMA `vfmadd213sd` & XMM coalescing; **Pettis–Hansen PGO layout**; **Rideau–Leroy `regalloc_verify`**; `--cpu-tiers` multi-versioning & `@intrinsic` dispatch; **ML compiler-pushdown** (fused quantized GEMM, online Flash softmax, `vmap` batch lifting, `vpshufb`/`vpermb`/`vtbl`/`vpdpbusd`/`sdot` quantized kernels); exact Payne–Hanek `<= 0.5 ULP` elementary math + boundary-only IEEE-754 NaN canonicalization; Z3-verified `MOp` ISA superoptimization peepholes; quantum-gated `HeartbeatScheduler` multicore work-stealing + speculative `&&&`/`\|\|\|` cancellation; GPU NESL/Futhark segmented flattening, recursion-free level-sorted tree folds, & hardware-verified Ozaki II `fp64` emulation (up to 83× on Blackwell); **Dual-Strategy Lowering** (`Speed` monomorphized vs. `Fast` layout-polymorphic). |
| **5. Enforce Performance Permanently** | Catch every asymptotic or allocation regression mechanically | `@cost(#required);` static complexity contracts (`f::cost`, `f::depth`, `f::costWithMultipliers`); `@equivalent` crossover checks; `zed_benchkit` Core-0 hardware-PMU (`RetiredInstructions`) + `CountingAllocator` $1\times \to 8\times$ asymptotic scaling assertions (`ExpectZero` / `MustAllocate`) with mandatory negative controls; **`OptFallback` zero-silent-degradation ledger** (`zedc opt-audit`, 11 typed `FallbackLoss` classes + LSP inlays + CI fallback budgets); **Quartz multi-core critical-path tracer** (`zedc profile`, $O(n \log n)$ sweep-line `dt / active_workers` + Hollingsworth critical-path DAG + Chrome Trace JSON); `--debug` location-preserving rewrite filter keeping DWARF 5 debugging intact. |

**Verified Hardware-PMU Performance Highlights:** On pinned Core-0 hardware-PMU runs (strict IEEE-754, zero `-ffast-math`, zero manual memory management), pure-Zed AOT binaries achieve **`1.37x` fewer cycles** than `gcc -O3 -flto` on `spectral_norm`, **`1.13x` fewer cycles** than `gcc -O3 -flto` on `nbody`, beat Wolaz and Google Heap/Arena on `protobuf_3way` at **`0.00 B/op` heap**, and deliver:

- **Multi-Level Nested-Record `Theta` SROA & Loop-Depth Hot Inlining:** **`118.59x`** Physika integrator speedup by recursively scalar-replacing nested loop-carried records into registers alongside loop-depth-weighted hot inlining.
- **Cold-Path Splitting & Inline 112-Bit Register `SmallStr`/`SmallBytes` Slicing:** **`12.33x`** speedup moving cold error/allocation paths out-of-line and slicing `<= 14 B` strings/bytes directly in 112-bit register lanes with zero heap traffic.
- **Lemire `fastmod`, Bit-Vector Peepholes & Branchless CMOV Widening:** 2-instruction Lemire `fastmod` (**`-26.9%` instructions**), 26 Lean-proved `bv_peephole` rewrites, overflow-elided small-int fast paths (**`-33.7%`**), and branchless CMOV widening.
- **Algebraic-Union Tree Reuse Pool & `#owned` Promotion:** Reuses dead algebraic-union shells in place (**`0` extra heap bytes**) paired with dual-layer OWN/DEMAND Perceus borrow inference and `#owned` promotion.
- **Concurrency, LICM, SWAR Codecs & Unique-Owner Containers:** **`42.53x`** serial `ParBool` fast path + 64B cache-padded `HeartbeatDeque` + zero-copy tiled wavefront; **`6.39x` / `0 B` heap** extended multi-level `Theta` unpacking & inner-loop LICM; **`7.36x` less heap / `1.9x` faster** streaming `StrJoin`/`rope_split_inner`; **`20.9x`** DBSP empty-delta noop & safe SWAR + slicing-by-8 CRC32 codecs; unique-owner fast paths for `FlatMap`/`PMap`/`PVec`/`PAM`, `BiMap .inv` constant-folding, `18.06x` `O(N)` `ArrayPush` `flatMap` & `0 B` direct-array ops, `O(1)` `ScopeStack`, and `7.07x` multi-stage `stream_fuse` zero-alloc pipeline fusion.

**Core Minimization & Stdlib Pushdown:** [`docs/CORE_MINIMIZATION_STDLIB_PUSHDOWN.md`](https://github.com/ZedPL/zedc/blob/main/docs/CORE_MINIMIZATION_STDLIB_PUSHDOWN.md) details pushing `~46,500+` LOC of non-axiomatic containers and codecs out of the compiler core into pure-Zed `zed/prelude/` and `ZedPL/libzed`, shrinking ZIR `PrimOp` from `129` to `~52` irreducible axiomatic operations (`-59.7%`) with zero performance or binary-size regression.

## 10. Supported Backends, ISAs, Hardware Accelerators, and 7 Compilation Targets
### 10.1 Pure-Zed Compiler Backends & 6 Native Targets + `wasm32-wasip1`

| Backend Package | Architecture & Role |
| --- | --- |
| **Pure-Zed Native (`zed/backend/{x64_full,arm64_full}`)** | 100% pure-Zed **3-tier unified-ABI x86-64/ARM64 codegen (`#baseline`, `#quick`, `#o3`)** with block parameters, Wimmer–Franz $O(N \log N)$ linear-scan regalloc + coalescing, AVX2+FMA `vfmadd213sd` FP lowering, **Rideau–Leroy `regalloc_verify`** + certified `#baseline` fallback, **Pettis–Hansen PGO layout**, `MOp` post-emit verifier, **post-link `@stack` SCC certification**, binary FFI `.init_array` static-constructor ban, pure-Zed native ELF64 `build` (down to `536 B`–`568 B`), and **built-in ELF64, Mach-O 64 (chained fixups + built-in SHA-256 ad-hoc `LC_CODE_SIGNATURE`), PE32+/COFF (`IAT`/SEH), and Wasm32 linkers** — any-to-any cross-compilation across all OS/ISA combinations with zero external SDKs, Xcode, or Visual Studio. |
| **WAMI Direct Wasm (`zed/backend/wasm_full`)** | Lowers structured RVSDG `Gamma`/`Theta` straight to structured Wasm `if`/`block`/`loop` with zero Relooper/Stackifier overhead (`wasm32-wasip1`, WasmGC, SIMD128). |
| **MLIR / LLVM & GPU (`zed/backend/{mlir_llvm,gpu_full}`)** | Lowers Mid/Low ZIR through `arith`/`scf`/`linalg`/`vector`/`gpu`/`llvm` dialects to CUDA PTX, validated Vulkan SPIR-V, and LLVM HPC vectorization. |
| **MCU & HDL (`zed/backend/{mcu_full,hdl_full}`)** | Pure-Zed microcontroller (`Cortex-M`, `RV32IMAC`, `RV64IMAC`, `AVR8`) and hardware-description (`SystemVerilog` / `FIRRTL`) packages ready for CLI exposure. |

**9/9 Cross-OS × Cross-ISA CI Matrix, `S0` Guard Tree-Shaking & Windows Unix-Structured Paths:**
- **Linux (`x86_64`, `aarch64` native + QEMU `riscv64`):** `openat2` confinement, `epoll`, **vDSO `CLOCK_MONOTONIC`** nanosecond timer, `perf_event_open`, ELF64 (`W^X`), SysV AMD64 / AAPCS64 / RV64GC.
- **macOS (`x86_64`, `aarch64` Apple Silicon):** `F_GETPATH`, `kqueue`, **`CLOCK_UPTIME_RAW`** nanosecond timer, `proc_pid_rusage`, Apple Silicon `x18` & `MAP_JIT`, Mach-O 64 + chained fixups + ad-hoc SHA-256 `LC_CODE_SIGNATURE` (zero Xcode required!), Developer ID signing (`org.zedpl.*`) & Apple notarization.
- **Windows (`x86_64`, `aarch64`):** `CreateFileW`, Winsock2, **128-bit QPC** nanosecond timer, Win64 shadow space & SEH `.pdata`/`.xdata`, ARM64 `x18` TEB, Azure Artifact Signing Authenticode, and **bidirectional Unix-structured path translation** (`/c/Users/alice/app.zed` ↔ `\\?\C:\Users\alice\app.zed`, `//srv/sh/a.zed` ↔ `\\?\UNC\srv\sh\a.zed`).
- **WASI Preview 1 (`wasm32-wasi` / `wasm32-wasip1`):** **`clock_time_get`** nanosecond timer, validated via `wasm-validate` and executed in `wasmtime`.

Under [`docs/TWO_AXIS_COMPILER_SPECIALIZATION.md`](https://github.com/ZedPL/zedc/blob/main/docs/TWO_AXIS_COMPILER_SPECIALIZATION.md), every `zedc` binary is specialized along $\text{CompilerBuild} = \text{HostSpec} \times \text{CompilerTargetProfile}$ via `S0` partial evaluation and tree-shaking — zero `#ifdef` and **`0 B`** emitted for excluded backends, linkers, or CLI subsystems.

### 10.2 Supported CPU ISAs, SIMD Tiers, & GPU Architectures
Zed supports `--cpu-tiers` multi-versioning and `@intrinsic("...")` / `@equivalent if target::has_intrinsic(...)` dispatch where pure-Zed bodies remain the normative executable specification:

- **x86-64:** Baseline, SSSE3/SSE4.2, AVX2 + FMA, BMI1/BMI2 (`ANDN`/`BLSI`/`BLSR`/`BZHI`/`RORX`/`PDEP`/`PEXT`/`MULX`), AVX-512 (decoupled `AVX512VL` vs. 512-bit ZMM), VNNI (`VPDPBUSD`), `PSHUFB`/`VPERMB` quantized LUTs, AVX10.2, AMX, SHA, and Intel DOIT constant-time audit.
- **ARM64 / AArch64 (Linux, Apple Silicon, Windows ARM64):** NEON, `SDOT`/`SMMLA`/`BFMMLA`, `TBL`/`LUTI2`/`LUTI4` quantized LUTs, SVE, SME2, and hardware `PSTATE.DIT` activation.
- **RISC-V:** RV64GC + RVV (EVL predicated tails) and RV64IMAC/RV32IMAC (`mcu_full`).
- **WebAssembly:** Wasm32 / Wasm64, WASI Preview 1/2 capability ports, WasmGC, and SIMD128 (`i8x16.swizzle` / `i32x4.dot`).
- **GPUs & Accelerators:** CUDA PTX (NVIDIA Hopper `sm_90`, Blackwell `sm_100`/`103`/`120`), Vulkan & WebGPU SPIR-V, AMD ROCm/AMDGPU (CDNA3/CDNA4/RDNA4), Apple Metal, and **DLPack v1.0** zero-copy tensor interop.

### 10.3 The Seven Surface Compilation Targets & Fail-Closed Contract
Every backend declares an **exhaustive, wildcard-free 12-variant `TargetProfile` / `TargetHooks` manifest**; unsupported features or targets never silently fall back to `#cpu` and instead emit structured `TargetBlocker` diagnostics:

| Target | Status | Highlights |
| --- | --- | --- |
| **`#cpu` (`cpu`)** | Active | Multicore `x86_64` / `aarch64` / `riscv64`, Linux/macOS/Windows, SIMD + Heartbeat work-stealing, `< 1 MB` stripped binaries |
| **`#wasm` (`wasm`)** | Active | Direct structured WAMI lowering, WASI capability ports, standalone browser playground bundles, SIMD128 |
| **`#gpu` (`gpu`)** | Active | CUDA PTX + validated Vulkan SPIR-V, segmented flattening, Ozaki II `fp64` emulation, DLPack v1.0 |
| **`#c_library` (`c-library`)** | Active | Symmetric `--c-library` export with C11/C++11 `_Static_assert` headers, sealed local-symbol object boundary, optional Landlock/seccomp isolated `@foreign` child workers |
| **`#cluster`** | Planned (fail-closed) | Naiad/DBSP partitioned workers, CALM barrier placement, `#lost` partition atoms, 2-phase content-addressed BLAKE3 ZIR shipping, Auto-RPC schema handshakes |
| **`#mcu`** | Pure-Zed packages (`zed/backend/mcu*`); CLI target fail-closed | ARM Cortex-M Thumb (`mcu_cortex_m`), RISC-V `RV32IMAC`/`RV64IMAC`, and AVR8 (`mcu_avr8`): `--total` + `@preallocated` + `@stack(bytes:)`, FPU-less `Fixed(m, n)` auto-integerization, shift-add CORDIC, static BSS/stack call-graph layout |
| **`#hdl`** | Pure-Zed packages (`zed/backend/hdl*`); CLI target fail-closed | SystemVerilog & FIRRTL RTL emission (`hdl`, `hdl_full`): `--total` + static-shape subset, backward bit-width propagation, Bluespec guarded atomic rules, SDF FIFOs, systolic stencils, and cycle-accurate RTL simulation |

## 11. Three Binaries (`zedc`, `zedi`, `zedsh`) and 16 Cross-Platform Installation Channels

Every official **`zedpl`** release ships **multi-call `zedc` / `zedi` / `zedsh` binaries** (shared pure-Zed core dispatching by `argv[0]` with unified semantics and single-inode footprint) — signed and verified across all **9/9 Cross-OS × Cross-ISA CI** gates (macOS Developer ID `org.zedpl.*` + Apple notarization, Windows Azure Artifact Signing, SLSA provenance, and `SHA256SUMS.txt`):

| Binary | Role | Key Entrypoints |
| --- | --- | --- |
| **`zedc`** | Compiler, formatter, tester, auditor, profiler, LSP & MCP server | `zedc build` (pure-Zed native ELF64 down to `536 B`–`568 B`), `check`, `test`, `bench`, `fmt`, `doc`, `query --ast-match`, `audit --idioms`, `proof --audit`, `kernel-gate`, `cache`, `opt-audit`, `sim`, `profile`, `verify-fixpoint`, `lsp`, `mcp`, `mcp install` |
| **`zedi`** ("Jedi") | Standalone interpreter, JIT script runner & interactive REPL | `zedi` (REPL), `zedi <script.zed> [args...]` (JIT default; `--interp` pure ZIR interpreter), `zedi -e '<expr>'`, `zedi -` (stdin), `#!/usr/bin/env zedi` |
| **`zedsh`** | Interactive & scripting shell (zero Bash footguns) | `zedsh` (interactive shell, `-l`/`--login` `/etc/shells`), `zedsh -c '<code>'`, `zedsh <script.zed>`, `#!/usr/bin/env zedsh`, single-stream `\|` pipes with `with prop: val` / `with stderr:` & `=>` sinks |

### All 16 Cross-Platform Installation Channels (`zedpl`)

| # | Channel | Platforms | Install Command / Artifact |
| --- | --- | --- | --- |
| 1 | **GitHub Releases + SLSA** | Linux, macOS, Windows, WASI | [`ZedPL/zedc` Releases](https://github.com/ZedPL/zedc/releases) (`zedpl-v<VER>-<target>.{tar.xz,zip}`, `zedc-wasm32-wasi.wasm`, `SHA256SUMS.txt`) |
| 2 | **Universal Installers (`curl` / PowerShell)** | Linux, macOS, Windows | `curl -fsSL https://zedpl.org/install.sh \| sh` · `irm https://zedpl.org/install.ps1 \| iex` (mandatory SHA-256 check) |
| 3 | **Homebrew Tap** | macOS & Linux (`x86_64`/`aarch64`) | `brew install zedpl/tap/zedpl` ([`ZedPL/homebrew-tap`](https://github.com/ZedPL/homebrew-tap)) |
| 4 | **Scoop Bucket** | Windows (`x86_64`/`aarch64`) | `scoop bucket add zedpl https://github.com/ZedPL/scoop-bucket && scoop install zedpl` |
| 5 | **WinGet** | Windows (`x86_64`/`aarch64`) | `winget install ZedPL.Zed` |
| 6 | **Chocolatey** | Windows (`x86_64`) | `choco install zedpl` |
| 7 | **Omarchy & Arch Linux (`pacman` / `omarchy-pkgs`)** | Omarchy & Arch Linux (`x86_64`/`aarch64`) | `omarchy pkg add zedpl-bin` (via `omacom/omarchy-pkgs` recipe) or `.pkg.tar.zst` from GitHub Releases → `sudo pacman -U zedpl-bin-*.pkg.tar.zst` (registers `/usr/bin/zedsh` in `/etc/shells`) |
| 8 | **Arch Linux AUR** *(deferred / paused)* | Arch Linux (`x86_64`/`aarch64`) | `zedpl-bin` PKGBUILD ready — **deferred/paused while AUR sign-ups remain closed** (use Channel 7 `.pkg.tar.zst` from GitHub Releases or `omarchy pkg add zedpl-bin`) |
| 9 | **Fedora / RHEL COPR** | Fedora / EPEL (`x86_64`/`aarch64`) | `sudo dnf copr enable zedpl/zedpl && sudo dnf install zedpl` |
| 10 | **APT / RPM (`.deb` / `.rpm`)** | Debian/Ubuntu & RPM distros | `zedpl_<VER>_{amd64,arm64}.deb` & `zedpl-<VER>-1.{x86_64,aarch64}.rpm` (nFPM packages in GitHub Releases) |
| 11 | **Nix Flake** | NixOS / Nix (`x86_64`/`aarch64`) | `nix profile install github:ZedPL/zedc` (`packages.zedpl`, `apps.{zedc,zedi,zedsh}`) |
| 12 | **npm (`@zedpl/cli`)** | Linux, macOS, Windows | `npm install -g @zedpl/cli` (6 native platform packages + launcher shims) |
| 13 | **PyPI (`zedpl`)** | Linux, macOS, Windows | `uv tool install zedpl` or `pipx install zedpl` (6 PEP 427 native binary wheels) |
| 14 | **mise / asdf** | Linux & macOS | `mise use asdf:ZedPL/asdf-zedpl` / `asdf plugin add zedpl https://github.com/ZedPL/asdf-zedpl` |
| 15 | **Docker / GHCR OCI** | `linux/amd64`, `linux/arm64` | `docker run --rm ghcr.io/zedpl/zedpl:latest --version` |
| 16 | **VS Code Marketplace (& Open VSX)** | All VS Code / VSCodium hosts | `code --install-extension zedpl.zed-language-server` (publisher `zedpl`, Open VSX `zedpl`; CI action `uses: ZedPL/setup-zed@v0.9.0`) |

## 12. Tooling, Self-Hosting, and Verification Ergonomics
- **4-Way Differential Equivalence & `2,241+` Zero-Trust Lean 4 Theorems:** Every feature and optimization is cross-checked across `kernel == Pre-PE JIT == Post-PE JIT == stripped AOT ELF` (`< 1 MB`, down to `536 B`–`568 B`, `0` compiler symbols, `live_objects() == 0`) and **9/9 Cross-OS × Cross-ISA CI**, backed by `2,241+` zero-trust Lean 4 theorems (`0` `sorry`, `0` custom axioms under `lean --trust=0 -DwarningAsError=true`), `@refines(by:)` + `S0`-erased `lemma(p)`, pure-Zed anti-cheating `kernel_gate` & cache-bypassing `proof_audit`, binary FFI `.init_array` static-constructor bans, built-in **VOPR deterministic fault-injection simulator** (`zedc sim`), **Quartz critical-path tracer** (`zedc profile`), and adversarial 4-way differential SMT fuzzing (see [Verification](Verification)).
- **Hermetic Pure-Zed Self-Hosting Fixpoint & Deterministic Parallel Builds:** Pure-Zed **`stage2 -> stage3` self-compilation completes in `7.57s`** (**`4.53 MB`** stripped, **bit-identical SHA-256** with zero Rust!), bootstrapping with Wheeler DDC (`zedc verify-fixpoint`), deterministic `jobs=1 == jobs=N` parallel compilation, Pettis–Hansen PGO layout, a single global bounded-LRU build cache (`$ZED_CACHE_DIR`, `zedc cache`), and the **Quartz multi-core critical-path tracer** (`zedc profile`) (see [Bootstrapping](Bootstrapping)).
- **20-Tool LSP-Backed MCP `2024-11-05` Server (`zedc mcp`), RP-DAG Dynamic-Input Dirty-Cone LSP Splicing & AST Structural Search:** Exposes 7 core tools (`dev`, `explain` over **400** diagnostic codes, `skills`, `ports`, `cover`, `patch_apply`, `skill_prompt`) + **13 `lsp_*` semantic tools** (including `lsp_ast_match`), `resources/*` (`zed://prompt/authoring`, `zed://skills/*`), `prompts/*` (`zed-authoring`, `zed-skill`), whole-codebase typed AST search (`zedc query --ast-match` / `--sig-match` with conflict-free `${var:kind}` slots & `$symbol -> CaptureRecord` JSON span maps, plus 10-rule `zedc audit --idioms`), native **RP-DAG dynamic-input dirty-cone LSP AST splicing**, clickable `[symbol]`/`[param]` hyperlinks in both LSP and generated HTML API docs (`zedc doc --out`), structured **`OptFallback` auditing** (`zedc opt-audit`), `CanonFmt(DotAssign)` (`4`-space indent, `<= 110` cols, packed imports), `ZedDoc --strict-links`, and Core-0 PMU scaling (`zed_benchkit`) — see [Tooling & MCP](Tooling-and-MCP) and [Language Guide](Language-Guide).

*See also: [Command-Line Options](Command-Line-Options) · [Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma) · [Language Guide](Language-Guide) · [Partial Evaluation](Partial-Evaluation) · [Unified Memory Plan](Unified-Memory-Plan) · [Motivations and Design Philosophy Behind Zed](Motivations-and-Design-Philosophy-Behind-Zed) · [Tooling & MCP](Tooling-and-MCP) · [Verification](Verification) · [Bootstrapping](Bootstrapping) · [Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing) · [Full 35-Chapter Spec](https://github.com/ZedPL/zedc/blob/main/design/README.md) · [zedpl.org](https://zedpl.org/)*
