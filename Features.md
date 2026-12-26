## Overview

**Zed** is a general-purpose, self-hosted dataflow programming language built on one foundational premise: **forbidding the ability to read the "current" value of a mutable place turns every program into an explicit, acyclic value-dependency graph**. Every binding has one precise origin and identity that never changes, every pure subgraph is referentially transparent, all memory management is implicit, and every program has one exact mathematical semantics across interpreters, multicore CPUs, GPUs, WebAssembly, C libraries, and beyond.

This guide has two parts in exact 1:1 correspondence:
1. [**Key Features**](#key-features) — a topical index of Zed's core capabilities with one-sentence synopses.
2. [**Feature Deep Dives**](#feature-deep-dives) — a full technical explanation and idiomatic Zed code example for every feature in the index.

Every official Zed release ships three unified command-line tools (all powered by one shared pure-Zed core binary) documented in full across the wiki: [**`zedc`**](Command-Line-Options) (the compiler, static verifier, formatter, test and benchmark runner, documentation compiler, profiler, Language Server, and AI Model Context Protocol server), [**`zedi`**](Zedi-and-Zedsh) (*"Jedi"* — the standalone interpreter, JIT script runner, and interactive REPL), and [**`zedsh`**](Zedi-and-Zedsh) (Zed's typed interactive and scripting shell).

---

## Key Features

### Performance & Automatic Optimization

* [**Automatically parallelizes all code**](https://github.com/ZedPL/zedc/wiki/Features#automatically-parallelizes-all-code): generates race-free code that optimally parallelizes across all available cores, whether CPUs, GPUs, or beyond (FPGAs and future clusters).
* [**Turns recurrence relations into optimal DP algorithms automatically**](https://github.com/ZedPL/zedc/wiki/Features#turns-recurrence-relations-into-optimal-dp-algorithms-automatically): compiles recurrence relations — whether written recursively or in array-builder notation — into $O(\log n)$ matrix exponentiation, $O(1)$-space register loops, or parallel SIMD wavefronts.
* [**Extremely memory efficient**](https://github.com/ZedPL/zedc/wiki/Features#extremely-memory-efficient): combines Beyond-Perceus zero-aliasing optimizations — compile-time stack promotion, guaranteed Functional-In-Place (FIP) reuse, borrow inference, and zero-refcount acyclic graphs — with register-level producer–consumer fusion and exact-instant drops without cycle collectors.
* [**Universal partial evaluation replacing macros, constexpr, and #ifdef**](https://github.com/ZedPL/zedc/wiki/Features#universal-partial-evaluation-replacing-macros-constexpr-and-ifdef): evaluates any pure function at compile time over values or abstract domains, tree-shaking unselected OS and CPU guards to `0 B` with zero `#ifdef` bit-rot.
* [**Beats gcc -O3 without unsafe or -ffast-math**](https://github.com/ZedPL/zedc/wiki/Features#beats-gcc--o3-without-unsafe-or--ffast-math): outperforms `gcc -O3 -march=native -flto` on 7 of the 8 "Core 8" hardware-counter benchmarks (across all 17 workloads in the same report, Zed is slower than C on average) under strict IEEE-754 semantics with zero manual memory management.
* [**Zero-copy layout and swizzle transformations**](https://github.com/ZedPL/zedc/wiki/Features#zero-copy-layout-and-swizzle-transformations): expresses matrix transposes, NHWC↔NCHW flips, AoS↔SoA transforms, sparse formats, and bank-conflict-free GF(2) XOR swizzles as layout hints copying `0 B`.
* [**Statically checked Big-O complexity contracts and PMU scaling gates**](https://github.com/ZedPL/zedc/wiki/Features#statically-checked-big-o-complexity-contracts-and-pmu-scaling-gates): verifies `@cost(O(...))` upper bounds statically, audits every declined optimization via `OptFallback`, and catches regressions with hardware-counter `1× → 8×` scaling gates.

### Memory Safety, Robustness & Concurrency

* [**Guaranteed memory safety**](https://github.com/ZedPL/zedc/wiki/Features#guaranteed-memory-safety): statically guaranteed memory safety backed by Lean 4 soundness models of Perceus ownership and runtime invariants, with no cantankerous borrow checker, no need for manual `malloc`/`free`, and no garbage collection pauses because there is no garbage collector.
* [**Crash-isolated C FFI**](https://github.com/ZedPL/zedc/wiki/Features#crash-isolated-c-ffi): runs untrusted C libraries inside Landlock/seccomp child workers so if an isolated C library segfaults, corrupts memory, or OOMs, only the child worker dies while your Zed program recovers cleanly via `#lost`.
* [**Bit-identical determinism across core counts**](https://github.com/ZedPL/zedc/wiki/Features#bit-identical-determinism-across-core-counts): guarantees bit-for-bit identical output whether run on 1 core or 64, including canonical balanced-tree floating-point reductions and byte-identical parallel builds.
* [**Coordination-free CALM fixpoints, LVars, and wave-stamped streams**](https://github.com/ZedPL/zedc/wiki/Features#coordination-free-calm-fixpoints-lvars-and-wave-stamped-streams): classifies monotone `fix` cones from time-ordered `gen` barriers using Consistency As Logical Monotonicity (CALM), pairing commutative reducer pushes (`<-`), deterministic Lattice Variable (LVar) threshold reads, cross-node `#lost` semantics, and hierarchically wave-stamped `Stream(T)` pipelines.
* [**Speculative parallel execution with instant cancellation**](https://github.com/ZedPL/zedc/wiki/Features#speculative-parallel-execution-with-instant-cancellation): runs short-circuit booleans (`&&&`/`|||`) and collection searches (`.any`/`.all`/`.find`) concurrently and cancels losing work the instant an earlier witness decides the outcome.
* [**Built-in spreadsheet-style incrementality**](https://github.com/ZedPL/zedc/wiki/Features#built-in-spreadsheet-style-incrementality): compiles `@memoized` queries into incremental differential dataflow (DBSP) graphs that recompute only the affected $O(|\Delta|)$ dirty slice with early cutoff.
* [**Deterministic resource cleanup without try/finally**](https://github.com/ZedPL/zedc/wiki/Features#deterministic-resource-cleanup-without-tryfinally): closes files, sockets, database transactions, and GPU handles automatically in consumer postorder at exact last use with compile-time `mustConsume` protocol checks.
* [**Zero-cost time-travel debugging and deterministic replay**](https://github.com/ZedPL/zedc/wiki/Features#zero-cost-time-travel-debugging-and-deterministic-replay): exposes every loop's full state history (`::frames`) at `0 B` cost unless read, alongside bit-exact external port replay and provenance-coned state inspection.
* [**Inverse-Futamura live runtime evolution and dynamic code splicing**](https://github.com/ZedPL/zedc/wiki/Features#inverse-futamura-live-runtime-evolution-and-dynamic-code-splicing): unifies source interpretation, Zed Intermediate Representation (ZIR) evaluation, adaptive JIT promotion, and capability-gated `W^X` live function splicing with zero-leak Perceus state reconciliation.

### Type System, Verification & Security

* [**Deterministic polynomial static verification backed by Lean 4**](https://github.com/ZedPL/zedc/wiki/Features#deterministic-polynomial-static-verification-backed-by-lean-4): pairs a 12-domain $O(n \log n)$ abstract interpretation ladder and opt-in Logic for Computable Functions (LCF) `proof { }` kernel with `454` standalone zero-trust Lean 4.36 proof modules (`bwrap` sandbox, `lean --trust=0`, `leanchecker`, and external `.olean` axiom auditor).
* [**Explicit, unignorable failure handling with zero null or exceptions**](https://github.com/ZedPL/zedc/wiki/Features#explicit-unignorable-failure-handling-with-zero-null-or-exceptions): surfaces fallible outcomes as typed failure atoms (`#outOfBounds`, `#notFound`, `#lost`) handled in one `else` clause with explicit `@sentinel` discipline and zero silent `-1` sentinels.
* [**Set-theoretic types, one unified mapping law, and bijective maps**](https://github.com/ZedPL/zedc/wiki/Features#set-theoretic-types-one-unified-mapping-law-and-bijective-maps): unifies functions, arrays, strings, maps, tensors, and $O(1)$ invertible maps (`K <-> V`) with full Boolean type algebra, refinements, and zero-tag spare-bit atom packing.
* [**Three-region join algebra, weighted relations, and schema-checked stores**](https://github.com/ZedPL/zedc/wiki/Features#three-region-join-algebra-weighted-relations-and-schema-checked-stores): expresses all 15 relational joins with static region deletion, generalizes maps to weighted semiring relations, and checks `with store(...)` collections against pinned schemas with startup drift handshakes.
* [**Clean value-oriented syntax with DotAssign blocks and single-origin generations**](https://github.com/ZedPL/zedc/wiki/Features#clean-value-oriented-syntax-with-dotassign-blocks-and-single-origin-generations): pairs bidirectional singleton inference and typed holes (`?`) with default-local blocks, explicit `.field` exposure, unambiguous `acc`/`acc'` loop generations, and `.where`/`.whereMap` comprehensions.
* [**Unified facets and structural algebraic theories**](https://github.com/ZedPL/zedc/wiki/Features#unified-facets-and-structural-algebraic-theories): expresses units, taints, layouts, laws, and `mustConsume` through one compile-time `Facet` lattice alongside law-checked algebraic `interface` models passed as ordinary values with zero orphan-rule hazards.
* [**Compiler-verified constant-time cryptography**](https://github.com/ZedPL/zedc/wiki/Features#compiler-verified-constant-time-cryptography): verifies constant-time execution under `@cryptosafe` down to machine-code General-Purpose Register (GPR) and XMM vector register-class secret masks, lowering to branchless selects, hardware Data-Independent Timing (DIT), and automatic secret register/stack wiping.
* [**End-to-end taint tracking, capabilities, and compile-time idempotency**](https://github.com/ZedPL/zedc/wiki/Features#end-to-end-taint-tracking-capabilities-and-compile-time-idempotency): blocks untrusted data from security sinks without `@sanitizer` (`0 B` cost), eliminates ambient OS authority via manifest grants, and statically rejects unsafe retries of non-idempotent writes.
* [**Nanosecond monotonic timers and immutable cryptographic Random**](https://github.com/ZedPL/zedc/wiki/Features#nanosecond-monotonic-timers-and-immutable-cryptographic-random): pairs low-overhead OS-native nanosecond timers with value-threaded `Random.from_seed` (splittable Xoshiro256++) and `Random.system` (ChaCha20 CSPRNG with NIST SP 800-90B entropy health monitoring).

### Math, Numerics & Scientific Computing

* [**Exact unbounded numbers, strict IEEE-754 floats, and 15 AI/GPU formats**](https://github.com/ZedPL/zedc/wiki/Features#exact-unbounded-numbers-strict-ieee-754-floats-and-15-aigpu-formats): combines overflow-free `int`/`rat` and strictly bit-identical `<= 0.5 ULP` IEEE floats with `f128` down to `f4e2m1`/`bf16`/`fp8`/`e8m0`, sub-byte integers (`i1..=i128`, `t1_58`), Taylor-proved `@approx`, and Ozaki II `fp64` emulation.
* [**Zero-cost compile-time physical units and affine temperatures**](https://github.com/ZedPL/zedc/wiki/Features#zero-cost-compile-time-physical-units-and-affine-temperatures): enforces full dimensional analysis across `948` SI, IEC, affine (`°C` vs. `K`), quantity-kind, and logarithmic units at compile time and erases to `0 B` at runtime.
* [**First-class automatic differentiation and symbolic calculus**](https://github.com/ZedPL/zedc/wiki/Features#first-class-automatic-differentiation-and-symbolic-calculus): builds forward/reverse AD (`grad`, `jvp`, `vjp`, `hvp` with Revolve checkpointing) and symbolic differentiation, integration, simplification, and SAT minimization directly into the language with automatic unit propagation.
* [**Native N-D tensors and all four Hurwitz division algebras**](https://github.com/ZedPL/zedc/wiki/Features#native-n-d-tensors-and-all-four-hurwitz-division-algebras): provides $k$-dimensional tensors `[T; d1, ..., dk]` with per-axis units alongside arity-overloaded `real`, `complex`, `quat`, and `oct` algebras honoring non-commutativity and non-associativity.
* [**Automatic algebraic property discovery**](https://github.com/ZedPL/zedc/wiki/Features#automatic-algebraic-property-discovery): derives 17 carrier-specific algebraic properties and drives weakly term-acyclic Associative-Commutative (AC) e-graph rewriting (28 kernel laws), Third Homomorphism Theorem parallelization, catamorphism fusion, and semiring prefix scans.

### Targets, Cross-Compilation & Interoperability

* [**Zero-SDK any-to-any cross-compilation across OSes and ISAs**](https://github.com/ZedPL/zedc/wiki/Features#zero-sdk-any-to-any-cross-compilation-across-oses-and-isas): builds binaries for Linux (`x86_64`, `aarch64`, `riscv64`), macOS (`x86_64`, `aarch64`), Windows (`x86_64`, `aarch64`), and `wasm32-wasip1` from any host using built-in ELF64, Mach-O 64 (ad-hoc signed, zero Xcode required), PE32+, and Wasm linkers.
* [**Native GPU, WebAssembly, FPGA/HDL, and microcontroller backends**](https://github.com/ZedPL/zedc/wiki/Features#native-gpu-webassembly-fpgahdl-and-microcontroller-backends): targets CUDA PTX, Vulkan/WebGPU SPIR-V, and Wasm32/WASI, plus pure-Zed SystemVerilog/FIRRTL HDL and Cortex-M/RV32IMAC/AVR8 MCU packages, with partitioned `#cluster` execution on the roadmap.
* [**Symmetric C library export**](https://github.com/ZedPL/zedc/wiki/Features#symmetric-c-library-export): compiles Zed modules into C11/C++11 libraries (`--c-library`) with `_Static_assert`-checked headers, sealed symbol boundaries, and $O(N)$ single-arena DAG marshaling freed in $O(1)$.
* [**Declarative lossless bidirectional binary and text codecs**](https://github.com/ZedPL/zedc/wiki/Features#declarative-lossless-bidirectional-binary-and-text-codecs): compiles one `struct ... grammar` specification via partial evaluation into both a zero-allocation native parser and serializer guaranteed to round-trip losslessly.

### Toolchain, Shell & AI-Ready Developer Experience

* [**Fast, low-RAM self-hosted compilation and tiny binaries**](https://github.com/ZedPL/zedc/wiki/Features#fast-low-ram-self-hosted-compilation-and-tiny-binaries): self-compiles in pure Zed with native x86-64/ARM64/RISC-V/WebAssembly backends (zero LLVM or C++ toolchain), Wheeler Diverse Double-Compiling (DDC) Trusting-Trust verification, post-link `W^X` ELF64 audits, `14×` less RAM than LLVM, and stripped executables down to `536 B`.
* [**Unified compiler, interpreter, and shell toolchain across all distribution channels**](https://github.com/ZedPL/zedc/wiki/Features#unified-compiler-interpreter-and-shell-toolchain-across-all-distribution-channels): ships signed [`zedc`](Command-Line-Options) (compiler), [`zedi`](Zedi-and-Zedsh) (interpreter/JIT/REPL), and [`zedsh`](Zedi-and-Zedsh) (typed shell with safe `|` pipelines and portable Windows `/c/...` paths) across 18 package, container, CI, WASI, and editor distribution channels.
* [**Built-in LSP-backed MCP server with one-command AI harness install**](https://github.com/ZedPL/zedc/wiki/Features#built-in-lsp-backed-mcp-server-with-one-command-ai-harness-install): bundles a 20-tool semantic Model Context Protocol (MCP) server and embedded language specification installed across `46` AI coding harnesses via `zedc mcp install` with an interactive Terminal User Interface (TUI) checkbox selector.
* [**Incremental RP-DAG LSP, HTML API docs, and typed AST search**](https://github.com/ZedPL/zedc/wiki/Features#incremental-rp-dag-lsp-html-api-docs-and-typed-ast-search): delivers zero-recompute Reactive Propagation Directed Acyclic Graph (RP-DAG) Language Server updates, clickable `[symbol]`/`[param]` hyperlinks in both VS Code and generated HTML API docs (`zedc doc`), and $O(N \log N)$ whole-codebase `${var:kind}` AST search.
* [**Verified four-part diagnostics and machine-checked repair menus**](https://github.com/ZedPL/zedc/wiki/Features#verified-four-part-diagnostics-and-machine-checked-repair-menus): equips every compiler diagnostic with a concrete witness, a line-shift-invariant BLAKE3 `--suppress` address, a causal derivation in surface Zed terms, and a repair menu whose edits are verified to type-check before being offered.
* [**Built-in adversarial testing, VOPR fault simulation, and concolic fuzzing**](https://github.com/ZedPL/zedc/wiki/Features#built-in-adversarial-testing-vopr-fault-simulation-and-concolic-fuzzing): integrates deterministic property tests, mutation auditing (`--mutate`), deterministic fault simulation (VOPR via `zedc sim`), Quartz multi-core critical-path profiling (`zedc profile`), and pure-Zed concolic SMT fuzzing directly into `zedc`.

---

## Feature Deep Dives

### Automatically Parallelizes All Code

Because Zed forbids reading the current value of a mutable place, every Zed program lowers into an explicit, acyclic value-dependency DAG (Directed Acyclic Graph) with zero hidden aliasing. Data races are not merely detected by a runtime sanitizer or gated behind lifetime annotations — they are **structurally impossible**. As a result, parallelism is not an opt-in library ecosystem (`async`/`await` function coloring, mutexes, thread-pool boilerplate, or manual channel wiring); it is an intrinsic property of ordinary Zed code (see [Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma)).

The compiler automatically extracts and schedules parallelism across every level of a program:
- **Fork-join & data-parallel comprehensions:** Independent sub-expressions, `for` / `fam` comprehensions, `.where`/`.map` pipelines, and associative reductions (`><`) partition automatically across CPU cores using Zed's quantum-gated **`HeartbeatScheduler`** (work-stealing deques padded to 64-byte cache lines). Measured in-process scaling is still limited: a `1.30×` geometric mean on 16 cores across nine benchmarks on 13 December 2026 ([scaling report](https://github.com/ZedPL/zed-benchmarks/blob/main/SCALING_1TO16_REPORT.md)). Share-nothing worker *processes* reach up to `14.7×` on 16 cores in the [HTTP benchmark](https://github.com/ZedPL/zed-benchmarks/blob/main/HTTP_ARENA_REPORT.md).
- **Algebraic & stateful loop parallelization:** Finite-state loops (`state[i] = step(state[i - 1], ch[i])`, such as CSV/JSON lexers) lift into $O(\log n)$-span parallel Blelloch prefix scans; affine/semiring recurrences lower to parallel semiring matrix scans; monotone `fix` cones run chaotically or as wavefronts without coordination barriers; and $d$-dimensional dynamic-programming grids execute as parallel anti-diagonal tiles.
- **Zero-overhead serial collapse:** Every parallel region is gated by a calibrated work quantum (and compile-time `TargetSpec`). Below the work threshold — or whenever `--single-core`, `--no-threads`, or `wasm32-wasi` is targeted — parallel constructs collapse cleanly to L1-resident serial Single Instruction, Multiple Data (SIMD) loops with zero thread-pool spawn or atomic synchronization overhead.
- **Beyond CPUs — GPUs, FPGAs, and future clusters:** The exact same pure dataflow semantics lower onto GPUs via NESL/Futhark segmented flattening (CUDA PTX, Vulkan/WebGPU SPIR-V), onto **FPGAs/HDL** (Hardware Description Language) via pure-Zed SystemVerilog/FIRRTL Synchronous Dataflow (SDF) FIFOs and systolic stencils, and onto planned distributed **`#cluster`** workers using Consistency As Logical Monotonicity (CALM) barrier placement at non-monotone operators.

<pre><code><i>// Ordinary pure Zed: zero threads, locks, or async coloring.</i>
<i>// Independent tiles, associative `&gt;&lt; (+)` reductions, and scatter-by-key</i>
<i>// buckets automatically parallelize across all available cores (or GPU/FPGA).</i>
parallel_word_stats(chunks: [[<b>Utf8String</b>]], min_len: <b>int</b>) -&gt; { total: <b>int</b>, by_len: <b>int</b> -&gt;? <b>int</b> } {
    per_chunk = <b>for</b> chunk <b>in</b> chunks {
        filtered = chunk.where(w -&gt; w.len &gt;= min_len);
        .count = filtered.len;
        .hist = filtered.group(w -&gt; w.len).map(g -&gt; g.count);
    };
    <i>// Associative exact integer addition lowers to an O(log n)-span parallel tree.</i>
    .total = per_chunk.map(c -&gt; c.count) &gt;&lt; (+) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> 0;
    <i>// Reducer pushes merge concurrently in any order because (+) is associative &amp; commutative.</i>
    .by_len = {
        hist: <b>int</b> -&gt;? <b>int</b> <b>with</b> <b>reducer</b>((+));
        <b>for</b> chunk <b>in</b> chunks {
            <b>for</b> w <b>in</b> chunk <b>where</b> w.len &gt;= min_len {
                hist[w.len] &lt;- 1;
            }
        }
        hist
    };
}</code></pre>

### Turns Recurrence Relations into Optimal DP Algorithms Automatically

In conventional languages, writing a textbook recurrence relation recursively causes catastrophic exponential blowup ($O(2^n)$ for Fibonacci or $O(3^{m+n})$ for Levenshtein edit distance), forcing programmers to manually invert recursion into error-prone nested loops, hand-allocate 2D tables, manually compress rows into rolling ping-pong buffers, and hand-skew loops to vectorize or parallelize across cores. In Zed, **you write the recurrence directly — either as a naive recursive function or in declarative array-builder notation (`f[i in ...] = ...`)** — and the compiler proves the exact dependence vectors fail-closed and synthesizes the asymptotically optimal dynamic programming algorithm automatically.

Both surface forms lower through the exact same certified recurrence and $d$-D affine wavefront engine:

| Recurrence Shape (Recursive or Array-Builder) | Automatic Lowering Synthesized | Complexity & Memory |
| --- | --- | --- |
| **1D constant-coefficient linear ($L \le 4$)** — e.g., `fib(n)` | Companion-matrix binary exponentiation | $O(L^3 \log n)$ time, $O(1)$ space (even for 100+-digit `BigInt`!) |
| **1D general bounded-lag ($L \le 8$)** — e.g., `f(n - 1) + f(n - 2) + n` | Rolling $L$-register `Theta` loop (`0 B` heap) | $O(n)$ time, $O(1)$ registers |
| **$d$-D bounded-lag ($d \ge 2$)** — e.g., Levenshtein `lev(i, j)`, 2D/3D LCS, 4D hypergrid, skewed stencils | Separating hyperplane normal $\mathbf{n}$ ($\mathbf{n} \cdot \mathbf{d}_k \ge 1$) + unimodular shear $U \in GL_d(\mathbb{Z})$ ($\det U = \pm 1$) + intra-hyperplane SIMD strip $\mathbf{v} \in \ker(\mathbf{n})$ | $O(\prod N_r)$ time, $O(N^{d-1})$ frontier ring buffer + multicore tiled wavefront |
| **Interval / optimal-parenthesization DP** — e.g., matrix-chain multiplication $m[i, j] = \min_{i \le k < j} (m[i, k] + m[k + 1, j] + d_i d_{k+1} d_{j+1})$ | Length-ordered upper-triangular DP; chains $> 50$ matrices chunked into runs of $\le 50$ | $O(n^3)$ for $n \le 50$; strictly **$O(N)$ linear** for $N > 50$, $O(\min(n, 50)^2)$ table |

Because $\mathbf{n} \cdot \mathbf{v} = 0$ while $\mathbf{n} \cdot \mathbf{d}_k \ge 1$, every cell along a SIMD strip $\mathbf{p}, \mathbf{p} + \mathbf{v}, \dots, \mathbf{p} + (W-1)\mathbf{v}$ and every tile on the same hyperplane wave $w = \mathbf{n} \cdot \mathbf{t}$ is **mathematically data-race-free**. Tight 2D DP problems (like Levenshtein edit distance) lower straight to stack-resident ping-pong / 2×-skewed ring buffers with register-pinned recurrences (`0 B` heap), beating hand-tuned `gcc -O3` while scaling across cores above the `65,536`-cell work quantum.

Zed even deploys the **matrix-chain parenthesization DP** inside its own compiler optimizer and vector/matrix/tensor libraries: because matrix multiplication is associative (unconditionally over exact rings and semirings, and under `@approx` on IEEE-754 floats), multiplying $A_{10\times 100} B_{100\times 5} C_{5\times 50}$ as $(AB)C$ costs $75{,}000$ scalar multiply-adds while $A(BC)$ costs only $7{,}500$ ($10\times$ fewer), and multiplying a chain of matrices by a column vector $A B C v$ automatically right-associates to $A(B(Cv))$ ($O(n^2)$ instead of $O(n^3)$). To keep compile-time and runtime planning strictly **linear $O(N)$** even on huge expressions, Zed runs the exact $O(n^3)$ DP over windows of up to **50 matrices** (`MAX_CHAIN_WINDOW = 50`) and breaks any longer sequence into contiguous runs of up to 50 whose resulting block shapes are then grouped recursively.

<pre><code><i>// 1. Recursive 1D linear recurrence -&gt; O(log n) companion-matrix exponentiation (exact BigInt!).</i>
fib(n: <b>int</b>) -&gt; <b>int</b> = <b>if</b> n &lt;= 1 { n } <b>else</b> { fib(n - 1) + fib(n - 2) };

<i>// 2. Recursive 2D DP (Levenshtein) -&gt; tiled SIMD 2D affine wavefront in O(min(m, n)) frontier RAM.</i>
lev(i: <b>int</b>, j: <b>int</b>, a: [<b>int</b>], b: [<b>int</b>]) -&gt; <b>int</b> =
    <b>if</b> i &lt;= 0 { j }
    <b>else</b> <b>if</b> j &lt;= 0 { i }
    <b>else</b> {
        ca = a[i - 1] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> -1;
        cb = b[j - 1] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> -2;
        <b>if</b> ca == cb { lev(i - 1, j - 1, a, b) } <b>else</b> {
            1 + min(min(lev(i - 1, j, a, b), lev(i, j - 1, a, b)), lev(i - 1, j - 1, a, b))
        }
    };

<i>// 3. Array-builder notation -&gt; lowers through the EXACT same DP &amp; frontier-compression engine!</i>
fib_builder(n: <b>int</b>[0..=16384]) -&gt; <b>int</b> {
    f[i <b>in</b> 2..=n] = f[i - 1] + f[i - 2] <b>with</b> f[0] = 0, f[1] = 1;
    f[n] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0
}

<i>// 4. 2D array-builder recurrence (weighted grid path) -&gt; automatic rolling 1D row + SIMD diagonal.</i>
grid_best(w: [<b>int</b>; h, cols], h: <b>int</b>[1..], cols: <b>int</b>[1..]) -&gt; <b>int</b> {
    dp[i <b>in</b> 0..&lt;h, j <b>in</b> 0..&lt;cols] =
        w[i, j]
            + <b>if</b> i == 0 &amp;&amp; j == 0 { 0 }
              <b>else</b> <b>if</b> i == 0 { dp[0, j - 1] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0 }
              <b>else</b> <b>if</b> j == 0 { dp[i - 1, 0] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0 }
              <b>else</b> {
                  up = dp[i - 1, j] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0;
                  left = dp[i, j - 1] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0;
                  max(up, left)
              };
    dp[h - 1, cols - 1] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0
}

<i>// 5. Interval DP (Matrix-Chain Multiplication): dims d[0..=n] where matrix i has shape d[i] x d[i+1].</i>
<i>//    Recurrence: m[i, i] = 0;  m[i, j] = min_{i &lt;= k &lt; j} (m[i, k] + m[k + 1, j] + d[i]*d[k + 1]*d[j + 1]).</i>
<i>//    Compiles to an O(n^3) length-ordered upper-triangular DP; Zed's tensor/matrix libraries run this</i>
<i>//    over windows of &lt;= 50 matrices (breaking chains &gt; 50 into runs of up to 50) for O(N) planning.</i>
matrix_chain_min_ops(d: [<b>int</b>; n + 1], n: <b>int</b>[1..=50]) -&gt; <b>int</b> {
    mc[i <b>in</b> 0..&lt;n, j <b>in</b> i..&lt;n] =
        <b>if</b> i == j { 0 }
        <b>else</b> {
            (<b>for</b> k <b>in</b> i..&lt;j {
                left = mc[i, k] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0;
                right = mc[k + 1, j] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0;
                left + right + d[i] * d[k + 1] * d[j + 1]
            }).min() <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> 0
        };
    mc[0, n - 1] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> 0
}</code></pre>

### Extremely Memory Efficient

Modern DRAM fetches are hundreds of cycles slower than CPU registers. Because value aliasing is impossible in Zed, the compiler knows every value's exact origin, cardinality, and consumer graph — eliminating allocations altogether wherever data can stream, and reclaiming or reusing every remaining heap cell the instant its last consumer finishes (see [Unified Memory Plan](Unified-Memory-Plan)):

- **Zero-RAM producer–consumer fusion & consumer hoisting:** Multi-stage `.where`/`.map`/`flatMap`/`group`/`><` chains fuse vertically into a single loop (`Weld` builder algebra) and horizontally so `(sum(xs), max(xs), count(xs))` reads memory once. Cross-function deforestation (`RecDeforest`, `TrmcStageFuse`, `FusedPushPull`, and `cross_fn_fuse` across `consume(produce(xs))` and 2-input zipped producers `consume(zip_produce(xs, ys))`) hoists the consumer straight inside the producer so elements stream through CPU registers at **`0 B` intermediate heap RAM**.
- **Beyond-Perceus zero-aliasing & guaranteed Functional-In-Place (FIP) reuse:** Whenever a value must materialize, deterministic **Perceus** exact reference counting (`RC`) frees objects at exact last use (with zero cycle collector because the value graph is strictly acyclic) and mutates uniquely owned arrays (`.push`/`.set`), records (`with { ... }`), maps, and trees **in place at C speed**. Because aliasing is statically impossible, Zed goes beyond classical Perceus with Lean-verified zero-aliasing passes: **compile-time stack promotion** of non-escaping aggregates (`BeyondPerceusArenaEscapeStackPromoteSound`, `ZeroAliasSroaStackAggSound`), **guaranteed FIP allocation reuse** (`BeyondPerceusAliasFreeFipReuseSound`), **automatic borrow inference** (`ZeroAliasBorrowInferSound`, cutting `2K → 0` atomic read-modify-write / RMW operations across joins), **zero-refcount `Card == 1` header-free linear values**, residual-shell `DismantleTake`, `OutcomeDisjointRestitution` (avoiding speculative `Dup`s on fallible `.set` updates), whole-subgraph bump-arena mark-reset frames, cross-type size-class reuse, and zero-copy dominated slices (`BorrowedSlice { ptr, len }`).
- **Compact unboxed representations:** Inline 112-bit register `SmallString`/`SmallBytes` (`0..=14 B` with `0` heap allocs), spare-value atom packing (`u8`), flat unboxed `FlatI64`/`FlatF64`, SIMD tag-window `FlatMap` (`87.5%` load, zero tombstones), and static `SharePlan` non-atomic local RC match or undercut C's `1.9–2.2 MiB` Resident Set Size (RSS) — and let the pure-Zed self-hosted compiler compile itself in `183 MB` peak RSS vs. `2.57 GB` for `rustc`/LLVM (`14×` less RAM).

<pre><code><i>// Cross-function fusion: `active_scores` and `zip_products` NEVER allocate intermediate</i>
<i>// arrays in RAM — `sum_all` is hoisted directly into both loops in CPU registers (0 B heap).</i>
active_scores(xs: [<b>int</b>], cutoff: <b>int</b>) -&gt; [<b>int</b>] =
    xs.where(x -&gt; x &gt;= cutoff).map(x -&gt; x * 2).orderedValues;

zip_products(xs: [<b>int</b>], ys: [<b>int</b>]) -&gt; [<b>int</b>] =
    <b>for</b> i <b>in</b> 0..&lt;min(xs.len, ys.len) {
        xi = xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0;
        yi = ys[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0;
        xi * yi
    };

sum_all(ys: [<b>int</b>]) -&gt; <b>int</b> = ys &gt;&lt; (+) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> 0;

fused_total(xs: [<b>int</b>], ys: [<b>int</b>]) -&gt; <b>int</b> =
    sum_all(active_scores(xs, 10)) + sum_all(zip_products(xs, ys));

<i>// Perceus RC == 1 in-place update: non-aliasing fallback preserves uniqueness (`rc == 1`)</i>
<i>// so `.set` overwrites the backing buffer in O(1) with 0 array copies.</i>
set_in_place(xs: [<b>int</b>], idx: <b>int</b>, val: <b>int</b>) -&gt; [<b>int</b>] =
    xs.set(idx, val) <b>else</b> <b>#outOfBounds</b> -&gt; [];</code></pre>

### Universal Partial Evaluation Replacing Macros, Constexpr, and #ifdef

Traditional languages maintain separate, mutually incompatible sub-languages for static type checking, runtime validation, `constexpr`/`const fn`, `#ifdef`/`#[cfg]` conditional compilation, templates/`const generics`, procedural macros, external parser generators (`protoc`, `yacc`), `no_std` runtime forks, and incremental caches. Zed replaces all ten with **one universal Partial Evaluation (PE) engine** (`mix(p, s)`) generalized along two axes (see [Partial Evaluation](Partial-Evaluation)):

1. **Domain PE (Abstract Early Inputs):** Early inputs need not be concrete constants; they can be abstract domain sets (`int[1..=65535]`, `x mod 4 == 0`, `units("m/s")`, `taint(#untrusted)`). Partially evaluating a safety check against abstract domains *is* static verification: proved checks erase (`#divByZero` / `#outOfBounds` vanish), refuted checks emit concrete counterexamples, and uncertain checks stay explicit runtime failure atoms.
2. **Five-Tier Variability Lattice (`ChangeStratum`):** Every IR node sits on a totally ordered stability spectrum:

```math
\mathbf{S}_0 \;\text{(Build-Time)} \;<\; \mathbf{I}_1 \;\text{(Startup)} \;<\; \mathbf{L}_d \;\text{(Loop-Invariant)} \;<\; \mathbf{W}_D \;\text{(Reactive Wave)} \;<\; \mathbf{H}_\infty \;\text{(Hot / Port / Secret)}
```

- **Any pure function runs at $\mathbf{S}_0$** under explicit deterministic resource caps (`StageLimits(W, M)`, defaulting to $10^8$ steps / `64 MiB`) — no restricted `const fn` subset. Polyvariant specialization deduplicates identical residual specializations by BLAKE3 content hash (`CanonicalSpecHash`) and applies Jones's "The Trick" to tabulate small finite domains into `.rodata` lookup tables.
- **Cross-Platform Guard Tree-Shaking (`target_os()`, `target_isa()`, `TargetSpec`):** Every OS and ISA branch is parsed and type-checked on every host build (eliminating `#ifdef` / `#[cfg]` bit-rot forever), and $\mathbf{S}_0$ folding via `GuardSelect` + interprocedural tree-shaking **erases 100% of unselected OS/ISA branches, string literals, and runtime adapters to `0 B` per binary**. Targeting `--single-core`, `--no-threads`, `--freestanding`, or `wasm32-wasi` drops thread pools and atomic RC automatically without a separate `no_std` ecosystem.

<pre><code><i>// 1. Cross-platform S0 guard tree-shaking: all four OS/ISA arms type-check on every host,</i>
<i>//    and S0 folding erases 100% of unselected branches, strings, and adapters to 0 B.</i>
page_size() -&gt; <b>int</b> = <b>match</b> target_os() {
    <b>#macos</b> -&gt; <b>if</b> target_isa() == <b>#aarch64</b> <b>then</b> 16384 <b>else</b> 4096,
    <b>#linux</b> -&gt; 4096,
    <b>#windows</b> -&gt; 4096,
    <b>#wasi</b> -&gt; 65536,
};

<i>// 2. Unified static/dynamic checking via Domain PE:</i>
<i>//    `int[1..]` erases `#divByZero` at S0; unrefined `int` keeps it explicit.</i>
safe_ratio(a: <b>int</b>, b: <b>int</b>) -&gt; <b>int</b> = a <b>div</b> b <b>else</b> <b>#divByZero</b> -&gt; <b><i>@sentinel</i></b> 0;
fast_ratio(a: <b>int</b>, b: <b>int</b>[1..]) -&gt; <b>int</b> = a <b>div</b> b;   <i>// 0 runtime checks emitted</i>

<i>// 3. Explicit Stage-0 specialization with deterministic resource budgets (`compile`).</i>
horner2(a: <b>int</b>, b: <b>int</b>, c: <b>int</b>, x: <b>int</b>) -&gt; <b>int</b> = (a * x + b) * x + c;
poly_eval(x: <b>int</b>) -&gt; <b>int</b> {
    specialized = compile(horner2, 2, -3, 5, workLimit: 100000, memLimit: 1048576);
    specialized(x)
}</code></pre>

### Beats gcc -O3 Without Unsafe or -ffast-math

Because zero aliasing gives the optimizer complete visibility into value lifetimes, algebraic laws, and bounds proofs, pure-Zed Ahead-of-Time (AOT) binaries beat `gcc -O3 -march=native -flto` on **7 of the 8 "Core 8"** pinned hardware Performance Monitoring Unit (PMU) benchmark workloads (`0.748×` wall / `0.744×` cycle geometric mean — `1.34×` faster overall, including `1.98×` on `binary_trees`, `1.74×` on `mandelbrot`, `1.34×`–`1.37×` on `spectral_norm`, `1.24×` on `nbody`, and `0.00 B/op` heap beating Google and Wolaz protobuf) under strict IEEE-754 semantics, zero `unsafe` blocks, and zero manual memory management. Across all 17 workloads in the same [report](https://github.com/ZedPL/zed-benchmarks/blob/main/BENCHMARK_REPORT.md), Zed's wall-time geometric mean is `1.457×` that of C (`zedc 14288c432`). Every optimization sits in one of five cooperating layers, emitting a BLAKE3 `RewriteCertificate` checked independently by Zed's isolated verifier:

| Layer | Principle | Key Passes & Measured Wins |
| --- | --- | --- |
| **1. $\mathbf{S}_0$ Partial Evaluation** | Never emit work knowable at build time | Full-language constant folding, `CanonicalSpecHash` specialization, `.rodata` LUTs, OS/ISA guard tree-shaking, zero-cost erasure of units/taints/proofs |
| **2. Registers & Reuse** | Keep data in CPU registers and L1 | Vertical/horizontal Weld fusion, `cross_fn_fuse` (`0 B` intermediate heap), multi-level nested-record `Theta` Scalar Replacement of Aggregates (SROA, **`118.59×`** Physika speedup), 14 B register-lane Small-String Optimization (SSO, **`12.33×`**), Perceus `RC == 1` reuse |
| **3. Algorithmic & Loop Lowering** | Reduce asymptotic work & strip hot checks | Nested-loop invariant reduction hoisting ($O(N^2) \to O(N)$), zero-`idiv` `iv_mod_sr` wraparound SIMD, 2-inst Lemire `fastmod` (**`-26.9%`** insts), Blelloch FSM scans, Tarjan-SCC Bellman closure, Knuth–Dijkstra fixpoints, exact $O(n \log n)$ NTT + Chinese Remainder Theorem (CRT) convolution |
| **4. Hardware Throughput** | Saturate vector lanes, cores & GPUs | Direct AVX2+FMA `vfmadd213sd` / ARM64 NEON `fmadd`, 32-byte hot-loop alignment, Explicit Vector Length (EVL) predicated tails, Pettis–Hansen Profile-Guided Optimization (PGO) layout, Rideau–Leroy `regalloc_verify`, Z3-verified `MOp` peepholes, `HeartbeatScheduler` |
| **5. Mechanical Enforcement** | Catch every regression automatically | `@cost(O(...))` contracts, `OptFallback` ledger (`zedc opt-audit`), Core-0 PMU `1× → 8×` scaling gates (`zed_benchkit`), Quartz profiler (`zedc profile`) |

<pre><code><i>// Nested loop: `nested_licm` proves the inner exact-integer sum independent of `i` and hoists</i>
<i>// it out (collapsing O(N^2) -&gt; O(N)); `iv_mod_sr` replaces `j mod u` with a branchless</i>
<i>// wraparound counter (zero hardware `idiv`), unlocking native SIMD vectorization.</i>
nested_mod_sum(n: <b>int</b>[1..=10000], u: <b>int</b>[1..], r: <b>int</b>[0..&lt;10000]) -&gt; <b>int</b> {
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

### Zero-Copy Layout and Swizzle Transformations

In most systems languages, switching between row-major and column-major matrices, flipping NHWC↔NCHW image tensors, converting Array-of-Structs (AoS) to Struct-of-Arrays (SoA), or tiling GPU shared memory to eliminate bank conflicts requires rewriting indexing loops throughout the codebase or paying for full memory copies. In Zed, **physical memory layout is a `#hint` facet strictly separated from logical meaning and equality**:

- **Zero-copy dimension remapping:** Writing `a as (r -> c -> x) into (c -> r -> x)` for a matrix transpose or NHWC↔NCHW tensor flip updates the index map descriptor with **`0 B` data copied**, leaving logical coordinates and `==` value equality completely invariant.
- **Scatter–gather kernel unification:** Writing a histogram as a scatter (`words.group(w -> w.len).count`) or a gather (`for n in 0..=maxLen { words.where(w -> w.len == n).count }`) lowers to the **exact same kernel normal form**, letting the planner pick the parallelizable scatter implementation automatically.
- **CuTe-style hierarchical layouts, GF(2) XOR swizzles, & sparse formats:** `layout(...)` and `swizzle(...)` combinators (`coalesce`, `compose`, `zippedDivide`, `tile`, `distribute`, Morton Z-order GF(2) bit-interleaving, Hilbert curves, and TACO-style sparse `#csr`/`#csc`/`#coo` physical hints) pack cache tiles and conflict-free GPU shared-memory banks without polluting domain logic.

<pre><code><i>// 1. Zero-copy NHWC -&gt; NCHW tensor transpose (0 B copied; logical equality preserved).</i>
to_nchw(img: [<b>f32</b>; n: _, h: 224, w: 224, c: 3]) -&gt; [<b>f32</b>; n: _, c: 3, h: 224, w: 224] =
    img <b>as</b> (n -&gt; h -&gt; w -&gt; c -&gt; x) <b>into</b> (n -&gt; c -&gt; h -&gt; w -&gt; x);

<i>// 2. Bank-conflict-free tiled matrix layout hint (never changes semantics or `==`).</i>
<b>type</b> TiledMat(m: <b>int</b>[1..], n: <b>int</b>[1..]) =
    [<b>f32</b>; r: m, c: n] <b>with</b> <b>layout</b>(tile(32, 32), <b>swizzle</b>(3, 0, 3));

<i>// 3. Scatter vs. gather histograms lower to the exact same kernel normal form.</i>
hist_scatter(words: [<b>Utf8String</b>]) -&gt; <b>int</b> -&gt; <b>int</b> = words.group(w -&gt; w.len).count;
hist_gather(words: [<b>Utf8String</b>], max_len: <b>int</b>[0..]) -&gt; [<b>int</b>] =
    <b>for</b> n <b>in</b> 0..=max_len { words.where(w -&gt; w.len == n).count };</code></pre>

### Statically Checked Big-O Complexity Contracts and PMU Scaling Gates

Performance bugs rarely announce themselves in unit tests on 10-element inputs; an accidental quadratic scan or an unexpected `RC == 2` copy-on-write fallback silently ships to production and blows up at scale. Zed closes this gap at **both compile time and benchmark time**:

- **Static `@cost(O(...))` contracts:** Putting `@cost(#required);` at the top of a module mandates a statically checked asymptotic upper bound on every function (enforced across the self-hosted compiler itself). Any function exceeding $O(n \log n)$ requires an explicit `reason:` explaining why, and compile-time reflection (`f::cost`, `f::depth`, `f::costWithMultipliers`) plus `@equivalent` crossover checks let libraries select algorithms cleanly by input scale.
- **Zero-silent-degradation `OptFallback` ledger (`zedc opt-audit`):** Whenever the optimizer declines a fusion, downgrades a `Unique` in-place mutation to a dynamic `RC` branch, or skips SROA/SIMD vectorization, it records a typed `FallbackLoss` entry (11 classes) visible via `zedc opt-audit` and IDE inlays (without making unannotated optimization remarks break compilation, while opt-in `@inPlace` contracts let critical loops fail closed if an escaping alias would force a copy).
- **Hardware-PMU `1× → 8×` scaling gates (`zed_benchkit`):** Benchmarks run pinned on Core 0 reading real CPU `RetiredInstructions` alongside an exact `CountingAllocator` (`BytesExpectation::ExpectZero` or `MustAllocate`), asserting `1× → 8×` instruction and heap ratios (`<= 9.0×` preferred / `< 10.5×` hard cap for $O(n)$, `<= 1.5×` for $O(1)$, `<= 2.0×` for $O(\log n)$) with mandatory negative controls proving every gate can fail.

<pre><code><b><i>@cost</i></b>(<b>#required</b>);

<i>// Statically verified O(xs::len) upper bound + Hoare loop invariant.</i>
<b><i>@cost</i></b>(O(xs::len))
sum_positive(xs: [<b>int</b>[0..]]) -&gt; <b>int</b>[0..] {
    run = <b>loop</b> i {
        <b>initial</b> .acc = 0;
        <b>while</b> i &lt; xs.len;
        <b><i>@invariant</i></b>(acc &gt;= 0);
        v = xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0;
        .acc' = acc + v;
    };
    run.acc'
}

<i>// Opt-in `@inPlace` contract: fails compilation with exact alias witness if any update</i>
<i>// cannot lower to zero-copy in-place reuse (`rc == 1`).</i>
<b><i>@inPlace</i></b>
<b><i>@cost</i></b>(O(xs::len))
scale_in_place(xs: [<b>int</b>], factor: <b>int</b>) -&gt; [<b>int</b>] =
    <b>loop</b> i {
        <b>initial</b> cur = xs;
        <b>while</b> i &lt; cur.len;
        v = cur[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0;
        cur' = cur.set(i, v * factor) <b>else</b> <b>#outOfBounds</b> -&gt; cur;
        cur'
    };</code></pre>

### Guaranteed Memory Safety

Zed achieves full memory safety — zero use-after-free, zero double-free, zero null dereferences, zero data races, and zero buffer overflows — with **no cantankerous borrow checker, no lifetime sigils, no garbage-collector pauses, and no manual `malloc`/`free`**.

The key theorem is **construction-rank acyclicity**: because every binding is written once and every new heap value can reference only values constructed strictly earlier, the heap graph always satisfies $\text{rank}(\text{child}) < \text{rank}(\text{parent})$. Reference cycles are mathematically unconstructible in the value heap, making exact Perceus reference counting both sound and complete without a tracing collector or cycle detector.

- **Out-of-memory (OOM)-safe $O(1)$-stack teardown & post-link `@stack` bounds:** Dropping a million-node linked list or deep Abstract Syntax Tree (AST) never overflows the native call stack; teardowns drain iteratively through an intrusive, zero-allocation `DropQueue`. Whole-program stack usage is certified post-link via Tarjan strongly-connected-component frame-depth analysis (`@stack`).
- **Machine-checked Lean 4.36 soundness models & runtime verification:** Mathematical models and soundness theorems for Zed's proof kernel, typed IR representation (`TypedIrSoundness.lean`), linear Perceus ownership rules (`PerceusVerifierSound.lean`), optimizer rewrites (`OptBlitzSound.lean`), and Beyond-Perceus zero-aliasing passes (`BeyondPerceusSound.lean`, `BeyondPerceusAliasFreeFipReuseSound.lean`, `ZeroAliasBorrowInferSound.lean`) are formally verified across **`454` standalone zero-trust Lean 4.36 proof modules** (plus `137` core `ZedVerify` modules) checked inside a read-only `bwrap` sandbox with `lean --trust=0 -DwarningAsError=true`, independent `leanchecker` replay, and an external `.olean` axiom auditor — paired in production builds with machine-checked `ir_validate`/`mop_verify` validation, 4-way differential parity, and an opt-in strict runtime (`ZED_RT_STRICT=1`) with allocation magic cookies and a poisoned use-after-free (UAF) quarantine ring.
- **Cyclic data without reference cycles:** Algorithms requiring cycles — such as Union-Find with path compression or directed graphs with strongly connected components — live cleanly inside generational index arenas (`libzed`'s `UniqueArena`, `DisjointSet`, and iterative `tarjan_scc`), mutating in place at $O(\alpha(n))$ under `rc == 1` with automatic ABA protection (`#staleId`) and zero reference cycles.

<pre><code><i>// Pure immutable binary-tree rebuild: Perceus reuses nodes in place whenever `rc == 1`,</i>
<i>// drops unused branches deterministically in O(1) call-stack space, and needs zero lifetimes.</i>
<b>type</b> IntTree = <b>#leaf</b> | <b>#node</b>(IntTree, <b>int</b>, IntTree);

tree_insert(t: IntTree, x: <b>int</b>) -&gt; IntTree = <b>match</b> t {
    <b>#leaf</b> -&gt; <b>#node</b>(<b>#leaf</b>, x, <b>#leaf</b>),
    <b>#node</b>(l, v, r) -&gt;
        <b>if</b> x &lt; v { <b>#node</b>(tree_insert(l, x), v, r) }
        <b>else</b> <b>if</b> x &gt; v { <b>#node</b>(l, v, tree_insert(r, x)) }
        <b>else</b> { <b>#node</b>(l, v, r) },
};

<i>// Cyclic graphs &amp; union-find run in-place over generational IDs (zero GC, zero pointer cycles).</i>
dsu_link_demo() -&gt; <b>int</b> | <b>#outOfBounds</b> {
    d0 = dsu_new(4);
    (d1, _) = dsu_union(d0, 0, 1);
    (d2, _) = dsu_union(d1, 1, 2);
    dsu_component_count(d2)   <i>// 2 components: {0, 1, 2} and {3}; g_s1_live_objects == 0</i>
}</code></pre>

### Crash-Isolated C FFI

In most memory-safe languages, calling a single C library punches a hole through every safety guarantee: one buffer overflow, null dereference, `abort()`, heap corruption, or out-of-memory crash inside a Foreign Function Interface (FFI) dependency immediately kills or silently corrupts the entire host process. Zed treats untrusted C libraries as an explicit **robustness and fault-containment boundary**:

- **Process-level isolation (`isolate: true`):** Marking a `@foreign` C import with `isolate: true` executes the foreign library inside a dedicated child worker confined by OS sandboxing (**Linux Landlock + seccomp**, macOS sandbox confinement, Windows Job Objects). **If an isolated C library segfaults (`SIGSEGV`), aborts (`SIGABRT`), corrupts its own heap, or OOMs, only the child worker dies.** The parent Zed process stays completely intact and receives a typed **`#lost`** failure atom (`#lost(#signal(11))` or `#lost(#exit(code))`), which your program must handle explicitly in an `else` clause (for example, restarting the worker, falling back to pure Zed, or returning a structured error).
- **Binary `.init_array` static-constructor bans:** Before linking or loading foreign objects, `zedc` audits ELF/Mach-O/PE constructor tables to reject hidden C/C++ global static constructors that could run ambient code before capability checks execute.
- **Explicit FFI ownership facets:** Foreign signatures declare exact pointer ownership (`consumes`, `release`, `keeps`, `held`, `dropsHeld`) so the static checker verifies every borrowed or transferred handle without leaks or double-frees, and `zedc build --strict` forbids non-isolated foreign libraries in hardened builds.

<pre><code><i>// Untrusted C image decoder isolated inside a Landlock/seccomp child worker.</i>
<i>// If `libuntrusted_img` segfaults, corrupts its heap, or OOMs, ONLY the child worker dies;</i>
<i>// the caller recovers cleanly via the unignorable `#lost` failure atom.</i>
<b><i>@foreign</i></b>(lib: "untrusted_img", symbol: "decode_rgba", isolate: <b>true</b>)
c_decode_rgba(raw: <b>Bytes</b>) -&gt; <b>Bytes</b> | <b>#badHeader</b> | <b>#lost</b>;

decode_thumbnail(raw: <b>Bytes</b>, placeholder: <b>Bytes</b>) -&gt; <b>Bytes</b> =
    c_decode_rgba(raw) <b>else</b> {
        <b>#badHeader</b> -&gt; placeholder,
        <b>#lost</b> -&gt; placeholder,    <i>// child worker crashed/OOMed; parent process unaffected!</i>
    };</code></pre>

### Bit-Identical Determinism Across Core Counts

In conventional multithreaded languages, parallel reductions over floating-point data return slightly different answers from run to run depending on OS thread scheduling, making scientific reproducibility, financial auditing, and regression testing notoriously fragile. In Zed, **every pure program produces bit-for-bit identical output whether executed on 1 core, 16 cores, 64 cores, WebAssembly, or a GPU**:

- **Exact vs. IEEE-754 reduction trees:** Associative exact integer (`int`) and exact rational (`rat`) reductions reassociate freely across cores because mathematical addition and multiplication on $\mathbb{Z}$ and $\mathbb{Q}$ are strictly associative. Floating-point sums (`f64` / `f32`) are *never* reassociated silently; instead, parallel `>< (+)` sums along a **canonical balanced binary reduction tree** (with compensated summation where requested) whose tree shape depends solely on array length — never on core count or work-stealing timing.
- **Boundary-only NaN canonicalization & `<= 0.5 ULP` elementary math:** Inner arithmetic loops run completely branch-free while canonicalizing any NaN bit pattern to `0x7ff8_0000_0000_0000` at all 11 observation and boxing boundaries (soundness model verified in Lean 4 `ZedVerify.F64NanCanonSinkSound`, with `--debug-nan-origin` tracing). Elementary functions (`sin`, `cos`, `exp`, `log`, `pow`) guarantee `<= 0.5` Unit in the Last Place (ULP) exact rounding (`elem_cr`) across every CPU, OS, and GPU.
- **Byte-identical parallel builds:** Compilation itself obeys the same rule: `zedc build -j 1` and `zedc build -j 32` emit executables with the exact same SHA-256 digest.

<pre><code><i>// Exact `int` folds reassociate freely; IEEE-754 `f64` folds reduce along a canonical</i>
<i>// balanced tree whose bit pattern is 100% identical on 1 core, 16 cores, Wasm, and GPU.</i>
deterministic_metrics(xs: [<b>f64</b>], counts: [<b>int</b>]) -&gt; { sum_f: <b>f64</b>, sum_i: <b>int</b> } {
    .sum_f = xs &gt;&lt; (+) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> 0.0;
    .sum_i = counts &gt;&lt; (+) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> 0;
}</code></pre>

### Coordination-Free CALM Fixpoints, LVars, and Wave-Stamped Streams

Distributed and concurrent systems spend most of their latency waiting on consensus barriers, distributed locks, or global synchronization — even when large parts of the computation are logically monotone and need zero coordination at all. Zed builds the **Consistency As Logical Monotonicity (CALM)** theorem, **Lattice Variables (LVars)**, and **hierarchically wave-stamped reactive streams** directly into the static type and effect system:

- **Static monotone `fix` (pen lane) vs. time-ordered `gen` (commitment lane) classifier:** Zed's compiler analyzes every recursive or iterative loop statically (soundness models proved in Lean 4.36 `CalmMonotoneFixGenClassifierSound`, `CheckT7MultiEdgeCalmLatticeOrderSound`, `MonotoneCalmBarrierMinimalSound`) to separate monotone `fix` cones — which grow strictly along a join-semilattice and execute asynchronously across cores or cluster nodes with **zero coordination barriers** — from non-monotone `gen` commitment edges (such as `!s.contains(k)`, `count == k`, or `else #notFound`) that require an explicit synchronization barrier or commitment signer (`zed/lib/cluster/calm_commitment_signer.zed`).
- **Commutative reducer pushes (`<-`) & LVar threshold reads:** Collections annotated `with reducer(op)` where `op` is proved associative and commutative (and idempotent for semilattices) accept concurrent unordered `m[k] <- v` pushes without locks. **LVar threshold reads** allow consumers to observe partial lattice states deterministically the moment a monotone threshold is crossed (`CodexL4LVarThresholdWitnessDetSound`), surfacing `#notYetFinal` when a non-monotone final read is attempted before convergence — while cross-node partitions surface cleanly as unignorable **`#lost`** failure atoms.
- **Unbounded `Stream(T)` with hierarchical wave stamps (`WaveStamp = (a, c1, ..., ck)`):** Streams are immutable, demand-driven append-only sequences tagged with hierarchical wave stamps that carry two complementary orders: the **product partial order ($\le_p$)** lets incomparable waves execute concurrently and overtake one another inside pure regions, while the **lexicographic total order ($\le_{	ext{lex}}$)** guarantees bit-identical canonical output order on `#keypath` ports (`m.stdout`, logs, ordered streams). *(Planned architecture in `design/03-07`: first-class `EventLoop` / `LoopGroup` multiplexed I/O reactors over `io_uring`/`epoll`/`kqueue`/`IOCP` with compile-time `WaitMode` verification, `KeepAlivePolicy` idempotency checks, and high/low water-mark backpressure.)*

<pre><code><i>// Monotone CALM `fix` cone: graph reachability grows strictly along Set union,</i>
<i>// so edges and reducer pushes (`&lt;-`) converge asynchronously with ZERO coordination barriers.</i>
<b><i>@monotone</i></b>
step_reach(edges: <b>int</b> -&gt; <b>Set</b>(<b>int</b>), seen: <b>Set</b>(<b>int</b>)) -&gt; <b>Set</b>(<b>int</b>) {
    frontier = <b>for</b> u <b>in</b> seen {
        edges[u] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> <b>Set</b>.empty()
    };
    frontier &gt;&lt; (<b>Set</b>.union) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> seen
}

reachable_from(edges: <b>int</b> -&gt; <b>Set</b>(<b>int</b>), start: <b>int</b>) -&gt; <b>Set</b>(<b>int</b>) =
    fix seen = <b>Set</b>.singleton(start) {
        step_reach(edges, seen)
    };

<i>// Commutative-associative reducer pushes merge concurrently in any arrival order.</i>
tally_hits(events: [{ route: <b>Utf8String</b>, hits: <b>int</b> }]) -&gt; <b>Utf8String</b> -&gt;? <b>int</b> {
    counts: <b>Utf8String</b> -&gt;? <b>int</b> <b>with</b> <b>reducer</b>((+));
    <b>for</b> ev <b>in</b> events {
        counts[ev.route] &lt;- ev.hits;
    }
    counts
}</code></pre>

### Speculative Parallel Execution with Instant Cancellation

Traditional `&&` and `||` operators force sequential evaluation: if the left operand takes 50 ms and the right operand fails in 1 ms, you still wait 51 ms. Conversely, spawning two threads manually requires explicit cancellation tokens, shared atomics, and careful teardown so the losing task does not leak memory or hold open file handles.

Zed provides **speculative parallel short-circuiting** as first-class pure syntax and collection combinators:
- **Parallel short-circuit booleans (`&&&` and `|||`)**: `p(x) &&& q(x)` runs both predicates concurrently; the instant *either* side evaluates to `false`, the `HeartbeatScheduler` cancels the losing sibling immediately and cleans up its thread-local Perceus allocations deterministically (`0` leaks). Likewise, `p(x) ||| q(x)` cancels the loser the instant either side returns `true`. Below the calibrated work quantum, `&&&`/`|||` collapses to a zero-overhead serial fast path (`42.53×` speedup on tiny predicates).
- **Cost-gated parallel quantifiers & searches:** Collection operations `.any`, `.all`, `.none`, `.find`, and `.first` over filtered streams speculate chunks across cores and cancel all higher-index chunks the moment an earlier witness resolves the result — while preserving **exact left-to-right deterministic witness selection** (if both index 3 and index 900 match `.find`, index 3 always wins).

<pre><code><i>// Runs both expensive validators concurrently and cancels the loser the instant either fails.</i>
passes_all_gates(tx: LedgerBatch) -&gt; <b>bool</b> =
    verify_merkle_proofs(tx) &amp;&amp;&amp; verify_signatures(tx);

<i>// Speculates across cores in chunks, cancels higher-index work immediately upon finding</i>
<i>// the smallest prime &gt;= n, and always returns the exact left-to-right first witness.</i>
first_prime_from(n: <b>int</b>[2..]) -&gt; <b>int</b> | <b>#notFound</b> =
    (<b>for</b> i <b>in</b> n.. { i }).where(is_prime).first <b>else</b> <b>#none</b> -&gt; <b>#notFound</b>;</code></pre>

### Built-In Spreadsheet-Style Incrementality

Most applications — build systems, UI views, financial risk dashboards, IDE analyzers, and streaming analytics — repeatedly recompute derived queries after tiny input edits. Writing hand-rolled incremental caches is notoriously bug-prone, especially when deletions or non-monotone aggregations (such as `count`, `min`, or set difference) require retracting earlier outputs.

Annotating any derived query, view, or aggregation with **`@memoized`** compiles it automatically into an incremental **DBSP** (Database Stream Processor) Z-set differential dataflow graph:
- **$O(|\Delta|)$ dirty-cone recomputation with retraction:** Input collections become Z-sets carrying integer weights (`+1` for insert, `-1` for delete). Editing one row pushes only the affected delta through joins, filters, groups, and aggregations — handling non-monotone operators cleanly via negative weights with zero hand-written invalidation logic.
- **Early cutoff & `FusedPushPull` streaming:** Whenever an intermediate aggregate (such as a region subtotal or a module's exported type signature) produces the same value after an edit, downstream propagation terminates immediately (`20.9×` speedup on empty/unchanged deltas), and `FusedPushPull` fuses multi-stage DBSP operators to avoid materializing intermediate arrangements.

<pre><code><i>// Annotating a query `@memoized` compiles it into an incremental DBSP Z-set graph.</i>
<i>// Updating a single sale or cost row recomputes ONLY the affected region's margin in O(|Δ|)</i>
<i>// and cuts off downstream updates whenever a region's total does not change.</i>
<b><i>@memoized</i></b>
region_margin(sales: [SaleRow], costs: [CostRow]) -&gt; <b>Utf8String</b> -&gt; <b>int</b> =
    sales
        .join(costs, on: <b>#sku</b>)
        .group(((s, c)) -&gt; s.region)
        .map(rows -&gt; rows.map(((s, c)) -&gt; s.revenue - c.unit_cost * s.qty) &gt;&lt; (+)
            <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> 0);</code></pre>

### Deterministic Resource Cleanup Without Try/Finally

Garbage-collected languages cannot guarantee *when* a file descriptor, socket, database connection, or GPU buffer is released, forcing every language to bolt on separate scoping blocks (`try/finally`, `with`, `using`, `defer`) that break down the moment a resource is returned from a helper, stored in a struct, or shared across closures. Conversely, RAII in C++/Rust ties cleanup to lexical stack frames or borrow-checker lifetimes.

Zed unifies OS, database, GPU, and FFI resource lifetime under **`PerceusResource`** (`ResourceSpec(R, Cfg, E)`):
- **DAG consumer postorder cleanup:** Because reference counts are exact and acyclic, every resource closes deterministically the exact instant its final consumer finishes (`rc == 0`). If a prepared statement holds a reference to its parent database connection, the statement is **guaranteed to close before the connection** — even across returned structs, closures, or parallel branches.
- **Idempotent `close_once` latches & `onError` hooks:** Built-in `close_once` latches prevent double-close bugs structurally, and `onError` hooks automatically trigger rollback handlers when a failure atom bubbles out without disturbing sibling owners.
- **Linear `mustConsume` protocol enforcement:** Attaching `with mustConsume(by: [commit, rollback])` statically forces every control-flow path (including early failure exits) to transition a transaction or file handle through one of the declared terminal operations — with zero lifetime annotations or borrow-checker sigils.

<pre><code><i>// Linear protocol facet: every path (including `#ioErr` early exits) MUST pass `tx`</i>
<i>// through `commit` or `rollback`; forgetting either is a static compile error.</i>
<b>type</b> OpenTx = TxHandle <b>with</b> <b>mustConsume</b>(
    by: [commit, rollback],
    else: "every transaction must be committed or rolled back",
);

transfer_funds(db: DbConn, from_id: <b>int</b>, to_id: <b>int</b>, cents: <b>int</b>[1..]) -&gt; <b>#ok</b> | <b>#dbErr</b> {
    tx: OpenTx = db_begin(db);
    res = db_exec(tx, from_id, to_id, cents);
    <b>match</b> res {
        <b>#ok</b> -&gt; commit(tx),
        <b>#dbErr</b> -&gt; {
            _ = rollback(tx);
            <b>#dbErr</b>
        },
    }
}</code></pre>

### Zero-Cost Time-Travel Debugging and Deterministic Replay

Every generation loop in Zed is a formal state machine closely analogous to **TLA+**: `initial` defines `Init`, primed assignments `x' = ...` define `Next`, `@invariant(p)` checks $\square P$, and the loop's entire execution history is directly accessible as an ordinary indexed array **`run::frames[t].field`**.

- **Zero overhead when unread:** Retention-window analysis inspects how `::frames` is used downstream. If `::frames` is never read, retention collapses to **`0 B` overhead** and the loop updates its state in place in registers. If a program reads lookback depth `k` (such as `sim::frames[sim::len - 2]` for undo or `t - 1` / `t - 2` for a stencil), Zed allocates an exact `(k + 1)`-slot ring buffer — keeping only the history that actually has a reader.
- **Deterministic port replay & live hot-swap:** External port interactions (`Files`, `Net`, `Clock`, `Process`) can be recorded as deterministic logs and replayed bit-for-bit offline to reproduce production bugs on the first try, and provenance-coned live function hot-swap (`Continue` / `Replay`) reconciles updated code against in-flight state without memory leaks.

<pre><code><i>// `sim::frames` exposes every generation's state as an immutable array.</i>
<i>// Because only the previous frame (`sim::len - 2`) is read, retention analysis keeps</i>
<i>// an exact 2-slot rolling window — and drops to 0 B if `::frames` is never read.</i>
apply_edits_with_undo(initial_doc: Doc, edits: [<b>Edit</b>]) -&gt; { current: Doc, previous: Doc } {
    sim = <b>loop</b> t <b>with</b> <b>bound</b>(edits.len) {
        <b>initial</b> .doc = initial_doc;
        <b>while</b> t &lt; edits.len;
        e = edits[t] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> noop_edit();
        .doc' = doc_patch(doc, e);
    };
    .current = sim.doc';
    .previous = <b>if</b> sim::len &gt;= 2 {
        sim::frames[sim::len - 2].doc <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> initial_doc
    } <b>else</b> { initial_doc };
}</code></pre>

### Inverse-Futamura Live Runtime Evolution and Dynamic Code Splicing

In most languages, the Ahead-of-Time (AOT) compiler, interpreter, Just-in-Time (JIT) engine, and hot-code reloader are four separate implementations that inevitably drift apart in edge-case semantics, overflow rules, or memory behavior. Zed turns the **first Futamura projection** inside out: because `compile_zir` is the single shared semantic frontend (parsing, unit resolution, set-theoretic type checking, capability verification, Perceus RC planning, and `TraceOrderCert` verification), the compiler's lowering pass is the exact specialization of the canonical ZIR evaluator:

- **Four unified execution modes with bit-exact equivalence:** Every running Zed runtime — including [`zedi`](Zedi-and-Zedsh), the Language Server, and long-lived services — can execute through all four modes with **guaranteed bit-identical semantics** across all 15 floating-point formats, failure atoms, trace ordering, and Perceus zero-leak balance (`live_objects() == 0`):
  1. `interpret_source(cap, src, input)` (`src -> ZIR -> eval`) for instant REPL probes and watch expressions;
  2. `compile_source_to_native(cap, src)` (`src -> ZIR -> W^X native splice`) for live hot-compiled modules;
  3. `interpret_zir(cap, zir, input)` for runtime-generated or partially evaluated `ZirModule` graphs below the native break-even threshold $N_{	ext{jit}}^*$;
  4. `compile_zir_to_native(cap, zir)` for hot-promoted functions, `@staged` kernels, and shipped ZIR modules.
- **Capability-gated `W^X` splicing & pre-splice verification:** Dynamic evaluation and live patching never run ambiently — they require explicit **`EvalCap`** (pure evaluation) or **`LivePatchCap`** (live function-table splicing) capability tokens. Before any `ZirModule` executes or seals from writable to executable (`RW -> RX` `W^X`), the runtime runs `validate_module`, `rc_verify`, capability-grant containment (`grants(Z) <= grants(cap)`), and `TraceOrderCert` checks, rejecting tampered or unverified ZIR fail-closed via `#invalidZir` or `#capDenied`.
- **Zero-leak live value reconciliation:** When a live function is replaced in a running process, provenance-coned stack overlap analysis reconciles in-flight values and Perceus reference counts cleanly (`Continue` or `Replay` heuristics) and drops the superseded code page once its final active frame exits.

<pre><code><i>// Capability-gated Inverse-Futamura evaluation &amp; live W^X code splicing:</i>
<i>// `EvalCap` licenses pure source/ZIR evaluation; `LivePatchCap` licenses verified hot-swap.</i>
eval_dynamic_rule(
    cap: EvalCap,
    rule_src: <b>Utf8String</b>,
    payload: <b>int</b>,
) -&gt; <b>int</b> | <b>#syntaxError</b> | <b>#invalidZir</b> | <b>#capDenied</b> {
    zir = compile_source_to_zir(cap, rule_src);
    interpret_zir(cap, zir, payload)
}

hot_swap_handler(
    patch_cap: LivePatchCap,
    new_src: <b>Utf8String</b>,
) -&gt; <b>#patched</b> | <b>#syntaxError</b> | <b>#invalidZir</b> | <b>#capDenied</b> {
    zir = compile_source_to_zir(patch_cap, new_src);
    live_replace_fn(patch_cap, "handle_request", zir)
}</code></pre>

### Deterministic Polynomial Static Verification Backed by Lean 4

Verification systems built on general-purpose Satisfiability Modulo Theories (SMT) solvers suffer from unpredictable wall-clock timeouts and butterfly effects where renaming a variable flips a proof from pass to timeout. Zed's **12-domain polynomial abstract interpretation ladder** runs in **provably polynomial time (targeting $O(n \log n)$)** with zero online NP-complete SMT and zero wall-clock timeouts — acceptance, rejection, and structured `DomainRefusal` counterexamples are strictly invariant to declaration order and CPU speed (see [Verification](Verification)).

| # | Abstract Domain / Solver | Representation & Complexity | Certified Facts |
| --- | --- | --- | --- |
| 1 | **Set-Theoretic Types** | Canonical Disjunctive Normal Form (DNF) + `CarrierMask` | Subtyping, disjointness, exhaustiveness, dead-arm pruning |
| 2 | **Integer Intervals & `IntervalSet`** | Exact unbounded intervals + sorted disjoint unions | `0 <= i && i < n`, `cp is int[0..<32, 92, 127..=159]`, machine-word fit |
| 3 | **Stirling Congruences** | $x \equiv r \pmod m$ (CRT, Granger reduced product) + Stirling basis | `(x^3 - x) mod 6 == 0`, `(x mod 2 == 1) => (x^2 mod 8 == 1)` |
| 4 | **Finite Sets** | Canonical sorted `FiniteSet<T>` of scalars or atoms | `c in {#red, #green}`, exact switch/case coverage |
| 5 | **Float Classes** | `FloatInterval` in IEEE 754 `totalOrder` + `may_be_nan` | `f64[finite]`, `f64[nonNaN]`, branch-free bounds |
| 6 | **Rational Domains** | Reduced `rat[num a..=b, den c..=d]` (`den >= 1`) | Exact positive/bounded rationals, zero division-by-zero |
| 7 | **Lengths & Cardinalities** | Integer intervals over `.len` and `::card` | Non-empty proofs (`xs::len >= 1`), Bounds-Check Elimination (BCE) |
| 8 | **Grammar Types** | Nominal `Utf8String matching grammar { ... }` implications | `Ident`, `UnitText`, lossless codec invariants |
| 9 | **Linear Relations** | `DiffGraph` ($x - y \le c$), PLDI-2025 labeled union-find ($x = y + c$), Unit Two-Variable Per Inequality (UTVPI) octagons ($\pm x \pm y \le c$), acyclic linear + 1-pass HC4 nonlinear + Bourdoncle Weak Topological Ordering (WTO) | Array bounds `i < n`, slice `lo <= hi`, parity (`2x <= 2k + 1 => x <= k`), `x * x < 100 => int[-9..=9]`, backward `@ensure` preimages |
| 10 | **Units & Facets** | Rational unit vectors, taint lattices, `@cryptosafe`, `mustConsume` | Dimensional agreement, `#clean` sinks, secret isolation |
| 11 | **Binding Time** | 5-tier `ChangeStratum` lattice (`S0`..`H∞`) | Static partial evaluation, guard tree-shaking, loop hoisting |
| 12 | **Cost** | Upper bounds on work and parallel span (`@cost(O(...))`) | Verified asymptotic complexity & `@equivalent` crossover dispatch |

Propositions (`law`), `@invariant`, `@measure`, `@refines(by:)`, `S0`-erased `lemma(p)`, and algebraic properties flow through a **spec-fixed 9-rung verification ladder** over the grade lattice $\texttt{Axiom} > \texttt{CheckedExhaustive} \mid \texttt{Proved(cert)} > \texttt{Bounded} > \texttt{Obligated} > \texttt{Unknown}$: (1) exhaustive PE & **parametricity/naturality reduction** (testing fixed-shape polymorphic identities once at `T := int` on distinct slot indices to prove them for all keyable types!), (2) tractable domains, Stirling residues & bilinear polynomials, (3) weakly term-acyclic Associative-Commutative (AC) e-graph (28 kernel laws, guaranteed termination), (4) automatic structural/Park/Hoare/measure induction, (5) $O(n \log n)$ ordered decision-list bypass, (6) explicit bounded model checking, (7) BLAKE3-seeded property testing (never licenses optimizations), (8) opt-in 10-constructor Logic for Computable Functions (LCF) `proof { }` kernel + `@decides` reflection + BLAKE3-pinned `--replay-only` `zed.proof` replay, and (9) auditable `@assume` waivers (rejected under `--strict`).

**Zero-Trust Lean 4.36 Formal Soundness & Sealed Trusted Computing Base (TCB):** Zed's isolated pure-Zed `verify` package has zero dependency on `domains`, `check`, `opt`, `stage`, or `codegen`; it replays Farkas/Gomory–Chvátal `LinearCert`s, `BilinearCert`s, `FPTaylor` bounds, and LCF proofs in $O(|\text{cert}|)$ time, guarded by `kernel_gate`, cache-bypassing `proof_audit` (`zedc proof --audit --no-cache`), and three monotonic build tiers (`zedc build`, `--strict`, `--total`). Beneath it sits a **`454`-module standalone Lean 4.36 proof suite** (plus `137` core modules in `ZedVerify/`, locking `2,241` core SHA-256 baseline-hashed theorems and `32,218` total theorem/lemma declarations across the proof tree) checked by a hardened 3-stage anti-cheating pipeline (`scripts/check_lean_proofs.sh`): every proof compiles inside a read-only, network-isolated **`bwrap` (bubblewrap) sandbox** with `lean --trust=0 -DwarningAsError=true`, replays independently through **`leanchecker`** (catching `debug.skipKernelTC` bypasses), and passes a compiled **external `.olean` axiom auditor** (`Lean.collectAxioms`, SHA-256 verified before and after) guaranteeing zero `sorry`, zero custom axioms, and zero metaprogramming `run_elab` injections — paired with machine-checked `ir_validate`/`mop_verify` backend validation and 4-way differential parity.

<pre><code><i>// Proved automatically at Rung 2 via Stirling falling-factorial residue basis (0 SMT calls).</i>
<b>law</b> cube_mod_six(x: <b>int</b>) = (x * x * x - x) <b>mod</b> 6 == 0;

<i>// Proved automatically at Rung 2 via bilinear premise products (`y * w + x &lt; h * w`).</i>
<b>law</b> stride_in_bounds(y: <b>int</b>[0..], x: <b>int</b>[0..], h: <b>int</b>[1..], w: <b>int</b>[1..]) =
    (y &lt; h &amp;&amp; x &lt; w).implies(y * w + x &lt; h * w);

<i>// Compile-time constraint introspection (`::min`, `::max`, `::constraints`).</i>
width_bits(x: <b>int</b>[0..=255]) -&gt; <b>int</b> =
    <b>if</b> x::max &lt;= 255 { 8 } <b>else</b> { 64 };</code></pre>

### Explicit, Unignorable Failure Handling with Zero Null or Exceptions

Zed has **no `null`, no uncaught exceptions, and no silent `-1` error sentinels**. Fallible operations return lightweight typed failure atoms — such as `int | #outOfBounds | #divByZero | #notFound | #lost` — that remain in the static type until handled explicitly:

- **Single-`else` failure discipline:** Failure atoms bubble naturally across expressions and handle cleanly in **one explicit `else` clause** (`else #outOfBounds -> ...`, `else { #a -> x, #b -> y }`, `else (#a | #b) -> x`, or `_ -> ...` for remaining atoms). Bare `else val` (`E_SYN_BARE_ELSE`) and chained `else ... else ...` (`E_SYNTAX_CHAINED_ELSE`) are rejected at parse so no failure mode is ever accidentally swallowed.
- **Explicit `@sentinel` vs. domain-atom rewrites:** Translating one failure atom into a domain-specific atom (`else #notFound -> #userNotFound`) compiles with zero warnings. Substituting an in-domain fallback value (such as `-1` or `0`) requires explicit **`@sentinel`** (`else #outOfBounds -> @sentinel -1` or double-ended conditional forms); unannotated swallowers emit `W_SILENT_SENTINEL`.
- **Zero-cost elimination when statically total:** When the static checker proves an index in bounds (e.g., `i < xs.len`, bounded `s.byte_at(i)`, constant-literal `s.char_at(i)`, or a key inside a constant map's covered domain), the failure atom disappears from the type completely and **zero runtime check is emitted**.

<pre><code><i>// Failure atoms bubble out of `divisors[slot]` and `120 div d` into the return union</i>
<i>// until handled together in one single `else` clause.</i>
compute_rate(divisors: [<b>int</b>], slot: <b>int</b>) -&gt; <b>int</b> | <b>#outOfBounds</b> | <b>#divByZero</b> {
    d = divisors[slot];
    120 <b>div</b> d
}

<i>// Multi-arm single-`else` with explicit `@sentinel` markers for in-domain defaults.</i>
rate_or_code(divisors: [<b>int</b>], slot: <b>int</b>, stale: <b>bool</b>) -&gt; <b>int</b> {
    raw = <b>if</b> stale <b>then</b> <b>#staleSlot</b> <b>else</b> compute_rate(divisors, slot);
    raw <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> -1, <b>#divByZero</b> -&gt; <b><i>@sentinel</i></b> 0, _ -&gt; <b><i>@sentinel</i></b> -2
}

<i>// Disjoint domain-atom rewrite needs zero annotation; double-ended conditional `@sentinel`.</i>
find_user(users: <b>Utf8String</b> -&gt;? <b>int</b>, uid: <b>Utf8String</b>) -&gt; <b>int</b> | <b>#userNotFound</b> =
    users[uid] <b>else</b> <b>#notFound</b> -&gt; <b>#userNotFound</b>;

clamped_at(xs: [<b>int</b>], i: <b>int</b>) -&gt; <b>int</b> =
    xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b>if</b> i &lt; 0 <b>then</b> <b><i>@sentinel</i></b> -1 <b>else</b> <b><i>@sentinel</i></b> 999999;</code></pre>

### Set-Theoretic Types, One Unified Mapping Law, and Bijective Maps

Types in Zed denote mathematical sets of values across pairwise-disjoint carriers (`()`, `bool`, `int`, `rat`, distinct float formats, `Utf8String`/`Bytes`, `#_` atoms, tuples, open structural records `{..}`, arrays `[T]`, sets `Set(T)`, and general morphisms `L .. U -> V`). Subtyping is strictly semantic:

```math
S <: T \iff \text{is\_empty}(S \mathbin{\&} !T)
```

- **Full Boolean connectives, refinements, & spare-value packing:** Types support unions (`A | B`), intersections (`A & B`), kind-local complements (`int & !0`), differences (`T \ #notFound`), predicate refinements (`(b: int[0..=255] where b mod 2 == 0)`), multi-interval `IntervalSet` refinements (`int[0..<32, 92, 127..=159]` lowered across 5 native tiers down to branchless bitmasks), contractive recursive `mu` types with automatic `.fold`/`.map`, no `enum` keyword (named atom unions give `::values` and exhaustive `match`), and **spare-value atom packing** (`int[0..<100] | #unknown | #bad` fits in a single `u8` with zero separate tag word!).
- **One unified two-bound mapping law (`L .. U -> V`):** Functions, arrays, strings, maps, tensors, and records all obey the exact same variance rule:

```math
(L_1 .. U_1 \to V_1) <: (L_2 .. U_2 \to V_2) \iff L_2 <: L_1 \;\land\; U_1 <: U_2 \;\land\; V_1 <: V_2
```

  Guarantee `L` specifies keys proved present (indexing `k <: L` is total with zero runtime check); permission `U` bounds allowed keys (`k` disjoint from `U` is a compile error; callable functions have open `U = _`, so any array or map passes directly wherever a function is expected). Multi-level maps support named-axis slicing `m[region: "west"]` and relational joins (`&&` inner, `||` outer, `&& ?` left, `&& !` anti-join).
- **First-class $O(1)$ bijective maps (`K <-> V`, `m.inv`):** Static displays verify bijectivity exhaustively at compile time (`CheckedExhaustive`), runtime `<->?` construction rejects duplicate values fail-closed, both forward and reverse indices stay co-indexed synchronously on mutation, and **`m.inv` returns the inverse in $O(1)$**.

<pre><code><i>// Predicate refinement &amp; coalesced IntervalSet membership (branchless bitmask lowering).</i>
<b>type</b> EvenByte = (b: <b>int</b>[0..=255] <b>where</b> b <b>mod</b> 2 == 0);
<b>type</b> EscapeCp = <b>int</b>[0..&lt;32, 92, 127..=159, 8234..=8238];
needs_escape(cp: <b>int</b>) -&gt; <b>bool</b> = cp <b>is</b> EscapeCp;

<i>// Named atom union + first-class bijective map (`K &lt;-&gt; V`):</i>
<i>// both directions are statically total (0 runtime `#notFound` checks!) and `.inv` is O(1).</i>
<b>type</b> JoinKind = <b>#inner</b> | <b>#left</b> | <b>#right</b> | <b>#outer</b>;
JOIN_CODE: JoinKind &lt;-&gt; <b>int</b>[0..=3] = {
    <b>#inner</b> &lt;-&gt; 0,
    <b>#left</b> &lt;-&gt; 1,
    <b>#right</b> &lt;-&gt; 2,
    <b>#outer</b> &lt;-&gt; 3,
};
encode_join(k: JoinKind) -&gt; <b>int</b>[0..=3] = JOIN_CODE[k];
decode_join(code: <b>int</b>[0..=3]) -&gt; JoinKind = JOIN_CODE.inv[code];</code></pre>

### Three-Region Join Algebra, Weighted Relations, and Schema-Checked Stores

Relational queries, graph algorithms, and database access normally live in separate worlds — SQL strings, Object-Relational Mappers (ORMs) with runtime schema mismatches, and ad-hoc join loops that silently drop unmatched keys or conflate missing rows with `NULL`. Zed unifies all three directly on top of its `L .. U -> V` mapping algebra:

- **Three-region join algebra (all 15 relational joins in one calculus):** Joining any two collections `A : K ->? V_A` and `B : K ->? V_B` over a common key space `K` partitions $	ext{dom}(A) \cup 	ext{dom}(B)$ into three disjoint Venn regions — **Left-only** ($A \setminus B$), **Both** ($A \cap B$), and **Right-only** ($B \setminus A$) — each assigned `#keep`, `#drop`, or `#assertEmpty`. That single triple generates all **15 meaningful relational joins** (`innerJoin`/`&&`, `zip`, `leftJoin`/`&& ?`, `rightJoin`, `outerJoin`/`||`, `leftAntiJoin`/`&& !`, `rightAntiJoin`, `symmetricDiff`, and `disjointUnion` `⊎`). Whenever static domain bounds prove a region empty (such as two arrays of equal length `int[0..<n]`), `#assertEmpty` vanishes at compile time with zero runtime check.
- **Weighted semiring relations & collection spreads (`...`, `...?`):** Because maps generalize cleanly to `K -> S` over any proved semiring `S` (boolean, exact `int`, tropical `(min, +)`, or probabilistic weights), relational joins, matrix-vector products, and graph shortest-path contractions share the same fusion and factoring optimizer, while literal spread operators (`...xs`, atom-aware `...?xs`) compose collections declaratively.
- **Schema-checked stored collections (`with store(...)`):** Attaching `with store(postgres(...))`, `with store(file(path, format))`, or `with store(kv(endpoint))` pins a **compile-time schema artifact** (e.g., `sql("db/orders.sql")` — never querying a live database during compilation) and enforces **bidirectional subtyping**: reads require `StoreRow <: ProgramRow` (projecting only needed columns), writes require `ProgramRow <: StoreRequiredCols` (checking `NOT NULL` coverage and column widths statically), missing rows (`#notFound`) stay cleanly distinct from SQL `NULL` (`#none`), a **startup catalog fingerprint handshake** fails loudly on schema drift before the first query executes, and primed generation updates commit wave-atomically.

<pre><code><i>// 1. Three-region join algebra: inner join (`&amp;&amp;`), left join (`&amp;&amp; ?`), and anti-join (`&amp;&amp; !`)</i>
<i>//    over typed maps, distinguishing missing keys (`#notFound`) from absent right values (`#none`).</i>
reconcile_orders(
    orders: <b>int</b> -&gt;? { sku: <b>Utf8String</b>, cents: <b>int</b> },
    shipped: <b>int</b> -&gt;? { carrier: <b>Utf8String</b> },
) -&gt; { matched: <b>int</b>, pending: <b>int</b> } {
    both = orders.innerJoin(shipped);       <i>// (#drop, #keep, #drop)</i>
    unshipped = orders.leftAntiJoin(shipped); <i>// (#keep, #drop, #drop)</i>
    .matched = both::card;
    .pending = unshipped::card;
}

<i>// 2. Schema-checked stored collection pinned to a compile-time SQL schema artifact:</i>
<i>//    read/write column widths check statically and startup verifies live catalog drift.</i>
<b>type</b> OrderRow = { id: <b>int</b>, total_cents: <b>int</b>[0..], note: <b>Utf8String</b> | <b>#none</b> };
<b>type</b> OrdersTable = <b>int</b> -&gt;? OrderRow <b>with</b> store(postgres(schema: sql("db/orders.sql")));</code></pre>

### Clean Value-Oriented Syntax with DotAssign Blocks and Single-Origin Generations

Zed's surface syntax is designed so every line reads cleanly without mutable-variable confusion, lifetime noise, or boilerplate (see [Language Guide](Language-Guide)):

- **Bidirectional singleton inference & typed holes (`?`):** Literals infer exact singleton types (`x = 42` $\to$ `int[42..=42]`), collapsing smoothly at type ascriptions and widening at loop heads. Path-sensitive narrowing refines types and relational intervals through `if`, `match`, `is`, `else`, `&&`, and `||`. Writing `?` anywhere prints the exact expected type and matching in-scope bindings (`zedc query --holes --json`).
- **Default-local `DotAssign` blocks:** Inside `{ ... }`, bare `x = e;` is *always* block-local; a leading dot `.x = e;` explicitly exposes a field in a structural record return (`{ .a = 1; .b = 2; }` $\to$ `{ a: int, b: int }`), while a bare trailing expression returns a single value. The `local` keyword is needed only on private top-level declarations and private struct fields.
- **Single-origin loop generations (`acc` vs. `acc'`):** Inside any loop body, `acc` *always* names the value entering the current iteration, and `acc'` *always* names the next-generation value (scheduled automatically after `acc' = ...` computes). Ending a loop with `acc'` returns the final updated state, and `xs*.push(v)` is pure syntactic sugar for `xs' = xs.push(v)`.
- **Idiomatic comprehensions & ergonomics:** Canonical `.where(pred)` filtering, `.whereMap(f)` (fusing filter + projection by skipping `#none`), `for x in xs where match { #ok(n) -> n }`, Uniform Function Call Syntax (UFCS, `x.f(a)`), canonical punning (`x:`), named & default arguments, partial currying via `...`, and infix calls via `~name~`.

<pre><code><i>// Form 2 DotAssign block: `raw` and `kept` stay block-local; `.count` and `.total`</i>
<i>// form the returned structural record cleanly without boilerplate wrapper structs.</i>
summarize_ok(results: [<b>#ok</b>(<b>int</b>) | <b>#err</b>(<b>Utf8String</b>)]) -&gt; { count: <b>int</b>, total: <b>int</b> } {
    kept = <b>for</b> r <b>in</b> results <b>where</b> <b>match</b> { <b>#ok</b>(n) -&gt; n };
    .count = kept.len;
    .total = <b>loop</b> i {
        <b>initial</b> sum = 0;
        <b>while</b> i &lt; kept.len;
        v = kept[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0;
        sum' = sum + v;
        sum'
    };
}</code></pre>

### Unified Facets and Structural Algebraic Theories

Instead of bolting separate annotation processors, type-class coherence checkers, linter plugins, and pragma syntaxes onto the language, Zed models metadata and algebraic abstractions through **two small, composable mechanisms**:

- **One `Facet(E, V)` / `Lattice(E)` algebra (`@` and `with`):** Physical units, taints, numerical precision, collection ordering, tensor layouts, algebraic laws, complexity bounds, and `mustConsume` protocols are all instances of one compile-time facet lattice (`25` prelude facets + `35` language facts + user-defined total facets). Prefix `@name(args)` and postfix `with name(args)` are identical spellings, `x::name` reads metadata without calling functions, dead branches never leak facets out, and safety facets (`taint`, `inexact`, `precision`, `mustConsume`) can never be stripped via `without`.
- **Three power-bounded facet kinds:** `#semantic` (participates in typing/subtyping), `#evidence` (carries a `holds: (E, V) -> bool` predicate that must reach proof grade, e.g., `@associative`, `@monotone`), and `#hint` (optimization guidance like `layout(...)` that can *never* alter semantics or `==`).
- **Structural algebraic theories without global coherence hazards:** An algebraic trait is an ordinary structural `interface` carrying machine-checked `law` members (`Semigroup`, `Monoid`, `CommRing`, `Field`, `OrderedMap`). Models are ordinary values passed explicitly — eliminating orphan-rule conflicts, allowing multiple monoids on `int` (`(+)` and `(*)`), statically rejecting unsound instances (such as `Field` over `f64`), and pinning caller proofs to the interface's BLAKE3 hash so swapping implementations reuses all proofs immediately.

<pre><code><i>// Structural algebraic theory carrying machine-checked laws.</i>
<b>interface</b> <b>Monoid</b>(T) {
    zero: T,
    combine: (T, T) -&gt; T,
    <b>law</b> assoc(a: T, b: T, c: T) = combine(combine(a, b), c) == combine(a, combine(b, c)),
    <b>law</b> left_id(a: T) = combine(zero, a) == a,
}

<i>// Explicit model values: both additive and multiplicative monoids over `int` coexist</i>
<i>// cleanly with zero global type-class table or orphan-rule conflicts.</i>
INT_ADD: <b>Monoid</b>(<b>int</b>) = { zero: 0, combine: (a, b) -&gt; a + b };
INT_MUL: <b>Monoid</b>(<b>int</b>) = { zero: 1, combine: (a, b) -&gt; a * b };

fold_monoid(m: <b>Monoid</b>(<b>int</b>), xs: [<b>int</b>]) -&gt; <b>int</b> =
    <b>loop</b> i {
        <b>initial</b> acc = m.zero;
        <b>while</b> i &lt; xs.len;
        v = xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> m.zero;
        acc' = m.combine(acc, v);
        acc'
    };</code></pre>

### Compiler-Verified Constant-Time Cryptography

Timing side channels in cryptographic code routinely survive code review because compilers silently turn constant-time idioms back into conditional branches or variable-latency instructions during optimization. Marking a function or parameter with **`@cryptosafe(#secret)`** makes constant-time execution a **compiler-enforced invariant from source all the way to machine code**:

- **Transitive end-to-end taint & control-flow verification:** Context-sensitively verifies across every callee that no branch condition, memory address, array index, allocation size, failure trap, or port call depends on `#secret` bits.
- **Automatic constant-time lowering:** Secret `if` and `match` lower automatically to branchless `ctselect` / `cmov` / `csel` instructions; secret comparisons and lookups perform full scans; secret loops pad to public upper bounds; and secret-indexed table lookups or variable-time `div`/`mod` instructions are rejected statically with exact constant-time repair guidance.
- **Machine-code GPR/XMM secret masks, hardware DIT, & zeroization on return:** Constant-time verification extends all the way down to machine code: a post-emit Instruction Set Architecture (ISA) verifier tracks **separate General-Purpose Register (GPR) and XMM vector register-class secret masks** (including dual-slot `movaps` spill taint and SysV/Win64 ABI boundaries — formally modeled in Lean 4.36 `X64L8SysVAbiSeparateGprXmmSecretSound`, `X64L9MovapsDualSlotSecretTaintSound`, `CryptoSafeSecretMemAddrSound`, and `X64CryptoSafeMultiBlockTaintSound`), refusing any non-Data Operand Independent Timing (DOIT) SIMD/FP op; AArch64 activates hardware Data-Independent Timing (`PSTATE.DIT`) and x86-64 probes Intel `DOIT`; and the function epilogue zeroes spill slots and scratch registers on return. Zed's pure-Zed standard library (`zed/lib/crypto/`) ships 22 cryptographic modules including ChaCha20-Poly1305, Ed25519, X25519, post-quantum ML-KEM NTT, and TLS 1.3 record framing built on these guarantees. *Planned, not implemented yet:* locked trampoline stacks and pages (`mlock`, `MADV_DONTDUMP`, `MADV_WIPEONFORK`).

<pre><code><i>// End-to-end verified constant-time X25519 conditional swap &amp; MAC equality.</i>
<i>// Zero secret-dependent branches or memory addresses survive optimization or codegen;</i>
<i>// secret registers and stack slots are wiped automatically on return.</i>
<b><i>@cryptosafe</i></b>(<b>#secret</b>)
ct_swap_word(
    swap: <b>int</b>[0..=1] <b>with</b> <b>taint</b>(<b>#secret</b>),
    a: <b>int</b>[0..=4294967295],
    b: <b>int</b>[0..=4294967295],
) -&gt; (<b>int</b>, <b>int</b>) {
    mask = 0 - swap;
    diff = bitAnd(bitXor(a, b), mask);
    (bitXor(a, diff), bitXor(b, diff))
}

<b><i>@cryptosafe</i></b>(<b>#secret</b>)
ct_mac_equal(expected: <b>Bytes</b> <b>with</b> <b>taint</b>(<b>#secret</b>), actual: <b>Bytes</b>) -&gt; <b>bool</b> =
    expected == actual;</code></pre>

### End-to-End Taint Tracking, Capabilities, and Compile-Time Idempotency

Zed builds three production security and reliability guarantees directly into the static type and effect system at **`0 B` runtime overhead**:

- **Zero-cost Regionalized Value-State Dependence Graph (RVSDG) information-flow taint tracking:** Tracks `#clean < #untrusted` (plus custom `#pii` and `#secret` lattices) through arithmetic, string interpolation, branch selectors, map lookup keys, collection lengths, and failure atoms. Security sinks (SQL queries, HTML templates, regex engines, and `Process.spawn` paths — which never invoke a shell) require `with taint(#clean)`; only explicit, auditable **`@sanitizer`** functions can lower `#untrusted` to `#clean`.
- **Capability-based security (zero ambient OS authority):** No module can read a file, open a socket, spawn a process, or read the system clock by calling a global function. External authority flows strictly through explicit port values (`MainArgs`, `Files`, `Net`, `Clock`, `Process`) granted per module in `zed.manifest` and audited against the post-PE live call graph (`zedc ports`).
- **Compile-time `@idempotentWrite` verification for safe retries:** External writes track genuine write idempotency (`1 == 2`, never confusing it with no-op `0 == 1`) across call graphs. Resilience combinators (`retry`, `repeat`, `hedge`) statically require `@idempotentWrite` — permitting automatic retries on transient failures (`#busy`, `#refused`, `#unreachable`, `#lost`, `#timeout`) while **statically rejecting** unsafe retries of non-idempotent writes like ledger debits or append-only logs (`E_EOP_NON_IDEMPOTENT_COMBINATOR`).

<pre><code><i>// Auditable sanitizer lowers `#untrusted` -&gt; `#clean` (0 B runtime wrapper).</i>
<b><i>@sanitizer</i></b>
sanitize_slug(raw: <b>Utf8String</b> <b>with</b> <b>taint</b>(<b>#untrusted</b>)) -&gt; <b>Utf8String</b> <b>with</b> <b>taint</b>(<b>#clean</b>) =
    <b>if</b> raw.len == 0 <b>then</b> "default" <b>else</b> raw.trim.lower;

<i>// `@idempotentWrite` licenses safe automatic retry on transient network failures;</i>
<i>// passing a non-idempotent `debit_account` write to `retry` is a static compile error.</i>
<b><i>@idempotentWrite</i></b>
put_kv(store: KvPort, key: <b>Utf8String</b> <b>with</b> <b>taint</b>(<b>#clean</b>), val: <b>Bytes</b>) -&gt; <b>#ok</b> | <b>#timeout</b> | <b>#lost</b> =
    store.put(key, val);

reliable_put(store: KvPort, raw_key: <b>Utf8String</b> <b>with</b> <b>taint</b>(<b>#untrusted</b>), val: <b>Bytes</b>) -&gt; <b>#ok</b> | <b>#lost</b> {
    clean_key = sanitize_slug(raw_key);
    retry(attempts: 3, on: <b>#transientOnly</b>, () -&gt; put_kv(store, clean_key, val))
        <b>else</b> <b>#timeout</b> -&gt; <b>#lost</b>
}</code></pre>

### Nanosecond Monotonic Timers and Immutable Cryptographic Random

Timing and randomness are two of the most common sources of subtle non-determinism, OS portability bugs, and silent cryptographic weakness. Zed separates wall-clock time, high-precision latency measurement, deterministic simulation PRNGs, and cryptographic entropy into clean, zero-overhead primitives:

- **Low-overhead nanosecond monotonic timer (`Clock` port):** Alongside wall-clock timestamps, Zed provides a nanosecond-accurate monotonic timer specialized at $\mathbf{S}_0$ directly to each OS's lowest-overhead clock — Linux vDSO `CLOCK_MONOTONIC`, macOS `CLOCK_UPTIME_RAW`, Windows 128-bit `QueryPerformanceCounter`, and WASI `clock_time_get` — with `0 B` of unselected OS code linked into the binary and `EINTR`-safe deadline calculation.
- **Immutable value-threaded `Random` object:** Rather than mutating hidden global pseudorandom number generator (PRNG) state (which breaks parallel determinism and creates hidden data races), every draw takes a `Random` value and returns `(sample, next_rng)`:
  - **`Random.from_seed(seed)`** runs a pure, splittable **Xoshiro256++** generator (`PortCaps = []`) — calling `.split()` produces independent child streams so parallel workers stay 100% bit-identical across core counts.
  - **`Random.system`** runs a **ChaCha20 cryptographically secure PRNG (CSPRNG)** seeded from OS entropy (`getrandom` / `CCRandomGenerateBytes` / `BCryptGenRandom` / WASI `random_get`) with continuous **NIST SP 800-90B** Repetition Count Test (RCT) and Adaptive Proportion Test (APT) entropy health monitoring, surfacing failures explicitly via `#insufficientEntropy`, `#entropyHealthFailed`, and `#nonCryptoRng` (statically preventing seeded PRNGs from ever being used where cryptographic randomness is required).

<pre><code><i>// 1. Deterministic, splittable pure PRNG (`PortCaps = []`) for reproducible parallel sims.</i>
roll_pair(seed: <b>int</b>) -&gt; (<b>int</b>, <b>int</b>) {
    r0 = Random.from_seed(seed);
    (r1, left_rng) = r0.split();
    (a, _) = left_rng.next_int_range(1, 7) <b>else</b> <b>#invalidRange</b> -&gt; <b><i>@sentinel</i></b> (1, left_rng);
    (b, _) = r1.next_int_range(1, 7) <b>else</b> <b>#invalidRange</b> -&gt; <b><i>@sentinel</i></b> (1, r1);
    (a, b)
}

<i>// 2. OS-native nanosecond monotonic timer + NIST SP 800-90B monitored ChaCha20 CSPRNG.</i>
timed_token(clk: Clock, csprng: Random) -&gt; { elapsed_ns: <b>int</b>, token: <b>Bytes</b> }
    | <b>#insufficientEntropy</b> | <b>#entropyHealthFailed</b> | <b>#nonCryptoRng</b> {
    t0 = clk.monotonic_ns();
    (key, _) = csprng.crypto_bytes(32);
    t1 = clk.monotonic_ns();
    .elapsed_ns = t1 - t0;
    .token = key;
}</code></pre>

### Exact Unbounded Numbers, Strict IEEE-754 Floats, and 15 AI/GPU Formats

Zed separates **exact mathematics** from **bounded hardware floating point** cleanly, eliminating silent integer wraparound, hidden precision drift, and fragmented ML quantization libraries:

- **Overflow-free `int` & exact reduced `rat`:** Unbounded `int` never overflows silently; machine widths (`i8`–`i128`, `u8`–`u128`) are ordinary interval domain aliases (`u8 = int[0..=255]`) lowered straight to native CPU registers whenever proven in range. Exact kept-power arithmetic ($s \cdot \prod q_i^{e_i}$) computes giant powers like `2^10000` in linear time over coprime bases, `rat` stores exact normalized fractions (`den >= 1`), Euclidean `div`/`mod` guarantees $0 \le x \bmod m < m$, and `allocate(total, weights, places: k)` performs exact largest-remainder financial conservation.
- **Strict IEEE 754-2019 default & precision-contamination lattice:** Floating point defaults to strict bit-identical IEEE-754 (zero `-ffast-math`), with branch-free inner arithmetic, boundary-only NaN canonicalization (`0x7ff8_0000_0000_0000`), and `<= 0.5 ULP` correctly rounded elementary math (`elem_cr`). The precision lattice (`#exact < #ieee < #approx < #quantized`) tracks rounding provenance and warns against `==` or map keys over `inexact()` floats.
- **Lexical `@approx` (`FPTaylor`-proved), 15 float formats, sub-byte ints, & Ozaki II:** Opt-in `@approx` unlocks `RSQRTPS`, Remez minimax polynomials, 256-entry SIMD LUTs, CORDIC, or `Fixed(intBits:, fracBits:)` only when Zed's isolated verifier proves the error bound via first-order Taylor sensitivity (`FPTaylor`). AI and HPC workloads get all **15 native float formats** (`f128`, `f64`, `f32`, `tf32`, `f16`, `bf16`, `f8e5m2`, `f8e5m2fnuz`, `f8e4m3`, `f8e4m3fn`, `f8e4m3fnuz`, `f6e3m2`, `f6e2m3`, `f4e2m1`, plus OCP MX v1.0 `e8m0` shared scales), sub-byte integers (`i1..=i128`, `u1..=u128`, balanced ternary `t1_58`), and hardware-verified **Ozaki II** `fp64` emulation (up to `83×` on NVIDIA Blackwell).

<pre><code><i>// Native 15-format AI/HPC struct: FP4 weights, OCP MX E8M0 shared scale, BF16 bias,</i>
<i>// 4-bit unsigned mask, and balanced ternary `t1_58` — all checked &amp; portable across CPU/GPU.</i>
<b>struct</b> QuantTile {
    w_fp4: [<b>f4e2m1</b>; 32],
    scale: <b>e8m0</b>,
    bias: <b>bf16</b>,
    mask: u4,
    tern: <b>t1_58</b>,
}

<i>// Exact rational conservation &amp; unbounded integer math (zero silent overflow).</i>
split_invoice(total: <b>rat</b>, weights: [<b>rat</b>]) -&gt; [<b>rat</b>] =
    allocate(total, weights, places: 2);</code></pre>

### Zero-Cost Compile-Time Physical Units and Affine Temperatures

Dimensional bugs — mixing meters with feet, adding Celsius to Celsius, or conflating torque with energy — have destroyed spacecraft and silently corrupted simulations for decades. In Zed, physical units are a **finite-dimensional vector space over $\mathbb{Q}$** tracked directly in the type system and **erased completely to `0 B` at compile time ($\mathbf{S}_0$)**:

- **948 collision-free SI, IEC, and information units:** Supports full Unicode and ASCII parity (`m s^-2`, `m/s^2`, `°C`/`degC`, `Ω`/`ohm`, `KiB`, `MiB`), rational exponents (`m^(3/2)`, `Hz^(1/2)`), and automatic lossless scaling across compatible prefixes (`ms` ↔ `s`, `km` ↔ `m`).
- **Quantity kinds & affine point units:** Quantity kinds distinguish dimensionally identical physical concepts (`N m #torque` vs. `J`, `Gy` vs. `Sv`, `Bq` vs. `Hz`). Affine point units obey exact temperature algebra: subtracting two temperatures yields a temperature difference (`degC - degC -> K`), adding a difference shifts a point (`degC + K -> degC`), while nonsensical operations (`degC + degC`, `2.0 * degC`, or `degC > K`) are static compile errors.
- **Exact cross-unit comparisons & shortest-form diagnostics:** Comparisons across differently scaled exact units (`7 with units("bit") < 1 with units("B")`) evaluate without lossy rounding, `log`/`exp` propagate logarithmic units cleanly, and diagnostics render canonical base units alongside their shortest human alias (`kg m^2/s^2 (J)`, `8388608 B (8 MiB)`).

<pre><code><i>// Affine temperature algebra (`degC` vs. `K`), quantity kinds, and exact bit/byte comparison —</i>
<i>// 100% checked at compile time and erased to 0 B at runtime.</i>
thermal_check() -&gt; { delta: <b>f64</b> <b>with</b> <b>units</b>("K"), warmed: <b>f64</b> <b>with</b> <b>units</b>("degC"), fits: <b>bool</b> } {
    t_cold = 20.0 <b>with</b> <b>units</b>("degC");
    t_warm = 25.0 <b>with</b> <b>units</b>("degC");
    .delta = t_warm - t_cold;                           <i>// 5.0 K (point - point = delta)</i>
    .warmed = t_cold + (5.0 <b>with</b> <b>units</b>("K"));           <i>// 25.0 degC (point + delta = point)</i>
    .fits = (7 <b>with</b> <b>units</b>("bit")) &lt; (1 <b>with</b> <b>units</b>("B")); <i>// true (exact, no rounding!)</i>
}</code></pre>

### First-Class Automatic Differentiation and Symbolic Calculus

In most languages, automatic differentiation (AD) requires rebuilding every model inside a heavyweight external tensor framework with taped operator overloading and fragile dynamic graphs. In Zed, **any pure function's hash-consed IR (`::zir`) is directly differentiable and symbolically transformable inside the language itself**:

- **Forward, reverse, & second-order AD:** Built-in `jvp` (forward-mode Jacobian-vector product), `vjp` and `grad` / `gradient` (reverse mode synthesized via `jvp` $\to$ partial-evaluation unzipping $\to$ linear transpose, backed by a linear tape or **Revolve binomial checkpointing** for bounded memory), and $O(\text{work}(f))$ forward-over-reverse `hvp` (Hessian-vector products). Non-differentiable kinks (such as `abs(0.0)` or `relu(0.0)`) surface cleanly via `#notDifferentiable(at: site)`.
- **Symbolic Computer Algebra System (CAS) & Boolean/SAT algebra:** Built-in `derivative` / `diff`, `simplify` (floats require explicit `laws: #reals`), `expand`, `collect`, self-certified `integral` (with Risch `#notElementary` / `#notInCarrier` diagnostics), and Boolean/bit-word `nnf`, `anf`, `dnf`, `cnf`, Espresso `minimize`, `sat`, `valid`, and `equivalent`.
- **Automatic dimensional-unit propagation:** Physical units propagate functorially through every symbolic derivative, gradient, integral, JVP, VJP, and HVP — differentiating `m` with respect to `s` automatically yields `m s^-1`, and taking the gradient of `J` with respect to `(m, s)` automatically produces `(N, W)`!

<pre><code><i>// Symbolic differentiation with automatic SI unit propagation (`m` -&gt; `m s^-1` -&gt; `m s^-2`).</i>
pos(t: <b>f64</b> <b>with</b> <b>units</b>("s")) -&gt; <b>f64</b> <b>with</b> <b>units</b>("m") =
    0.5 * (9.81 <b>with</b> <b>units</b>("m s^-2")) * t * t;

vel = derivative(pos);              <i>// (f64 with units("s")) -&gt; f64 with units("m s^-1")</i>
acc = derivative(vel);              <i>// (f64 with units("s")) -&gt; f64 with units("m s^-2")</i>
v3 = vel(3000.0 <b>with</b> <b>units</b>("ms"));  <i>// lossless rescaling ms -&gt; s -&gt; 29.43 m s^-1</i>

<i>// Built-in forward, reverse, &amp; second-order AD (`grad`, `jvp`, `vjp`, `hvp`) + multi-unit gradient.</i>
cubic(x: <b>f64</b>) -&gt; <b>f64</b> = x * x * x - 3.0 * x;
slope_at_2 = grad(cubic, 2.0);               <i>// 9.0</i>
(y_fwd, dy_fwd) = jvp(cubic, 2.0, 1.0);      <i>// (2.0, 9.0)</i>
(y_rev, pullback) = vjp(cubic, 2.0);         <i>// primal + reverse pullback closure</i>
curv_at_2 = hvp(cubic, 2.0, 1.0);            <i>// 12.0 in O(work(cubic))</i>

energy(x: <b>f64</b> <b>with</b> <b>units</b>("m"), t: <b>f64</b> <b>with</b> <b>units</b>("s")) -&gt; <b>f64</b> <b>with</b> <b>units</b>("J") =
    (10.0 <b>with</b> <b>units</b>("N")) * x + (5.0 <b>with</b> <b>units</b>("W")) * t;
(force_n, power_w) = gradient(energy, 2.0 <b>with</b> <b>units</b>("m"), 3.0 <b>with</b> <b>units</b>("s")); <i>// (N, W)</i></code></pre>

### Native N-D Tensors and All Four Hurwitz Division Algebras

Scientific computing, robotics, graphics, and machine learning depend on multidimensional arrays and geometric algebras that conventional languages relegate to mismatched third-party libraries with runtime shape errors. Zed builds both directly into the core type system:

- **Native $k$-dimensional tensors (`[T; d1, ..., dk]`):** Sugar for nested domain-bounded maps `int[0..<d1] -> ... -> int[0..<dk] -> T`, where each dimension `di` may be an integer expression, `_`, or size variable, and each axis may carry both a **name** (`[f32; n: _, h: 224, w: 224, c: 3]`) and a **physical unit**. Built-in `matmul` contracts the last axis of the left tensor against the first axis of the right tensor — statically rejecting both dimension mismatches and mismatched axis units (with zero implicit broadcasting bugs; elementwise Hadamard product is explicit `(u, v) into (i -> u[i] * v[i])`).
- **Linear-time optimal matrix-chain parenthesization:** Because matrix multiplication is associative over exact rings/semirings (and under `@approx` on IEEE-754 floats), Zed's tensor optimizer and linear-algebra libraries (`math.matrix_chain`, `linalg.mat_mul_chain`, `ml.torch.tensor.matmul_chain`, `ml.jax.linalg.bmatmul_chain`) automatically group chains of matrix/vector products using the [$O(n^3)$ matrix-chain DP recurrence](https://github.com/ZedPL/zedc/wiki/Features#turns-recurrence-relations-into-optimal-dp-algorithms-automatically) — capped to windows of up to **50 matrices** (`MAX_CHAIN_WINDOW = 50`, breaking longer chains into runs of up to 50 grouped recursively) so choosing the optimal grouping stays strictly **linear $O(N)$** in chain length while avoiding $O(n^3)$ matrix-matrix intermediates when contracting against a vector.
- **All four Hurwitz normed division algebras:** Native `real` ($\mathbb{R}$), `complex` ($\mathbb{C}$), `quat` ($\mathbb{H}$), and `oct` ($\mathbb{O}$) with arity-overloaded constructors (`quat(re, [i, j, k])` or `quat(w, x, y, z)`; `oct(re, [e1..e7])` or `oct(e0..e7)`), exact carrier laws (non-commutative `quat`, non-associative `oct`, 3D & 7D `cross`), and full `alg_mul`/`alg_add`/`conj`/`re`/`im`/`normSq` + built-in AD differentiation (`grad`/`vjp` over quaternion/octonion dynamics).

<pre><code><i>// 1. Named-axis tensor contraction with compile-time dimension &amp; unit agreement.</i>
project_batch(
    x: [<b>f64</b>; batch: _, feat: 64],
    w: [<b>f64</b>; feat: 64, out: 16],
) -&gt; [<b>f64</b>; batch: _, out: 16] = matmul(x, w);

<i>// 2. Native Hurwitz `quat` (non-commutative) &amp; `oct` (non-associative) with arity overloading.</i>
so3_rotate(q: QuatF64, vx: <b>f64</b>, vy: <b>f64</b>, vz: <b>f64</b>) -&gt; QuatF64 {
    pure = <b>quat</b>(0.0, vx, vy, vz);                    <i>// 4-arg flat form (2-arg quat(re, [x,y,z]) also supported)</i>
    alg_mul(alg_mul(q, pure), conj(q))
}

oct_associator_nonzero() -&gt; <b>bool</b> {
    a = <b>oct</b>(0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0); <i>// e1</i>
    b = <b>oct</b>(0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0); <i>// e2</i>
    c = <b>oct</b>(0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0); <i>// e4</i>
    lhs = alg_mul(alg_mul(a, b), c);
    rhs = alg_mul(a, alg_mul(b, c));
    !alg_eq(lhs, rhs)                                <i>// true: octonion multiplication is non-associative!</i>
}</code></pre>

### Automatic Algebraic Property Discovery

Most compilers hardcode a tiny list of peephole identities for `+` and `*` on machine integers and give up on every user-defined operator. Zed tracks **17 algebraic properties automatically and demand-driven on every function arrow**, strictly carrier-aware (`+` is associative on `int` and `rat`, refuted on `f64`; `*` is associative on `quat` and non-associative on `oct`):

| Tracked Properties | Automatic Derivation | Optimization / Freedom Licensed |
| --- | --- | --- |
| `associative`, `commutative`, `idempotent`, `identity(e)`, `zero(z)`, `selective` | Rung 2 canonical normal forms (lattice, tropical, GF(2) ANF, Stirling), Light's test w/ Hopcroft refinement | Parallel tree folds (`><`), unordered combine-as-arrives, deduplication, empty-fold identity, Knuth–Dijkstra (`selective` + superior) |
| `injective`, `surjective`, `inverse(g)` | Strict monotonicity (`↑s`/`↓s`) $\implies$ `injective`, witness bijections, exhaustive display checks | Collision-free remaps (`as ... into ...`), bijective `<->` / `.inv`, AoS↔SoA & swizzle remapping |
| `monotone`, `inflationary` | Interval/sign analysis over total arrows + exportable `@monotone` `#evidence` facet | Semi-naive delta `fix`, **CALM coordination-free pen-lane cones** (vs. commitment-lane `gen` barriers), sorted-order preservation |
| `leftDistributesOver`, `rightDistributesOver` | Algebraic normalizers + proved laws | Parallel semiring matrix prefix scans, Tarjan-SCC Bellman closure, factored tensor contractions |
| `reflexive`, `symmetric`, `transitive`, `total` | Order/equivalence law discharge | Deterministic sorting, canonical map/set keys, `match` decision lists |

**AC E-Graph Rewriting, Third Homomorphism Synthesis, & Strict Soundness Split:** Proved properties feed directly into Zed's **weakly term-acyclic Associative-Commutative (AC) e-graph** (28 kernel laws, guaranteed termination without arbitrary step cutoffs) to synthesize **Third Homomorphism Theorem** parallel folds, **catamorphism/deforestation stream fusion** (`CatamorphismStreamFuseSound`), and **semiring contraction factoring & parallel prefix scans** (`SemiringDistribFactorSound`) — while enforcing **exact carrier-specific laws** (refusing `Field` over IEEE `f64` and refusing associativity over octonions `oct`). Only proof-grade evidence (`Axiom`, `CheckedExhaustive`, `Proved(cert)`) licenses optimizations or coordination-free scheduling; property tests never do. Moreover, Zed's CALM verdict analyzer distinguishes monotone pen-lane `fix` edges from non-monotone commitment-lane `gen` edges (`!s.contains(k)`, `count == k`, `else #notFound`) and lets exported functions carry a Datafun-style verified `@monotone` facet across module boundaries.

<pre><code><i>// Because `max` is proved associative, commutative, and idempotent (a join-semilattice),</i>
<i>// reducer pushes run concurrently in any order with zero locks or coordination barriers;</i>
<i>// `(min, +)` forms a selective tropical semiring -&gt; lowers to Knuth-Dijkstra fixpoint!</i>
max_by_bucket(events: [{ key: <b>int</b>, score: <b>int</b> }]) -&gt; <b>int</b> -&gt;? <b>int</b> {
    peaks: <b>int</b> -&gt;? <b>int</b> <b>with</b> <b>reducer</b>(max);
    <b>for</b> ev <b>in</b> events {
        peaks[ev.key] &lt;- ev.score;
    }
    peaks
}

<i>// Exportable `@monotone` `#evidence` facet verified fail-closed across module boundaries.</i>
<b><i>@monotone</i></b>
grows_approval(votes: <b>Set</b>(<b>Utf8String</b>), reviewer: <b>Utf8String</b>) -&gt; <b>Set</b>(<b>Utf8String</b>) =
    votes.insert(reviewer);</code></pre>

### Zero-SDK Any-to-Any Cross-Compilation Across OSes and ISAs

Cross-compiling in C, C++, or Rust usually means installing gigabytes of target sysroots, external cross-linkers, Visual Studio Build Tools, or macOS Xcode Software Development Kits (SDKs) — and building macOS binaries from Linux or Windows is notoriously painful. **Cross-compilation across different Instruction Set Architectures (ISAs) and different operating systems is built directly into [`zedc`](Command-Line-Options) out of the box with zero additional tools**: any OS/ISA host can build a ready-to-run binary for any other OS/ISA target.

- **Zero Xcode, zero Visual Studio, zero LLVM, zero external cross-linkers:** Notably, **neither Xcode nor Xcode Command Line Tools are needed to build `x86_64-macos` or `aarch64-macos` binaries — whether on macOS itself or when cross-compiling from Linux or Windows**. `zedc` ships its own pure-Zed Mach-O 64 linker (`macho64_link`) with chained fixups and built-in SHA-256 ad-hoc `LC_CODE_SIGNATURE` signing, alongside built-in pure-Zed ELF64, PE32+/COFF (`IAT`/SEH), and WebAssembly/WASI linkers.
- **Complete Supported Platforms (OS × ISA) & Cross-Compilation Matrix:**

| Platform / Target Triple (Aliases) | OS / Runtime | ISA & Vector / ISA Extensions | Built-In Binary & Linker Format | Shipped Prebuilt Toolchain | Cross-Compile From Any Host? | Signing & Verification |
| --- | --- | --- | --- | --- | --- | --- |
| **`x86_64-unknown-linux-gnu`** (`x86_64-linux`, `linux-x86_64`) & **`x86_64-unknown-linux-musl`** | Linux (glibc / static musl & zero-`DT_NEEDED` syscall ELF) | `x86_64` (SSE4.2, AVX2+FMA, BMI1/2, AVX-512, VNNI, AMX; `--cpu-tiers`) | Pure-Zed ELF64 | Yes (native CI) | Yes (zero SDK) | `SHA256SUMS.txt` + SLSA provenance |
| **`aarch64-unknown-linux-gnu`** (`aarch64-linux`, `arm64-linux`) & **`aarch64-unknown-linux-musl`** | Linux (glibc / static musl & syscall ELF) | `aarch64` (NEON, SDOT/SMMLA, SVE, SME2, `PSTATE.DIT`) | Pure-Zed ELF64 | Yes (native CI) | Yes (zero SDK) | `SHA256SUMS.txt` + SLSA provenance |
| **`riscv64-linux`** (`riscv64-unknown-linux-gnu`) | Linux | `riscv64` (`RV64GC` + `RVV` vector) | Pure-Zed ELF64 | Cross-built & QEMU-tested in CI | Yes (zero SDK) | QEMU cross-ISA syscall suite |
| **`x86_64-apple-darwin`** (`x86_64-macos`, `macos-x64`) | macOS (Intel) | `x86_64` | Pure-Zed Mach-O 64 (`macho64_link`, chained fixups) | Yes (native CI) | Yes (**zero Xcode / CLT**) | Built-in ad-hoc `LC_CODE_SIGNATURE`; official releases Developer ID signed & Apple notarized |
| **`aarch64-apple-darwin`** (`aarch64-macos`, `macos-arm64`) | macOS (Apple Silicon) | `aarch64` (`arm64`) | Pure-Zed Mach-O 64 (`macho64_link`, chained fixups) | Yes (native CI) | Yes (**zero Xcode / CLT**) | Built-in ad-hoc `LC_CODE_SIGNATURE`; official releases Developer ID signed & Apple notarized |
| **`x86_64-pc-windows-msvc`** (`x86_64-windows`, `windows-x64`, `-gnu`) | Windows 10/11 / Server | `x86_64` | Pure-Zed PE32+ / COFF (`IAT`, SEH) | Yes (native CI) | Yes (**zero Visual Studio**) | Official releases Authenticode-signed via Azure Artifact Signing; portable `/c/...` path translation |
| **`aarch64-pc-windows-msvc`** (`aarch64-windows`, `windows-arm64`) | Windows ARM64 | `aarch64` | Pure-Zed PE32+ / COFF (`IAT`, SEH) | Yes (native CI) | Yes (**zero Visual Studio**) | Official releases Authenticode-signed via Azure Artifact Signing; verified on native Windows ARM64 |
| **`wasm32-wasip1`** (`wasm32-wasi`, `wasm32-unknown-unknown`, `wasm`) | WASI Preview 1 & Browser Wasm | `wasm32` (SIMD128, WasmGC) | Pure-Zed direct structured WAMI $\to$ `.wasm` | Yes (`zedc-wasm32-wasi.wasm`, runs on any OS/ISA via `wasmtime`) | Yes (zero SDK) | `wasm-validate` + `wasmtime` execution verified in CI |

- **Additional Non-CPU Compilation Targets:** From any host OS/ISA, `zedc` also compiles directly to **GPU** targets (`#gpu`: CUDA PTX, Vulkan & WebGPU SPIR-V, AMD ROCm/AMDGPU, Apple Metal), **symmetric C11/C++11 libraries** (`--c-library` with `_Static_assert` headers), and includes pure-Zed **MCU** (`ARM Cortex-M`, `RV32IMAC`/`RV64IMAC`, `AVR8`) and **FPGA/HDL** (`SystemVerilog`, `FIRRTL`) backend packages (see the full target table directly below).
- **Two-Axis `S0` Compiler Specialization & Multi-Tier CPU Dispatch:** Every `zedc` binary specializes along $\text{CompilerBuild} = \text{HostSpec} \times \text{CompilerTargetProfile}$ via partial evaluation (`0 B` emitted for excluded backends, linkers, or platform adapters), and `--cpu-tiers` emits fat binaries that dispatch to the fastest verified SIMD tier at startup while keeping bit-identical semantics.

<pre><code><i>// Cross-compile the exact same source from ANY host (Linux, macOS, or Windows) to ANY target</i>
<i>// with zero Xcode, zero Visual Studio, and zero external cross-linkers:</i>
<i>//   zedc build --target aarch64-macos   --out app_mac_arm64 app.zed</i>
<i>//   zedc build --target x86_64-windows  --out app_win64.exe app.zed</i>
<i>//   zedc build --target riscv64-linux   --out app_rv64      app.zed</i>
<i>//   zedc build --target wasm32-wasi     --out app.wasm      app.zed</i>
describe_target() -&gt; <b>Utf8String</b> {
    os = <b>match</b> target_os() {
        <b>#linux</b> -&gt; "linux",
        <b>#macos</b> -&gt; "macos",
        <b>#windows</b> -&gt; "windows",
        <b>#wasi</b> -&gt; "wasi",
    };
    isa = <b>match</b> target_isa() {
        <b>#x86_64</b> -&gt; "x86_64",
        <b>#aarch64</b> -&gt; "aarch64",
        <b>#riscv64</b> -&gt; "riscv64",
        <b>#wasm32</b> -&gt; "wasm32",
    };
    "${isa}-${os}"
}</code></pre>

### Native GPU, WebAssembly, FPGA/HDL, and Microcontroller Backends

Every compilation target in Zed declares an exhaustive, wildcard-free `TargetProfile` manifest. Unsupported targets or capabilities never silently fall back to CPU execution — they fail closed with structured `TargetBlocker` diagnostics explaining exactly what is unsupported:

| Target | Status | Architecture & Highlights |
| --- | --- | --- |
| **`#cpu`** | Active | Multicore `x86_64` (AVX2+FMA, BMI1/2, AVX-512, VNNI, AMX), `aarch64` (NEON, SDOT/SMMLA, SVE, SME2, `PSTATE.DIT`), `riscv64` (RV64GC + RVV); `--cpu-tiers` multi-versioning |
| **`#wasm`** | Active | Direct structured WebAssembly Machine IR (WAMI) lowering (`Gamma`/`Theta` $\to$ Wasm `if`/`block`/`loop`, zero Relooper overhead), `wasm32-wasip1` (WebAssembly System Interface / WASI), WasmGC, SIMD128, browser playground bundles |
| **`#gpu`** | Active | CUDA PTX (Hopper `sm_90`, Blackwell `sm_100`), validated Vulkan & WebGPU SPIR-V, AMD ROCm/AMDGPU, Apple Metal, NESL/Futhark flattening, Ozaki II `fp64` emulation, DLPack v1.0 |
| **`#c_library`** | Active | Symmetric C11/C++11 library export (`--c-library`) with `_Static_assert`-verified Application Binary Interface (ABI) headers & $O(1)$ arena marshaling |
| **`#mcu`** | Pure-Zed packages (`zed/backend/mcu*`); CLI target fail-closed | Microcontroller unit (MCU) targets — ARM Cortex-M Thumb, RISC-V `RV32IMAC`/`RV64IMAC`, AVR8: `--total` + `@preallocated` + `@stack(bytes:)`, FPU-less `Fixed(m, n)`, shift-add CORDIC |
| **`#hdl`** | Pure-Zed packages (`zed/backend/hdl*`); CLI target fail-closed | SystemVerilog & FIRRTL RTL emission: `--total` + static-shape subset, backward bit-width propagation, Bluespec guarded rules, SDF FIFOs, systolic stencils |
| **`#cluster`** | Planned (fail-closed) | Naiad/DBSP partitioned workers, CALM barrier placement with commitment signers, Lattice Variable (LVar) `#notYetFinal` reads, `#lost` partition atoms, wave-epoch lease cleanup |

<pre><code><i>// Portable pure-Zed kernel with optional hardware-tier `@equivalent` dispatch:</i>
<i>// the pure body remains the normative specification on CPU, GPU, Wasm, and beyond.</i>
<b><i>@target</i></b>(<b>#gpu</b>)
axpy_kernel(a: <b>f32</b>, xs: [<b>f32</b>; n: _], ys: [<b>f32</b>; n: _]) -&gt; [<b>f32</b>; n: _] =
    (xs, ys) <b>into</b> (i -&gt; a * xs[i] + ys[i]);</code></pre>

### Symmetric C Library Export

Zed interoperates cleanly in both directions: not only can Zed isolate untrusted C libraries safely, but any Zed module can be compiled into a **drop-in C11 / C++11 static or shared library** via **`zedc build --c-library`** (`@export("c")`) for embedding inside existing C, C++, Python, Rust, SQLite, or DataFusion hosts:

- **Generated `_Static_assert`-verified C11 headers:** `zedc` generates clean `.h` headers with exact ABI struct layouts and `_Static_assert(sizeof(...) == ...)` / `_Alignof` guards so host C compilers catch any ABI drift at compile time.
- **Sealed local-symbol boundaries:** Emitted libraries seal internal helper symbols cleanly so `0` Zed compiler or runtime internals collide with the host application's linker namespace.
- **$O(N)$ single-arena DAG marshaling freed in $O(1)$:** Returned graphs, arrays, and strings marshal into a single flat caller-owned arena block that the C host releases with one `O(1)` call to the generated `<prefix>_free(root)` function — eliminating per-node FFI destructor storms and cross-allocator heap corruption.

<pre><code><i>// Pure Zed module exported directly to C11/C++11 via `zedc build --c-library`.</i>
<i>// Generates `pricing.h` with `_Static_assert` ABI guards and O(1) arena teardown.</i>
<b>struct</b> Quote { price_cents: <b>i64</b>, qty: <b>i64</b> }

<b><i>@export</i></b>("c")
quote_total_cents(items: [Quote]) -&gt; <b>i64</b> =
    <b>loop</b> i {
        <b>initial</b> sum: <b>i64</b> = 0;
        <b>while</b> i &lt; items.len;
        q = items[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> Quote(price_cents: 0, qty: 0);
        sum' = sum + q.price_cents * q.qty;
        sum'
    };</code></pre>

### Declarative Lossless Bidirectional Binary and Text Codecs

Writing binary file parsers and wire serializers by hand is one of the highest-risk sources of buffer overflows, endianness bugs, and parser/serializer drift — while external IDL compilers (`protoc`, `flatc`, `yacc`) introduce awkward build-system code generation and duplicate type definitions.

In Zed, **`struct ... grammar`** declares a binary or text format once right alongside the struct definition, and **universal partial evaluation ($\mathbf{S}_0$ Futamura 1st projection)** compiles that single specification into **both** a zero-allocation native parser (`parseBytes` / `parseText`) and a lossless round-trip serializer (`serializeBytes` / `serializeText`):
- **Binary wire formats:** Explicit `bytes(...)` magic headers, `with endian(#little | #big)`, bit-level `bits(n)` packing, `length(...)` prefixes, `terminated(...)` frames, and `tagged` union discriminants lower directly to straight-line native loads and stores.
- **Text grammars & `#syntaxError` recovery:** Composable token grammars (`type Ident = Utf8String matching grammar { alpha+ };`), `sep ","` lists, and unignorable `#syntaxError` atoms guarantee that every valid serialized value parses back to the exact original value.

<pre><code><i>// 1. Binary wire codec (GGUF header): S0 PE synthesizes zero-alloc native parser + serializer.</i>
<b>struct</b> GgufHeader <b>grammar</b> {
    bytes(0x47, 0x47, 0x55, 0x46)
    version: <b>u32</b> <b>with</b> <b>endian</b>(<b>#little</b>)
    tensor_count: <b>u64</b> <b>with</b> <b>endian</b>(<b>#little</b>)
    kv_count: <b>u64</b> <b>with</b> <b>endian</b>(<b>#little</b>)
}

<i>// 2. Lossless text grammar codec with explicit `#syntaxError` recovery.</i>
<b>type</b> Ident = <b>Utf8String</b> <b>matching</b> <b>grammar</b> { alpha+ };
<b>type</b> Digits = <b>Utf8String</b> <b>matching</b> <b>grammar</b> { digit+ };
<b>struct</b> KvPair <b>grammar</b> { key: Ident "=" val: Digits }
<b>struct</b> KvMap <b>grammar</b> { "{" entries: KvPair* sep "," "}" }

roundtrip_kv(raw: <b>Utf8String</b>) -&gt; <b>Utf8String</b> | <b>#syntaxError</b> {
    parsed = KvMap.parseText(raw);
    parsed.serializeText   <i>// guaranteed lossless round-trip on every valid input!</i>
}</code></pre>

### Fast, Low-RAM Self-Hosted Compilation and Tiny Binaries

Heavy compiler toolchains routinely demand gigabytes of RAM, minutes of rebuild latency, and tens of megabytes of bloated runtime scaffolding. Zed's compiler is **100% pure-Zed self-hosted** and engineered from the ground up for speed, determinism, supply-chain verifiability, and minimal footprint (see [Bootstrapping](Bootstrapping)):

- **Native pure-Zed backends with zero external toolchain bloat:** Because `zedc` has its own native pure-Zed x86-64, ARM64, RISC-V, and WebAssembly backends and linkers — with **zero LLVM**, **zero C++ toolchain**, and **zero Xcode or Visual Studio sysroots** — even with per-module `.o` and content-addressed Zed Intermediate Representation (ZIR) caches (`$ZED_CACHE_DIR`, [`zedc cache`](Command-Line-Options)) with `.zedi` interface-hash early cutoff, both the on-disk build footprint and full or incremental build cycles stay tiny.
- **Seconds-fast builds at `14×` less RAM than LLVM:** Standalone compute programs compile in ~`20 ms` at `4.9 MB` RSS. Hermetic **`stage2 -> stage3` self-compilation completes in `7.57s`** at **`183 MB` peak RSS** (vs. `2.57 GB` for LLVM-backed compilers), producing a **`4.53 MB` stripped** self-hosted compiler binary.
- **Diverse Double-Compiling (DDC), Trusting-Trust resistance, & post-link `W^X` / `TraceOrderCert` audits:** Pure-Zed self-hosting reaches a bit-identical SHA-256 hermetic fixpoint (`sha256(stage3.o) == sha256(stage4.o)` / `s4.o == s5.o` under `env -i PATH=/nonexistent ZED_S1_VERIFY_LIVE_ZERO=1`), verified against Ken Thompson's Trusting-Trust attack by Zed's self-hosted **Wheeler Diverse Double-Compiling (DDC)** engine (`zed/bootstrap/ddc.zed`, `zedc verify-fixpoint`). Every emitted binary passes a **post-link ELF64 `W^X` audit** (`zed/bootstrap/ddc/elf_audit.zed` — proving zero writable-and-executable `PT_LOAD` segments, zero host RPATHs, and zero DWARF leaks), carries **`TraceOrderCert`** proofs guaranteeing deterministic side-effect ordering across optimizations, and is continuously cross-checked across four independent execution tiers: pure interpreter `==` Pre-PE JIT `==` Post-PE JIT `==` stripped AOT ELF (`live_objects() == 0`).
- **Tiny stripped executables (`536 B`–`< 1 MB`):** Because `S0` partial evaluation folds static programs and strips unused runtime subsystems cleanly, pure-Zed native ELF64 `build` emits standalone `x86_64-linux` binaries down to **`536 B`–`568 B`** (`0` `PT_INTERP`, `0` `DT_NEEDED`, direct Linux syscalls) and keeps general standalone stripped binaries strictly `< 1 MB` with zero compiler symbols and zero host RPATHs. Core minimization also pushed `~46,500+` LOC of containers and codecs out of the compiler core into pure-Zed `zed/prelude/` and `ZedPL/libzed`, shrinking ZIR `PrimOp` from `129` to `~52` (`-59.7%`).

<pre><code><i>// Pure-Zed standalone program folded by S0 partial evaluation into a ~568 B stripped ELF64</i>
<i>// binary with 0 shared library dependencies and 0 leaked Perceus heap objects:</i>
<i>//   zedc build --release --strip --out hello_min hello_min.zed</i>
<i>//   zedc verify-fixpoint   # verifies 3-stage bit-identical SHA-256 + Wheeler DDC</i>
main(m: <b>MainArgs</b>) -&gt; <b>int</b> {
    _ = m.stdout.write("hello from pure-Zed\n");
    0
}</code></pre>

### Unified Compiler, Interpreter, and Shell Toolchain Across All Distribution Channels

Every signed **`zedpl`** release ships **three unified multi-call binaries** (sharing one pure-Zed core that dispatches by `argv[0]` with single-inode footprint and identical language semantics — see [Command-Line Options](Command-Line-Options), [Zedi & Zedsh](Zedi-and-Zedsh), and [`INSTALL.md`](https://github.com/ZedPL/zedc/blob/main/INSTALL.md)):

| Binary | Role | Key Entrypoints |
| --- | --- | --- |
| [**`zedc`**](Command-Line-Options) | AOT compiler, static verifier, formatter, test/PMU runner, doc compiler, profiler, Language Server (LSP) & AI Model Context Protocol (MCP) server | `zedc build`, `check`, `test`, `bench`, `fmt`, `doc`, `query --ast-match`, `audit --idioms`, `proof --audit`, `cache`, `opt-audit`, `sim`, `profile`, `lsp`, `mcp`, `mcp install` |
| [**`zedi`**](Zedi-and-Zedsh) (*"Jedi"*) | Standalone script runner, instant expression evaluator, & interactive REPL (native JIT default; `--interp` pure ZIR interpreter) | `zedi` (REPL), `zedi script.zed [args...]`, `zedi -e '<expr>'`, `zedi -`, `#!/usr/bin/env zedi` |
| [**`zedsh`**](Zedi-and-Zedsh) | Interactive & scripting shell (`/etc/shells`-compatible) replacing brittle Bash scripts with typed Zed | `zedsh` (`-l`/`--login`), `zedsh -c '<code>'`, `zedsh script.zed`, `#!/usr/bin/env zedsh`, single-stream `\|` pipes with `with stderr:` / `with prop: val` & `=>` sinks |

In both `zedi` and `zedsh`, paths are always **Unix-structured across Linux, macOS, and Windows** (`/c/Users/alice/app.zed` ↔ `\\?\C:\Users\alice\app.zed`, `//srv/sh/a.zed` ↔ `\\?\UNC\srv\sh\a.zed`), eliminating backslash-escaping and word-splitting bugs forever. Out of the box, Zed ships a broad pure-Zed standard library (`zed/lib/`) spanning `31` collection modules (`RoaringBitmap`, `ART` radix trees, `B+` CoW trees, `S3-FIFO` & `W-TinyLFU` caches), `25` codecs (`JSON`, `CBOR`, `MsgPack`, `Protobuf`, `Parquet RLE`, `TOML`, `YAML`, `ASN.1 DER`, `Zstd`/`LZ4`/`Brotli`), `22` crypto modules, `58` networking modules (`HTTP/1.1–3`, `QUIC`), and `49` math/linear-algebra modules.

#### Distribution Channels, Platforms (OS × ISA), & Cross-Compilation

- **Supported Platforms (OS × ISA) & Zero-SDK Cross-Compilation:** Signed native toolchains ship for **Linux** (`x86_64`, `aarch64`, plus QEMU-tested `riscv64` cross-compilation), **macOS** (`x86_64`, `aarch64` — Developer ID signed & Apple notarized), **Windows** (`x86_64`, `aarch64` — Authenticode signed via Azure Artifact Signing), and portable **WebAssembly (`wasm32-wasip1`)**, plus GPU (`#gpu`: CUDA PTX, Vulkan/WebGPU SPIR-V, ROCm, Metal), C11/C++11 library (`--c-library`), and pure-Zed MCU/HDL backend packages. Any host OS/ISA cross-compiles to any target OS/ISA out of the box with zero external SDKs (including macOS `x86_64`/`aarch64` without Xcode or Xcode Command Line Tools — see the [full OS × ISA cross-compilation matrix](#zero-sdk-any-to-any-cross-compilation-across-oses-and-isas)).
- **All 18 Official Distribution Channels:** Every release is backed by `SHA256SUMS.txt` and SLSA provenance across every major package manager, container registry, CI runner, WebAssembly runtime, and code editor:

| # | Channel | Platforms (OS / ISA) | Status | Install Command / Artifact |
| --- | --- | --- | --- | --- |
| 1 | **GitHub Releases + SLSA** | Linux, macOS, Windows (`x86_64`, `aarch64`) + `wasm32-wasip1` | Live | [`ZedPL/zedc` Releases](https://github.com/ZedPL/zedc/releases) (`zedpl-v<VER>-<target>.{tar.xz,zip}`, `.deb`, `.rpm`, `.pkg.tar.zst`, `zedc-wasm32-wasi.wasm`, `SHA256SUMS.txt`) |
| 2 | **Universal Installers (`install.sh` / `install.ps1`)** | Linux & macOS (`x86_64`, `aarch64`); Windows (`x86_64`, `aarch64`) | Live | `curl -fsSL https://zedpl.org/install.sh \| sh` · `irm https://zedpl.org/install.ps1 \| iex` (mandatory SHA-256 check) |
| 3 | **Homebrew Tap** | macOS & Linux (`x86_64`, `aarch64`) | Live | `brew install zedpl/tap/zedpl` ([`ZedPL/homebrew-tap`](https://github.com/ZedPL/homebrew-tap)) |
| 4 | **DNF / RPM / Fedora & RHEL COPR** | Fedora 43–45, Rawhide, EPEL 9/10 (`x86_64`, `aarch64`) | Live | `sudo dnf copr enable zedpl/zedpl && sudo dnf install zedpl` |
| 5 | **APT / DEB (Debian & Ubuntu) & Direct RPM** | Debian/Ubuntu (`amd64`, `arm64`) & RPM distros (`x86_64`, `aarch64`) | Live | `sudo apt install ./zedpl_<VER>_{amd64,arm64}.deb` · `zedpl-<VER>-1.{x86_64,aarch64}.rpm` (GitHub Releases) |
| 6 | **Arch Linux & Omarchy (`pacman`)** | Arch Linux & Omarchy (`x86_64`, `aarch64`) | `.pkg.tar.zst` live; Omarchy PR [`#6532`](https://github.com/omacom/omarchy-pkgs/pull/6532) pending | `sudo pacman -U ./zedpl-bin-<VER>-1-<arch>.pkg.tar.zst` (registers `/usr/bin/zedsh` in `/etc/shells`); `omarchy pkg add zedpl-bin` |
| 7 | **Arch Linux AUR** | Arch Linux (`x86_64`, `aarch64`) | On hold (AUR sign-ups closed) | PKGBUILD ready — use Channel 6 `.pkg.tar.zst` / Omarchy in the meantime |
| 8 | **Nix Flake** | NixOS / Nix on Linux & macOS (`x86_64`, `aarch64`) | Live | `nix profile install github:ZedPL/zedc` · `nix run github:ZedPL/zedc -- --version` |
| 9 | **Scoop Bucket** | Windows (`x86_64`, `aarch64`) | Live | `scoop bucket add zedpl https://github.com/ZedPL/scoop-bucket && scoop install zedpl` |
| 10 | **WinGet** | Windows (`x86_64`, `aarch64`) | Initial PR [`#515765`](https://github.com/microsoft/winget-pkgs/pull/515765) pending | `winget install ZedPL.Zed` |
| 11 | **Chocolatey** | Windows (`x86_64`) | Initial moderation in progress | `choco install zedpl` |
| 12 | **PyPI / `uv` (`zedpl`)** | Linux, macOS, Windows (`x86_64`, `aarch64`) | Live | `uv tool install zedpl` · `pipx install zedpl` · `pip install zedpl` (6 native PEP 427 wheels) |
| 13 | **npm (`@zedpl/cli`)** | Linux, macOS, Windows (`x86_64`, `aarch64`) | Planned | `npm install -g @zedpl/cli` · `npx @zedpl/cli` (6 native platform packages + launcher shims) |
| 14 | **Docker / GHCR OCI** | `linux/amd64`, `linux/arm64` | Live | `docker run --rm -v "$PWD:/work" -w /work ghcr.io/zedpl/zedpl:latest zedc --version` |
| 15 | **GitHub Actions** | Linux, macOS, Windows (`x86_64`, `aarch64`) | Live | `uses: ZedPL/setup-zed@main` |
| 16 | **Portable WebAssembly (`wasm32-wasip1`)** | Any OS / ISA with `wasmtime` (or WASI host) | Live | `wasmtime --dir=. zedc-wasm32-wasi.wasm --version` |
| 17 | **mise / asdf** | Linux & macOS (`x86_64`, `aarch64`) | Planned | `mise use asdf:ZedPL/asdf-zedpl` · `asdf plugin add zedpl https://github.com/ZedPL/asdf-zedpl` |
| 18 | **VS Code Marketplace, Open VSX, & TextMate Grammar** | VS Code, Cursor, Windsurf, VSCodium, Positron, Theia, Sublime, TextMate, JetBrains, Shiki | Live | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=zedpl.zed-language-server) (`code --install-extension zedpl.zed-language-server`) · [Open VSX Registry](https://open-vsx.org/extension/zedpl/zed-language-server) (`codium --install-extension zedpl.zed-language-server`) · [`editors/textmate/`](https://github.com/ZedPL/zedc/tree/main/editors/textmate) |

<pre><code><i>#!/usr/bin/env zedsh</i>
<i>// Typed `zedsh` script replacing fragile Bash: explicit `with stderr:` routing,</i>
<i>// zero word-splitting, typed failure atoms, and portable `/c/...` Windows paths.</i>
main(m: <b>MainArgs</b>) -&gt; <b>int</b> {
    pattern = m.args[1] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> "ERROR";
    log_dir = m.args[2] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> "/var/log/app";
    hits = `rg`["--no-heading", pattern, log_dir] <b>with</b> stderr: <b>#drop</b>
        <b>else</b> <b>#exit</b>(_) -&gt; <b><i>@sentinel</i></b> "";
    _ = m.stdout.write("matched lines: ${hits.lines.len}\n");
    0
}</code></pre>

### Built-In LSP-Backed MCP Server with One-Command AI Harness Install

Zed is a new language, so today's LLMs have little or no Zed code in their pre-training corpora. Rather than treating that as a handicap, [`zedc`](Command-Line-Options) turns it into a superpower by bundling a **native Model Context Protocol (`2024-11-05`) server (`zedc mcp`)** directly inside the compiler binary (see [Tooling & MCP](Tooling-and-MCP)):

- **Embedded authoring specification & 400 diagnostic explanations:** Exposes the complete language syntax, grammar, idiomatic style guide, CLI reference, and targeted skill prompts (`zed://prompt/authoring`, `zed://skills/*`) plus `explain` lookup for all `400` compiler diagnostic codes — so any AI agent immediately learns exact idiomatic Zed without guessing.
- **20 live semantic tools (7 core + 13 `lsp_*`):** Agents call `dev` (format + check + test in one step), `ports` (capability audit), `cover` (branch/failure coverage), `patch_apply`, and 13 live Language Server tools (`lsp_diagnostics`, `lsp_hover`, `lsp_definition`, `lsp_references`, `lsp_completions`, `lsp_symbols`, `lsp_ast_match`, etc.) to inspect types, units, failure atoms, and whole-codebase structure deterministically.
- **One-command interactive setup across `46` AI coding harnesses:** Running **`zedc mcp install`** automatically scans OS-appropriate config directories across Linux, macOS, and Windows for **`46` AI coding harnesses** (including Claude Code, Claude Desktop, OpenAI Codex CLI, Gemini CLI, Google Antigravity, Cursor, Windsurf, GitHub Copilot, VS Code, Cline CLI, Roo Code, Devin, OpenCode, Qwen Code, Kimi Code, and 30+ more), presents an **interactive raw-mode Terminal User Interface (TUI) checkbox selector** (POSIX + Win32) so you can toggle exactly which detected harnesses to wire up, patches JSON/JSONC/YAML/TOML configs safely with backups, and prints a concise summary.

<pre><code><i>// 1. One command wires `zedc mcp` into every installed AI coding harness on your machine:</i>
<i>//      zedc mcp install</i>
<i>//    (or preview without modifying config files via `zedc mcp install --dry-run`)</i>
<i>//</i>
<i>// 2. Then simply ask your AI agent: "Use the zed MCP server to build a CLI parser in Zed."</i>
<i>//    The agent automatically loads the embedded Zed spec and iterates with `dev`,</i>
<i>//    `lsp_diagnostics`, and `zedc test` until there are 0 warnings and 0 leaks.</i>
verify_cli_banner(name: <b>Utf8String</b>) -&gt; <b>Utf8String</b> =
    "zed-mcp ready for ${name.trim}";</code></pre>

### Incremental RP-DAG LSP, HTML API Docs, and Typed AST Search

Modern developer tooling should never stall on multi-second re-typechecks, ship stale documentation links, or force brittle regex grep across codebases. Zed builds all three directly on the compiler's own pure-Zed frontend (see [Tooling & MCP](Tooling-and-MCP)):

- **Native RP-DAG incremental LSP & VS Code extension (`zedpl.zed-language-server`):** [`zedc lsp`](Command-Line-Options) attaches an OS file watcher to workspace directories and tracks static inputs (folded at `S0`) separately from dynamic editor buffers. Unchanged files perform **zero recomputation**, while edits recompute only the $O(|\text{dirty\_cone}|)$ transitive dependency slice with export-signature early cutoff and outline-first body skipping. The official VS Code / Open VSX extension displays inferred failure-atom inlays (`↑ #atom`), hover types/units/taints, typed holes (`?`), and **clickable `[symbol]` / `[param]` hyperlinks inside `///` and `//!` ZedDoc comments** (`F12` jumps straight to the parameter or symbol definition, and hovering shows the exact same tooltip as in code).
- **Compiled searchable HTML API docs (`zedc doc --out --strict-links`):** Compiles complete standalone HTML API documentation (shipped for `zed/prelude`, `zed/lib`, and `libzed` right beside the live browser playground on [zedpl.org](https://zedpl.org/)) resolving the exact same clickable `[symbol]` and `[param]` hyperlinks with XSS/traversal validation and fail-closed `--strict-links` auditing.
- **$O(N \log N)$ typed AST structural search (`zedc query --ast-match`):** Searches entire repositories structurally using conflict-free `${var:kind}` metavariables and `where` predicates (returning structured `$symbol -> CaptureRecord` JSON span maps), alongside the 10-rule `zedc audit --idioms` checker and `zedc fmt` (`CanonFmt(DotAssign)` canonical formatter).

<pre><code><i>/// Scales [value] by [factor] and clamps the result below [limit].</i>
<i>/// Clickable `[value]`, `[factor]`, and `[limit]` links jump to their parameter definitions</i>
<i>/// via F12 in VS Code AND compile to `&lt;a href="#..."&gt;` anchors in `zedc doc --out`.</i>
<i>///</i>
<i>/// Whole-codebase AST search example:</i>
<i>///   zedc query --ast-match 'if ${c:expr} then ${a:expr} else ${a:expr}' src/</i>
clamp_scaled(value: <b>int</b>, factor: <b>int</b>[1..], limit: <b>int</b>) -&gt; <b>int</b> {
    scaled = value * factor;
    <b>if</b> scaled &gt; limit { limit } <b>else</b> { scaled }
}</code></pre>

### Verified Four-Part Diagnostics and Machine-Checked Repair Menus

Most compilers emit free-form error prose paired with speculative IDE quick-fixes that frequently fail to compile once applied, and rely on fragile line-based `// nolint` comments that break whenever code shifts or warning text is reworded. Zed makes every static rejection and warning a **normative, four-part verified contract** (`zed/selfhost/diag/`):

1. **Concrete Counterexample Witnesses:** Every rejection surfaces the exact evidence from the checker — two colliding keypaths, an out-of-domain literal, two conflicting import origins, or the exact tractable fragment rule exceeded on a `DomainRefusal`.
2. **Source Span + Line-Shift-Invariant BLAKE3 `--suppress` Address:** Alongside UTF-8 scalar line/column spans, every advisory warning carries a stable 64-hex-digit BLAKE3-256 semantic address (`--addresses`) hashed over the permanent rule ID, enclosing declaration, whitespace-stripped offending syntax, and canonical witness types — **excluding line numbers and prose wording**. Unrelated edits never break `--suppress <address>`, and attempting to suppress a soundness error is a compile error.
3. **Machine-Checked Closed Repair Menus:** Every machine-applicable quick-fix rewrites the full expression or statement in surface Zed syntax and is offered **only after the checker verifies that applying the edit causes the unit to type-check cleanly** (including `@deprecated(use: replacement)` behavior-preserving mechanical migrations). Unchecked advice stays strictly plain prose.
4. **Causal Surface-Term Derivation & First-Class `DiagDoc`:** Every constraint step leading to the conflict is numbered once in causal order using **surface Zed terms only** (never leaking internal kernel or solver names), and diagnostics serialize deterministically as first-class `DiagDoc` values across CLI, LSP, and MCP JSON APIs alongside typed holes (`?`) that report expected types and matching in-scope bindings.

<pre><code><i>// 1. `@deprecated(use: ...)` attaches a verified behavior-preserving repair edit</i>
<i>//    that mechanically rewrites callers and is checked to compile before being offered.</i>
<b><i>@deprecated</i></b>(use: scale_checked)
scale_legacy(x: <b>int</b>) -&gt; <b>int</b> = x * 2;

scale_checked(x: <b>int</b>[0..=1000000]) -&gt; <b>int</b>[0..=2000000] = x * 2;

<i>// 2. Typed hole `?` asks the checker for the exact expected type and matching bindings:</i>
<i>//      zedc query --holes --json app.zed</i>
finish_invoice(subtotal: <b>int</b>[0..], tax: <b>int</b>[0..]) -&gt; <b>int</b>[0..] {
    total = subtotal + tax;
    total
}</code></pre>

### Built-In Adversarial Testing, VOPR Fault Simulation, and Concolic Fuzzing

Testing infrastructure in Zed is built directly into [`zedc`](Command-Line-Options) rather than fragmented across half a dozen incompatible third-party frameworks (see [Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing)):

- **Deterministic property testing, mutation auditing, & fault injection:** `zedc test` runs BLAKE3-seeded property tests with $O(n \log n)$ halving shrinkers, built-in **mutation testing (`zedc test --mutate`)** that plants arithmetic/boundary/branch faults to verify test strength, exhaustive failure-atom injection (`--fault-all`), capability auditing (`zedc ports`), and exact branch + failure-exit coverage (`zedc cover`).
- **Built-in VOPR-style deterministic fault-injection simulator (`zedc sim`):** Inspired by TigerBeetle's Viewstamped Operation Replicator (VOPR), models real storage, crash, and network hazards — including a torn-write Write-Ahead Log (WAL) virtual filesystem double, deterministic event scheduling, zero-leak Perceus oracle, and 1-minimal failing-trace shrinking — so distributed and storage code can be torture-tested deterministically on a single laptop.
- **Quartz multi-core critical-path profiler (`zedc profile`) & pure-Zed concolic SMT fuzzing:** `zedc profile` runs an $O(n \log n)$ sweep-line critical-path tracer (`dt / active_workers`, Hollingsworth critical-path DAG) outputting Chrome Trace JSON to pinpoint exact parallel bottlenecks, while `libzed.fuzz_smt` / `zed-fuzz` pairs structured grammar-aware generation, delta-minimization shrinking, and a pure-Zed SMT solver (zero external Z3 dependency) to cross-check `interpreter == unopt == opt` under `ZED_S1_VERIFY_LIVE_ZERO=1` and `ZED_RT_STRICT=1`.

<pre><code><i>// Pure-Zed unit + negative-control test runnable under:</i>
<i>//   ZED_S1_VERIFY_LIVE_ZERO=1 ZED_RT_STRICT=1 zedc test --no-cache --mutate app_tests.zed</i>
<i>//   zedc sim --seed 42 --steps 50000 storage_sim.zed</i>
<i>//   zedc profile --chrome-trace /tmp/trace.json bench.zed</i>
safe_withdraw(balance: <b>int</b>[0..], amount: <b>int</b>[0..]) -&gt; <b>int</b>[0..] | <b>#insufficientFunds</b> =
    <b>if</b> amount &lt;= balance <b>then</b> balance - amount <b>else</b> <b>#insufficientFunds</b>;

test_withdraw_positive_and_negative_control() -&gt; <b>bool</b> {
    ok_path = (safe_withdraw(100, 40) <b>else</b> <b>#insufficientFunds</b> -&gt; <b><i>@sentinel</i></b> -1) == 60;
    fail_path = <b>match</b> safe_withdraw(20, 50) {
        <b>#insufficientFunds</b> -&gt; <b>true</b>,
        _ -&gt; <b>false</b>,
    };
    ok_path &amp;&amp; fail_path
}</code></pre>

---

*See also: [Command-Line Options](Command-Line-Options) · [Zedi & Zedsh](Zedi-and-Zedsh) · [Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma) · [Language Guide](Language-Guide) · [Partial Evaluation](Partial-Evaluation) · [Unified Memory Plan](Unified-Memory-Plan) · [Motivations and Design Philosophy Behind Zed](Motivations-and-Design-Philosophy-Behind-Zed) · [Tooling & MCP](Tooling-and-MCP) · [Verification](Verification) · [Bootstrapping](Bootstrapping) · [Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing) · [Full 36-Chapter Spec](https://github.com/ZedPL/zedc/blob/main/design/README.md) · [zedpl.org](https://zedpl.org/)*
