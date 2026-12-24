# Features
**Zed** is a dataflow programming language built on one foundational premise: **forbidding the ability to read the "current" value of a mutable place turns every program into an explicit, acyclic value-dependency DAG**. Every binding writes once, every pure subgraph is referentially transparent, all memory management is implicit, and every program has one exact mathematical semantics across interpreters, multicore CPUs, GPUs, WebAssembly, and C libraries.

This guide begins with a ranked overview of Zed's most distinctive capabilities — focusing on longstanding programming problems Zed solves — followed by a deeper technical catalog of the language, type system, verification engine, numerics, performance architecture, and hardware targets.

## What Sets Zed Apart (Ranked by Impact)

* **Automatic, race-free parallelization with bit-identical results:** Zed automatically and safely parallelizes code across all available cores up to the Amdahl limit with zero locks, mutexes, `async`/`await` coloring, or manual thread management (scaling up to `14.7×` / `92%` efficiency on 16 physical cores) — making data races impossible by construction while guaranteeing bit-for-bit identical output whether run on 1 core or 64 (even for floating-point reductions).
* **Perfect (proved) memory safety without a borrow checker:** As memory-safe as Rust — zero use-after-free, double-free, null dereferences, or buffer overflows — without fighting lifetime annotations, borrow-checker errors, or garbage-collector pauses.
* **Order-of-magnitude lower memory usage & zero-allocation pipelines:** Zed frees every value the instant it is no longer needed, mutates uniquely owned collections and trees in place at C speed, and fuses producer-consumer state machines across function boundaries so intermediate data streams through CPU registers at `0 B` heap allocation (matching or undercutting C's `1.9–2.2 MiB` runtime RSS on compute kernels, with the self-hosted compiler using `183 MB` peak RSS vs. `2.57 GB` for `rustc`/LLVM — `14×` less RAM).
* **Beats `gcc -O3` on native benchmarks without `unsafe` or `-ffast-math`:** On pinned Core-0 hardware-PMU benchmarks, pure-Zed AOT binaries beat `gcc -O3 -march=native -flto` on **7 of 8** core workloads (`0.748×` wall / `0.744×` cycle geometric mean — `1.34×` faster overall; `1.98×` faster on `binary_trees`, `1.74×` on `mandelbrot`, `1.34×` on `spectral_norm`, `1.24×` on `nbody`, and beating Google/Wolaz protobuf at `0 B/op` heap), all with strict IEEE-754 and zero manual memory management.
* **Naive recursion automatically compiled into fast dynamic programming & parallel wavefronts:** Write textbook exponential recursive Fibonacci or 2D/3D Levenshtein edit distance, and the compiler automatically rewrites it into $O(\log n)$ matrix exponentiation, rolling $O(1)$-space register loops, or SIMD-vectorized multicore tiled wavefronts using only frontier memory.
* **One universal partial evaluator replaces macros, `constexpr`, `#ifdef`, code generators, and `no_std`:** Any pure function executes at compile time over concrete values *or* abstract types and ranges; **compile-time `S0` folding of `target_os()`, `target_isa()`, and `TargetSpec` guards erases 100% of unselected OS/ISA branches, strings, and platform adapters to `0 B` per binary** (eliminating `#ifdef` bit-rot); declarative grammars specialize into zero-alloc native parsers; and native AOT builds emit standalone `x86_64-linux` static-syscall executables down to **`536 B`–`568 B`** (with `180–650 KiB` typical stripped user binaries and a **`4.53 MB`** stripped self-hosted compiler vs. `22.69 MB` Cranelift-Speed `stage1` — `5.00×` smaller — and `63.2 MB` in Rust).
* **Fast, tiny, low-RAM compilation (`7.57s` pure-Zed self-compilation):** Pure-Zed **`stage2 -> stage3` self-compilation completes in `7.57s`** (**`2.96×` faster** and **`5.00×` smaller** at **`4.53 MB`** stripped vs. Cranelift-Speed `stage1` `22.41s` / `22.69 MB`, **bit-identical SHA-256**!), compiling standalone compute programs in `20 ms` at `4.9 MB` RSS and scaling multi-core builds deterministically (`jobs=1 == jobs=N`, bit-identical SHA-256 ELF) with a global bounded-LRU build cache (`$ZED_CACHE_DIR`), Pettis–Hansen PGO layout, and the **`zedc profile`** Quartz multi-core critical-path tracer.
* **Deterministic $O(n \log n)$ static verification — no SMT timeouts, backed by `2,241` Lean 4 theorems:** Array bounds, overflow safety, division-by-zero, exhaustiveness, loop invariants, relational offsets via **PLDI-2025 Labeled Union-Find (`x = y + c`)**, `@refines(by:)` + `S0`-erased `lemma(p)` (`0 B` at runtime), and termination are proved in predictable polynomial time with zero wall-clock timeouts or flaky heuristics — erasing proved runtime checks, returning concrete counterexamples with verified repairs on failure, and checked by an isolated proof kernel verified by **`2,241` zero-trust Lean 4 theorems** (`2,241/2,241` `#guard_msgs in #print axioms` guards, `0` `sorry`, `0` custom axioms under `lean --trust=0 -DwarningAsError=true`, `v4.36.0`, including Rideau–Leroy `regalloc_verify`, boundary-only NaN canonicalization, PLDI-2025 Labeled Union-Find, and post-link `@stack` SCC certification), guarded by pure-Zed `kernel_gate` (28 bypass patterns + 14 tamper self-tests) and cache-bypassing transitive trust auditor `proof_audit`.
* **Compiler-verified constant-time cryptography (`@cryptosafe`), nanosecond timers & immutable `Random`:** Tag secrets and the compiler proves end-to-end across all callees that no branch, memory address, allocation size, or variable-time instruction depends on secret data — automatically lowering secret branches to branchless selects, enabling hardware constant-time execution (DIT), and wiping secret registers, stack slots, and buffers on return. Built-in OS primitives pair low-overhead **nanosecond monotonic timers** (Linux vDSO `CLOCK_MONOTONIC`, macOS `CLOCK_UPTIME_RAW`, Windows 128-bit QPC, WASI `clock_time_get`) alongside wall clocks with an **immutable value-threaded `Random` object**: `Random.from_seed` deterministic **Xoshiro256++** PRNG with `split()`, plus `Random.system` **ChaCha20 CSPRNG** with continuous **NIST SP 800-90B** Repetition Count & Adaptive Proportion entropy health monitoring and fail-closed `#insufficientEntropy`/`#entropyHealthFailed`/`#nonCryptoRng` errors.
* **Automatic loop vectorization, hoisting, and algebraic parallelization:** Automatically hoists loop-invariant reductions (collapsing $O(N^2)$ nested loops to $O(N)$), eliminates hot integer modulo/division via branchless wraparound SIMD, lowers finite-state loops like lexers into $O(\log n)$ parallel prefix scans, scalar-replaces nested loop records (yielding up to `118.6×` speedups), and detects associativity, commutativity, and monotonicity automatically without manual annotations.
* **Built-in spreadsheet-style incremental recomputation (`@memoized`):** Mark any derived query or aggregation `@memoized` and the compiler compiles it into an incremental differential dataflow graph; editing one input recomputes only the affected $O(|\Delta|)$ downstream slice and cuts off early whenever intermediate aggregates don't change (`20.9×` faster on unchanged deltas).
* **Speculative parallel execution with instant cancellation:** Parallel short-circuit booleans (`&&&` / `|||`) and collection searches (`.any`, `.all`, `.find`) evaluate branches or chunks concurrently across cores and immediately cancel losing work the moment an earlier witness decides the outcome — preserving exact left-to-right semantics.
* **Out-of-the-box any-to-any cross-compilation (zero external SDKs or Xcode), 9/9 Cross-OS × Cross-ISA CI, GPUs, HDL & MCU backends:** Cross-compilation across different ISAs and different OSes is built directly into `zedc` with **no additional tools or platform SDKs** — **any OS/ISA combination can build a binary for any other OS/ISA combination** (notably, **neither Xcode nor Xcode Command Line Tools are needed to build macOS binaries on macOS or any other platform**, and neither Visual Studio nor external binutils are needed for Windows or Linux). Built-in pure-Zed ELF64, Mach-O 64 (chained fixups + built-in SHA-256 ad-hoc `LC_CODE_SIGNATURE`), PE32+/COFF, and Wasm linkers pair with **3-tier unified-ABI codegen** (`#baseline`/`#quick`/`#o3` with Rideau–Leroy `regalloc_verify` + certified `#baseline` fallback and Pettis–Hansen PGO layout), verified across **9/9 Cross-OS × Cross-ISA CI** targets — Linux (`x86_64`, `aarch64`), macOS (`x86_64`, `aarch64` Developer ID `org.zedpl.*` notarized), Windows (`x86_64`, `aarch64` Authenticode signed with bidirectional **Unix-structured paths** `/c/...` & `//srv/sh/...`), QEMU (`aarch64`, `riscv64`), and **WASI Preview 1** (`wasm32-wasi`) — plus post-link `@stack` SCC certification, binary FFI `.init_array` static-constructor bans, CUDA PTX / Vulkan SPIR-V GPUs, and pure-Zed HDL (SystemVerilog/FIRRTL) and MCU (ARM Cortex-M / RISC-V RV32IMAC / AVR8) backend packages.
* **Multi-call official binaries (`zedc`, `zedi`, `zedsh`) across 16 cross-platform installation channels:** Compile, check, format, audit, profile, and serve LSP/MCP with **`zedc`**; execute `.zed` scripts (`#!/usr/bin/env zedi`), inline expressions (`zedi -e`), stdin (`zedi -`), or interactive REPL sessions via **`zedi`** ("Jedi" — pure interpreter `--interp` or fast native JIT); and drive interactive/scripting shell workflows with **`zedsh`** (`#!/usr/bin/env zedsh`, `zedsh -c`, `/etc/shells` `-l` login support) — with bit-identical semantics across every execution mode, single-stream `|` pipelines with explicit `with prop: val` routing (`with stderr: #drop | #merge | m.stderr | fs["e.log"] | => errVar`, `with bytes: true`, `with exit: #capture`), zero Bash word-splitting or silent-`stderr` footguns, and one-command installs across **16 channels** (Homebrew, Scoop, WinGet, Chocolatey, **Omarchy & Arch Linux** `zedpl-bin` `.pkg.tar.zst` packages on GitHub Releases + `omacom/omarchy-pkgs` recipe for `omarchy pkg add zedpl-bin`, Arch AUR *(deferred/paused while AUR sign-ups remain closed)*, COPR, APT/RPM, Nix flake, npm, PyPI, mise/asdf, Docker/GHCR, `curl`/`PowerShell` installers, VS Code Marketplace `zedpl.zed-language-server`, and signed GitHub Releases).
* **Zero-cost compile-time physical units (`948` SI/IEC units, affine `°C` vs `K`, & log units):** Full dimensional analysis across `948` collision-free SI, IEC, and information units runs at compile time and erases to `0 B` runtime cost — catching unit-conversion disasters, separating torque from energy, forbidding invalid `°C + °C` additions, comparing bits to bytes without rounding, and tracking logarithmic units.
* **First-class automatic differentiation & symbolic calculus built into the language:** Forward and reverse automatic differentiation (`grad`, `jvp`, `vjp`, `hvp` with Revolve binomial checkpointing) plus symbolic differentiation, integration, algebraic simplification, and SAT/Boolean minimization operate directly on ordinary functions — automatically propagating physical units functorially with zero external autodiff frameworks.
* **N-D tensor algebra, Hurwitz division algebras, & zero-copy layout/swizzle combinators:** Built-in $k$-dimensional tensors `[T; d1, ..., dk]`, per-axis units, and all four normed division algebras (`real`, `complex`, `quat`, `oct`, with exact non-commutative/non-associative laws), paired with zero-copy hierarchical `layout(...)` and bank-conflict-free GF(2) XOR `swizzle(...)` combinators (transposes, NHWC↔NCHW flips, and AoS↔SoA transforms copy `0 B`).
* **Exact numbers by default, strict IEEE-754 floats, plus all `15` modern AI/GPU numeric formats:** Unbounded integers (with exact kept-power arithmetic like `2^10000`) and exact rationals never silently overflow; floats stay strictly bit-identical IEEE-754 across CPU, GPU, and Wasm with **boundary-only NaN canonicalization** (branch-free inner loops, canonical `0x7ff8_0000_0000_0000` at all 11 observation/boxing boundaries) and `<= 0.5 ULP` correctly-rounded elementary math (`elem_cr`); and ML/HPC workloads get first-class `f128` down to `f4e2m1`/`bf16`/`fp8`/`e8m0`, sub-byte integers (`i1..=i128`, ternary `t1_58`), statically Taylor-bounded `@approx` optimizations, and hardware-verified Ozaki II `fp64` emulation (up to `83×` on NVIDIA Blackwell).
* **No `null`, no exceptions, no silent `-1` sentinels — explicit, unignorable failure handling:** Fallible operations return lightweight typed failure atoms (`#notFound`, `#outOfBounds`, `#divByZero`) that bubble cleanly until handled in one explicit `else` clause; disjoint domain-atom rewrites (`else #notFound -> #userNotFound`) compile with zero warnings, intentional in-domain defaults require explicit `@sentinel` (`x = xs[i] else #outOfBounds -> @sentinel -1` and double-ended conditional forms; unannotated swallowers trigger `W_SILENT_SENTINEL`), and bounded `byte_at`/`char_at` narrow to statically total lookups with zero runtime checks.
* **Built-in LSP-backed MCP server for agentic coding (`zedc mcp` / `zedc mcp install`) & `OptFallback` telemetry:** Ships with a native Model Context Protocol (`2024-11-05`) server (configured across all installed harnesses via one command: `zedc mcp install`) exposing **20 semantic tools** (7 core compiler/skill tools over `400` diagnostic codes + **13 live `lsp_*` semantic tools**, including `lsp_ast_match`), backed by the zero-silent-degradation **`OptFallback` ledger** (`zedc opt-audit`, 11 typed decline classes) so both developers and AI agents inspect exact types, domains, proofs, fallbacks, and verified repairs directly.
* **RP-DAG incremental LSP watcher, VS Code extension (`zedpl.zed-language-server`), & whole-codebase typed AST search:** Native **RP-DAG incremental LSP file watcher + dirty-cone AST splicer** (`zedc lsp`, separating immutable `StaticInputs` from dynamic workspace files so **unchanged dynamic inputs incur zero recomputation** while **changed dynamic inputs trigger minimal dirty-cone transitive closure recomputation** with export-signature early cutoff and outline-first body-skipping parsing), official VS Code extension (`zedpl.zed-language-server`, publisher `zedpl`) with inferred failure-atom/fallback inlays (`↑ #atom`), hover types/units/taints, typed holes (`?`), canonical formatting (`zedc fmt`), strict doc-link checking, and $O(N \log N)$ whole-codebase structural search (`zedc query --ast-match` / `--sig-match`, `lsp_ast_match`, `zed/astSearch`) with conflict-free `${var:kind}` metavariables (avoiding bare `$var:kind` collisions with `:` in `with prop: val` and type annotations), `where` relations, and `$symbol -> CaptureRecord` JSON span maps.
* **Set-theoretic types & one unified model for functions, collections, tensors, and bijections:** Full union, intersection, complement, and multi-range refinement types (packing tag atoms into spare bits with zero tag word) unify functions, arrays, strings, maps, tensors, and invertible two-way bijective maps (`K <-> V` with $O(1)$ `.inv`) under one mapping law with declarative remapping and joins.
* **End-to-end information-flow taint tracking & capability-based security:** Untrusted data cannot reach SQL, template, regex, or process-spawn sinks — even indirectly via branches or collection lengths — without passing through an explicit, auditable `@sanitizer` (at `0 B` runtime cost), and modules have zero ambient OS authority beyond explicit manifest capability grants.
* **Persistent value semantics with $O(1)$ structural sharing & zero defensive copies:** `==` always compares mathematical value (never pointers or container layout), so passing multi-gigabyte arrays, maps, or snapshots across functions or parallel workers shares structure in $O(1)$ with automatic copy-on-write safety and zero defensive copies.
* **Automatic deterministic resource cleanup without `try`/`finally` or double-close bugs:** File descriptors, sockets, temporary files, GPU handles, and transactions close deterministically the instant their final reference dies — even when shared across nested slices or closures — with built-in idempotent close latches and compile-time linear `mustConsume` checks for commit/rollback protocols.
* **Compile-time idempotency checking for safe retries and hedging:** Tracks which external writes are genuinely idempotent (`1 == 2`, never confusing `0 == 1`) and composes that property soundly across calls — permitting safe `retry` and `hedge` resilience combinators while statically rejecting unsafe retries of non-idempotent writes like ledger debits or log appends.
* **Zero-cost time-travel debugging, deterministic replay, & live hot-swapping:** Every loop exposes its full state history (`::frames`) as a normal array at `0 B` cost unless read; recorded external port logs enable bit-exact replay of production bugs, and the runtime design supports live leak-free function hot-swapping in running binaries.
* **Declarative, lossless bidirectional binary & text codecs:** Write a wire format or file grammar once (`struct ... grammar`) and partial evaluation compiles both a zero-allocation native parser and serializer guaranteed to round-trip losslessly — eliminating boilerplate, buffer overflows, and parser/serializer drift.
* **Statically checked Big-O complexity contracts (`@cost`) & hardware-PMU scaling gates:** Annotate functions with checked asymptotic bounds (`@cost(O(n log n))`), backed by Core-0 hardware performance-counter `1× → 8×` scaling assertions (`RetiredInstructions` + exact heap bytes) that catch accidental quadratic or allocation regressions mechanically.
* **Structural algebraic traits without global coherence or orphan-rule headaches:** Interfaces carry machine-checked mathematical laws (associativity, commutativity, ordering) and pass as ordinary values — eliminating global type-class diamond conflicts, orphan rules, and unsound instances like treating IEEE `f64` as a mathematical field.
* **Built-in adversarial testing, concolic fuzzing, & mutation auditing:** `zedc test` ships with deterministic property testing, mutation testing (`--mutate`), fault injection (`--fault-all`), port/capability auditing (`zedc ports`), branch/failure-exit coverage (`zedc cover`), a built-in **VOPR deterministic fault-injection simulator** (`zedc sim` with torn-write WAL VFS double, zero-leak oracle, and 1-minimal trace shrinking), and pure-Zed concolic SMT fuzzing with zero external Z3 dependency.
* **Hermetic, trusting-trust-resistant self-hosting & 4-way semantic equivalence:** Every program is continuously cross-checked across 4 independent execution tiers (`interpreter == JIT == optimized JIT == native AOT binary`), and the self-hosted compiler builds to a byte-identical three-stage fixpoint verified by Diverse Double-Compiling (DDC).

## 1. Universal Partial Evaluation (One Mechanism Replacing Ten)
Traditional languages maintain separate, incompatible sub-languages for static type checking, runtime validation, `constexpr`/`const fn`, `#ifdef`/`#[cfg]`, templates/`const generics`, macros/parser generators (`protoc`, `yacc`), `no_std` runtime forks, and reactive caches. Zed replaces all of them with **one universal Partial Evaluation (PE) engine** (`mix(p, s)`) generalized along two axes (see [Partial Evaluation](Partial-Evaluation) for deep before/after comparisons):

1. **Domain PE (Abstract Early Inputs):** Early inputs need not be concrete constants; they can be abstract domain sets (`int[1..=65535]`, `x mod 4 == 0`, `units("m/s")`, `taint(#untrusted)`). Partially evaluating a safety check against abstract domains *is* static typechecking: proved checks erase (`#divByZero` / `#outOfBounds` vanish), refuted checks emit concrete counterexamples, and uncertain checks remain explicit runtime failure atoms.
2. **Five-Tier Variability Lattice (`ChangeStratum`):** Every ZIR node sits on a totally ordered stability spectrum:

```math
\mathbf{S}_0 \;\text{(Build-Time)} \;<\; \mathbf{I}_1 \;\text{(Startup)} \;<\; \mathbf{L}_d \;\text{(Loop-Invariant)} \;<\; \mathbf{W}_D \;\text{(Reactive Wave)} \;<\; \mathbf{H}_\infty \;\text{(Hot / Port / Secret)}
```

- **Any pure function runs at $`\mathbf{S}_0`$** under explicit deterministic resource caps (`StageLimits(W, M)`, defaulting to $10^8$ steps / $`64\text{ MiB}`$) — no `const fn` subset. Call-site polyvariant specialization projects arguments onto a relevance mask (`SpecMask`), deduplicates identical residual specializations by BLAKE3 content hash (`CanonicalSpecHash`), and applies **Jones's "The Trick"** to tabulate small finite domains into `.rodata` LUTs.
- **Cross-Platform Guard Tree-Shaking (`target_os()`, `target_isa()`, `TargetSpec`), `< 1 MB` slim runtime, & `568 B` pure-Zed native ELF64 `build`:** Platform configuration is exposed through ordinary typed $`\mathbf{S}_0`$ target guards — `target_os()`, `target_isa()`, and `TargetSpec` (`os`, `arch`, `cores`, `threads_allowed`, `freestanding`, `has_fpu`, `has_pmu`). Every OS/ISA branch is parsed and type-checked on every host build (zero `#ifdef`/`#[cfg]` bit-rot); compile-time $`\mathbf{S}_0`$ folding via `GuardSelect` + interprocedural IR tree-shaking **erases 100% of unselected OS/ISA branches, string literals, and platform adapters to `0 B` per binary**, dropping unused runtime subsystems (`pthreads`, work-stealing, `BigInt`, DBSP, PMU) cleanly. Passing `--single-core`, `--no-threads`, `--freestanding`, or targeting `wasm32-wasi` automatically downgrades reference counting from atomic to non-atomic and keeps stripped standalone executables strictly `< 1 MB` without a separate `no_std` fork — and pure-Zed **`zedc_full` native ELF64 `build`** emits standalone `x86_64-linux` executables down to **`568 B`** (`0` `PT_INTERP`, `0` `DT_NEEDED`, direct Linux syscalls when $`\mathbf{S}_0`$ PE folds `main` to constant output).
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

## 2. Implicit Memory Management, Zero-RAM Streaming, & Powerful Behavioral Semantics
Because Zed programs express *what* values depend on rather than *where* bytes live in memory, the compiler owns physical representation, allocation, reuse, concurrency, and incremental recomputation automatically:

### 2.1 Zero-RAM Producer-Consumer Fusion & Consumer Hoisting
Modern RAM access is orders of magnitude slower than CPU registers. In Zed, all memory management is implicit — there is no `malloc`/`free`, no garbage-collector pause, no lifetime/borrow-checker sigil clutter, and no manual iterator/stream plumbing (`IntoIterator`, `.collect()`). Whenever a producer builds a collection and passes it to a consumer (whether inside one function, across recursive functions, across DBSP streams, or across separate collection-producing/consuming functions), the optimizer **fuses the pipeline or hoists the consumer directly inside the producer** so each element is consumed in a register the moment it is produced, without storing the intermediate collection in RAM:

- **Vertical & horizontal Weld loop/builder fusion:** Multi-stage `.where`/`.map`/`flatMap`/`group`/`><` (`fold`) and counted `Theta` chains collapse into a single loop with zero intermediate arrays; multiple consumers reading one producer (`(sum(xs), max(xs), count(xs))`) undergo **horizontal fusion** into a single memory pass with all accumulators live in registers.
- **Cross-function deforestation & 2-input zipped producer hoisting:** Recursive list/tree producers feeding fold consumers (`RecDeforest`), chained Value-Hole TRMC stages (`TrmcStageFuse`), DBSP push-pull stream chains (`FusedPushPull`), and inter-procedural collection producer $\to$ consumer calls (`consume(produce(xs))`, `.where`/`.map`/`>< (+)` pipelines, `f3(f2(f1(xs)))`, and **2-input zipped producers** `consume(zip_produce(xs, ys))`) hoist and fuse across function boundaries when the intermediate collection does not escape — streaming elements directly in CPU registers with **`0 B` intermediate heap allocation** (and rolling back atomically if a candidate cannot fuse, guaranteeing zero code bloat).
- **Perceus exact reference counting with `RC == 1` in-place mutation & residual-shell reuse:** Whenever a value *must* be materialized, Zed uses deterministic, pause-free Perceus RC. Any array `.push`/`.set`, record `with { ... }`, map insert, or recursive tree rebuild whose reference count is `1` mutates **in place at C speed** (reusing matching dead shells via verified `reuse_tokens` and `Tuple2Slab` recycling), while static `SharePlan` analysis eliminates atomic RMW instructions on thread-local values.

### 2.2 Value-Identity Semantics, Zero Defensive Copies, & Layout-Abstract Remapping
- **Deep value equality & $O(1)$ structural sharing:** `==` always compares mathematical value (never pointer identity, ignoring collection traversal `order` and `#hint` facets such as `layout` and `names`). Passing a multi-gigabyte array, map, or document snapshot to another function or parallel task shares structure in $O(1)$ with copy-on-write safety and zero defensive copies.
- **Scatter–gather unification:** Scattering into buckets (`words.group(w -> w.len).count`) and gathering per key (`for n in 0..=maxLen { words.where(w -> w.len == n).count }`) lower to the **same kernel normal form**, letting the planner choose the fastest execution strategy automatically.
- **Zero-copy dimension remapping:** Transposing a matrix or switching NHWC $\leftrightarrow$ NCHW (`a as (r -> c -> x) into (c -> r -> x)`) updates its `layout(...)` `#hint` descriptor with **zero data copy**; AoS $`\leftrightarrow`$ SoA, cache blocking, and bank-conflict-free GF(2) XOR swizzles happen invisibly underneath invariant logical keypaths.

### 2.3 Deterministic Concurrency, Speculative Cancellation, Time Travel, & Reactive Incrementality
- **Zero data races & bit-identical `1-core == N-core` determinism:** Acyclic DDG semantics make data races impossible. Independent branches and parallel reductions (`><`) yield bit-identical outputs at any core count — including canonical balanced-tree compensated floating-point sums.
- **Speculative parallel booleans (`&&&` / `|||`), cost-gated parallel quantifiers, & automatic cancellation:** `p(x) &&& q(x)` evaluates `p(x)` and `q(x)` concurrently and **immediately cancels the losing sibling** the moment either returns `false`. Collection predicates and searches (`.any`, `.all`, `.none`, `.find`) use cost-gated parallel temporal short-circuiting: when work exceeds the calibrated quantum, chunks speculate across cores and cancel all higher-index tasks the instant an earlier witness decides the result (matching exact left-to-right sequential order), just like `(for i in n.. { i }).where(isPrime).first`.
- **Idiomatic `.where`, `.whereMap`, and `for ... where match` comprehensions:** Canonical collection filtering uses `.where(pred)` (enforced statically via `W_DEPRECATED_FILTER`), `.whereMap(f)` combines filtering and projection by skipping `#none` arms in one zero-overhead pass, and `for x in xs where match { #ok(n) -> n }` fuses pattern matching with collection filtering while warning statically (`W_WHERE_MATCH_EMPTY`) when no arm can match.
- **Non-empty chunks & explicit single-`else` failure bubbling:** `.chunkBy(...)` guarantees statically non-empty chunks (eliminating empty-group / flush-last-group bugs at compile time), while loose failure atoms bubble through `?.` and arithmetic until handled explicitly in a single `else` clause — disjoint domain-atom rewrites (`else #notFound -> #userNotFound`) require zero annotation, whereas intentional in-domain defaults require explicit `@sentinel` (`x = xs[i] else #outOfBounds -> @sentinel -1` and double-ended forms; zero `null`, zero uncaught exceptions, zero silent `-1` sentinels, and no chained `else ... else ...`).
- **Zero-cost-when-unread time travel (`::frames`) & deterministic port replay:** Every generation loop exposes its full state history as an ordinary indexed array `run::frames[t].field` — retained **only when demanded** (`0 B` overhead when unread!). External port logs enable bit-exact deterministic replay, time-travel debugging, and live hot-swap evolution (`Continue` / `Replay`).
- **Spreadsheet-style incrementality (`@memoized` / DBSP) with early cutoff:** Annotating a derived query `@memoized` compiles it into an incremental DBSP Z-set dataflow graph. Editing a single input row propagates only the $O(|\Delta|)$ dirty cone and cuts off early whenever an intermediate aggregate value is unchanged.

<pre><code><i>// 1. Cross-function producer -&gt; consumer: `.where`/`.map` pipelines and 2-input zipped</i>
<i>//    producers fuse into `&gt;&lt; (+)` consumers in CPU registers (0 B intermediate heap RAM).</i>
active_scores(xs: [<b>int</b>], cutoff: <b>int</b>) -&gt; [<b>int</b>] =
  xs.where(x -&gt; x &gt;= cutoff).map(x -&gt; x * 2).orderedValues;

zip_products(xs: [<b>int</b>], ys: [<b>int</b>]) -&gt; [<b>int</b>] =
  <b>for</b> i <b>in</b> 0..&lt;min(xs.len, ys.len) {
    xi = xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; 0;
    yi = ys[i] <b>else</b> <b>#outOfBounds</b> -&gt; 0;
    xi * yi
  };

sum_all(ys: [<b>int</b>]) -&gt; <b>int</b> = ys &gt;&lt; (+) <b>else</b> <b>#empty</b> -&gt; 0;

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

## 3. Automatic Vectorization & Parallelization of Recurrences, DP, and General Loops
Because Zed's dataflow graph exposes exact value dependencies with zero hidden aliasing, the compiler recognizes and lowers **both array-builder recurrences and naive recursive functions** — as well as general nested loops — into asymptotically optimal, vectorized, and parallelized code with **bit-identical `1-core == N-core` determinism**.

### 3.1 Naive Recursion Automatically Lowered to DP & Wavefronts
Pure top-level recursive functions whose self-calls shift $d \ge 1$ integer indices by constant affine offsets (while forwarding invariant parameters such as strings or tables unchanged) are automatically analyzed and rewritten fail-closed into loops, preserving exact semantics on every input (including negative coordinates and arbitrary-precision `BigInt`):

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
Beyond explicit recurrences, `zed-opt` automatically transforms general loops, folds, and fixpoints:

- **Nested-loop invariant reduction hoisting & unit-stride modulo strength reduction:** In nested loops like `for i in 0..<N { for j in 0..<N { a[i] += j mod u }; a[i] += r }`, `nested_licm` proves the inner exact-integer sum independent of `i` (guarding against 0-trip `#divByZero` traps and refusing unannotated floats) and hoists it out of the outer loop — reducing $O(N^2)$ to $O(N)$. Even when the inner loop *depends* on `i` (e.g., `(i + j) mod u`), `iv_mod_sr` replaces `j mod u` with a single pre-header remainder plus a branchless wraparound counter (`next_r = rem + 1; rem' = if next_r == u { 0 } else { next_r }`), eliminating every hardware `idiv` inside the hot loop and unlocking native SIMD vectorization (`I64X2`/`I32X4`) and multicore outer-loop chunking.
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
    ca = a[i - 1] <b>else</b> <b>#outOfBounds</b> -&gt; -1;
    cb = b[j - 1] <b>else</b> <b>#outOfBounds</b> -&gt; -2;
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
  f[n] <b>else</b> <b>#notFound</b> -&gt; 0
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
  a[r] <b>else</b> <b>#outOfBounds</b> -&gt; 0
}</code></pre>

## 4. Polynomial $O(n \log n)$ Static Verification, Certifiable Facts, and the 9-Rung Ladder
Every core domain and constraint solver in `zed-domains` runs in **provably polynomial time (targeting $`O(n \log n)`$)** with **zero wall-clock timeouts, zero heuristic iteration caps, and zero online NP-complete SMT**. Acceptance, rejection, and `DomainRefusal` (with concrete counterexamples and repair menus) are strictly invariant to declaration order, variable naming, and CPU speed.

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

### 4.2 Spec-Fixed 9-Rung Verification Ladder, `zed-verify`, and Lean 4 Audit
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

**Sealed Trusted Computing Base (`zed-verify` + Lean 4):** `zed-verify` sits isolated at Layer 3 with **zero dependency** on `zed-domains`, `zed-check`, `zed-opt`, `zed-stage`, or `zed-codegen`. It independently replays 3-opcode Farkas / Gomory–Chvátal `LinearCert`s (`Premise`, `NegatedGoal`, `Combine`), exact-integer `BilinearCert`s, `FPTaylor` error-bound proofs, 10-constructor `Proof`s, and ZIR BLAKE3 hash chains in $O(|\text{cert}|)$ time. Its core replay rules, UMP/Waves 5–14+ optimization laws (including **Rideau–Leroy `regalloc_verify`**, **boundary-only NaN canonicalization** `F64NanCanonSinkSound`, **PLDI-2025 Labeled Union-Find (`x = y + c`)**, **post-link `@stack` SCC certification**, `OutcomeDisjointRestitution`, `SentinelRestitutionSound`, `StrByteCharTotalitySound`, `SmallBytesRegPack`, `BiMapInvolutionSubtype`, `NestedRecordThetaSroa`, `MutMethodForm23Bisim`, `CodecGrammarZeroAlloc`, `SelfhostFixpointWheeler`, `InnerLicmAffineIvSr`, `CryptosafeHoistSwarAscii`, `StrSplitJoinStreaming`, `Unroll4TailPerceusRc`, `StaticStrEqRodata`, `BytesConcatPerceusGrowth`, and `Ump8CarrierCodecFuse`), and `MOp` machine-code verifier are formally machine-checked in Lean 4 (`verify/lean/ZedVerify.lean`, **`2,241` verified kernel theorems**, **`2,241/2,241` `#guard_msgs in #print axioms` guards**, **`0` `sorry`**, **`0` custom axioms**, `lean --trust=0 -DwarningAsError=true`, `v4.36.0`; see [Verification](Verification)). Pure-Zed anti-cheating **`kernel_gate`** (`zedc kernel-gate --self-test`, 28 forbidden bypass patterns + 14 tamper self-tests + `verify/lean/baseline.lock` SHA-256 locks), cache-bypassing transitive trust auditor **`proof_audit`** (`zedc proof --audit <SYMBOL> --no-cache`, 6-fault mutation suite `>= 98.0%`), post-link `@stack` SCC certification (`stack_and_frames`), and binary FFI `.init_array` static-constructor bans (`ffi_ctor_and_sig`) seal the end-to-end trust boundary.

**Three Monotonic Build Tiers (`zedc build`, `--strict`, `--total`) & TLA+ State-Machine Checking:**
- `--strict` rejects unproven `#bug` sites, `@assume` waivers, non-isolated foreign libraries, and unbounded memory values; `--total` additionally requires termination proofs on every loop/recursion.
- Generation loops directly model TLA+ state machines (`initial` = `Init`, primed `x'` = `Next`, `::frames` = behavior trace, `@invariant(p)` = $\square P$, monotone `fix` = explicit-state model checking with first-class replayable counterexample traces).
- `@cost(#required);` mandates checked `@cost(O(...))` bounds on every function in a unit (used across every file of the self-hosted compiler), requiring an explicit `reason:` whenever complexity exceeds $O(n \log n)$.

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
    v = xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; 0;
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
- **First-class bijective maps (`K <-> V`, `K <->? V`, `m.inv`):** Declares invertible mappings (ideal for wire/enum code tables) enforcing bijectivity at compile time on static displays (`CheckedExhaustive`) and dynamically on `<->?` fallible construction. Both key and value indices are co-indexed and updated synchronously on every mutation; `m.inv` returns the cached/co-indexed inverse in $O(1)$ without rebuilding, and creating a bijective map whose `.inv` is never used emits a compiler warning (`W_BIMAP_INV_UNUSED`) suggesting a standard `->` map instead.

### 5.3 Bidirectional Inference, `DotAssign` Blocks, Single-Origin `acc'`, and Syntax Highlights
- **Exact literal singletons & path-sensitive narrowing:** Literals infer singleton domains (`x = 42` $\to$ `int[42..=42]`), collapsing at explicit ascriptions and widening at loop heads and unannotated module exports. `if`, `match`, `is`, `else #atom ->`, `&&`, `||`, and compound guards narrow both types and relational intervals automatically. Typed holes (`?`) print expected types and matching in-scope bindings (`zedc query --holes --json`).
- **Default-local `DotAssign` blocks (Four Block Forms):** Inside `{ ... }`, bare `x = e;` is always block-local; leading `.x = e;` exposes a structural record field (Form 2 `{ .a = 1; .b = 2; }` $\to$ `{ a: int, b: int }`, Form 3 bare tail expression returns a value). `local` is used only on unit-private top-level declarations and private struct fields.
- **Single-origin loop generations (`acc` vs. `acc'`):** Inside a loop body, `acc` *always* means the value entering the current iteration, and `acc'` *always* means the updated value for the next iteration (DAG-scheduled after `acc' = ...` computes). Ending a Form 3 loop with `acc'` returns the final updated value (while ending with `acc` returns the penultimate value); Form 2 loops may also dot-expose `.acc'` and read `loop { ... }.acc'` on exit.
- **Uniform syntax, explicit `@sentinel` discipline, disjoint domain-atom rewrites, & statically total `byte_at`/`char_at`:** Zero implicit numeric conversions, zero null, zero exceptions. Fallible expressions handle errors in **one single `else` clause** — comma-separated or braced (`else { #a -> x, #b -> y }`, `else (#a | #b) -> x`), where `_ -> ...` matches remaining failure atoms without re-catching atoms from earlier arms; bare `else val` (`E_SYN_BARE_ELSE`) and chained `else ... else ...` (`E_SYNTAX_CHAINED_ELSE`) are rejected at parse. Rewriting to a **disjoint domain atom** (`user = users[uid] else #notFound -> #userNotFound`) compiles with zero warnings, while returning an **in-domain default** requires explicit **`@sentinel`** (`x = xs[i] else #outOfBounds -> @sentinel -1`, parenthesized `@sentinel (a + b)`, or **double-ended conditional forms** `else #outOfBounds -> if i < 0 then @sentinel -1 else @sentinel MAX` / `@sentinel if i < 0 then -1 else MAX`; unannotated swallowers emit `W_SILENT_SENTINEL`, redundant annotations emit `W_REDUNDANT_SENTINEL`, and misplaced annotations fail closed with `E_MISPLACED_SENTINEL`). Bounded `s.byte_at(i)` (under `i >= 0 && i < s.byte_len`) and `s.char_at(i)` on bounded constant string literals narrow to **statically total** lookups with zero runtime check. Also features **`with prop: val` pipe syntax** for single-stream `|` shell pipelines (`with stderr: #drop | #merge | m.stderr | fs["e.log"] | => errVar`, `with bytes: true`, `with exit: #capture`), UFCS (`x.f(a)`), canonical punning (`x:`), named & default parameters, partial currying via `...`, infix calls via `~name~`, and parenthesized operator patterns `(0..=9)` / `(-1 | 10)`.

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

## 6. Facets, Algebraic Theories (Traits), Information-Flow Taints, `mustConsume`, and `@cryptosafe`
### 6.1 One Unified `Facet(E, V)` Algebra (`@` and `with`)
Physical units, information-flow taints, numerical precision, collection ordering, tensor layouts, algebraic laws, cost bounds, and linear resource tracking are all instances of **one compile-time `Facet(E, V)` / `Lattice(E)` mechanism** (`25` prelude facets + `35` `LANG_FACTS` language-defined facts plus `@intrinsic`, and user-defined total facets). `@name(args)` (prefix) and `with name(args)` (postfix) are two spellings of the exact same attachment; `x::name` reads metadata facts without invoking functions, while `x.name` accesses fields or calls functions (UFCS).

- **Three power-bounded kinds:** `#semantic` (participates in typing and — except `order` — equality: `units`, `taint`, `inexact`, `precision`, `order`, `mustConsume`), `#evidence` (carries a `holds: (E, V) -> bool` concretization whose soundness laws must reach proof grade: `associative`, `commutative`, `idempotent`, `injective`, custom user `parity`), and `#hint` (never alters semantics or equality: `layout`, `names`, `cost`, `@target`).
- **Dead-branch exclusion & strict removal (`without`):** No facet, taint, precision downgrade, or capability requirement from a `GuardSelect`-pruned dead branch ever leaks out. Only `units`, `names`, and `order` allow explicit `without name(args)` (requiring the exact current fact to match); `taint`, `inexact`, `precision`, and `mustConsume` can never be silently stripped.

### 6.2 Algebraic Theories (Traits Without Global Coherence Hazards)
Zed has no global type-class instance table or orphan-rule diamond problems:
- A **theory** is a structural `interface` carrying `law` members (e.g., `Semigroup(T)`, `Monoid(T)`, `CommRing(T)`, `Field(T)`, `OrderedMap(K, V)`) and optional `@erased` specification predicates.
- **Models are ordinary values** passed explicitly as arguments; law obligations discharge at proof grade when ascribed. Inside a function holding a theory parameter over `T`, `+`/`*`/`/`/`0`/`1` elaborate automatically to the theory's operations (rejecting `/` unless `mul` is commutative, and rejecting `Field` models over `f64` or junk totalizations like `inv(0) = 0`).
- **Interface-pinned proof caching:** Caller proofs in `zed.proof` key against the **interface/theory content address**, never the concrete provider implementation — swapping `LinearMap` $\leftrightarrow$ `PamMap` reuses every caller's proofs instantaneously.

### 6.3 Information-Flow Taint, Capabilities, and Linear `mustConsume`
- **Total RVSDG taint noninterference (`#clean < #untrusted`, plus custom `#pii`, `#secret`):** Because control flow is data-flow selection in RVSDG, implicit flows require no program-counter hack. Every operation joins taints from all operands, `if`/`match` selectors, lookup keys, collection **domain taints** (`where`/`group`/`::len`/`::card`), and failure atoms. Security-sensitive sinks (SQL text, templates, regexes, `spawn` paths — which never invoke a shell) require `Utf8String with taint(#clean)`. Only auditable `@sanitizer` functions may lower taint; taint erases to `0 B` at runtime.
- **Structural capabilities & zero ambient authority:** Ports (`MainArgs`, `Files`, `Net`, `Clock`, `Process`) cannot be reached by bare global names; every live (post-PE-pruned) call graph is checked statically against importer `grants` in `zed.manifest`.
- **Linear `mustConsume` without borrow-checker sigils:** Attaching `with mustConsume(by: [commit, rollback], else: "commit or rollback tx")` enforces statically that every value is consumed exactly once by an explicit consumer transition (supporting fallible transitions and `onAbort` cleanup) without introducing lifetime annotations or mutable borrow syntax.

### 6.4 `@cryptosafe(#secret)`: End-to-End Constant-Time Execution & Return Wiping
`@cryptosafe(#secret)` verifies context-sensitively across all transitive callees that branches, memory addresses/allocation sizes, non-DIT instruction operands, and traps/port calls are **100% independent of secrets**:

- **Three automatic branch-free rewrites:** (1) `ctselect` side-by-side selection on secret `if`/`match` (with branch-free failure-flag propagation), (2) full-scan comparisons/lookups/booleans (no early exit or hash shortcuts), and (3) public-bound padded loops for secret `break;`/`until` stops.
- **Rejected leakage vectors:** Secret-indexed array/map lookups, secret-sized allocations, variable-width UTF-8/UTF-16 secret strings, non-constant `div`/`mod`, floats, `rat`, and `int` outside 128 bits are rejected statically with exact constant-time repairs (explicit scan or `ctDivRem`; fixed-layout binary grammars over full-width integers are permitted).
- **Backend preservation, DIT hardware, & return wiping:** Secret bits persist through every ZIR pass (re-verified after each pass), lowering to GPR `cmov`/`csel` (`select_spectre_guard`), `i8x16` `bitselect`, and constant-time Barrett/GM division. A post-emit machine-code verifier audits the final instructions, AArch64 enables `PSTATE.DIT` (x86-64 probes Intel `DOIT`), and every secret register, stack slot, and heap buffer is automatically wiped on return.

### 6.5 Low-Overhead Nanosecond Monotonic Timer & Immutable Value-Threaded `Random`
- **Nanosecond Monotonic Timer & Wall Clock (`Clock` port):** Alongside wall-clock timestamps, Zed provides a low-overhead nanosecond monotonic timer specialized at `S0` per target OS (`0 B` unselected OS adapters): **Linux vDSO `CLOCK_MONOTONIC`**, **macOS `CLOCK_UPTIME_RAW`**, **Windows 128-bit QPC**, and **WASI `clock_time_get`** — monotonic across NTP adjustments and ideal for high-frequency latency measurement and `EINTR`-safe absolute deadlines.
- **Immutable Value-Threaded `Random` (`Random.from_seed` & `Random.system`):** Because Zed forbids shared mutable global state, random number generation is modeled as an immutable value-threaded `Random` object returning `(next_rng, sample)`:
  - **`Random.from_seed(seed)`:** Deterministic **Xoshiro256++** PRNG supporting **`split()`** to derive independent, reproducible child generators across parallel tasks, Monte Carlo simulations, and fuzzing harnesses (`PortCaps = []`, bit-identical across cores).
  - **`Random.system`:** **ChaCha20 CSPRNG** seeded from OS entropy with continuous **NIST SP 800-90B Repetition Count** and **Adaptive Proportion** entropy health monitoring, failing closed with typed **`#insufficientEntropy`**, **`#entropyHealthFailed`**, and **`#nonCryptoRng`** errors (preventing deterministic `Random.from_seed` instances from silently reaching cryptographic key or nonce sinks).

<pre><code><i>// Structural algebraic theory (interface + law) with explicit model value</i>
<i>// (zero global coherence search)</i>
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
  <i>// lowered automatically to constant-time full scan + register/stack wipe</i>
  expected == actual;</code></pre>

## 7. Exact Numerics, 15 GPU/CPU Float Formats, Physical Units, and Symbolic/AD Calculus
### 7.1 Exact vs. Strict IEEE 754, Precision Lattice, `@approx`, `Fixed`, and `Quant`
- **Unbounded `int` (with exact kept powers $`s \cdot \prod q_i^{e_i}`$) & exact `rat`:** Machine widths (`i8`–`i128`, `u8`–`u128`) are ordinary domain aliases (`u8 = int[0..=255]`). Exact kept-power arithmetic computes products, quotients, and huge powers (`2^10000`) in linear time over coprime bases with decidable exact ordering and single-rounded float conversion. Euclidean `div`/`mod` guarantees $`0 \le x \bmod m \lt m`$ with static $m \ge 1$ enforcement.
- **Strict IEEE 754-2019 default with boundary-only NaN canonicalization & `<= 0.5 ULP` `elem_cr` (zero `-ffast-math`):** Bit-identical across `#cpu`, `#wasm`, `#gpu`, and `#mcu` including subnormals, certified `<= 0.5 ULP` correctly-rounded elementary math with exact Payne–Hanek range reduction (`elem_cr`), and **boundary-only NaN canonicalization** (keeping inner arithmetic loops branch-free while canonicalizing bit-identically to `0x7ff8_0000_0000_0000` at all 11 observation/boxing boundaries, proved in Lean 4 `F64NanCanonSinkSound`, with `--debug-nan-origin` origin tracing). `int(x)` on a float/rat is a *domain proof* requiring proven integrality; explicit rounding defaults to IEEE ties-to-even (`round`, `floor`, `ceil`, `trunc`, `awayFromZero`, `ties: #away`), decimal-place rounding `places: k` works on `int`/`rat` and rejects binary floats, and `allocate(total, weights, places: k)` performs exact largest-remainder conservation.
- **Precision-contamination lattice (`#exact < #ieee < #approx < #quantized`):** Tracks rounding provenance (recognizing exact integer/power-of-2/Sterbenz operations), warns on `==` or map keys over `inexact()` floats, and lets APIs require `with inexact(false)` or `with precision(#ieee)`.
- **Lexical `@approx` + `FPTaylor` verification:** `@approx(relErr: e)` / `@approx(absErr: e)` unlocks hardware `RSQRTPS`/`rcp.approx` + Newton steps, range-reduced Remez minimax polynomials, 256-entry SIMD activation LUTs, CORDIC, or auto-integerization (`prefer: #fixed` $\to$ `Fixed(intBits:, fracBits:)`). Every compound budget is statically proved inside `zed-verify` using first-order symbolic Taylor sensitivity bounds (`FPTaylor`), refusing with a concrete worst-case witness if exceeded.
- **Complete 15-format GPU/CPU float & sub-byte integer spectrum:**
  - **15 float formats:** `f128`, `f64`, `f32`, `tf32`, `f16`, `bf16`, `f8e5m2`, `f8e5m2fnuz`, `f8e4m3`, `f8e4m3fn`, `f8e4m3fnuz`, `f6e3m2`, `f6e2m3`, `f4e2m1`, plus `e8m0` OCP MX v1.0 shared block scales.
  - **Fixed/sub-byte integers & ternary:** `i1..=i128`, `u1..=u128`, balanced ternary `t1_58`, and explicit `Quant(elem:, scale:)` block/channel descriptors — all backed by deterministic CPU and GPU emulation fallbacks whenever native ISA instructions are absent, plus strict DAZ/FTZ subnormal guards and hardware-verified **Ozaki II** `fp64` emulation (up to 83× on NVIDIA Blackwell `sm_103`, automatically blocking reduced-accumulator Hopper `wgmma` FP8 units).
- **Four Hurwitz normed division algebras & N-D tensors:** `T` ($`\mathbb{R}`$), `complex(T)` ($`\mathbb{C}`$), `quat(T)` ($`\mathbb{H}`$), `oct(T)` ($`\mathbb{O}`$) with exact carrier laws (forbidding `/` on `quat`/`oct`; `cross` strictly in 3D and 7D), generalized $k$-level tensors `[T; d1, ..., dk]`, per-axis level units, and hierarchical `layout(...)` + GF(2) `swizzle(...)` `#hint` combinators (`coalesce`, `compose`, `zippedDivide`, `tile`, `distribute`, `isAffine`).

### 7.2 Physical Units (Zero Runtime Cost)
Physical units form a finite-dimensional vector space over $\mathbb{Q}$ (`units("kg m/s^2")`, rational powers `m^(3/2)`, 948 collision-free SI/IEC/information spellings with full Unicode & ASCII parity, completely erased at $`\mathbf{S}_0`$):

- **Quantity kinds:** Distinguish dimensionally identical concepts (`N m #torque` vs `J`, `Gy` absorbed dose vs `Sv` dose equivalent, `Bq` vs `Hz`).
- **Affine point units:** `°C` (offset $`273.15\text{ K}`$) obeys exact affine algebra — `°C - °C` yields `K`, `°C + K` yields `°C`, while `°C + °C`, `2 * °C`, and `°C > K` are compile errors.
- **Exact cross-unit comparisons & logarithmic units:** `7 with units("bit") < 1 with units("B")` compares exact scaled values without lossy rounding (using error-free FMA transforms on floats). `log(x)`/`log2(x)`/`log10(x)` carry invariant logarithmic units (`log(m) + log(s) -> log(m s)`, `exp(log(m)) -> m`).
- **$O(d \log d)$ shortest-form printing:** Diagnostics print canonical base form paired with the shortest single-alias form (`kg m^2/s^2 (J)`, `8388608 B (8 MiB)`).

### 7.3 First-Class Symbolic Algebra & Automatic Differentiation over `::zir`
Any pure lambda's hash-consed IR (`((x: f64) -> ...)::zir`) is directly transformable by proof-checked symbolic and AD operators, with **functorial dimensional-unit propagation** across every derivative, gradient, integral, JVP, VJP, and HVP:

- **Symbolic CAS:** `derivative` / `diff`, `simplify` (respecting binder domains as assumptions; floats require explicit `laws: #reals`), `expand`, `collect`, self-certified `integral` (with Risch `#notElementary` / `#notInCarrier` diagnostics), and Boolean/bit-word `nnf`, `anf`, `dnf`, `cnf`, `minimize` (Espresso), `sat`, `valid`, `equivalent`, `modelCount`.
- **Automatic differentiation (`grad`, `jvp`, `vjp`, `hvp`):** `jvp` (forward mode), `vjp` and `grad` / `gradient` (reverse mode via `jvp` $\to$ PE unzip $\to$ linear transpose, using linear tape or **Revolve binomial checkpointing**), and $O(\text{work}(f))$ forward-over-reverse `hvp`. At non-differentiable kinks/ties (`abs`, `min`, `max`), derivatives fail cleanly with `#notDifferentiable(at: site)`.

<pre><code><i>// 15-float (`f4e2m1`..`f128`, `bf16`, `e8m0`) &amp; sub-byte integer (`i4`, `t1_58`) carriers</i>
<i>// with deterministic CPU and GPU emulation fallbacks when native ISA ops are absent</i>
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

**Strict Soundness Split:** Only proof-grade evidence (`Axiom`, `CheckedExhaustive`, `Proved(cert)`) licenses typing conclusions (such as collision elimination) and dynamic scheduling freedoms; property tests (`Bounded`/`Obligated`) never license optimizations, and `@assume` is rejected under `--strict`.

## 9. Performance Architecture & Mechanisms (The 5-Layer Speed Engine)
Zed is engineered from first principles to match or beat `-O3` C on single-core workloads while scaling cleanly across multicore CPUs and GPUs — without manual memory management, unsafe pointers, or `-ffast-math`. Every performance mechanism sits in one of five cooperating layers, and every algebraic or fusion rewrite emits a BLAKE3 `RewriteCertificate` verified independently by `zed-verify`:

| Layer | Core Principle | Implemented Mechanisms |
| --- | --- | --- |
| **1. Eliminate Work Before Runtime ($`\mathbf{S}_0`$ PE)** | The fastest instruction is the one never emitted | Full-language $`\mathbf{S}_0`$ constant folding; polyvariant `mix` specialization deduplicated by `CanonicalSpecHash`; Jones's `.rodata` LUTs; **`S0` cross-platform guard tree-shaking** (`target_os()` / `target_isa()` / `TargetSpec` erasing 100% of unselected OS/ISA branches, strings, and platform adapters to `0 B` per binary); pure-Zed `zedc_full` native ELF64 `build` down to **`568 B`** standalone `x86_64-linux` executables (`< 1 MB` general stripped ceiling); zero-cost `S0` erasure of units, taints, `@refines(by:)` + `lemma(p)` proofs, `names`, and `layout`; Futamura 1st-projection `struct ... grammar` codecs; single **global bounded-LRU build cache** (`$ZED_CACHE_DIR`, `zedc cache`) with `.zedi` interface-hash early cutoff. |
| **2. Eliminate RAM Traffic (Registers & Reuse)** | Keep data in registers and L1; never allocate what can stream | **Vertical & horizontal Weld fusion** (`Appender`/`Merger`/`DictMerger`/`VecMerger`); **cross-function recursive/TRMC deforestation** (`RecDeforest`, `TrmcStageFuse`) & **cross-function collection producer-consumer hoisting** (`cross_fn_fuse`: `.where`/`.map`/`>< (+)` pipelines and 2-input zipped producers in registers with `0 B` intermediate heap RAM); **DBSP push-pull stream fusion** (`FusedPushPull`) + arrangement CSE; **Perceus `RC == 1` in-place mutation** + residual-shell reuse + 24B `NichedPairNode` / 56B `Tuple2Slab`; static `SharePlan` non-atomic local RC; **14-byte inline SSO `Word`** (`SmallString`/`SmallBytes` `0..=14` B in 112-bit register lanes, `0` allocs); **SIMD tag-window `FlatMap` (`87.5%` load, zero tombstones) & radix-16 persistent `PMapBTree`**; spare-value atom packing (`u8`); unboxed register SSA (zero artificial allocas); multi-state `for`-loop register unpacking (`theta_unpack_state`); flat-record direct field loads; zero-copy `layout(...)` + GF(2) XOR-swizzled cache blocking; $O(\text{frontier})$ ring buffers for $d$-D DP. |
| **3. Eliminate Algorithmic & Loop Overhead** | Lower asymptotic complexity and strip hot-loop checks | **28-law algebraic catalog** + $O(V + E)$ linear canonicalizer + **flattened sorted $O(m \log m)$ AC-multiset e-graph** + Schwartz–Zippel $O(n)$ refutation; naive recursion $\to O(\log n)$ companion-matrix squaring / $O(n)$ scalar rings / $d$-D affine wavefronts; nested-loop invariant reduction hoisting ($`O(N^2) \to O(N)`$); zero-`idiv` unit-stride modulo wraparound (`iv_mod_sr`) & loop-invariant `FastDiv` multiply-shift hoisting; 3-region boundary-unswitched branchless tiling; single-branch unsigned bounds checks (`UInt(idx) < UInt(len)` — never disabled); `zed-domains` + **PLDI-2025 Labeled Union-Find (`x = y + c`)**-proved bounds/overflow/`#divByZero` check elision; 5-tier `IntervalSet` bitmask lowering; $O(1)$-stack tail-call & mutual-SCC contification (`contify_scc`); small helper/leaf inlining + projection folding; finite-closure defunctionalization; finger-tree rope concatenation/slicing rewrites; Blelloch FSM scans, Tarjan-SCC Bellman closure, Knuth–Dijkstra fixpoints, exact $O(n \log n)$ NTT+CRT convolution. |
| **4. Maximize Hardware Throughput (SIMD, Multicore, GPU)** | Saturate vector lanes, cores, and tensor engines deterministically | Intra-hyperplane $d$-D SIMD strips ($`\mathbf{v} \in \ker(\mathbf{n})`$); EVL predicated-tail vectorization; SLP & loop auto-vectorization; **Pettis–Hansen PGO layout** (hot/cold block & function placement); **Rideau–Leroy `regalloc_verify`**; `--cpu-tiers` multi-versioning & `@intrinsic` dispatch; **ML compiler-pushdown** (fused quantized GEMM, online Flash softmax, `vmap` batch lifting, `vpshufb`/`vpermb`/`vtbl`/`vpdpbusd`/`sdot` quantized kernels — keeping `llama`/`torch`/`jax` ports thin); exact Payne–Hanek `<= 0.5 ULP` elementary math + boundary-only IEEE-754 NaN canonicalization (branch-free inner loops); Z3-verified `MOp` ISA superoptimization peepholes; quantum-gated `HeartbeatScheduler` multicore work-stealing + speculative `&&&`/`\|\|\|` cancellation; GPU NESL/Futhark segmented flattening, recursion-free level-sorted tree folds, & hardware-verified Ozaki II `fp64` emulation (up to 83× on Blackwell); **Dual-Strategy Lowering** (`Speed` monomorphized vs. `Fast` layout-polymorphic sharing one unboxed concrete layout). |
| **5. Enforce Performance Permanently** | Catch every asymptotic or allocation regression mechanically | `@cost(#required);` static complexity contracts (`f::cost`, `f::depth`, `f::costWithMultipliers`); `@equivalent` crossover checks; `zed-benchkit` Core-0 hardware-PMU (`RetiredInstructions`) + `CountingAllocator` $1\times \to 8\times$ asymptotic scaling assertions (`ExpectZero` / `MustAllocate`) with mandatory negative controls; **`OptFallback` zero-silent-degradation ledger** (`zedc opt-audit`, 11 typed `FallbackLoss` classes + LSP inlays + CI fallback budgets); **Quartz multi-core critical-path tracer** (`zedc profile`, `zed/selfhost/rt/quartz_trace/`, $O(n \log n)$ sweep-line `dt / active_workers` + Hollingsworth critical-path DAG + Chrome Trace JSON); `--debug` location-preserving rewrite filter keeping DWARF 5 line/task/keypath debugging intact. |

**Verified Hardware-PMU Performance Highlights:** On pinned Core-0 hardware-PMU runs (strict IEEE-754, zero `-ffast-math`, zero manual memory management), pure-Zed AOT binaries achieve **`1.37x` fewer cycles** than `gcc -O3 -flto` on `spectral_norm`, **`1.13x` fewer cycles** than `gcc -O3 -flto` on `nbody`, beat Wolaz and Google Heap/Arena on `protobuf_3way` (`packed_varints` and `wide_selective_route`) at **`0.00 B/op` heap**, and deliver:

- **Multi-Level Nested-Record `Theta` SROA & Loop-Depth Hot Inlining:** **`118.59x`** Physika integrator speedup by recursively scalar-replacing nested loop-carried records into registers alongside loop-depth-weighted hot inlining.
- **Cold-Path Splitting & Inline 112-Bit Register `SmallStr`/`SmallBytes` Slicing:** **`12.33x`** speedup by moving cold error/allocation paths out-of-line and slicing `<= 14 B` strings/bytes directly in 112-bit register lanes with zero heap traffic.
- **Lemire `fastmod`, Bit-Vector Peepholes & Branchless CMOV Widening:** 2-instruction Lemire `fastmod` (**`-26.9%` instructions**), 26 Lean-proved `bv_peephole` rewrites, overflow-elided small-int fast paths (**`-33.7%`**), and branchless CMOV widening.
- **Algebraic-Union Tree Reuse Pool & `#owned` Promotion:** Reuses dead algebraic-union shells in place (**`0` extra heap bytes**) paired with dual-layer OWN/DEMAND Perceus borrow inference and `#owned` promotion.
- **Concurrency, LICM, SWAR Codecs & Unique-Owner Containers:** **`42.53x`** serial `ParBool` fast path + 64B cache-padded `HeartbeatDeque` + zero-copy tiled wavefront; **`6.39x` / `0 B` heap** extended multi-level `Theta` unpacking & inner-loop LICM; **`7.36x` less heap / `1.9x` faster** streaming `StrJoin`/`rope_split_inner`; **`20.9x`** DBSP empty-delta noop & safe SWAR + slicing-by-8 CRC32 codecs; unique-owner fast paths for `FlatMap`/`PMap`/`PVec`/`PAM`, `BiMap .inv` constant-folding, `18.06x` `O(N)` `ArrayPush` `flatMap` & `0 B` direct-array ops, `O(1)` `ScopeStack`, and `7.07x` multi-stage `stream_fuse` zero-alloc pipeline fusion.

**Core Minimization & Stdlib Pushdown:** Because `S0` PE and UMP Laws M1–M6 eliminate abstraction overhead completely, [`docs/CORE_MINIMIZATION_STDLIB_PUSHDOWN.md`](https://github.com/ZedPL/zedc/blob/main/docs/CORE_MINIMIZATION_STDLIB_PUSHDOWN.md) details pushing `~46,500+` LOC of non-axiomatic containers and codecs out of the compiler core into pure-Zed `zed/prelude/` and `ZedPL/libzed`, shrinking ZIR `PrimOp` from `129` to `~52` irreducible axiomatic operations (`-59.7%`) with zero performance or binary-size regression.

## 10. Supported Backends, ISAs, Hardware Accelerators, and 7 Compilation Targets
### 10.1 Four Compiler Backends & 6 Native Targets + `wasm32-wasip1`

| Backend | Architecture & Role |
| --- | --- |
| **Pure-Zed Self-Hosted (`zed/backend/`)** | 100% pure Zed **3-tier unified-ABI x86-64/ARM64 codegen (`#baseline`, `#quick`, `#o3`)** with block parameters, Wimmer–Franz $O(N \log N)$ linear-scan regalloc + coalescing, **Rideau–Leroy `regalloc_verify`** (`check_alloc` / `arm64_validate_alloc`) + certified `#baseline` fallback & `TierTelemetry`, **Pettis–Hansen PGO layout**, `MOp` post-emit verifier, **post-link `@stack` SCC certification** (`stack_and_frames`), binary FFI `.init_array` static-constructor ban (`ffi_ctor_and_sig`), pure-Zed **`zedc_full` native ELF64 `build` (down to `568 B` standalone `x86_64-linux` executables)**, and **built-in ELF64, Mach-O 64 (chained fixups + built-in SHA-256 ad-hoc `LC_CODE_SIGNATURE`), PE32+/COFF (`IAT`/SEH), and Wasm32 linkers** — any-to-any cross-compilation across all OS/ISA combinations with zero external SDKs, Xcode, or Visual Studio. |
| **Cranelift SSA (`zed-codegen`)** | Bootstrap native JIT (`zedc run`/`test`) & AOT ELF/object emission with `ld.lld`/`mold`/system linker + sealed symbol boundary (`< 1 MB` stripped binaries, zero compiler symbols). |
| **WAMI Direct Wasm (`zed-codegen/wasm`, `zed/backend/wasm_full`)** | Lowers structured RVSDG `Gamma`/`Theta` straight to structured Wasm `if`/`block`/`loop` with zero Relooper/Stackifier overhead (`wasm32-wasip1`, WasmGC, SIMD128). |
| **MLIR / LLVM Optimizing & GPU Path (`zed-codegen/{mlir,gpu}`, `zed/backend/{mlir_llvm,gpu_full}`)** | Lowers Mid/Low ZIR through `arith`/`scf`/`linalg`/`vector`/`gpu`/`llvm` dialects to CUDA PTX, validated Vulkan SPIR-V, and LLVM HPC vectorization + cross-language `.bc` inlining. |

**Out-of-the-Box Any-to-Any Cross-Compilation (Zero External Tools or Xcode):** Cross-compilation for different ISAs and different operating systems is built directly into `zedc` out of the box without any additional tools, cross-compilers, or platform SDKs — **any OS/ISA combination can build a binary for any other OS/ISA combination**. Notably, **neither Xcode nor Xcode Command Line Tools are needed to build macOS (`x86_64-macos` or `aarch64-macos`) binaries — whether compiling on macOS itself or cross-compiling from Linux or Windows** — because `zedc` ships its own pure-Zed Mach-O 64 linker (`macho64_link`) with chained fixups and built-in SHA-256 ad-hoc `LC_CODE_SIGNATURE` signing (`macho64_codesign`), alongside built-in pure-Zed ELF64, PE32+/COFF, and WebAssembly/WASI linkers (requiring no Visual Studio, Windows SDK, or external binutils either).

**9/9 Cross-OS × Cross-ISA CI Matrix, `S0` Guard Tree-Shaking & Windows Unix-Structured Paths:** Continuous Cross-OS × Cross-ISA syscall and intrinsics verification (`cross-os-isa-syscalls.yml`) passes **9/9 target cells** end-to-end (with `S0` folding of `target_os()`/`target_isa()`/`TargetSpec` guards erasing 100% of unselected OS/ISA branches, strings, and platform adapters to `0 B` per binary):
- **Linux (`x86_64`, `aarch64` native + QEMU `aarch64`, QEMU `riscv64` — 4 cells):** `openat2` confinement, `epoll`, **vDSO `CLOCK_MONOTONIC`** nanosecond timer, `perf_event_open`, ELF64 (`W^X`), SysV AMD64 / AAPCS64 / RV64GC.
- **macOS (`x86_64`, `aarch64` Apple Silicon — 2 cells):** `F_GETPATH`, `kqueue`, **`CLOCK_UPTIME_RAW`** nanosecond timer, `proc_pid_rusage`, Apple Silicon `x18` & `MAP_JIT`, Mach-O 64 + chained fixups + ad-hoc SHA-256 `LC_CODE_SIGNATURE`, Developer ID signing (`org.zedpl.zedc`, `org.zedpl.zedi`, `org.zedpl.zedsh`) & Apple notarization.
- **Windows (`x86_64`, `aarch64` — 2 cells):** `CreateFileW`, Winsock2, **128-bit QPC** nanosecond timer, Win64 shadow space & SEH `.pdata`/`.xdata`, ARM64 `x18` TEB, Authenticode signing, and **bidirectional Unix-structured path translation** (`zed/selfhost/rt/win_path.zed`): all Zed paths are strictly Unix-structured (`/` separators, never raw `\`), translating `/c/Users/alice/app.zed` ↔ `\\?\C:\Users\alice\app.zed`, UNC `//srv/sh/a.zed` ↔ `\\?\UNC\srv\sh\a.zed`, and relative `a/b` ↔ `a\b` transparently at the OS syscall boundary.
- **WASI Preview 1 (`wasm32-wasi` / `wasm32-wasip1` — 1 cell):** **`clock_time_get`** nanosecond timer, validated via `wasm-validate` and executed in `wasmtime`, backed by OS-specific pure-Zed capability/ABI packages in `zed/lib/arch/{linux,macos,windows,wasi,ffi_bridge}.zed`.

Under [`docs/TWO_AXIS_COMPILER_SPECIALIZATION.md`](https://github.com/ZedPL/zedc/blob/main/docs/TWO_AXIS_COMPILER_SPECIALIZATION.md), every `zedc` binary is specialized along $\text{CompilerBuild} = \text{HostSpec} \times \text{CompilerTargetProfile}$ via `S0` partial evaluation and tree-shaking — zero `#ifdef` and **`0 B`** emitted for excluded backends, linkers, or CLI subsystems.

### 10.2 Supported CPU ISAs, SIMD Tiers, & GPU Architectures
Zed supports `--cpu-tiers` multi-versioning and `@intrinsic("...")` / `@equivalent if target::has_intrinsic(...)` dispatch where pure-Zed bodies remain the normative executable specification:

- **x86-64:** Baseline, SSSE3/SSE4.2, AVX2 + FMA, BMI1/BMI2 (`ANDN`/`BLSI`/`BLSR`/`BZHI`/`RORX`/`PDEP`/`PEXT`/`MULX`), AVX-512 (with decoupled `AVX512VL` vs. 512-bit ZMM gating), VNNI (`VPDPBUSD`), `PSHUFB`/`VPERMB` quantized LUTs, AVX10.2 (`VMINMAXPS`, subnormal-guarded `BF16`), AMX, SHA, and Intel DOIT constant-time audit.
- **ARM64 / AArch64 (Linux, Apple Silicon, Windows ARM64):** NEON, `SDOT`/`SMMLA`/`BFMMLA`, `TBL`/`LUTI2`/`LUTI4` quantized LUTs, SVE, SME2, and hardware `PSTATE.DIT` activation.
- **RISC-V:** RV64GC + RVV (EVL predicated tails) in Cranelift/spec; RV32IMAC in planned `#mcu`.
- **WebAssembly:** Wasm32 / Wasm64, WASI Preview 1/2 capability ports, WasmGC, and SIMD128 (`i8x16.swizzle` / `i32x4.dot` for `i4`/`t1_58` LUTs).
- **GPUs & Accelerators:** CUDA PTX (NVIDIA Hopper `sm_90`, Blackwell `sm_100`/`103`/`120`), Vulkan & WebGPU SPIR-V, AMD ROCm/AMDGPU (CDNA3/CDNA4/RDNA4), and Apple Metal — featuring NESL/Futhark multi-versioned segmented flattening, recursion-free level-sorted device tree folds, target-ABI `DeviceTypeEncoder`, vendor-abstracted asynchronous `PipelineBackend` (`mbarrier` / atomic rings / threadgroup barriers), and **DLPack v1.0** zero-copy tensor interop.

### 10.3 The Seven Surface Compilation Targets & Fail-Closed Contract
Every backend declares an **exhaustive, wildcard-free 12-variant `TargetProfile` / `TargetHooks` manifest**; unsupported features or targets never silently fall back to `#cpu` and instead emit structured `TargetBlocker` diagnostics:

| Target | Status | Highlights |
| --- | --- | --- |
| **`#cpu` (`cpu`)** | Active | Multicore `x86_64` / `aarch64` / `riscv64`, Linux/macOS/Windows, SIMD + Heartbeat work-stealing, `< 1 MB` stripped binaries |
| **`#wasm` (`wasm`)** | Active | Direct structured WAMI lowering, WASI capability ports, standalone browser playground bundles, SIMD128 |
| **`#gpu` (`gpu`)** | Active | CUDA PTX + validated Vulkan SPIR-V, segmented flattening, Ozaki II `fp64` emulation, DLPack v1.0 |
| **`#c_library` (`c-library`)** | Active | Symmetric `--c-library` export with C11/C++11 `_Static_assert` headers, sealed local-symbol object boundary, optional Landlock/seccomp isolated `@foreign` child workers |
| **`#cluster`** | Planned (fail-closed) | Naiad/DBSP partitioned workers, CALM barrier placement, 2-phase content-addressed BLAKE3 ZIR shipping, Auto-RPC schema handshakes |
| **`#mcu`** | Pure-Zed packages (`zed/backend/mcu*`); CLI target fail-closed | ARM Cortex-M Thumb (`mcu_cortex_m`), RISC-V `RV32IMAC` (`mcu_rv32`), and AVR8 (`mcu_avr8`): `--total` + `@preallocated` + `@stack(bytes:)`, FPU-less `Fixed(m, n)` auto-integerization, shift-add CORDIC, static BSS/stack call-graph layout |
| **`#hdl`** | Pure-Zed packages (`zed/backend/hdl*`); CLI target fail-closed | SystemVerilog & FIRRTL RTL emission (`hdl`, `hdl_full`): `--total` + static-shape subset, backward bit-width propagation, Bluespec guarded atomic rules, SDF FIFOs, systolic stencils, and cycle-accurate RTL simulation |

## 11. Three Binaries (`zedc`, `zedi`, `zedsh`) & 16 Cross-Platform Installation Channels

Every official **`zedpl`** release ships **multi-call `zedc` / `zedi` / `zedsh` binaries** (shared pure-Zed core dispatching by binary name with unified semantics and minimal footprint) — signed and verified across all **9/9 Cross-OS × Cross-ISA CI** gates (macOS Developer ID `org.zedpl.*` + Apple notarization, Windows Authenticode, SLSA provenance, and `SHA256SUMS.txt`):

| Binary | Role | Key Entrypoints |
| --- | --- | --- |
| **`zedc`** | Compiler, formatter, tester, auditor, profiler, LSP & MCP server | `zedc build` (pure-Zed `zedc_full` native ELF64 down to `568 B`), `check`, `test`, `bench`, `fmt`, `doc`, `query --ast-match`, `audit --idioms`, `proof --audit`, `kernel-gate`, `cache`, `opt-audit`, `sim`, `profile`, `verify-fixpoint`, `lsp`, `mcp`, `mcp install` |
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
- **4-Way Differential Equivalence & `2,241` Zero-Trust Lean 4 Theorems:** Every feature and optimization is cross-checked across `zed-kernel == Pre-PE JIT == Post-PE JIT == stripped AOT ELF` (`< 1 MB`, down to `568 B` via pure-Zed `zedc_full` native ELF64 `build`, `0` compiler symbols, `live_objects() == 0`) and **9/9 Cross-OS × Cross-ISA CI**, backed by `>= 95%` test coverage across compiler and backend packages, **`2,241` zero-trust Lean 4 theorems** (`2,241/2,241` `#guard_msgs in #print axioms` guards, `0` `sorry`, `0` custom axioms, `v4.36.0`, including Rideau–Leroy `regalloc_verify`, boundary-only NaN canonicalization, PLDI-2025 Labeled Union-Find `x = y + c`, and post-link `@stack` SCC certification), `@refines(by:)` + `S0`-erased `lemma(p)`, pure-Zed anti-cheating `kernel_gate` & cache-bypassing `proof_audit`, binary FFI `.init_array` static-constructor bans, built-in **VOPR deterministic fault-injection simulator** (`zedc sim`), **Quartz critical-path tracer** (`zedc profile`), and adversarial 4-way differential SMT fuzzing (see [Verification](Verification)).
- **Hermetic `7.57s` Pure-Zed Self-Hosting Fixpoint & Deterministic Parallel Builds:** Pure-Zed **`stage2 -> stage3` self-compilation completes in `7.57s`** (**`2.96×` faster** & **`5.00×` smaller** at **`4.53 MB`** stripped vs. Cranelift-Speed `stage1` `22.41s` / `22.69 MB`, **bit-identical SHA-256**!), bootstrapping with Wheeler DDC (`zedc verify-fixpoint`), deterministic `jobs=1 == jobs=N` parallel compilation, Pettis–Hansen PGO layout, a single global bounded-LRU build cache (`$ZED_CACHE_DIR`, `zedc cache`), and the **Quartz multi-core critical-path tracer** (`zedc profile`, `zed/selfhost/rt/quartz_trace/`) (see [Bootstrapping](Bootstrapping)).
- **20-Tool LSP-Backed MCP `2024-11-05` Server (`zedc mcp`), RP-DAG Dynamic-Input Dirty-Cone LSP Splicing & AST Structural Search:** Exposes 7 core tools (`dev`, `explain` over **400** diagnostic codes, `skills`, `ports`, `cover`, `patch_apply`, `skill_prompt`) + **13 `lsp_*` semantic tools** (including `lsp_ast_match`), `resources/*` (`zed://prompt/authoring`, `zed://skills/*`), `prompts/*` (`zed-authoring`, `zed-skill`), whole-codebase typed AST search (`zedc query --ast-match` / `--sig-match` with conflict-free `${var:kind}` slots — avoiding bare `$var:kind` collisions with `:` — & `$symbol -> CaptureRecord` JSON span maps, plus 10-rule `zedc audit --idioms`), native **RP-DAG dynamic-input dirty-cone LSP AST splicing** (`lsp_rp_watcher` computing minimal dirty-cone transitive closure for changed vs. unchanged dynamic inputs + `outline_inc`), structured **`OptFallback` auditing** (`zedc opt-audit`), `CanonFmt(DotAssign)` (`4`-space indent, `<= 110` cols, packed imports), `ZedDoc --strict-links`, and Core-0 PMU scaling (`zed-benchkit`) — see [Tooling & MCP](Tooling-and-MCP) and [Language Guide](Language-Guide).

*See also: [Command-Line Options](Command-Line-Options) · [Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma) · [Language Guide](Language-Guide) · [Partial Evaluation](Partial-Evaluation) · [Unified Memory Plan](Unified-Memory-Plan) · [Motivations and Design Philosophy Behind Zed](Motivations-and-Design-Philosophy-Behind-Zed) · [Tooling & MCP](Tooling-and-MCP) · [Verification](Verification) · [Bootstrapping](Bootstrapping) · [Full 35-Chapter Spec](https://github.com/ZedPL/zedc/blob/main/design/README.md) · [zedpl.org](https://zedpl.org/)*
