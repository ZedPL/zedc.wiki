# Partial Evaluation in Zed

Most programming languages accumulate a dozen separate, mutually incompatible sub-languages over time: a static type checker, a runtime validation layer, a restricted `const fn` or `constexpr` dialect, a textual preprocessor (`#ifdef` / `#[cfg]`), templates or `const generics` alongside dynamic vtables, a separate macro system or external parser generator (`protoc`, `yacc`), a monolithic runtime archive alongside `no_std` forks, and manual caching or reactive frameworks.

Beneath the surface, every one of those mechanisms is a restricted fragment of a single mathematical idea: **Partial Evaluation (PE)** — specializing a program $p$ with respect to its early-known inputs $s$ to produce a residual program $\text{mix}(p, s)$ such that for all late-arriving inputs $d$:

```math
\text{eval}\big(\text{mix}(p, s),\, d\big) \;=\; \text{eval}(p,\, s,\, d)
```

Because every pure Zed subgraph is referentially transparent and every runtime execution trace is statically proved to be an acyclic data-dependency graph (DDG), Zed elevates Partial Evaluation into one **universal, composable mechanism** across the entire compiler, standard library, LSP, and runtime — backed by a zero-silent-degradation `OptFallback` telemetry ledger (`zedc opt-audit`) and unified `stage/reactive` RP-DAG wiring in `zedc_full`.

---

## 1. Two Generalizations That Unify Everything

Textbook partial evaluation splits inputs into just two buckets — concrete compile-time constants vs. unknown runtime values. Zed generalizes that model along two axes:

1. **Abstract values as early inputs (Domain PE):** The early input $s$ does not have to be a single literal number. It can be an abstract set of values tracked by the `domains` package (`zed/selfhost/domains/`): an exact integer interval (`int[1..=65535]`), a congruence (`x mod 4 == 0`), a structural union, a physical dimension (`units("m s^-2")`), or a taint label (`#untrusted`). Partially evaluating a safety predicate against abstract inputs *is* static typechecking and proof discharge.
2. **A five-tier variability spectrum (`ChangeStratum`):** Inputs do not arrive only at compile time or per call. Every value-producing node in Zed's RVSDG IR (`ZirModule`) sits on a totally ordered variability lattice:

```math
\mathbf{S}_0 \;<\; \mathbf{I}_1 \;<\; \mathbf{L}_1 \;<\; \dots \;<\; \mathbf{L}_{D-1} \;<\; \mathbf{W}_D \;<\; \mathbf{H}_\infty
```

| Stratum | Name | When It Stabilizes | Compiler Action |
| --- | --- | --- | --- |
| **$`\mathbf{S}_0`$** | `Static` | Build time (literals, pinned `@hash` files, `TargetSpec`, prelude/config hashes, types, shapes, units) | Constant folding, `mix` specialization, `.rodata` LUTs, dead-arm erasure, static compiler/LSP input folding |
| **$`\mathbf{I}_1`$** | `InitOnce` | Once at startup/session boundary (CLI flags, loaded config, schema, workspace `StaticInputs`) | One-shot hoisting into a direct slot — zero per-wave tracking overhead |
| **$`\mathbf{L}_d`$** | `LoopInvariant(d)` | Invariant across inner loop levels $d+1 \dots D$ | Trap-safe loop-invariant code motion (LICM) |
| **$`\mathbf{W}_D`$** | `WaveReactive(D)` | Changes across reactive waves, stream ticks, or live editor file edits | Selective `@reactive` / DBSP incremental memoization & RP-DAG dirty-cone recomputation with early cutoff |
| **$`\mathbf{H}_\infty`$** | `HotTransient` | Impure ports, `@cryptosafe` / `#secret` values, trivial transients | Inline recomputation; **never** cached, specialized, or LUT-indexed |

Because type checking and partial evaluation depend on each other (types can depend on compile-time values, and PE requires resolved, type-checked pure expressions), the `stage` package (`zed/selfhost/stage/`) schedules fine-grained facts in a single **interleaved Check–PE `CompileDag`** governed by a zero-duplication PE-blocker barrier.

---

## 2. How PE Powers Every Layer of Zed

- **Unified static and dynamic checking (Domain PE):** Every partial operation (division, array indexing, `byte_at`/`char_at`, narrowed contracts) obeys one pure `T | #failureAtom` semantics. Partially evaluating the check against `domains` either proves it statically (pruning the failure atom and emitting zero runtime guard), refutes it statically (producing a concrete counterexample witness), or leaves it residual as an explicit runtime check (where intentional in-domain defaults require explicit `@sentinel`, while disjoint domain-atom rewrites like `else #notFound -> #userNotFound` compile cleanly with zero annotation).
- **Constant folding, `S0` / `S1` staging (`mix`), & global bounded-LRU caching:** Any pure Zed function runs at compile time under explicit, deterministic resource caps (`StageLimits(W, M)`, defaulting to $W = 10^8$ abstract steps and $`M = 64\text{ MiB}`$). Call-site polyvariant specialization projects arguments onto a relevance mask (`SpecMask`) so irrelevant constants never cause code bloat, deduplicates folded clones by content hash (`CanonicalSpecHash`), and applies **Jones's "The Trick"** to turn small finite-domain dynamic lookups into `.rodata` tables. Precompiled prelude and cross-workspace `libzed` packages hit the **single global content-addressed bounded-LRU build cache** (`$ZED_CACHE_DIR`, `zedc cache`) with `.zedi` public export-signature early cutoff.
- **Runtime tree-shaking (`< 1 MB` standalone binaries & `568 B` pure-Zed native ELF64 `build`):** Zed's pure-Zed runtime is ordinary library code parameterized by `S0` target guards (`target_os()`, `target_isa()`, and `TargetSpec`: `os`, `arch`, `cores`, `threads_allowed`, `freestanding`, `has_fpu`, `has_pmu`). Passing `--single-core`, `--no-threads`, or `--freestanding` specializes over `TargetSpec` and prunes unreachable arms, dropping unused subsystems (`pthreads`, work-stealing, `BigInt`, DBSP, hardware PMU) to `0 B`, downgrading single-core and WASI reference counting from atomic to non-atomic without maintaining a separate `no_std` fork, and keeping stripped standalone executables strictly under `1 MB`. Pure-Zed **`zedc_full` native ELF64 `build`** emits standalone `x86_64-linux` executables down to **`568 B`** (`0` `PT_INTERP`, `0` `DT_NEEDED`, direct Linux syscalls when $`\mathbf{S}_0`$ PE folds `main` to constant output).
- **Cross-Platform Guard Tree-Shaking (`target_os()`, `target_isa()`, `TargetSpec`):** Build and platform configuration are ordinary typed `S0` target queries (`target_os()`, `target_isa()`, `BuildEnv`, and `TargetSpec`). Every OS and ISA branch is parsed and type-checked on every host build; compile-time `S0` folding via `GuardSelect` + IR tree-shaking **erases 100% of unselected OS/ISA branches, string literals, and platform adapters to `0 B` per binary** — eliminating `#ifdef` / `#[cfg]` bit-rot across all **9/9 Cross-OS × Cross-ISA CI** targets (including nanosecond timer adapters: Linux vDSO `CLOCK_MONOTONIC`, macOS `CLOCK_UPTIME_RAW`, Windows 128-bit QPC, WASI `clock_time_get`).
- **Boundary-only NaN canonicalization, exact Payne–Hanek `elem_cr` & 14B inline SSO `Word`:** Domain and boundary staging sink IEEE-754 NaN canonicalization out of hot inner loops (keeping arithmetic branch-free while canonicalizing bit-identically to `0x7ff8_0000_0000_0000` at all 11 observation/boxing boundaries, verified by Lean 4 `F64NanCanonSinkSound`) alongside exact Payne–Hanek `<= 0.5 ULP` elementary math (`elem_cr`), while strings and bytes `<= 14 B` specialize into a **14-byte inline SSO `Word`** (112-bit register lanes, `12.33x` slicing speedup, `0 B` heap).
- **Physical unit, taint, and `@refines(by:)` / `lemma(p)` erasure:** Physical units (`units("m s^-2")`, affine `units("degC")`), taint labels, `@erased` ghost proof fields, **`@refines(by:)`** proof witnesses, **`S0`-erased `lemma(p)`** declarations, and symbolic/AD unit metadata sit at $`\mathbf{S}_0`$. Once verified and unit conversions are folded (`km -> m` folds to `* 1000.0`), projecting away $`\mathbf{S}_0`$ leaves raw unboxed registers with **`0 B` runtime overhead**.
- **Futamura projections, dual-strategy lowering, and runtime staging:** One generic or shape-polymorphic function specializes via `mix` when type descriptors or matrix dimensions are $`\mathbf{S}_0`$, and lowers cleanly through witness/stride descriptors when dynamic. Declarative `struct ... grammar` codecs, format strings, regex matchers, HTTP/gRPC routers, and static bijective maps (`K <-> V`) are pure Zed interpreters that `mix` specializes via **Futamura's first projection** ($`\text{mix}(\text{interp}, \text{spec})`$) into straight-line native loops and zero-heap `.rodata` tables — while runtime `compile(...)` and Zed's **inverse-Futamura** shared `ZirModule` pipeline (`interpret_source`, `compile_source`, `interpret_zir`, `compile_zir_to_native`) reuse the exact same verified IR for dynamic staging and live binary evolution.
- **Zero-silent-degradation `OptFallback` ledger (`zedc opt-audit`):** Whenever `mix`, PE specialization, bounds elimination, fusion, or SIMD vectorization declines a fast path (e.g., hitting `StageLimits(W, M)`, `K_spec`, dynamic bounds, or shared RC), `zed/selfhost/opt/fallback_ledger/` records a structured, span-anchored `OptFallback` entry across **11 typed `FallbackLoss` classes** (`#onePass`, `#unsimplified`, `#partlySimplified`, `#plainFrame`, `#unspecialized`, `#sharedRc`, `#outgrown`, `#calledExternal`, `#boundsDynamic`, `#simdDeclined`, `#fusionDeclined`) with deterministic total ordering for parallel worker merges — surfaced via `zedc opt-audit` and LSP inlay hints so no specialization regression can ever hide silently.
- **`S0` PE folding of static LSP/compiler inputs vs. dynamic dirty cones (`zedc_full` + `stage/reactive`):** The compiler and LSP themselves run on Zed's unified Reactive Programming DAG (`zed/selfhost/stage/reactive/` wired directly into `zedc_full` and `zed/selfhost/zedc/lsp_rp_watcher/`). `StaticInputs` (prelude content hash, `SyntaxMode`, compiler strictness/config) fold once at $`\mathbf{S}_0`$/$`\mathbf{I}_1`$, while live dynamic inputs (`#disk` files and `#overlay` editor buffers) are hashed and diffed per wave into **unchanged units** (`0` recomputation, reused verbatim) vs. **changed dirty roots**. `stage/reactive` (`planner.zed`, `lattice.zed`, `memo_plan.zed`, `cost.zed`, `effects.zed`, `DOM_REACTIVE_PLAN_V1`) computes the deterministic `ReactivityPlan` across `ReactivityProfile` tiers (`balanced`, `playground`, `throughput`, `tiny`), and `lsp_rp_watcher` propagates only the cycle-safe topological `DirtyCone` — halting downstream work immediately via **export-signature early cutoff** and splicing updated `UnitAstSlice`s into the live `LspModel` via `ast_splicer` with exact `SpliceTelemetry`.

---

## 3. Concrete Before / After Examples

### 3.1 Cross-Platform Guard Tree-Shaking: `#ifdef` / `#[cfg]` vs. `target_os()` / `target_isa()` / `TargetSpec` PE

In **C/C++** and **Rust**, conditional compilation uses a separate preprocessor or attribute dialect that strips inactive tokens before type checking, so a typo in a non-host OS branch silently rots until CI runs on that OS.

**Before (C / Rust — untyped textual or AST-stripping conditional compilation):**

```c
// C: inactive branch is never even parsed or type-checked on Linux
#if defined(_WIN32)
  uint64_t ticks = win32_qpc_ticks(); // typo here goes undetected on Linux!
#elif defined(__linux__)
  uint64_t ticks = linux_monotonic_ns();
#endif
```

**After (Zed — ordinary typed `match` on `S0` `target_os()` / `target_isa()` / `TargetSpec`, 100% of unselected branches, strings, and platform adapters erased to `0 B`):**

<pre><code><i>// Zed: every branch is type-checked on every host; S0 folding erases 100% of</i>
<i>// unselected OS/ISA branches, strings, and platform adapters to 0 B per binary.</i>
pick_page_size() -&gt; <b>int</b> {
  <b>match</b> target_os() {
    <b>#macos</b> -&gt; <b>if</b> target_isa() == <b>#aarch64</b> <b>then</b> 16384 <b>else</b> 4096,
    <b>#linux</b> -&gt; 4096,
    <b>#windows</b> -&gt; 4096,
    <b>#wasi</b> -&gt; 65536,
  }
}</code></pre>

When compiling for `aarch64-macos`, `S0` PE folds `pick_page_size()` to the literal constant `16384` and erases all other OS/ISA branches, strings, and adapters to `0 B` — while still type-checking every branch on Linux, macOS, Windows, and WASI builds alike.

---

### 3.2 Static vs. Dynamic Checking: Siloed Type Systems & JITs vs. Unified Domain PE

In **TypeScript** and **Python**, static type annotations are erased or ignored at runtime, forcing developers to duplicate every invariant as manual runtime `if` checks (while Python/Java JITs such as PyPy or HotSpot try to speculate those checks away only after warm-up).

**Before (TypeScript & Java — duplicated runtime guards or speculative JIT elimination):**

```ts
// TypeScript: static types cannot express non-zero or bounded range;
// must duplicate runtime checks
function normalizedBucket(xs: number[], idx: number, scale: number): number {
  if (scale === 0) throw new Error("div by zero");
  if (idx < 0 || idx >= xs.length) throw new Error("out of bounds");
  return xs[idx] / scale;
}
```

```java
// Java: bytecode always emits runtime bounds/zero checks and relies on
// a warm-up JIT to speculate them away
static int normalizedBucket(int[] xs, int idx, int scale) {
  return xs[idx] / scale; // ArrayIndexOutOfBoundsException / ArithmeticException at runtime
}
```

```python
# Python: type hints are unchecked at runtime;
# invariants require explicit guards or JIT tracing
def normalized_bucket(xs: list[int], idx: int, scale: int) -> int:
    if scale == 0:
        raise ValueError("div by zero")
    return xs[idx] // scale
```

**After (Zed — one `T | #failureAtom` semantics specialized by Domain PE):**

<pre><code><b>type</b> PositiveScale = <b>int</b>[1..=1000];

<i>// Caller with a statically bounded divisor: Domain PE proves `scale != 0` at S0.</i>
<i>// `#divByZero` is pruned from the return union (`#outOfBounds` bubbles automatically).</i>
scale_item(xs: [<b>int</b>], idx: <b>int</b>, scale: PositiveScale) -&gt; <b>int</b> | <b>#outOfBounds</b> =
  xs[idx] <b>div</b> scale;

<i>// Caller with an unrefined runtime divisor: `#divByZero` stays residual alongside</i>
<i>// `#outOfBounds`, handled explicitly with `@sentinel` in-domain defaults (or disjoint</i>
<i>// domain-atom rewrites like `else #outOfBounds -&gt; #bucketMissing`).</i>
safe_bucket(xs: [<b>int</b>], idx: <b>int</b>, scale: <b>int</b>) -&gt; <b>int</b> =
  (xs[idx] <b>div</b> scale) <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> -1, <b>#divByZero</b> -&gt; <b><i>@sentinel</i></b> 0;</code></pre>

One semantics covers both ends of the scripting-to-systems spectrum: refine the domain and the check disappears statically; leave the input dynamic and the failure atom remains explicit and checked.

---

### 3.3 `constexpr`, Templates & `const generics` vs. Stage-Polymorphic `mix`

In **C++** and **Rust**, compile-time evaluation is confined to a restricted sub-language (`constexpr`, `const fn`), while compile-time specialization (templates, `const generics`) and runtime polymorphism (`virtual`, slices, `dyn Trait`) require separate syntax and duplicate function signatures.

**Before (C++ templates/`constexpr` & Rust `const generics` — split static vs. runtime signatures):**

```cpp
// C++: separate template + constexpr overload for compile-time N vs. runtime span
template <size_t N>
constexpr double dot_static(const double (&a)[N], const double (&b)[N]) {
  double acc = 0.0;
  for (size_t i = 0; i < N; ++i) acc += a[i] * b[i];
  return acc;
}
```

```rust
// Rust: const-generic fixed-array API cannot unify with runtime &[f64] slices
// without duplicating code
const fn dot_static<const N: usize>(a: &[f64; N], b: &[f64; N]) -> f64 {
    let mut acc = 0.0;
    let mut i = 0;
    while i < N { acc += a[i] * b[i]; i += 1; }
    acc
}
```

**After (Zed — one ordinary function; `S0` dimensions specialize, `I1`/`W_D` dimensions run dynamically):**

<pre><code><i>// One pure Zed function — no `constexpr`, no template syntax, no separate runtime copy.</i>
dot(a: [<b>f64</b>], b: [<b>f64</b>]) -&gt; <b>f64</b> {
  n = <b>if</b> a.len &lt; b.len <b>then</b> a.len <b>else</b> b.len;
  <b>loop</b> i {
    <b>initial</b> acc = 0.0;
    <b>while</b> i &lt; n;
    av = a[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0.0;
    bv = b[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0.0;
    acc' = acc + av * bv;
    acc'
  }
}</code></pre>

When `a` and `b` have small `S0`-known lengths (or literal arrays), `mix` specializes and folds `dot` directly at compile time; when lengths arrive at runtime, the exact same function lowers to a tight native loop with `domains` eliminating both `#outOfBounds` guards inside `i < n`.

---

### 3.4 External Parser Generators, Macros & Runtime JITs vs. Futamura Staging (`mix` & `compile`)

In **C/C++**, **Rust**, **Java**, and **Haskell**, zero-overhead binary parsers, serialization codecs, and static lookup tables usually require external code generators (`protoc`, `yacc`), fragile procedural macros, or complex type-level programming (`Template Haskell`, type families), while runtime specialization of user queries or rules requires embedding a separate bytecode interpreter or JIT engine.

**Before (External code generator, Rust `proc-macro` token-stream expansion, or hand-rolled runtime JIT):**

```text
schema.proto  -->  protoc / #[derive(Decode)] proc-macro  -->  generated codec code
runtime rule  -->  separate custom bytecode VM or ad-hoc JIT engine
```

**After (Zed — one pure interpreter specialized at `S0` via `mix` or at runtime via `compile`):**

<pre><code><i>// 1. Build-time Futamura 1st projection: declarative pure-Zed grammar derives both</i>
<i>//    parser and serializer, specialized at S0 into zero-alloc native byte loads/stores.</i>
<b>struct</b> GgufHeader <b>grammar</b> {
  bytes(0x47, 0x47, 0x55, 0x46)
  version: <b>u32</b> <b>with</b> endian(<b>#little</b>)
  tensor_count: <b>u64</b> <b>with</b> endian(<b>#little</b>)
  kv_count: <b>u64</b> <b>with</b> endian(<b>#little</b>)
}

<i>// 2. Runtime specialization: `compile(...)` invokes the exact same verified `mix` pipeline</i>
<i>//    on a late-arriving `I1` rule or threshold, emitting content-hashed W^X native code.</i>
make_threshold_filter(cutoff: <b>int</b>) -&gt; (<b>int</b> -&gt; <b>bool</b>) =
  compile((x: <b>int</b>) -&gt; x &gt;= cutoff);</code></pre>

---

### 3.5 Monolithic Runtime & `no_std` Forks vs. Slim PE Runtime (`< 1 MB` Down to `568 B`)

Traditional languages either link a large monolithic runtime archive (GC, thread pool, reflection, formatting tables) into every binary or force the ecosystem to maintain a parallel `no_std` / embedded fork.

In Zed, the runtime is parameterized by `target_os()`, `target_isa()`, `BuildEnv`, and `TargetSpec` at $`\mathbf{S}_0`$:

- A `--single-core`, `--no-threads` (`#noThreads` single-core specialization), `--freestanding`, or `wasm32-wasip1` / `wasm32-wasi` build specializes with `threads_allowed = false`, pruning the work-stealing thread pool (`0 B`) and lowering reference-count updates to plain non-atomic increments/decrements.
- A program that never uses `BigInt`, DBSP streams, or hardware PMU counters prunes those runtime packages completely (`0 B`), producing stripped standalone native executables strictly below `1 MB` with zero leaked compiler symbols.
- Pure-Zed **`zedc_full` native ELF64 `build`** emits standalone `x86_64-linux` executables down to **`568 B`** (`0` `PT_INTERP`, `0` `DT_NEEDED`, direct Linux syscalls when $`\mathbf{S}_0`$ PE folds `main` to constant output).

---

### 3.6 Incremental LSP & Compiler Caching: Bespoke Caches vs. `S0`/`W_D` RP-DAG Partitioning

Traditional compilers and IDE servers bolt on ad-hoc invalidation caches that either over-invalidate on whitespace/body edits or drift out of sync with the batch compiler. In Zed, `zedc_full` wires the compiler and LSP directly onto the **`stage/reactive` RP-DAG** (`zed/selfhost/stage/reactive/` + `zed/selfhost/zedc/lsp_rp_watcher/`):

- **Static vs. Dynamic Input Partitioning (`input_partition.zed`):** Workspace-wide `StaticInputs` (`prelude_hash`, `syntax_mode`, `strict_warnings`, `config_hash`) fold at $`\mathbf{S}_0`$/$`\mathbf{I}_1`$ and remain invariant across ordinary keystrokes. Dynamic workspace units (`#disk` files and in-memory `#overlay` buffers) are hashed per `WaveEvent` so **unchanged dynamic inputs incur zero recomputation**.
- **Topological `DirtyCone` Transitive Closure & Export-Signature Early Cutoff (`dirty_cone.zed`):** Only changed dynamic inputs seed the cycle-safe topological reverse-dependency **dirty-cone transitive closure** (`compute_dirty_cone`). Whenever a recompiled unit's public export signature hash matches its cached signature hash, downstream propagation halts immediately — matching the global bounded-LRU build cache's `.zedi` interface-hash early cutoff (`$ZED_CACHE_DIR`).
- **Minimal AST Splicing (`ast_splicer.zed`):** Only surviving dirty units are reparsed (paired with `outline_inc` body-skipping for sub-100 ms body edits) and spliced into the live `LspModel` and `symbol_index`, emitting exact `SpliceTelemetry` (`unchanged_reused`, `dirty_recompiled`, `early_cutoffs`, `spliced_units`, `removed_units`).

---

### 3.7 Symbolic Algebra, Automatic Differentiation, & Physical Units at $`\mathbf{S}_0`$

In traditional ecosystems, symbolic differentiation, automatic differentiation, algebraic simplification, and dimensional analysis live in separate external libraries (SymPy, CasADi, Boost.Units) that either incur runtime AST overhead or rely on brittle C++ template metaprogramming. In Zed, `derivative`, `integral`, `simplify`, `grad`, `jvp`, `vjp`, and `hvp` operate over canonical hash-consed ZIR alongside SI and affine (`degC`) dimensional checking, then erase all unit metadata at $`\mathbf{S}_0`$ before machine code emission:

<pre><code>fall(t: <b>f64</b> <b>with</b> <b>units</b>("s")) -&gt; <b>f64</b> <b>with</b> <b>units</b>("m") =
  0.5 * (9.81 <b>with</b> <b>units</b>("m s^-2")) * t * t;

<i>// Specialized at S0: `derivative(fall)` simplifies to `9.81 * t` with unit `m s^-1`,</i>
<i>// `grad`/`jvp` propagate units functorially, and unit metadata erases to a single `fmul`.</i>
speed_at(t: <b>f64</b> <b>with</b> <b>units</b>("s")) -&gt; <b>f64</b> <b>with</b> <b>units</b>("m s^-1") = derivative(fall)(t);</code></pre>

---

### 3.8 ML Compiler-Pushdown: Custom C++/CUDA Kernels & Tracing JITs vs. Pure-Zed PE Fusion

In **Python** ML stacks (**PyTorch**, **JAX**), writing quantized matrix multiplies, online softmax, or batched transforms in plain user code materializes large intermediate tensors and stalls on memory bandwidth. Achieving peak throughput requires dropping into hand-written C++/CUDA kernels or wrapping code in a separate tracing JIT (`torch.compile`, `jax.jit`) with distinct control-flow restrictions.

**Before (Python — separate tracing JIT or hand-written C++/CUDA fused kernels):**

```python
# Python / PyTorch: naive dequantize allocates a full fp32 weight tensor unless
# rewritten as a custom C++/CUDA/Triton kernel or traced by an external JIT compiler.
w_fp = q_weights.float() * scale   # temporary O(N) tensor allocation
out = (w_fp * x).sum()
```

**After (Zed — pure-Zed fused quantized dot, online softmax, and `vmap` specialized at $`\mathbf{S}_0`$):**

<pre><code><i>// Pure-Zed fused Q8 dequantize-dot + online softmax + vmap batching.</i>
<i>// When block/scale parameters or batch functions are S0, PE specializes and fuses</i>
<i>// dequantization into the inner GEMM / softmax reduction without temporary buffers.</i>
q8_dot_fused(q_weights: [<b>int</b>], scale: <b>f64</b>, x: [<b>f64</b>]) -&gt; <b>f64</b> {
  n = <b>if</b> q_weights.len &lt; x.len <b>then</b> q_weights.len <b>else</b> x.len;
  <b>loop</b> i {
    <b>initial</b> acc = 0.0;
    <b>while</b> i &lt; n;
    qw = q_weights[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0;
    xi = x[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0.0;
    acc' = acc + (<b>f64</b>(qw) * scale) * xi;
    acc'
  }
}

online_softmax_denom(logits: [<b>f64</b>]) -&gt; <b>f64</b> = <b>loop</b> i {
  <b>initial</b> .m = -1.0e300;
  <b>initial</b> .d = 0.0;
  <b>while</b> i &lt; logits.len;
  v = logits[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0.0;
  next_m = <b>if</b> v &gt; m <b>then</b> v <b>else</b> m;
  m' = next_m;
  d' = d * exp(m - next_m) + exp(v - next_m);
}.d;

vmap_f64(f: <b>f64</b> -&gt; <b>f64</b>, xs: [<b>f64</b>]) -&gt; [<b>f64</b>] = <b>loop</b> i {
  <b>initial</b> .out: [<b>f64</b>] = [];
  <b>while</b> i &lt; xs.len;
  x = xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> 0.0;
  out' = out.push(f(x));
}.out;</code></pre>

Because `q8_dot_fused`, `online_softmax_denom`, and `vmap_f64` are ordinary pure-Zed functions with explicit acyclic loop recurrences, `mix` specializes `S0`-known scale factors, block geometries, and mapped closures directly into tight native or GPU loops — fusing dequantization in registers and reusing `RC=1` output buffers in place without a separate kernel DSL.

---

## 4. Unification Map: Traditional Mechanisms vs. Zed PE

| Traditional Siloed Mechanism | Common Languages | What It Really Is | How Zed Unifies It via PE |
| --- | --- | --- | --- |
| `#ifdef`, `#[cfg]`, build tags | C, C++, Rust, Go | Untyped textual/AST pruning of compile-time flags | Type-checked `S0` `target_os()`, `target_isa()`, `BuildEnv`, & `TargetSpec` guards erasing 100% of unselected branches, strings, & adapters to `0 B` |
| `constexpr`, `const fn`, `comptime` | C++, Rust, Zig | Restricted subset of the language evaluated at `S0` | Any pure Zed function runs at `S0` under deterministic `StageLimits(W, M)` |
| Templates, monomorphization, `const generics` | C++, Rust | Compile-time specialization over `S0` types/constants | Stage-polymorphic `mix` + `SpecMask` + Dual-Strategy Lowering |
| Static typechecker vs. runtime guards | TypeScript, Python, Java | Split checking: compile-time vs. always-runtime | Unified Domain PE over `domains` and `T \| #failureAtom` (with `@sentinel` discipline) |
| JIT tracing & inline caches | Java (HotSpot), Python, JS | Late dynamic specialization over hot runtime values | `ChangeStratum` hoisting (`I1`/`L_d`) + explicit `@reactive` / `mix` |
| Proc-macros, `protoc`, `yacc`, regex JITs | Rust, C++, Java | Ad-hoc staging / Futamura 1st projection | Pure-Zed interpreters (`struct ... grammar`, codecs, routers) specialized by `mix` |
| Type families, rewrite rules, phantom types | Haskell, Rust | Encoding `S0` metadata inside the type system | First-class `S0` facets (`units(...)`, taint, `@refines(by:)` + `S0`-erased `lemma(p)`, `@erased` proofs) erased after checking |
| Monolithic runtime vs. `no_std` forks | Go, Java, Rust | Manually maintaining separate runtime builds per target | `TargetSpec`-parameterized pure-Zed Slim Runtime tree-shaken to `0 B` unused (`< 1 MB` stripped; `568 B` pure-Zed `zedc_full` native ELF64 `build`) |
| Manual caches, IDE servers & reactive frameworks | JS, Java, Python, Rust | Ad-hoc memoization of partially invariant computations | Unified `stage/reactive` RP-DAG (`S0` static input folding, `I1`/`L_d` hoist, `W_D` RP-DAG dynamic-input dirty-cone LSP AST splicing in `zedc_full`) |
| Silent compiler/JIT bailouts | C++, Java, Python | Unreported optimization or specialization failures | Structured **`OptFallback` ledger** (`zedc opt-audit`, 11 typed `FallbackLoss` classes, LSP inlay hints, CI budgets) |
| ML kernel fusion & tracing JITs | Python (PyTorch/JAX), C++/CUDA | Staging quantization, reduction, and batching loops into fused kernels | Pure-Zed loops (fused quant GEMM, online softmax, `vmap`) specialized by `S0` PE & compiler pushdown |

---

## 5. Non-Negotiable PE Invariants

Zed's partial evaluator obeys six strict invariants verified continuously in CI:

1. **Bit-exact 4-way semantic parity:** `kernel == Pre-PE JIT == Post-PE JIT == Stripped AOT` across integers, boundary-canonicalized IEEE-754 floats, balanced-tree parallel reductions, and failure atoms.
2. **Deterministic resource termination & zero silent degradation:** Specialization never uses wall-clock timeouts. Exceeding `StageLimits(W, M)` or the per-function clone cap (`K_spec`) deterministically residualizes the subgraph at a later stratum with identical semantics **and records a structured `OptFallback` entry** (`zedc opt-audit`) rather than silently degrading.
3. **Hard `@cryptosafe` / `#secret` barrier ($`\mathbf{H}_\infty`$):** Secret-tainted values are statically forbidden from driving branches, specialization keys, code clones, `.rodata` LUT lookups, or reactive memo tables — preserving hardware constant-time execution (Intel DOIT, Arm DIT, RISC-V `Zkt`).
4. **Trap and effect purity:** Impure capability-port operations never reorder or duplicate across stages, and fallible expressions never hoist out of potentially zero-trip loops unless proved total or guarded behind a one-shot lazy slot.
5. **Deterministic RP-DAG early cutoff:** `stage/reactive` and `lsp_rp_watcher` produce bit-identical `ReactivityPlan` digests (`DOM_REACTIVE_PLAN_V1`) and `DirtyCone` topological slices regardless of edit order or worker count, reusing unchanged units with zero drift from batch compilation.
6. **Full inspectability:** Developers and tooling can inspect pre-PE IR (`f::zir`), post-PE specialized IR (`f::residual`), lowered IR and native code (`zedc inspect --emit clif|vcode`), optimizer decline telemetry (`zedc opt-audit --json`), and active laws (`zedc inspect --relevant-laws <TARGET>`) deterministically.

---

## Further Reading

- [Language Guide](Language-Guide)
- [Zed Features Catalog](Zed-Features)
- [Unified Memory Plan](Unified-Memory-Plan)
- [Verification & Formal Proofs](Verification)
- [Tooling & MCP](Tooling-and-MCP)
- [Motivations and Design Philosophy Behind Zed](Motivations-and-Design-Philosophy-Behind-Zed)
- [Design Philosophy, Goals & Pillars](https://github.com/ZedPL/zedc/blob/main/design/01-philosophy-and-overview/01-design-philosophy.md)
- [Interleaved Check–PE Compilation DAG, Staging & Totality](https://github.com/ZedPL/zedc/blob/main/design/05-compilation-and-runtime/02-interleaved-check-pe-dag.md)
- [Universal Partial Evaluation, Reactivity & Multi-Axis Staging Theory](https://github.com/ZedPL/zedc/blob/main/design/05-compilation-and-runtime/07-reactivity-and-staging-theory.md)
- [§9.2 Core Minimization & Stdlib Pushdown via `S0` PE](https://github.com/ZedPL/zedc/blob/main/docs/CORE_MINIMIZATION_STDLIB_PUSHDOWN.md)
- [§10.0 Two-Axis Compiler Specialization (`HostSpec × TargetProfile`)](https://github.com/ZedPL/zedc/blob/main/docs/TWO_AXIS_COMPILER_SPECIALIZATION.md)
- [Bootstrapping `zedc` from Source](Bootstrapping)
- [Interactive Zed Documentation & Playground](https://zedpl.org/)
