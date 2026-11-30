Zed is a general-purpose programming language built on a single premise: **a program's source code directly expresses its acyclic data dependency graph**. Every value is written once and read only after it is complete; the only thing that orders two computations is one value depending on another. From that single rule, the compiler parallelizes ordinary code across cores without threads or locks, reclaims memory without a tracing garbage collector or manual lifetime annotations, recomputes only what changed when inputs or source code edit, and produces bit-identical results at any core count by default.

Around that core, Zed eliminates entire classes of everyday bugs and security flaws statically, without forcing programmers to write proofs or leave familiar syntax behind. Everything in Zed is explicit and behaves the same in every context: there are no implicit numeric conversions, no operator overloading, no null, and no unchecked exceptions. A minimal Zed program is already statically typed, parallel, memory-managed, and deterministic before you write a single annotation. Everything added on top—written types, domain refinements, physical units, laws, proofs, cost bounds, opt-in quantization, or hardware placement—is an optional layer that can check or accelerate a program without silently altering its meaning.

This essay explains why Zed exists and how its mechanisms fit into one unified architecture, from the seven-generator pure calculus beneath the surface to the interleaved compilation DAG, verifiable optimization certificates, and self-hosting compiler.

## Contents

1. [One Premise, One Calculus: Values, Morphisms, and the 7-Generator Core](#1-one-premise-one-calculus-values-morphisms-and-the-7-generator-core)
2. [Pause-Free Memory Management: Exact Reference Counting and Perceus Reuse](#2-pause-free-memory-management-exact-reference-counting-and-perceus-reuse)
3. [Set-Theoretic Types, Refinement Domains, and Total Failure Handling](#3-set-theoretic-types-refinement-domains-and-total-failure-handling)
4. [Numbers, Bit-Identical Reductions, and Opt-In Quantization and Approximation](#4-numbers-bit-identical-reductions-and-opt-in-quantization-and-approximation)
5. [State, Time, and Incrementality: Generations, Ports, and DBSP Streams](#5-state-time-and-incrementality-generations-ports-and-dbsp-streams)
6. [The Interleaved Check and Partial-Evaluation Compilation DAG](#6-the-interleaved-check-and-partial-evaluation-compilation-dag)
7. [Units, Facets, Security, and Vulnerabilities That Cannot Occur](#7-units-facets-security-and-vulnerabilities-that-cannot-occur)
8. [Cost Bounds, Laws, Proofs, Tests, and Verifiable Optimization](#8-cost-bounds-laws-proofs-tests-and-verifiable-optimization)
9. [Grammars, Symbolic Math, Foreign Interop, Targets, and Self-Hosting](#9-grammars-symbolic-math-foreign-interop-targets-and-self-hosting)
10. [Intentional Non-Goals of Zed](#10-intentional-non-goals-of-zed)

---

## 1. One Premise, One Calculus: Values, Morphisms, and the 7-Generator Core

### Removing the mutable place

Most programming languages let code read the *current* value of a mutable variable. That single capability creates a cascade of complexity: which write a read sees depends on execution order and timing, so the program's real data dependencies stay hidden until run time. Compilers and out-of-order CPUs spend enormous effort trying to rediscover the parallelism the source text serialized away, while programmers reintroduce concurrency by hand with threads, locks, and async runtimes—bringing along data races and deadlocks the underlying computation never had.

Zed removes mutable places completely. Every binding names one immutable value. Inside a loop, each step's bindings belong to that step rather than overwriting a shared slot. When multiple computations contribute to the same key, an explicit combining operator merges them:

```zed
hist: int ->? int with reducer((+));
// Each word pushes 1 to its length's bucket; (+) merges contributions once all pushes finish.
for w in words { hist[w.len] <- 1; };
```

With mutable places gone, the source text directly defines a directed acyclic graph (DAG) of values. Paths in the graph form a partial order; any two computations without a dependency path between them can run on separate cores simultaneously. Within a block, names are written above their uses for human readability, yet line order never constrains evaluation order. Data races cannot be expressed, and internal deadlocks cannot form because the value graph has no cycles. See [Solving the Multicore Dilemma](Solving-the-Multicore-Dilemma) for the full parallelization argument.

### Everything is a morphism

In most languages, arrays, maps, sets, structs, blocks, functions, loops, and streams are separate constructs with separate rules and standard-library APIs. Zed unifies them into one semantic object: a *morphism* `K -> V`, a map from a tracked key domain `K` to values `V`. Familiar forms differ only in what their keys are and whether entries are stored or computed on demand:

| Surface form | Morphism reading |
|---|---|
| `42` | `() -> int`, a scalar value (map from the unit key) |
| `[a, b, c]` | `int[0..<3] -> T`, a contiguous sequence keyed by range |
| `{ "a" -> 1 }` | a finite key-value map from `"a"` to `1` |
| `{ "a", "b" }` | a set: a map sending each element to itself |
| `{ x = f(a); y = g(b); }` | a block: a map from local names to values |
| `double(positional x) = x * 2` | a function: a map computed on demand |
| `for i in D { ... }` | a loop: a map from `D` to each iteration's result |
| a loop variable over time | a map from generation step numbers to values |
| a stream | a map over an unbounded, ordered sequence of wave keys |
| the whole program | a map from its input ports to its output ports |

Calling a function and indexing a collection are the same lookup operation. A two-parameter function is a map of maps, so `f(x, y)` is `f[x][y]`, and struct field access `p.x` is `p[#x]`:

```zed
add(positional a, positional b) = a + b;
inc = add[1];                                  // partial application: b -> add(1, b)
greet(positional name: Utf8String, punct = "!") = "Hello, ${name}${punct}";
hello = greet("Al", ...);                      // fixes name, leaves punct open
```

Because every collection shares this shape, one small vocabulary (`map`, `where`, `group`, `join`, `sort`, and the reduction operator `><`) works uniformly across arrays, maps, struct fields, loop histories, and streams. Every value also carries a *keypath*—the chain of keys across loop indices, collection keys, step numbers, and input waves that produced it. Keypaths unify provenance, incremental recomputation keys, and distributed data partitioning. Cyclic data structures (such as arbitrary graphs) are written as maps from identifiers to nodes (`Id ->? Node`), so looking up a missing node returns `#notFound` and dangling pointers cannot exist.

Combining two collections is likewise one morphism rule. Given two maps, every key falls into one of three regions: left-only, shared, or right-only. A join specifies per region whether to keep it, drop it, or require the checker to prove it empty. Concatenation, `zip`, set difference, and inner/left/right/outer joins are all cases of that single rule. Because a loop doing keyed lookups elaborates to the same IR as a join, the compiler freely executes either as a hash join or a nested loop according to cost, and builds secondary key indexes only when keyed lookups demand them.

### The 7-generator pure calculus

Beneath the surface syntax, the entire language lowers into **seven pure generators** over an acyclic Regionalized Value State Dependence Graph (RVSDG) intermediate representation called **ZIR**:

1. **`fam`** — construct a lazy, demand-driven family (morphism) over a key domain.
2. **`reindex`** — rearrange keys (`map`, `rekey`, `group`, slicing, projection) subject to keypath integrity.
3. **`discard`** — restrict or truncate a domain; unreferenced subgraphs prune cleanly.
4. **`fold` (`><`)** — merge multiple values onto one key using an operator whose algebraic laws are checked.
5. **`fix`** — monotone information-ordered fixpoint iteration (recursion, dataflow equations, transitive closure).
6. **`gen`** — time-ordered generational iteration (`loop`, sliding history windows, waves).
7. **`port`** — ordered interaction with the external world (I/O, clocks, files, sockets, stores, processes).

ZIR has no basic blocks and no raw control-flow back edges: conditionals, loops, and recursive groups are structured regions with typed value edges (carrying types, domains, aliasing, and facets) and linear state edges (ordering ports). Every ZIR node has an alpha-invariant BLAKE3 content address computed from its canonical form, enabling deduplication, build caching, library distribution without re-checking source, and independent certificate verification.

### Remapping without silent collisions

Changing a collection's keys in a way that could map two values onto the same key is a compile error, never a silent last-write-wins overwrite. Suppose `revenue` is keyed by `region -> day -> sku -> r`. Dropping `sku` collapses multiple products onto one `(region, day)` pair and is rejected unless you keep the distinguishing key, discard the values, or specify an explicit reduction with `><`:

```zed
// Compile error: two skus can land on one (region, day) keypath
// daily = revenue as (region -> day -> sku -> r) into (region -> day -> r);

// Accepted: colliding values combine explicitly with (+)
daily = revenue as (region -> day -> sku -> r) into (region -> day -> sku >< (+) -> r);
```

A fixed, decidable catalog of one-to-one key transforms (such as keeping the original index as an inner key: `byLower = words into (w.lower -> i -> w);`) needs no reducer. Anything outside the catalog produces a deterministic rejection listing every valid resolution: retain the key, supply a reducer, prove injectivity, or group into `#collision` on duplicates. Because reduction is the only operation that merges values, concurrent writes to a key can never race.

---

## 2. Pause-Free Memory Management: Exact Reference Counting and Perceus Reuse

In mainstream languages, automatic memory management forces an unpleasant choice: a tracing garbage collector with latency pauses and memory overhead, or manual ownership and lifetime annotations (`&'a mut`, borrow-checker gymnastics) across every signature.

Zed avoids both because the value graph is **acyclic**. On an acyclic graph, reference counting is exact—reference cycles cannot form among heap values, so no tracing collector and no cycle detector are needed:

- **Static last-use drops and borrow inference:** Where the dependency graph reveals a value's exact last reader statically, the compiler inserts a direct release or passes the value borrowed without touching any reference count.
- **Unboxed scalars by domain proof:** Whenever the domain checker proves an `int` fits inside a machine word (for instance `int[0..=1_000_000]`), it unboxes cleanly to an immediate 64-bit register with zero heap allocation and zero reference-count traffic.
- **Perceus refcount-1 in-place reuse:** When a value is consumed at its last use (reference count `1`) and a new value of matching layout is constructed—such as updating a struct with `with`, patching a persistent vector, or stepping a loop frame—the runtime reuses the memory slot directly in place with zero allocation and zero copying.
- **Constant-stack iterative release:** Dropping deeply nested structures (such as a 100,000-node tree or chain) runs an explicit iterative worklist in constant stack space, eliminating stack-overflow crashes on drop.
- **Share-analyzed RC:** Values that never escape to another worker thread use non-atomic reference counts; atomic operations are emitted only on edges proven to cross thread boundaries.

Memory safety is therefore automatic, pause-free, deterministic, and completely invisible in the surface syntax.

---

## 3. Set-Theoretic Types, Refinement Domains, and Total Failure Handling

### Types are sets of values

In Zed, a type is a set of values combined by union (`|`), intersection (`&`), and difference (`\`). Subtyping is semantic set inclusion: `A` is a subtype of `B` if and only if `A & !B` is empty. There is no nominal inheritance hierarchy to maintain.

Structs are structural records with width subtyping and pure functional updates (`with { ... }`). Methods are ordinary functions invoked via uniform call syntax (UFCS), and a method that updates a receiver returns the next value ahead of its result (`c', v = c.bump(3);` or shorthand `v = c*.bump(3);`). Parameters are named by default unless marked `positional` (single-parameter functions accept either form), and any plain two-parameter function can be written infix with `~name~`:

```zed
struct Point { x: int, y: int }
plus(a: Point, b: Point) = Point(x: a.x + b.x, y: a.y + b.y);
shifted = p ~plus~ delta;
updated = p with { x: p.x + 1 };
```

Conditionals (`if`, `is`, `match`) narrow types directly by set arithmetic: testing `v is T` narrows the true branch to `old & T` and the false branch to `old \ T`. Every `match` is checked for exhaustiveness via semantic emptiness and rejects missing cases with a concrete counterexample witness.

### Failure is a value: handle it or carry it

Null pointers and unchecked exceptions fail at run time when a caller forgets a check. In Zed, every partial operation declares its failure outcomes directly in its return union using named *atoms* such as `#divByZero`, `#outOfBounds`, `#notFound`, or `#parseError`:

```zed
(div) : ((int, int \ 0) -> int) & ((int, 0) -> #divByZero)
```

If the checker proves the divisor excludes `0`, `a div b` has type `int`. If `0` remains possible, `#divByZero` stays in the result type. Array indexing `a[i]` works identically: `#outOfBounds` disappears when `i` is proved in bounds, and stays otherwise.

Unhandled failure atoms bubble automatically into the enclosing function's result type, and callers handle them explicitly by naming the atom with `else #atom -> fallback` or `match` (bare `else` without naming the failure atom is disallowed so new failure modes can never be silently swallowed):

```zed
port = parse(text)?.server?.port else (#parseError | #notFound) -> 8080;
```

An expression proved to fail for every input (such as dividing by a value proved equal to `0`) is a compile-time error. A programmer-written `#bug("...")` invariant marker is deleted wherever the checker proves the branch unreachable; any surviving `#bug` draws a warning in default builds and fails `zedc build --strict`.

### Tractable $O(n \log n)$ domains and deterministic structural refusal

Zed's constraint store tracks unbounded integer intervals, IEEE `totalOrder` floating-point intervals, modular congruences (`aZ + b`), finite sets, collection lengths, and a tractable $O(n \log n)$ relational fragment (difference constraints, two-variable UTVPI octagons `±x ± y <= c`, and acyclic linear systems) solved via Bourdoncle weak topological order (WTO).

Full Presburger integer arithmetic and arbitrary Boolean-combination emptiness are worst-case exponential. Rather than hiding arbitrary millisecond timeouts or input-size cutoffs that make type checking flaky across machines, Zed obeys a strict algorithmic rule: **solve the largest provably exact $O(n \log n)$ fragment and deterministically refuse inputs outside it**, reporting the exact structural cause and a menu of repairs (narrow a domain, split a constraint, or attach a kernel-checked `proof { }`). Every check therefore has three explicit outcomes—**proved**, **refuted with a witness**, or **undecided**—and never treats "undecided" as proved or false. Every compiler pass is verified under `1x`-vs-`8x` scaling benchmarks on both retired CPU instructions and allocated heap bytes.

### Error messages that show verified fixes

Every diagnostic reports four parts: the exact cause, the derivation trace showing how facts reached the failing site, types printed in standard Zed syntax, and a closed menu of replacement snippets that **the compiler has already run through the checker** to confirm they compile at that site:

```zed
twice(x: int) = x * 2.0;
```

```text
error: A decimal literal is never an `int`: `x : int * 2.0`. Try `twice(x: int) = x * 2` instead.
```

Placing a `?` hole anywhere an expression, type, guard, or proof belongs asks the compiler for the expected type and every in-scope binding that fits.

---

## 4. Numbers, Bit-Identical Reductions, and Opt-In Quantization and Approximation

### Exact integers and rationals; tracked floating-point rounding

Fixed-width integer overflow is a perennial source of silent corruption and exploits. A Zed `int` has arbitrary precision and never overflows; its tracked range selects the machine width automatically (`int[0..=255] + int[0..=255]` yields `int[0..=510]`, fitting unboxed in 16 bits). Exact arbitrary-precision rationals (`rat`) are built in as well. Fixed-range `@checked` integer and float types surface `#overflow`, `#NaN`, and `#inf` explicitly as failure atoms instead of wrapping silently.

Zed performs zero implicit numeric conversions: `x: f64 = 9007199254740993;` is rejected because `f64` cannot hold `2^53 + 1` without rounding, and `1 / 2` is rejected unless you state the carrier (`1r / 2` for exact rational one-half, or `1.0 / 2.0` for `f64`). Floating-point rounding is tracked statically by the `inexact()` flow facet, so code demanding exact binary floats rejects rounded inputs at compile time:

```zed
exactSum = 0.5f64 + 0.25f64;        // 0.75, exact: no inexact() facet
rounded  = 0.1f64 + 0.2f64;         // 0.30000000000000004 with inexact()
twice(x: f64 with inexact(false)) = x * 2.0;
// bad = twice(rounded);            // Compile error: rounded value reaches inexact(false) parameter
```

Instead of ambient mode-flipping flags that break context independence, float hazard safety uses refined types (`f64[nonNaN]`, `f64[finite]`) and `@checked` carriers so every operation has one meaning everywhere. Complex numbers, quaternions, octonions, and shape-checked tensors `[T; d1, ..., dk]` are built into the numeric prelude.

### Parallel reductions and bit-identical floats

To parallelize `xs >< op` across CPU cores, the checker proves algebraic laws (associativity, commutativity, idempotence, identity) directly from `op`'s definition—even for user-defined functions—and rejects invalid reductions with a concrete counterexample (e.g., `((a, b) -> a - b)` fails associativity at `(0, 0, 1)`). Stateful left folds whose transitions compose associatively (such as maximum-prefix-sum over the `(max, +)` semiring) automatically synthesize into parallel $O(\log n)$-depth prefix scans.

Because IEEE 754 floating-point addition is not associative, naive parallel summation varies by thread count. By default, Zed evaluates every floating-point reduction over a **canonical balanced binary tree** determined solely by input length, delivering **bit-identical results across 1, 8, or 128 cores** at logarithmic parallel depth, with no hidden FMA contraction and correctly rounded elementary functions. When you explicitly want a different point on the accuracy-versus-speed curve, you write it directly on the reduction:

```zed
total   = readings >< (+);               // canonical tree: bit-identical at every core count
precise = readings >< (+) compensated;   // Neumaier compensated summation on the canonical tree
fast    = readings >< (+) unordered;     // schedule-dependent speed; variation recorded in the type
```

### Opt-in quantization, integerization, and fast approximations

Strict IEEE 754 `f64`/`f32` (and exact `int`/`rat`) is Zed's inviolable default everywhere. At the same time, modern hardware—from Blackwell GPUs and AVX-512/AMX/SME CPUs to WebAssembly SIMD128 and FPU-less microcontrollers—delivers 8× to 100× higher throughput and bandwidth on low-precision integer, fixed-point, microscaling float, and approximate transcendental units. Rather than exposing an unsafe global `-ffast-math` switch, Zed provides three orthogonal, explicitly opted-in mechanisms:

1. **Monotone precision-contamination facet:** Extending `inexact` into a flow lattice (`#exact < #ieee < #approx < #quantized`) prevents approximate or quantized values from ever silently leaking into exact or strict-IEEE code.
2. **Statically error-bounded `@approx(relErr:, absErr:)` for general matmul and non-matmul code:** Generalizing fast approximations beyond matrix multiplication to `exp`, `log`, `sin`, `cos`, `tanh`, `sigmoid`, `gelu`, `softmax`, `sqrt`, `rsqrt`, division, and compound pure expressions. Using `zed-domains` input intervals and symbolic differentiation, the compiler verifies worst-case error bounds statically (in the style of FPTaylor and Daisy) and lowers to the fastest compliant target sequence—vectorized Remez minimax polynomials, SIMD lookup tables (`PSHUFB`/`VPERMB`/`TBL`), Newton-Raphson refinement, shift-add CORDIC on FPU-less MCUs, or **provably overflow-free `Fixed(m, n)` Q-format auto-integerization** where `zed-domains` proves every intermediate width safe from overflow.
3. **Explicit storage quantization and verified GPU `fp64` emulation:** First-class `Fixed(intBits, fracBits)` (exact deterministic scaled integer semantics) and `Quant(elem, scale, rounding)` descriptors cover `i1` (binary XNOR-popcount), `1.58-bit` ternary (`{-1, 0, +1}`, BitNet-style zero-multiply LUT kernels), `i2`, `i4`, `i8`, `fp4`/`fp6`/`fp8`/`fp16`/`bf16`, OCP Microscaling (`MXFP4`/`MXFP6`/`MXFP8` with `E8M0` scales), Blackwell `NVFP4`, and explicitly seeded deterministic stochastic rounding (`#stochastic(seed:)`). On AI-focused GPUs where native `fp64` throughput is starved, opt-in CRT-based Ozaki II emulation (`arXiv:2609.37693`) accelerates `fp64` matrix multiplication up to 83× using `INT8`/`FP8`/`FP6`/`FP4` matrix units, guarded by verified hardware accumulator capabilities and optional static row-range proofs.

---

## 5. State, Time, and Incrementality: Generations, Ports, and DBSP Streams

### Loops are values over generations

A Zed loop describes one step from the previous frame (`x`) to the next (`x'`), seeded at step 0 by `initial`:

```zed
sim = loop t {
  while t < maxSteps;
  initial pos = p0;
  initial vel = v0;
  pos' = pos + vel * dt;
  vel' = vel + a(pos) * dt;
  until pos'.x > bound;
};
```

The loop itself is a value: `sim.pos` is the final state, `sim::frames` is the step-indexed history (`Frame | #outOfBounds`), and `sim::len` is the step count. Early exits via `break;` evaluate cleanly on upstream-closure checkpoints so partially computed updates never leak or commit. Storage follows demand per variable: if nothing reads `sim::frames` and every read of `pos` finishes before `pos'` writes, the sliding window shrinks to zero and updates overwrite in place via Perceus reuse.

### Ports are the sole boundary with the outside world

Files, standard streams, clocks, sockets, databases, and child processes enter a Zed program exclusively through explicit *ports*; everything outside ports is pure. Execution begins at `main(m: MainArgs)`, and two operations on the same port must either commute or be ordered by data dependency or `@after`:

```zed
main(m: MainArgs) {
  m.stdout <- "Hello, world!";
}
```

Because ports are ordinary values, tests substitute any port with plain data without a mock framework:

```zed
late(positional deadline: Instant) -> bool = now().s > deadline.s
  test with now = () -> Instant(s: 3600r) {
    Instant(s: 3599r) -> true,
    Instant(s: 3600r) -> false
  }
```

Persistent tables (`store(...)` checked against SQL schemas at build time), lossless layered codecs (`m.stdin::bytes.via(utf8Text().then(json(Event)))`), and operational resilience policies (`retry`, `hedge`, `breaker`, `rate`, `bound`, `timeout`) attach directly to ports. The checker rejects `retry` on non-idempotent operations, sizes every internal queue directly from the dependency graph (confining back-pressure strictly to external ports), and launches child processes directly from argument arrays with no shell.

### DBSP incremental streams, waves, and live edits

Because values are immutable facts keyed by keypath and generation, Zed unifies batch computation, streaming pipelines, spreadsheets, and reactive applications under one DBSP-inspired incremental engine:

- **Algebraic delta fast path:** Collections lift internally to signed integer-weighted Z-sets; linear operators (including `map`, `where`, and `group`) incrementalize to themselves, joins incrementalize via bilinear delta rules, and group-invertible folds update in $O(1)$ per edit ($O(\log n)$ via augmented PAM trees for associative non-invertible folds).
- **Content-addressed `@memoized` dirty cones:** User functions escapes fall back to BLAKE3 fact-addressed memoization (freed cleanly at `@memoizationArena` boundaries—no arbitrary LRU eviction) with compare-before-propagate cutoffs. Every incremental result is guaranteed identical to from-scratch recomputation.
- **Live code edits (`Replay` and `Continue`):** A saved source edit arrives as an input wave. Under *Replay*, the runtime re-evaluates only the dirty cone over recorded port inputs (comparing prior outputs rather than re-emitting them); under *Continue* (for long-running services), compatible generation frames carry forward automatically while type-changed frames either run a type-checked `--migrate` function or restart cleanly along their dependent cone.

---

## 6. The Interleaved Check and Partial-Evaluation Compilation DAG

### One evaluator replaces macros, templates, and `constexpr`

C has preprocessor macros; C++ and Rust maintain separate restricted compile-time dialects (`constexpr`, `const fn`, proc macros). Zed has one evaluator (`mix`) for build time and run time alike. Any pure, checked expression whose inputs are known at build time—constant arithmetic, schema readers (`types = protobuf("schema/orders.proto"); type Order = types.Order;`), or generic type inspection (`T::shape`, `T::fields`)—evaluates directly at compile time and specializes away. The standard JSON decoder is ordinary Zed code over `T::shape`; for a concrete `struct User`, `mix` erases all generic dispatch into a dedicated decoder with no intermediate tree:

```zed
struct User { id: int, name: Utf8String }
u: User | #parseError(..) = Json.decode(text);
ok: User | #parseError(..) = Json.decode("{\"id\": 5, \"name\": \"John\"}");   // folds at build time
```

Programs invoke the exact same specialization machinery at run time via `compile` (turning an interpreter for a regex, query, or rule set into native machine code keyed by content hash). Explicit deterministic work (`W`) and memory (`M`) switches decide only whether a static call runs at build time or remains in the residual program—never changing program meaning.

### Why checking and partial evaluation form one interleaved DAG

In a language with both static domain checking and general partial evaluation, compilation **cannot** be a linear `Check -> PE` or `PE -> Check` pipeline:

- **Partial evaluation unlocks static checking:** Evaluating `n = f(40)` to `8` (tightening an abstract bound `3..=9`) discharges `i: int[0..<n]`, eliminates `#outOfBounds` and `#divByZero`, and unboxes integers to machine words; evaluating `protobuf("orders.proto")` defines `type Order` before downstream code can typecheck; evaluating `T::shape` prunes dead union arms before checking heterogeneous field accesses.
- **Static checking unlocks partial evaluation:** `mix` never executes unchecked, impure, or non-terminating code; checking proves soundness, purity, and termination admission, narrows dynamic variables to constants (`if x == 5` yields singleton `5`), collapses unreachable branches, resolves overloaded callees, and establishes finite domains ("The Trick") for specialization.

Running the whole checker first under loose bounds and then re-checking after partial evaluation would duplicate work across every alternating layer. Instead, Zed compiles every program on a **single fine-grained, fact-level compilation DAG (`CompileDag`)** governed by a **zero-duplication PE-blocker barrier**:

```mermaid
flowchart TD
    R["Resolve & Signatures"] --> C1["Check pure helper f\n(PE-quiescent: checked ONCE)"]
    C1 -->|authorizes pure total call| P1["PE: eval n = f(40) -> 8"]
    P1 -->|releases downstream cone| G["GuardSelect: if n < 10"]
    G -.->|pruned: NEVER checked| DEAD["Dead else arm (skipped)"]
    G -->|n = 8 known| C2["Check square(7) against int[0..<8]\n(checked ONCE, #outOfBounds discharged)"]
    C2 -->|authorizes| P2["PE: eval last = square(7) -> 49"]
    P2 --> C3["Check & elaborate consumers -> ZIR -> Native"]
```

- **Iterable facts** (`Sig`, recursive/loop `Domains`, `Effects`, on-demand `Cost`) solve once per SCC via WTO fixpoint iteration.
- **Once facts** (`CheckNode`, `GuardSelect`, `Eval`, `Spec`, `Elab`, `Codegen`) run only when all upstream dependencies are final **and** no unexecuted PE node can still touch their inputs, types, or enclosing guards.
- Because newly unlocked PE nodes execute eagerly ahead of higher-rank checker nodes, every check node executes **at most once per specialization instance** in $O((V + E) \log V)$ scheduling time, across arbitrarily many alternating layers. Any true cycle through a `Once` node (such as a type bound depending on the evaluation of a definition checked against that same bound) is caught via Tarjan SCC and deterministically rejected with the shortest cycle witness.

---

## 7. Units, Facets, Security, and Vulnerabilities That Cannot Occur

### Physical units and unified facets

Units of measure, taint, sort order, layout hints, and numeric precision are all instances of one mechanism—well-typed *facets* (`Facet(E, V)` and `Reduction(E, R, V)`) checked uniformly alongside types. Physical units track rational exponents over base dimensions (`ℚⁿ`) with lossless compile-time rescaling, distinct quantity kinds (so torque and energy cannot be added), and affine temperature rules:

```zed
noon = 20.0f64 with units("°C");
morning = 12.5f64 with units("degC");
rise = noon - morning;                 // 7.5 with units("K")
absolute = noon.to("K");               // 293.15 with units("K")
// bad = morning + noon;               // Compile error: cannot add two affine point readings
```

Dropping a removable facet must be written explicitly with `without`, and the checker verifies the value actually carries the facet being removed (`"${n without units("m")}"`).

### Taint, constant-time crypto, and hash-pinned dependencies

Untrusted inputs carry a monotone taint facet (`#clean < #untrusted`) that propagates through both data and control flow until cleared by a declared `@sanitizer`, stopping SQL and command injection statically. Functions marked `@cryptosafe(#secret)` are verified down to machine instructions so no branch, memory address, allocation size, or variable-time instruction depends on `#secret` values, and secret buffers and registers are wiped on return:

```zed
type SecretByte = u8 with taint(#secret);
@cryptosafe(#secret)
tagsMatch(expected: [SecretByte; 16], got: [SecretByte; 16]) =
  (0..<16).map(i -> bitXor(expected[i], got[i])) >< bitOr == 0;
```

Third-party imports are pinned by canonical BLAKE3 `@hash` lockfiles (`zed.pins`) and receive zero ambient access to files, networks, stores, or foreign libraries unless explicitly granted in `zed.manifest`. Updating a dependency diff-checks every exported type, proof grade, and port capability and re-runs the prior version's test tables.

### Vulnerabilities that cannot occur in Zed

MITRE's Common Weakness Enumeration (CWE List Version 5.0, October 2026) catalogs 955 weaknesses, and the OWASP Top 10:2025 groups the major web-application risks. Excluding hardware, deployment, and process entries outside a language's control, 434 entries concern what a program does. Of those, **166 cannot be written in Zed at all**, and another **81 require an explicit, searchable source escape** (foreign code, declared taint/secrets, or an explicit trust waiver rejected by `zedc build --strict`).

The table lists classes of vulnerability behind well-known attacks, each with example CVEs, and the Zed rule that prevents it:

| Vulnerability | CVEs | Why it cannot happen in Zed |
|---|---|---|
| Out-of-bounds read (CWE-125) | Heartbleed (CVE-2014-0160): OpenSSL copied up to 64 KB of memory past a heartbeat record into its reply, leaking private keys and passwords | This class of vulnerability is impossible in Zed, and checked when the program is compiled: either the checker proves `i` is in range, or the type of `a[i]` includes `#outOfBounds` and the checker requires the program to handle a miss. No Zed program reads raw memory addresses; only foreign code can. |
| Out-of-bounds write and heap overflow (CWE-787, CWE-122) | The libwebp overflow (CVE-2023-4863), exploited through crafted images; sudo's "Baron Samedit" heap overflow (CVE-2021-3156), caused by an off-by-one error in argument parsing | These classes of vulnerability are impossible in Zed, by the same compile-time rule: a write names a key, and either the checker proves the key is in the domain, or the write yields a failure value that the program must handle. No write can reach a neighboring object. |
| Use after free, double free and uninitialized use (CWE-416, CWE-415, CWE-457, CWE-908) | The Internet Explorer use after free (CVE-2014-1776), exploited before a patch existed | These classes of vulnerability are impossible in Zed. A program's data dependency graph is determined statically and must be acyclic ([The Fundamental Principle](Solving-the-Multicore-Dilemma#the-fundamental-principle)). No operation runs before its inputs are complete, so nothing is read uninitialized. Because the graph is acyclic, reference counting is exact and values release only after their last reader finishes ([Memory without a garbage collector](Solving-the-Multicore-Dilemma#memory-without-a-garbage-collector)). Only a foreign pointer marked `@borrowed` can outlive its owner. |
| Null pointer dereference (CWE-476 in OWASP A10:2025) | Linux kernel CVE-2009-2692: a socket operations table left out a function pointer, so the field was NULL, and calling it gave a local user root privileges | This class of vulnerability is impossible in Zed: there is no null. Absence is a typed atom such as `#none` or `#notFound` that the compiler requires the program to handle explicitly. |
| Integer overflow and wraparound (CWE-190, CWE-191, CWE-680) | The BEC token (CVE-2018-10299): `batchTransfer` multiplied a recipient count by an amount, the product wrapped to zero, and the balance check passed while 2^256 tokens were created | These classes of vulnerability are impossible in Zed: `int` has arbitrary precision and cannot overflow, and its range is tracked at compile time. In a `@checked` fixed-range type, any operation that may leave the range includes `#overflow` in its result type and must be handled; no value silently wraps. |
| Race conditions (CWE-362 in OWASP A06:2025, CWE-366) | Dirty COW (CVE-2016-5195): a race in the Linux kernel's copy-on-write handling let any local user write to read-only files that user could read | These classes of vulnerability are impossible in Zed: no value is mutated in place. Multiple contributions to one key merge only through a declared reducer, and operations on one port must commute or be ordered by data dependency. |
| Type confusion (CWE-843, CWE-704, CWE-681) | Chrome's V8 engine (CVE-2021-30551), exploited to corrupt the heap from a web page | These classes of vulnerability are impossible in Zed: no cast reinterprets raw bits, no number converts implicitly, and every type test narrows via sound set arithmetic. |
| OS command injection through a shell (CWE-78; OWASP A05:2025) | Shellshock (CVE-2014-6271): Bash ran commands appended to function definitions in environment variables, reached through web servers that ran CGI scripts | This class of vulnerability is impossible in Zed: child processes start from an explicit argument array with no shell, so program-constructed text never passes through a shell parser. |
| Deserialization of untrusted data (CWE-502; OWASP A08:2025) | Oracle WebLogic (CVE-2015-4852): a serialized Java object in a network message ran arbitrary commands through classes in Apache Commons Collections | This class of vulnerability is impossible in Zed: there is no runtime reflection. Every decoder specializes at build time to construct only the static target type, and input bytes can never name a type or code to execute. |
| Changing fields chosen by input (CWE-915 in OWASP A08:2025, CWE-470 in OWASP A05:2025) | Spring4Shell (CVE-2022-22965, filed by NVD as CWE-94): request parameters followed `class.module.classLoader` to Tomcat's logging settings and wrote a web shell | These classes of vulnerability are impossible in Zed: struct fields are fixed by the static type, decoders populate only declared fields, and no runtime string can select a field or class. |
| Format string from input (CWE-134) | sudo (CVE-2012-0809): the program name was passed into a `vfprintf` format string, allowing `%n` to write to memory | This class of vulnerability is impossible in Zed: no function interprets runtime text as a format string. String interpolation `"${x}"` desugars at compile time into `++` and explicit conversions. |
| Malicious code in a dependency (CWE-506; OWASP A08:2025) | The xz backdoor (CVE-2024-3094), hidden in release tarballs and inserted during the build | A dependency can do nothing the manifest does not grant: it has no port, foreign call, or build step of its own unless granted. Imports are pinned by content hash, the checker never runs untrusted user build scripts, and re-pinning reports every changed export or port capability. |
| Timing that reveals a secret (CWE-208) | Lucky Thirteen (CVE-2013-0169): the time that TLS/DTLS CBC padding checks took to reject malformed records leaked plaintext | This class of vulnerability is impossible in code marked `@cryptosafe(#secret)`: no branch, memory address, allocation size, or variable-time instruction may depend on a `#secret`-tainted value, verified down to machine code. |

The same rules eliminate division by zero (CWE-369), non-exhaustive `match` and switch fallthrough (CWE-478, CWE-484), assignment in conditions (CWE-481), duplicate keys in literals (CWE-462), and ungranted remote/local capability escapes (CWE-829).

---

## 8. Cost Bounds, Laws, Proofs, Tests, and Verifiable Optimization

### Cost bounds, termination, and build tiers

On every build, the checker reports termination and peak-live-memory verdicts per definition (with concrete diverging witnesses such as `n = 1` for `halve(n - 2)` when `n: int`). Where demanded by `f::cost`, `@cost`, `@noalloc`, `@preallocated`, or `@stack`, the compiler derives symbolic asymptotic work and depth bounds over input sizes and rejects violations:

```zed
// Compile error: derived cost is O(n ^ 2), exceeding @cost(O(n))
@cost(O(n))
table(positional n: int[0..]) = for i in 0..<n { for j in 0..<n { i * j } };
```

Three clear build tiers govern enforcement:
- **`zedc build`** (default): rejects type, range, collision, and explicit law/claim failures; warns on surviving `#bug`, unbounded memory, unisolated foreign calls, `@assume` waivers, or undetermined termination.
- **`zedc build --strict`** (production): turns every warning except intentional long-running service loops into a hard compile error.
- **`zedc build --total`** (contracts, real-time, hardware synthesis): adds proved termination (structural recursion, inferred ranking measure, or explicit `@measure`/fuel) and finite timeouts on every wait.

### Laws, inline tests, and sealed proof checking

A `law` asserts a property for all inputs of its parameter types and is checked through a fixed, deterministic ladder (finite enumeration, polynomial/domain decision procedures, proved-law rewriting, structural/loop induction, case splits, bounded model checking, and written `proof { }` certificates checked by an isolated tiny-TCB proof kernel `zed-verify`):

```zed
law sixDivides(x: int) = (x^3 - x) mod 6 == 0;    // proved
law fourDivides(x: int) = (x^3 - x) mod 4 == 0;   // refuted at x = 2 (x^3 - x == 6)

@invariant(2 * s == i * (i + 1) && i <= n)
```

Lightweight unit tests sit right beside functions as input-output tables (`double(positional x) = x * 2 test { 0 -> 0, 2 -> 4 }`), paired with scope-exact branch coverage (`zedc cover`), full-domain checking over small types (`@exhaustive`), and automated mutation testing (`zedc test --mutate`).

### Algebra under the syntax and verifiable optimization

Category theory and abstract algebra govern Zed's optimizer while staying completely out of the surface syntax. Reductions are unique homomorphisms out of lists or bags; recursive `.fold` satisfies its unique fold equation (proving `size(mirror(t)) == size(t)` without manual induction); joins followed by reductions form semiring matrix products; and reverse-mode automatic differentiation is the transpose of the graph's edges.

Because algebraically equal programs can have very different costs, Zed's optimizer (`zed-opt`) applies proved algebraic laws, Weld-style loop/builder fusion, and congruence-closure e-graph equality saturation, selecting the lowest-cost plan according to the cost model. Critically, **the optimizer is untrusted**: every rewrite and fusion emits a compact certificate independently checked by the sealed **`zed-verify`** crate (which shares zero rewrite or solver code with `zed-opt`).

---

## 9. Grammars, Symbolic Math, Foreign Interop, Targets, and Self-Hosting

### Bijective grammars

One `grammar` declaration on a struct generates both its parser and its canonical printer, checking emission-disjointness statically so `T.parse(v.serialize) == v` holds by construction—for both text and endian-pinned binary wire formats:

```zed
struct Vec3 grammar { "(" x: f64 "," y: f64 "," z: f64 ")" }
v = Vec3.parse("(1.0, 2.0, 3.0)") else #parseError -> Vec3(x: 0.0, y: 0.0, z: 0.0);
s = v.serialize;
```

### Symbolic math and automatic differentiation over `::zir`

While `::source` exposes the raw concrete syntax tree (with comments and layout) for formatting and diagnostics, **`::zir`** exposes a declaration's canonical, name-resolved, hash-consed DAG as ordinary data. A symbolic algebra and automatic-differentiation library written in Zed performs simplification, differentiation, integration (`integral` returning kernel-verified antiderivatives or `#noClosedForm`), forward-mode `jvp`, reverse-mode `vjp`/`gradient`, and Hessian-vector products `hvp`—using parameter types directly as mathematical assumptions and surfacing non-differentiable kinks (`#notDifferentiable`) explicitly:

```zed
loss = ((w: [f64]) -> w.map(x -> x * x) >< (+))::zir;
g = gradient(loss);   // canonical ZIR for (w: [f64]) -> w.map(x -> x + x)
```

### Explicit, isolated C interop

Calling C never silently breaks Zed's safety guarantees. Pointer reads check alignment and nulls, ownership rules (`@borrowed`, `release`, `keeps`, `consumes`) are explicit, foreign calls restore Zed's pinned floating-point environment on return, and marking a foreign library `isolate: true` runs it in a sandboxed child process that turns crashes into ordinary `#signal` failure values. Exporting Zed libraries to C (`@export("c")`) uses a symmetric flat arena that preserves DAG sharing in $O(N)$ space rather than exploding shared graphs exponentially.

### One IR across every hardware target

Because ZIR preserves the dependency graph, static domains, algebraic laws, and cost expressions, one source program compiles across multicore CPUs (x86-64, ARM64, RISC-V), WebAssembly (including browser-hosted tooling and SIMD128 quantized LUTs), GPUs (with opt-in quantized, microscaling, and Ozaki II `fp64` kernels), distributed clusters (automatically splitting client/server RPC boundaries along keypath cuts), FPU-less microcontrollers (with provably overflow-free `Fixed(m, n)` auto-integerization and CORDIC), and `--total` hardware synthesis.

### Modular self-hosting (`Zed₀`)

Zed's compiler is built inside-out in strictly nested, independently verified language rings (`R0` through `R9`), starting from a lean 5-layer acyclic Rust host written in pure, value-to-value, flat-arena "Zed-esque" style so every crate ports 1-to-1 into Zed itself. Self-hosting completes when `stage1` (built by the Rust host) builds `stage2`, `stage2` builds `stage3`, `stage2` and `stage3` match byte for byte, and diverse double-compiling passes—at which point the Rust host retires and extra targets (Wasm, MLIR/LLVM, GPU, pure-Zed native lowering, and LSP tooling) are written once directly in Zed.

---

## 10. Intentional Non-Goals of Zed

A language is defined as much by what it refuses to add as by what it includes:

- **Classes, inheritance, and object identity.** Structs, structural interfaces, and uniform call syntax cover data modeling without duplicating concepts, and omitting object identity removes shared mutable state and data races.
- **User-defined operator overloading.** `+` and `*` mean the same thing in every file so readers never hunt for hidden definitions and the compiler can rely on algebraic laws for automatic parallelization.
- **General dependent types.** Arbitrary term equality inside types makes type checking undecidable and turns routine code into proof obligations; Zed's set-theoretic types, tractable $O(n \log n)$ refinement domains, and interleaved compile-time evaluation capture the practical safety wins while staying decidable and fast.
- **Viral effect annotations (`throws`, `async`, effect polymorphism).** Effect annotations cascade through every caller's signature on small internal changes. In Zed, external interaction enters exclusively through explicit ports, which are ordinary typed values.
- **Ambient mode-flipping flags (`-ffast-math`, global strict/unsafe toggles).** A function's meaning must be visible in its source text, never altered silently by a build flag or enclosing mode; precision tradeoffs are always explicit, localized, and error-bound checked.
- **A fixed lazy or strict evaluation strategy.** Unbounded default laziness causes unpredictable space leaks; strictness computes values nobody reads. Because Zed's semantics are order-independent, the compiler chooses demand-driven vs. eager evaluation by cost.
- **Surface-level category-theory jargon.** Monads, functors, and adjunctions stay inside the compiler's algebra and optimizer rather than becoming a prerequisite vocabulary for reading application code.
