# Partial Evaluation in Zed

Almost every mainstream programming language is built out of a dozen separate, mutually incompatible sub-languages: a type checker, a constant folder, a `const fn` / `constexpr` dialect, a macro or template expander, a `#ifdef` / `#[cfg]` preprocessor, an external parser or serializer generator, a monolithic runtime library, a loop optimizer, and a reactive or memoization framework.

Beneath the surface, **nearly all of these are restricted, ad-hoc fragments of one single mathematical idea: Partial Evaluation (PE).**

Because every Zed program is a statically proved acyclic data-dependency graph (DDG) with pure value semantics and explicit capability ports, Zed elevates Partial Evaluation from a narrow compiler trick into a **first-class, universal architectural principle** spanning the type checker, standard library, runtime, optimizer, code generator, and live tooling.

---

## Contents

1. [What Partial Evaluation Actually Is](#1-what-partial-evaluation-actually-is)
2. [How Traditional Languages Reinvented Narrow Fragments of PE](#2-how-traditional-languages-reinvented-narrow-fragments-of-pe)
3. [Zed's Unified Model: One Semantics Across Five Variability Strata](#3-zeds-unified-model-one-semantics-across-five-variability-strata)
4. [Universal Partial Evaluation Across Every Layer of Zed](#4-universal-partial-evaluation-across-every-layer-of-zed)
5. [Why Universal PE Works in Zed: Five Non-Negotiable Guardrails](#5-why-universal-pe-works-in-zed-five-non-negotiable-guardrails)
6. [Summary & Further Reading](#6-summary--further-reading)

---

## 1. What Partial Evaluation Actually Is

Given a pure program `p(s, d)` whose inputs split into an **earlier-known** part `s` and a **later-known** part `d`, a partial evaluator `mix` specializes `p` with respect to `s`, producing a smaller, faster **residual program** `p_s = mix(p, s)` such that for every `d`:

```text
eval(mix(p, s), d)  ==  eval(p, s, d)
```

Everything that depends only on `s` executes once up front and disappears; everything that genuinely depends on `d` stays behind in `p_s`, simplified by what `s` revealed.

Two generalizations turn this textbook definition into a complete foundation for programming language design:

1. **Abstract values as early inputs (Abstract Interpretation = Domain PE):** `s` does not have to be a single concrete number like `42`. It can be a *set of values* — an integer interval `int[1..=65535]`, a congruence `x mod 4 == 0`, a structural union, a physical dimension `m s^-2`, or a taint tag `#untrusted`. Partially evaluating a predicate against an abstract value *is* static typechecking and static proof discharge.
2. **More than two stages (A Variability Spectrum):** Information does not arrive at only "compile time" or "runtime." Some values are fixed at build time, some arrive once at process startup (configuration files, CLI flags, CPU features), some stay fixed across an entire loop, and only a narrow cone changes on every tick, request, or user edit.

Traditional languages struggled to unify these because pervasive mutable shared state, pointer aliasing, implicit I/O, and unrestricted side effects make it unsafe to run ordinary code early. **Zed's acyclic pure DDG removes that barrier completely.**

---

## 2. How Traditional Languages Reinvented Narrow Fragments of PE

Looking back across fifty years of language design, mainstream languages repeatedly reinvented tiny, siloed slices of partial evaluation — each with its own syntax, semantics, limitations, and failure modes:

### 2.1 Constant Folding vs. `const fn` / `constexpr` vs. `build.rs`
- **Traditional pattern:** C, C++, and Rust maintain *two* languages: a regular runtime language and a restricted compile-time subset (`constexpr`, `const fn`). When you need a compile-time CRC32 table, UTF-8 state machine, or trig lookup table that exceeds the subset's restrictions, you drop into an external build script (`build.rs`, Python codegen, CMake) that emits source text.
- **What was missed:** Evaluating an initializer at compile time and evaluating it at runtime are the exact same computation over the exact same pure function. A separate `const` dialect only exists when the base language lacks purity and deterministic budgets.

### 2.2 Static Typechecking vs. Dynamic Validation
- **Traditional pattern:** Languages treat static typechecking ("does `x` have type `int`?") and runtime validation ("is `divisor != 0`?", "is `idx < arr.len`?", "is `port` in `1..=65535`?", `assert(...)`) as completely unrelated worlds. Developers duplicate invariants between types, runtime guards, and sanitizer functions — and when they drift apart, bugs or redundant runtime checks result.
- **What was missed:** Static checking and dynamic checking are **one predicate semantics** evaluated at different stages. If a check `0 <= i && i < xs.len` evaluates to `true` under domain PE, it vanishes at compile time; if it evaluates to `false`, it is a compile error; if it remains residual, it stays as a checked runtime guard returning a failure value.

### 2.3 Generics, Templates, `const generics`, and Dynamic Dispatch
- **Traditional pattern:** C++ invented a separate, Turing-complete textual meta-language (templates) for specializing code over types, another mechanism for value parameters (`template<int N>`), and `virtual` vtables for runtime polymorphism. Rust separates generics, `const generics`, and `dyn Trait` objects — forcing libraries to duplicate fixed-size `Matrix<3, 3>` and dynamic `DMatrix` APIs.
- **What was missed:** A generic function `sort(xs, cmp)` or `Matrix(rows, cols)` is just an ordinary function taking a type descriptor or dimension parameter. Specializing it when that parameter is known at compile time is **monomorphization**; leaving it dynamic is **witness-table polymorphism**. One function handles both seamlessly.

### 2.4 Preprocessors (`#ifdef`), `#[cfg]`, and Feature Flags
- **Traditional pattern:** C `#ifdef`, Rust `#[cfg(...)]`, and Go build tags delete tokens *before* typechecking. Untaken branches silently bit-rot across operating systems, architectures, and feature combinations, while runtime CPU feature dispatch (SSE4 vs. AVX2 vs. AVX-512) requires a completely separate mechanism (`ifunc` / manual dispatch tables).
- **What was missed:** Platform configuration (`os`, `arch`, `cpu_features`, `debug`, `threads_allowed`) is just an immutable compile-time (or startup-time) record. Type-check *every* branch once, then let PE erase dead branches cleanly — or generate an init-once runtime dispatch table when the CPU target is known at startup rather than build time.

### 2.5 Macros, Proc-Macros, Code Generators, and Embedded JITs
- **Traditional pattern:** Ecosystems accumulate dozens of bespoke code generators: `serde_derive`, `format!`, `sqlx!`, `protoc`, `yacc`/`antlr`, regex JITs, and HTTP router macro compilers. Every one of them parses a mini-DSL and emits source code or bytecode by hand.
- **What was missed (Futamura's First Projection):** Every one of those tools is simply `mix(interpreter, static_spec)`. Write **one** clean, readable, testable interpreter in the normal language (a schema codec, a format-string renderer, a regex matcher, an HTTP route matcher, a query plan executor). Specializing that interpreter on a static schema, format string, regex, or route table compiles it straight into optimal native code with zero macro languages.

### 2.6 Monolithic Runtimes
- **Traditional pattern:** Languages ship a fixed runtime (`libc` + `libpthread`, the Go scheduler + GC, the JVM, or a monolithic static runtime archive) linked into every binary regardless of what the program actually uses. Single-core microcontrollers, WebAssembly modules, and OS kernel modules either cannot use the language at all or require fragile `no_std` forks.
- **What was missed:** A runtime is just a library parameterized by `TargetSpec` (`cores`, `threads_allowed`, `freestanding`, `has_fpu`, `allocator`). Specializing the runtime via PE and tree-shaking eliminates unused subsystems completely — zero threads, zero work-stealing scheduler, and non-atomic reference counting whenever the target forbids threading.

### 2.7 Constant Folding, Loop Hoisting, Caching, and Reactivity
- **Traditional pattern:** Compilers treat constant folding, loop-invariant code motion (LICM), startup memoization, and reactive/incremental UI or streaming frameworks as four unrelated disciplines written by different teams.
- **What was missed:** All four are points on **one ordered variability spectrum** — deciding *when* a pure subgraph's inputs stop changing, and computing it at the earliest profitable stratum.

### 2.8 Data Layout, Loop Schedules, and Middleware Abstraction Tax
- **Traditional pattern:** Struct-of-Arrays (SoA) vs. Array-of-Structs (AoS), cache-tiled dynamic programming loops, and layered server middleware (`Box<dyn Service>`, `if log_level <= DEBUG`) force developers to choose between clean, modular code and C-level hardware speed.
- **What was missed:** When layouts, tiling schedules, and capability/middleware environments are passed as static values, PE collapses the abstraction layers completely before machine code is emitted.

---

## 3. Zed's Unified Model: One Semantics Across Five Variability Strata

Zed unifies constant folding, compile-time specialization (`mix`), static lookup tables, init-once and loop-invariant hoisting, and wave-incremental reactivity (`@reactive` / DBSP) under a single ordered variability lattice (`ChangeStratum`):

```text
S0 (Static)  <  I1 (InitOnce)  <  L_d (LoopInvariant)  <  W_D (WaveReactive)  <  H_inf (HotTransient)
```

| Stratum | When Inputs Become Known | What Zed Does Automatically | Concrete Examples |
|---|---|---|---|
| **`S0` — Static** | Compile time | Constant folding, `mix` specialization, domain-PE proof elimination, `.rodata` LUT synthesis, dead-branch & runtime tree-shaking | `2 * pi`, `TargetSpec`, `BuildEnv`, literal regexes, `struct T grammar`, static `K <-> V` maps, unit conversion factors |
| **`I1` — InitOnce** | Once at startup / session entry | One-shot hoisting into direct slots (zero per-wave tracking) or optional one-shot `rt_compile` specialization | CLI flags, loaded config/schema, runtime `cpuid` tier, pre-normalized session lookup tables |
| **`L_d` — LoopInvariant** | Fixed across inner loop iterations | Trap-safe loop-invariant code motion into outer frame/register slots | Matrix row strides, invariant bounds, precomputed per-row prefixes |
| **`W_D` — WaveReactive** | Changes on each wave, request, or edit | Executes only across the forward dirty cone (`Reach+(R_wave)`), with selective `@reactive` early-cutoff checkpoints | Live playground edits, DBSP stream deltas, incremental compiler/LSP edits |
| **`H_inf` — HotTransient** | Never cacheable or specializable | Hard barrier: never folded into branches, clones, or LUT indices | `@cryptosafe` / `#secret` values, impure port I/O, volatile clocks |

### Explicit Four-Axis Tradeoffs (`ReactivityProfile`)
Partial evaluation always trades among **compile time**, **code / `.rodata` size**, **runtime memo memory**, and **runtime speed**. Rather than hiding magic heuristics inside the compiler, Zed exposes explicit, deterministic profiles (`#tiny`, `#balanced`, `#throughput`, `#playground`) or per-scope overrides:

```zed
@reactive(profile: #balanced, lutBytes: 65_536, memoBytes: 4_194_304)
```

If a candidate specialization exceeds its compile-work or byte budget, Zed deterministically leaves that subgraph residual at a later stratum (`I1` or `W_D`). **Semantics never change across any budget boundary.**

---

## 4. Universal Partial Evaluation Across Every Layer of Zed

### 4.1 One Checking Mechanism: Static Types, Refinements & Dynamic Guards
In Zed, every safety check — division by zero, array bounds, range refinements, and user contracts — has **one pure predicate semantics** returning `T | #failureAtom`:

```zed
safe_scale(numerator: int, divisor: int, items: [int], idx: int) -> int | #divByZero | #outOfBounds {
    weight = items[idx];
    (numerator * weight) div divisor
}

// Call site 1: `divisor` and `idx` are statically proved safe via domain PE.
// Both `#divByZero` and `#outOfBounds` evaluate to unreachable and vanish completely
// from both the static return type and the emitted machine code!
fast_path(n: int) -> int {
    weights = [10, 20, 30];
    safe_scale(numerator: n, divisor: 5, items: weights, idx: 1)
}

// Call site 2: `divisor` is dynamic (`int`), so `#divByZero` stays residual and
// must be handled explicitly with `else` (or bubbled in the signature).
dynamic_path(n: int, d: int) -> int {
    weights = [10, 20, 30];
    safe_scale(numerator: n, divisor: d, items: weights, idx: 1) else #divByZero -> 0
}
```

There is no rift between "the type checker" and "runtime checks." Domain PE over `zed-domains` (exact intervals, congruences, difference/UTVPI constraints, and set-theoretic unions) evaluates the exact same guard:
- Proved `true` -> failure atom pruned, zero runtime check emitted.
- Proved `false` -> compile-time rejection with a concrete counterexample witness.
- Residual (`true | false`) -> failure atom remains in the union type, and the runtime check executes cleanly.

### 4.2 Units, Taint, Proofs & Symbolic Calculus as `S0` Projection
Physical units (`units("m s^-2")`), security taint (`#clean < #untrusted`, `#secret`), `@erased` ghost proof fields, and user `Facet(E, V)` values behave as **static-stratum (`S0`) metadata paired with runtime values**.

During PE, Zed resolves all dimensional algebra, inserts exact compile-time conversion factors (for example, `km -> m` folds to `* 1000.0`), verifies taint sanitization boundaries, and audits proof certificates. Once verified, projecting away the `S0` fields erases every trace of units, taint, and proofs — leaving raw unboxed `f64`/`i64` registers with zero runtime cost.

Even **symbolic differentiation and AD with physical units** follow naturally:

```zed
position(t: f64 with units("s")) -> f64 with units("m") =
    (4.9 with units("m s^-2")) * t * t;

// `derivative` partially evaluates `position` symbolically over (value, unit) pairs at S0,
// simplifies `d/dt(4.9 * t * t)` -> `9.8 * t`, and infers the return unit `m s^-1`.
// At runtime, `velocity(t)` compiles to a single floating-point multiply!
velocity = derivative(position);
```

### 4.3 Zero Separate Runtime: Target-Specialized Pure-Zed Runtime
Zed does not require a monolithic runtime archive or a separate `no_std` dialect. The runtime (`zed/selfhost/rt/`) is ordinary pure Zed code parameterized by an `S0` `TargetSpec` (`cores`, `threads_allowed`, `freestanding`, `simd_width`, `has_fpu`, `has_pmu`):

```zed
// Inside the pure-Zed runtime:
run_fork_join(target: TargetSpec, left: () -> A, right: () -> B) -> (A, B) =
    if target.threads_allowed && target.cores > 1 {
        work_steal_fork(left, right)
    } else {
        (left(), right())
    };
```

When compiling for a single-core target, `--no-threads`, WebAssembly, an embedded MCU, or a freestanding OS kernel module:
1. PE folds `target.threads_allowed && target.cores > 1` to `false`.
2. Post-specialization tree-shaking eliminates `work_steal_fork`, thread pools, deques, and `pthread` imports down to **zero bytes**.
3. Reference counting automatically specializes from atomic (`lock xadd`) to plain non-atomic integer increments/decrements.
4. Any unused runtime domain (`bigint`, `Map`, linear algebra, DBSP, PMU) vanishes completely, while the hot runtime operations that *are* used (`FlatVec` indexing, Perceus `rc == 1` reuse checks, slab allocation fast paths) compile as ZIR alongside user code and inline directly into hot loops with zero `extern "C"` call barrier.

### 4.4 Stage-Polymorphic Generics, Dimensions & `BuildEnv`
- **Unified generics & dimensions:** A matrix operation `matmul(a, b)` parameterized by element type `T` and shapes `(m, k, n)` is written once. When `T` and `(3, 3, 3)` sit at `S0`, `mix` monomorphizes and unrolls into register-resident unboxed arithmetic; when shapes are `W_D`, the exact same code lowers cleanly via witness/stride parameters under Zed's Dual-Strategy Lowering without needing a separate `const generics` sub-language.
- **Zero `#ifdef` / `#[cfg]` bit-rot:** Platform branches read an immutable `S0` `BuildEnv` (`os`, `arch`, `endian`, `profile`). Every branch is type-checked on every build; PE erases non-matching target branches cleanly. Hardware SIMD tiers (`baseline`, `avx2`, `avx512`, `neon`) specialize the exact same pure kernel at `S0` (for `-mcpu=native`) or `I1` (for init-once `cpuid` dispatch).

### 4.5 Futamura 1st Projection Across `libzed`: Zero-Macro Codecs, Routers, Queries & Static Bijective Maps
Every classic macro or codegen ecosystem becomes one ordinary pure-Zed interpreter specialized by `mix`:

- **Bijective grammars & wire codecs (`struct T grammar { ... }`):** One generic schema/grammar interpreter specialized at `S0` produces zero-allocation, straight-line native parsers and serializers (JSON, CBOR, TCP/IP packet headers, Protobuf) matching hand-written C.
- **Format strings & regular expressions:** One pure format/NFA interpreter specialized on a literal string compiles to direct buffer appends or dense `br_table` DFA transitions — zero runtime parsing and zero macro DSLs.
- **HTTP / gRPC route tables & DBSP query plans:** A declarative server route table or relational/DBSP operator graph specialized at `S0` (or `I1` on startup config load) lowers to an optimal prefix-trie dispatcher or fused unboxed loop nest.
- **First-class bijective maps (`K <-> V` and `.inv`):** When a bijective map is static (`S0`), PE compiles both forward lookup `m[k]` and inverse lookup `m.inv[v]` into zero-heap `.rodata` perfect hashes or dense lookup tables (`0 B` heap allocation, `O(1)` lookup), while dynamic bijective maps seamlessly use the runtime co-indexed structure.

### 4.6 Staged Layouts, Wavefront DP Schedules & Zero-Tax Effects
- **Data layouts (`S0` representation policies):** Because Zed values are pure and immutable with no exposed interior pointer identity, specializing field accessors over an `S0` layout policy (`Packed`, `SoA`, `NicheTagged`, `InlineSmall`) transforms Array-of-Structs into SIMD-friendly Struct-of-Arrays or compact 16-byte niche ADTs without changing a line of business logic.
- **Wavefront DP schedules:** A natural 2D recurrence relation (such as Levenshtein edit distance `dp[i, j] = min(...)`) separates algorithm from schedule. Passing tile sizes, anti-diagonal wavefront skewing, `O(min(m, n))` ring-buffer reuse, and the minimum parallel work-unit quantum as `S0` schedule parameters compiles the recurrence into flat, cache-tiled native loops competitive with hand-tuned C.
- **Effect-Oriented Programming & middleware (`Wire`/`Layer`):** Capability ports, retry `Schedule` policies, `TestClock`/`TestRandom` doubles, and `trace_enabled` / `log_level` flags are ordinary values. Specializing at `S0`/`I1` devirtualizes production middleware stacks completely and reduces disabled tracing or debug logging to **zero instructions** (not even a branch).

### 4.7 Futamura 2nd & 3rd Projections: Compiler, LSP & Live Evolution
Because the self-hosted Zed compiler (`zedc`) is itself pure Zed code over a `CompileDag`:
- **Domain compilers for free (Futamura 2nd Projection):** Any user who writes a clean interpreter for a domain language (policy engine, shader DSL, rules engine, SQL subset) obtains a native optimizing compiler by running `mix(interpreter, program)`.
- **Incremental IDE & LSP (`W_D` reactivity):** Re-checking an edited module is reactive evaluation of the compiler's own pure DAG where unchanged modules remain at `I1`.
- **Inverse-Futamura Live Evolution:** Upgrading a running service live without dropping state re-specializes the residual program against updated code while preserving verified state invariants.

---

## 5. Why Universal PE Works in Zed: Five Non-Negotiable Guardrails

Historical partial evaluators often stumbled on exponential code blowup, non-terminating specialization loops, semantic surprises, or timing side channels. Zed enforces five structural invariants across every PE pass:

1. **Bit-Exact Semantic Invariance:** `eval(mix(p, s), d) == eval(p, s, d)` holds strictly for every program — identical numeric precision, IEEE-754 NaN canonicalization, canonical balanced-tree float reduction order, and failure atoms — enforced continuously by the 4-way differential oracle (`zed-kernel == Pre-PE JIT == Post-PE JIT == Stripped AOT ELF`).
2. **Strict `O(n log n)` / Explicit `ReactivityProfile` Termination:** Specialization never relies on wall-clock timeouts or unbounded unfolding. Every pass obeys static `TerminationCert` bounds and explicit `StageLimits(W, M)` budgets, falling back cleanly to later-stratum execution with identical semantics.
3. **Hard `@cryptosafe` / `#secret` Barrier (`H_inf`):** Secret-tainted values are statically forbidden from driving branches, specialization keys, code clones, or `.rodata` LUT lookups — preserving hardware constant-time guarantees (Intel DOIT / Arm DIT).
4. **Trap & Effect Purity:** Impure port operations never reorder or duplicate across stages, and potentially trapping expressions never hoist out of zero-trip loops unless proved total or guarded by a one-shot lazy slot.
5. **Inspectable Residuals (`::residual`, `zedc explain --pe`):** Every elimination, lookup table, hoisted slot, and residual check is deterministic and inspectable by both humans and agents — eliminating "sufficiently smart compiler" opacity.

---

## 6. Summary & Further Reading

| Traditional Fragment | Unified Zed Equivalent |
|---|---|
| `const fn` / `constexpr` / `build.rs` | Any pure function at stratum `S0` |
| Static types + separate runtime checks | One predicate semantics via `zed-domains` PE |
| Generics + `const generics` + vtables | Functions over `TypeDesc` / dimensions (`S0` vs. `I1`/`W_D`) |
| `#ifdef` / `#[cfg]` / manual SIMD dispatch | Type-checked `BuildEnv` (`S0`) & `CpuFeatures` (`S0`/`I1`) |
| Proc-macros / `protoc` / `yacc` / regex JITs | Futamura 1st Projection (`mix(interpreter, spec)`) |
| Monolithic runtime archive / `no_std` forks | Pure-Zed runtime specialized over `TargetSpec` (`S0`) |
| Constant folding + LICM + caching + reactivity | One `ChangeStratum` lattice + `ReactivityProfile` |
| Boxed middleware / `if debug` logging tax | PE over capability ports & `Wire`/`Layer` environments |

### Further Reading
- **[Motivations and Design Philosophy Behind Zed](Motivations-and-Design-Philosophy-Behind-Zed)** — Zed's ten core design goals (`G1`–`G10`), acyclic DDGs, and No-Surprises Invariance.
- **[Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma)** — Automatic deterministic parallelism and Perceus memory management from pure value semantics.
- **[Unified Theory of Reactivity, Hoisting, and Multi-Axis Partial Evaluation (`design/05-compilation-and-runtime/07-reactivity-and-staging-theory.md`)](https://github.com/ZedPL/zedc/blob/main/design/05-compilation-and-runtime/07-reactivity-and-staging-theory.md)** — Formal `ChangeStratum` lattice, closed-form admission rules, and four-axis `ReactivityProfile` specification.
- **[Interleaved Check & Partial Evaluation (`design/05-compilation-and-runtime/02-interleaved-check-pe-dag.md`)](https://github.com/ZedPL/zedc/blob/main/design/05-compilation-and-runtime/02-interleaved-check-pe-dag.md)** — Fact-level `CompileDag` zero-duplication scheduling.
- **[Inverse-Futamura Live Evolution (`design/05-compilation-and-runtime/08-inverse-futamura-and-live-evolution.md`)](https://github.com/ZedPL/zedc/blob/main/design/05-compilation-and-runtime/08-inverse-futamura-and-live-evolution.md)** — Live code upgrades and state migration via partial evaluation.
