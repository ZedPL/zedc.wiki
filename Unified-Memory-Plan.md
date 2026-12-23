# Unified Memory Plan (UMP) in Zed

Most compilers treat **reference-counting overhead elimination** and **cross-function collection or buffer deforestation** as completely unrelated subsystems. One team writes a local refcount peephole pass; another writes a fragile iterator or stream fusion pass; a third maintains escape analysis and scalar replacement; and none of them share a formal model or a certification boundary.

In **Zed**, those passes are projections of **one single compile-time partial evaluation plan** — the **Unified Memory Plan (UMP)** — operating over Zed's acyclic RVSDG IR (`ZirModule`) and explicit data-dependency graph (DDG).

- **Formal Specification:** [`design/05-compilation-and-runtime/10-unified-memory-plan.md`](https://github.com/ZedPL/zedc/blob/main/design/05-compilation-and-runtime/10-unified-memory-plan.md)
- **Companion Wiki Guides:** [Home](Home) · [Partial Evaluation](Partial-Evaluation) · [Zed Features](Zed-Features) · [Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing) · [Bootstrapping](Bootstrapping)

---

## Executive Overview: Allocation as Residualized Demand

In a pure, acyclic-DAG language where values cannot be mutated through shared aliases, every runtime heap allocation and every runtime Perceus reference-count check exists for at most two structural reasons:

1. **Temporal Bridging:** A value produced at step $`t_1`$ is observed at step $`t_2 \gt t_1`$ in an order, multiplicity, or random-access pattern that cannot be co-scheduled directly in SSA registers.
2. **Unresolved Dynamic Sharing:** A materialized heap object may have more than one live consumer whose relative lifetimes or update order are not statically decided.

The Unified Memory Plan assigns every ZIR SSA value $`v`$ a certified triple:

```math
\text{MemoryPlan}(v) \;=\; \big(\text{Materialization}(v),\; \text{Ownership}(v),\; \text{Algebra}(v)\big)
```

and drives $`v`$ as far **downward** in runtime cost as `zed-verify` can **independently certify in $`O(V + E)`$ linear time** (failing closed to standard dynamic Perceus on any unproven edge):

| Cost Tier | `Materialization(v)` | `Ownership(v)` | Runtime Heap & RC Cost |
| --- | --- | --- | --- |
| **Tier 0** | `Elided::FusedStream` | None (vanished) | `0 B` heap, `0 B` stack, `0` RC ops |
| **Tier 1** | `Elided::Scalarized` (SROA) | None (SSA registers) | `0 B` heap, `0 B` stack, `0` RC ops |
| **Tier 2** | `Placed::StackLocal` | `Unique` (frame-scoped) | `0 B` heap, `0` RC header word, `0` `free()` |
| **Tier 3** | `Placed::RegionArena` | Region-scoped | Bump allocation, $`O(1)`$ bulk release, `0` RC |
| **Tier 4a** | `Placed::Heap` | `Borrowed` | Existing heap block, `0` `Dup`, `0` `Drop` |
| **Tier 4b** | `Placed::Heap` | `Unique` ($`\text{rc} = 1`$) | `0` `rc == 1` checks, `0` CoW fallback, direct `drop_unique` |
| **Tier 4c** | `Placed::Heap` | `KnownShared` ($`\text{rc} \ge 2`$) | Branchless `rc -= 1`, `0` free branch |
| **Tier 4d** | `Placed::Heap` | `Dynamic` ($`\text{rc} \ge 1`$) | Standard Perceus RC & CoW |

```mermaid
flowchart TD
    ZIR["ZIR RVSDG Module + Perceus ModuleRcPlan"]
    P1["Axis I: Algebraic Fusion (Laws M1-M6)"]
    P2["Axis II: Inter-Procedural SROA & Stack/Region Placement"]
    P3["Axis III: StaticCard Lattice & Polyvariant RC Specialization"]
    CERT["Tiny-TCB zed-verify BLAKE3 Certificate (Fail-Closed O(V+E))"]
    CG["Cranelift JIT / AOT + Unconditional rc==1 C-ABI Shims"]
    ZIR --> P1 --> P2 --> P3 --> CERT --> CG
```

---

## Part I — Static Partial Evaluation of Perceus Reference Counting (`UMP-1A`, `UMP-1B`, `UMP-2`)

When a value must materialize on the heap (`Placed::Heap`), standard Perceus still pays for defensive runtime checks on every linear update (`load rc; cmp rc, 1; jne cow_clone`), every reuse site (`TryReuse`), every field take (`DismantleTake`), and every `Drop` (`dec rc; jz slow_free`). **Static Perceus Partial Evaluation** eliminates those checks whenever uniqueness or sharing is statically decidable.

### 1.1 The `StaticCard` Semilattice & $`O(V + E)`$ Forward Analysis (`UMP-1A`)

The `zir` package (`zed/selfhost/zir/memory_plan*.zed`, legacy Rust bootstrap mirror `crates/zed-zir/src/memory_plan.rs`) assigns every ZIR `ValueId` a value in the bounded height-2 monotone semilattice `StaticCard`:

```text
                Dynamic (rc >= 1)
               /        |        \
    Unique (rc == 1)  Borrowed  KnownShared (rc >= 2)
               \        |        /
               Scalar (unboxed / unreachable)
```

Join is commutative, associative, and idempotent (`Unique` $`\sqcup`$ `Unique` = `Unique`, `KnownShared` $`\sqcup`$ `KnownShared` = `KnownShared`, `Borrowed` $`\sqcup`$ `Borrowed` = `Borrowed`, `Scalar` is the identity element, and any mixed heap cards join to `Dynamic`).

The forward analyzer (`memory_plan_eval.rs`, `memory_plan_ops.rs`, `memory_plan_rc.rs`, `memory_plan_ctrl.rs`) walks the RVSDG in $`O(V + E)`$ time across `Prim`, `Gamma`, `Theta`, `ElseHandle`, `ParFork`, and `Apply`:

- Fresh allocations (`ArrayMake`, `MapMake`, `SetMake`, `RecordMake`, `TupleMake`, `ClosureMake`, unique-producing primitives) start at `Unique`.
- Linear mutators consuming a `Unique` container produce a `Unique` result with zero runtime refcount checks.
- `RcOp::Dup(v)` demotes `v` from `Unique` to `KnownShared` (or `Dynamic` across control joins).
- `Gamma` branches use an **$`O(\text{touched})`$ undo-log rollback** instead of cloning the full environment map per branch, guaranteeing strict $`O(V + E)`$ scaling even on deep branch trees.
- `Theta` loop-carried slots converge in at most 2 iterations per slot: a freshly allocated accumulator threaded linearly through a loop body remains `Unique` on every iteration.
- `ParFork` barriers conservatively demote cross-thread shared values (respecting `SharePlan` / `RC_ATOMIC_BIT`).

### 1.2 Post-Perceus Check Elision & Unconditional `rc == 1` Shims (`UMP-1B`, `UMP-1B-SHIMS`)

Once `zed-verify::verify_memory_plan_cert` returns `Grade::Proved`, codegen consumes `NodeElisionPlan` and `RegionElisionPlan` directly:

| Operation | `Dynamic` Lowering | Certified `Unique` ($`\text{rc} = 1`$) Lowering | Certified `KnownShared` ($`\text{rc} \ge 2`$) |
| --- | --- | --- | --- |
| Linear mutators (`ArrayPush`, `ArraySet`, `MapSet`, `MapRemove`, `SetInsert`, `SetRemove`, `RecordWith`) | Load `FLAT_RC_OFF`, `cmp rc, 1`, cold CoW clone block | **Elide RC load, branch, and CoW slow block** — direct in-place mutation | Skip `rc == 1` check; allocate fresh |
| `RcOp::Drop(v)` | Load `rc`, decrement, branch on `0` to recursive free | **Unconditional `zed_rt_drop_unique`** (zero `rc` branch) | **Branchless decrement**: `select(rc == -1, rc, rc - 1)` (never frees) |
| `RcOp::TryReuse` | Runtime `rc == 1` check + CoW alloc/free fallback | **Unconditional in-place overwrite** (`zed_jit_*_reuse_unique_owned`) | Direct `dec_rc` + allocate |
| `RcOp::DismantleTake` | Runtime `rc == 1` check + conditional `inc_rc` | **Unconditional move-out** (`zed_jit_*_take_unique_owned`) | Load + `inc_rc` |
| `RcOp::DropResidual` | Runtime `rc == 1` check on shell | **Unconditional residual slot drop + free** (`zed_jit_drop_residual_unique_owned`) | Bare `rc -= 1` |

The 6 unconditional `rc == 1` Perceus shims live in `zed/selfhost/codegen/rt_ump_fast.zed` (mirrored in the legacy Rust bootstrap package `crates/zed-codegen/src/rt_ump_fast_shims.rs` with zero Cranelift dependency so `rt_archive_src.rs` compiles them directly into `libzed_aot_rt.a`) and are declared and registered via `UmpRtSymbols`:

- `zed_jit_tuple_reuse_unique_owned(ctx, atoms, old, ptr, len) -> Word`
- `zed_jit_record_make_reuse_unique_owned(ctx, atoms, old, ptr, len) -> Word`
- `zed_jit_atom_wrap_reuse_unique_owned(ctx, atoms, old, tag, ptr, len) -> Word`
- `zed_jit_tuple_take_unique_owned(ctx, atoms, tup, idx) -> Word`
- `zed_jit_record_take_unique_owned(ctx, atoms, rec, field_id) -> Word`
- `zed_jit_drop_residual_unique_owned(ctx, agg, remaining_mask)` — lowered via `direct_field_drop_mask`, which translates `RcOp::DropResidual::remaining_mask` from flattened ownership-slot bitspace into the direct field-index bitmask (falling back conservatively to `u64::MAX` for records or `> 64` fields so zero live fields are leaked).

**Generalized Outcome-Disjoint Restitution & Perceus Tree Reuse:** When a value is temporarily shared (`rc == 2`) across mutually exclusive `Gamma` / `ElseHandle` outcome paths where one arm drops its alias before the live arm consumes or reconstructs the node (such as `xs.set(i, v) else #outOfBounds -> @sentinel xs`, where the failure arm and success update are outcome-disjoint), **Generalized Outcome-Disjoint Restitution** (`ZedVerify.OutcomeDisjointRestitution`) proves uniqueness is restored (`rc == 2 -> rc == 1`) so in-place mutation and **recursive tree reuse** (`TryReuse` / `DropResidual` on algebraic tree nodes) fire without falling back to CoW allocation. (For the cleanest idiomatic code, pre-guarding `if i >= 0 && i < xs.len { xs.set(i, v) } else { xs }` eliminates the `#outOfBounds` arm at type-checking time altogether.)

### 1.3 Polyvariant Perceus Ownership Specialization (`UMP-2`)

A helper function called from two sites — once with a freshly allocated `Unique` collection and once with a shared alias — would normally force a single monomorphic signature (`Dynamic`), paying CoW checks on the hot unique path.

The `opt/rc_specialize` package (`zed/selfhost/opt/rc_specialize/`, mirrored in `crates/zed-opt/src/rc_specialize/`) solves this with **polyvariant ownership specialization** under strict code-size budgets (`DEFAULT_MAX_CLONES_PER_FUNC = 4`, `DEFAULT_MAX_CALLEE_NODES = 128`, profitability check, and self-recursive call remapping):

<pre><code>SCALE_FACTOR = 3;

<i>// One ordinary helper function — called with both Unique and aliased arrays.</i>
push_scaled(xs: [<b>int</b>], n: <b>int</b>) -&gt; [<b>int</b>] = <b>loop</b> i {
  <b>initial</b> .acc = xs;
  <b>while</b> i &lt; n;
  acc' = acc.push(i * SCALE_FACTOR);
}.acc;

<i>// Call site 1: `[]` is statically Unique -&gt; routed to certified `Unique` clone</i>
<i>// (zero `rc == 1` load, zero CoW branch inside the loop).</i>
fresh_run(n: <b>int</b>) -&gt; [<b>int</b>] = push_scaled([], n);

<i>// Call site 2: `base` is returned alongside the result -&gt; routed to safe `Dynamic` clone.</i>
shared_run(base: [<b>int</b>], n: <b>int</b>) -&gt; ([<b>int</b>], [<b>int</b>]) = (base, push_scaled(base, n));</code></pre>

Inside the specialized `Unique` clone, `plan_static_memory_with_seeds` seeds `xs` as `StaticCard::Unique`, verifies inductive invariance across recursive and loop back-edges (`verify_param_seeds_inductive`), and strips the CoW slow path completely — while `shared_run` continues to invoke the original `Dynamic` function safely.

---

## Part II — Inter-Procedural Placement Collapse (`UMP-3A`, `UMP-3B`)

Values that do not vanish through stream fusion descend down `StaticPlacement` (`zed/selfhost/zir/memory_plan.zed`):

```text
Register  -->  StackLocal { enclosing_region }  -->  RegionArena { enclosing_region }  -->  Heap
```

1. **Inter-Procedural Scalar Replacement of Aggregates (`UMP-3A`, `Elided::Scalarized`):**
   Small non-escaping structs, tuples, records (`1..=16` fields), fixed-key small maps (`1..=8` constant scalar keys), and closures whose field sets are statically fixed across direct call boundaries or loop-carried `Theta` state are flattened into unboxed scalar SSA parameters, nested `Gamma` tree return values (`GammaTupleSplitTree`), and loop registers (`zed/selfhost/opt/{interproc_sroa/,loop_record_sroa.zed,certify_inline_sroa.zed}`, independently certified by `verify::verify_interproc_sroa_cert`) — delivering **`17.42x`** measured Core-0 PMU speedup on loop-carried SROA workloads and **`4.03x`** from `ParFork` scalar elision.

<pre><code><b>struct</b> PairStats { total: <b>int</b>, count: <b>int</b> }

<i>// Non-escaping struct threaded across a direct helper call inside a loop:</i>
<i>// Inter-procedural SROA flattens `PairStats` into two integer registers (0 B heap, 0 RC).</i>
step_stats(s: PairStats, v: <b>int</b>) -&gt; PairStats =
  PairStats(total: s.total + v, count: s.count + 1);

summarize(xs: [<b>int</b>]) -&gt; PairStats = <b>loop</b> i {
  <b>initial</b> .st = PairStats(total: 0, count: 0);
  <b>while</b> i &lt; xs.len;
  st' = step_stats(st, xs[i]);   <i>// statically total under `while i &lt; xs.len`</i>
}.st;</code></pre>

2. **Stack-Local Placement (`Placed::StackLocal`):**
   Non-escaping aggregates whose lifetime is strictly enclosed within a function or loop region allocate on the stack frame with zero RC header word, zero `malloc`/`free`, and zero Perceus operations.

3. **Scoped Zero-RC Bump Arenas (`UMP-3B`, `Placed::RegionArena`):**
   When a loop wave or request handler constructs a connected component of dynamic collections that never escapes the enclosing region, allocations route into a scoped bump arena (`RegionArena`). On region exit, the entire arena resets in $`O(1)`$ with zero per-object RC traffic — formally proved in Lean 4 (`region_arena_bulk_drop_preserves_external`) to leave all external heap objects untouched.

---

## Part III — Cross-Function Algebraic & Multi-Carrier Allocation Elision (Laws M1–M6: `UMP-4`, `UMP-5`, `UMP-8`)

Unlike `ArrayPush` (which appends strictly in index order), `Map.set(k, v)` can **overwrite** an earlier binding for `k`, and `Set.insert(x)` **deduplicates** equal elements. Eliding an intermediate map, set, or producer buffer across function boundaries is sound **only** when an independently checkable algebraic law guarantees exact equivalence.

### Law M1 — Injective-Key Map Elimination (`0 B` heap)

**Precondition:** Producer $`A`$ proves all emitted keys $`k_0, k_1, \dots`$ are pairwise distinct (e.g., affine monotone counter $`k = a \cdot i + b`$ with $`a \neq 0`$ and no modular wraparound, distinct literal tags, or a `zed-domains` injectivity witness) **and** consumer $`B`$ folds entries with a commutative, associative operator (or in emission order).

**Before (clean modular producer + consumer):**

<pre><code>KEY_STRIDE = 4;
KEY_OFFSET = 1;
SCALE_FACTOR = 3;
EMPTY_TOTAL = 0;

build_indexed_scores(n: <b>int</b>) -&gt; <b>Map</b>(<b>int</b>, <b>int</b>) = <b>loop</b> i {
  <b>initial</b> .m = <b>Map</b>();
  <b>while</b> i &lt; n;
  k = i * KEY_STRIDE + KEY_OFFSET;
  m' = m.set(k, i * SCALE_FACTOR);
}.m;

sum_scores(n: <b>int</b>) -&gt; <b>int</b> {
  scores = build_indexed_scores(n);
  (scores.values &gt;&lt; (+)) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> EMPTY_TOTAL
}</code></pre>

**After (certified Law M1 fusion — `0 B` map allocation):**

<pre><code>sum_scores_fused(n: <b>int</b>) -&gt; <b>int</b> = <b>loop</b> i {
  <b>initial</b> .acc = EMPTY_TOTAL;
  <b>while</b> i &lt; n;
  acc' = acc + i * SCALE_FACTOR;
}.acc;</code></pre>

### Law M2a — General-Key Point-Query / Last-Write-Wins (`0 B` heap)

**Precondition:** Consumer $`B`$ observes map $`m`$ only via bounded loop-invariant point lookups $`m[q_1], \dots, m[q_r]`$ ($`r \le 8`$) — **even when producer $`A`$ emits colliding keys!**

**Before (colliding keys `i mod BUCKET_COUNT` queried at `q`):**

<pre><code>BUCKET_COUNT = 8;
MISSING_VAL = -1;

build_latest(xs: [<b>int</b>]) -&gt; <b>Map</b>(<b>int</b>, <b>int</b>) = <b>loop</b> i {
  <b>initial</b> .m = <b>Map</b>();
  <b>while</b> i &lt; xs.len;
  m' = m.set(i <b>mod</b> BUCKET_COUNT, xs[i]);
}.m;

latest_bucket(xs: [<b>int</b>], q: <b>int</b>) -&gt; <b>int</b> {
  m = build_latest(xs);
  m[q] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> MISSING_VAL
}</code></pre>

**After (certified Law M2a fusion — exact last-write-wins in one register, `0 B` heap):**

<pre><code>latest_bucket_fused(xs: [<b>int</b>], q: <b>int</b>) -&gt; <b>int</b> = <b>loop</b> i {
  <b>initial</b> .found = MISSING_VAL;
  <b>while</b> i &lt; xs.len;
  found' = <b>if</b> i <b>mod</b> BUCKET_COUNT == q <b>then</b> xs[i] <b>else</b> found;
}.found;</code></pre>

### Laws M2b & M2c — Homomorphic Map-Reduce & Key-Preserving Pipeline Fusion

- **Law M2b (Homomorphic Aggregation Deforestation):** When producer $`A`$ accumulates `m[k] = (m[k] else #notFound -> @sentinel z) ⊕ delta` and consumer $`B`$ reduces all values via a homomorphism $`h`$ satisfying $`h(a \oplus b) = h(a) \otimes h(b)`$ and $`h(z) = e_\otimes`$, the entire map collapses to direct scalar accumulation `acc = acc ⊗ h(delta)` (`0 B` heap).
- **Law M2c (Key-Preserving Pipeline Fusion):** When consumer $`B`$ applies key-preserving transforms (`.where`, value mapping, or injective rekeying) between producer $`A`$ and downstream consumer $`C`$, intermediate maps vanish into a single fused pass:

<pre><code>BUCKET_COUNT = 8;
EMPTY_TOTAL = 0;
MIN_WEIGHT = 10;

build_histogram(xs: [<b>int</b>]) -&gt; <b>Map</b>(<b>int</b>, <b>int</b>) = <b>loop</b> i {
  <b>initial</b> .m = <b>Map</b>();
  <b>while</b> i &lt; xs.len;
  v = xs[i];
  k = v <b>mod</b> BUCKET_COUNT;
  prev = m[k] <b>else</b> <b>#notFound</b> -&gt; <b><i>@sentinel</i></b> EMPTY_TOTAL;
  m' = m.set(k, prev + v);
}.m;

total_heavy_buckets(xs: [<b>int</b>]) -&gt; <b>int</b> {
  h = build_histogram(xs);
  (h.values.where(v -&gt; v &gt;= MIN_WEIGHT) &gt;&lt; (+)) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> EMPTY_TOTAL
}</code></pre>

### Law M3 — Set Idempotent-Monoid Reduction (`0 B` heap)

**Precondition:** Producer $`A`$ builds `Set(T)` via `SetInsert` and consumer $`B`$ folds with a **commutative, associative, idempotent** operator $`(\oplus, e)`$ (`min`, `max`, `|`, `&`, `||`, `&&`, `.any`, `.all`, `.contains(q)`). Because $`x \oplus x = x`$, duplicate insertions are algebraically invisible.

**Before:**

<pre><code>BUCKET_COUNT = 8;
EMPTY_TOTAL = 0;

collect_buckets(xs: [<b>int</b>]) -&gt; <b>Set</b>(<b>int</b>) = <b>loop</b> i {
  <b>initial</b> .s = <b>Set</b>();
  <b>while</b> i &lt; xs.len;
  s' = s.insert(xs[i] <b>mod</b> BUCKET_COUNT);
}.s;

max_bucket(xs: [<b>int</b>]) -&gt; <b>int</b> {
  s = collect_buckets(xs);
  (s &gt;&lt; ((a, b) -&gt; <b>if</b> a &gt; b <b>then</b> a <b>else</b> b)) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> EMPTY_TOTAL
}</code></pre>

**After (certified Law M3 fusion — `0 B` set allocation):**

<pre><code>max_bucket_fused(xs: [<b>int</b>]) -&gt; <b>int</b> = <b>loop</b> i {
  <b>initial</b> .best = EMPTY_TOTAL;
  <b>while</b> i &lt; xs.len;
  b = xs[i] <b>mod</b> BUCKET_COUNT;
  best' = <b>if</b> b &gt; best <b>then</b> b <b>else</b> best;
}.best;</code></pre>

### Law M4 — Cross-Function State-Machine Product Fusion (`0 B` buffer + Early Exit)

**Precondition:** Pure producer $`A`$ is a bounded-state push automaton $`(S_A, \text{init}_A, \text{step}_A)`$ and consumer $`B`$ is a consume automaton $`(S_B, \text{init}_B, \text{feed}_B, \text{finish}_B)`$ that may emit `EarlyStop(r)`. Co-specializing their product $`S_A \times S_B`$ into a single flat `Theta` loop eliminates the intermediate buffer **and** stops the producer immediately on `EarlyStop`.

**Before (modular generator feeding an early-exit search):**

<pre><code>SCALE_FACTOR = 3;
KEY_OFFSET = 1;
MISSING_VAL = -1;

gen_candidates(n: <b>int</b>) -&gt; [<b>int</b>] = <b>loop</b> i {
  <b>initial</b> .out = [];
  <b>while</b> i &lt; n;
  out' = out.push(i * SCALE_FACTOR + KEY_OFFSET);
}.out;

first_over(xs: [<b>int</b>], limit: <b>int</b>) -&gt; <b>int</b> = <b>loop</b> i {
  <b>initial</b> .found = MISSING_VAL;
  <b>while</b> i &lt; xs.len &amp;&amp; found == MISSING_VAL;
  found' = <b>if</b> xs[i] &gt; limit <b>then</b> xs[i] <b>else</b> found;
}.found;

find_first_candidate(n: <b>int</b>, limit: <b>int</b>) -&gt; <b>int</b> = first_over(gen_candidates(n), limit);</code></pre>

**After (certified Law M4 product `Theta` — `0 B` buffer, terminates on first hit):**

<pre><code>find_first_candidate_fused(n: <b>int</b>, limit: <b>int</b>) -&gt; <b>int</b> = <b>loop</b> i {
  <b>initial</b> .found = MISSING_VAL;
  <b>while</b> i &lt; n &amp;&amp; found == MISSING_VAL;
  cand = i * SCALE_FACTOR + KEY_OFFSET;
  found' = <b>if</b> cand &gt; limit <b>then</b> cand <b>else</b> found;
}.found;</code></pre>

### Law M5 — Universal Multi-Carrier Deforestation (`carrier_fuse` & `stream_bridge`: Lists/Arrays, Strings/Ropes, Bytes & Streams)

The UMP treats **every** Zed carrier uniformly — not just `Map` and `Set`. Any pure producer/consumer boundary over:

- **Lists / Arrays / Sequences** (`ArrayPush`, `ArrayConcat`, `SeqConcat`, `ArraySlice`, `.where`, `.whereMap`),
- **Strings / Ropes (`Utf8String`)** (`ConstVal::Str("")`, `Str` concat `+`, `StrFromCodepoint`, `StrFromBytes`, `StrSlice`, `StrBytes`, `StrCodepoints`, `StrSplit`, `StrLower`/`StrUpper`/`StrTrim`),
- **Byte Buffers (`Bytes`)** (`BytesMake`, `BytesConcat`, `BytesSlice`, `BytesLen`, `BytesGet`), and
- **Streams & Faceted Generators** (`StreamPlan` / `FusedPushPull`, `Range`, `::bytes`, `::chars`, `::lines`, `.any`, `.all`, `.none`, `.find`, `.fold`)

obeys the same Tier-0 allocation-elision contract (`Elided::FusedStream`): intermediate slices fold algebraically (`slice(slice(x, a, b), c, d) -> slice(x, a + c, min(a + d, b))`, `len(concat(a, b)) -> len(a) + len(b)`), and non-escaping intermediate carriers are hoisted directly into the downstream consumer's `Theta` loop with `0 B` heap allocation.

### Law M6 — Multi-Stage Allocation-Less Codec Push-Automaton Composition (`codec_fuse`, `UMP-8`)

Real-world decoders and data pipelines compose **multiple heterogeneous stages** (e.g., `raw: Bytes` -> Stage 1 framing/unescape/RLE -> Stage 2 UTF-8/varint/TLV/CSV structured record decoding -> Stage 3 predicate filtering -> Stage 4 direct consumer). In a naive implementation in C or most compiled languages, separating each codec layer into a reusable function forces allocating an intermediate byte buffer, an intermediate token/string array, and an intermediate array of decoded structs.

Under **Law M6**, UMP composes arbitrarily many **1-to-N** producers (nested emit loops such as RLE expansion, unescaping, or delimiter splitting) and **N-to-1** stateful consumers (multi-byte state machines such as 2-nibble hex decoding, 7-bit varint decoding, or length-prefixed TLV frame parsers) iteratively across stages $`S_1 \triangleright S_2 \triangleright \dots \triangleright S_k \triangleright \text{Sink}`$:

- Each intermediate `Bytes`, `Utf8String`, `[T]`, or stream carrier vanishes into direct push transitions inside one flat `Theta` loop (`0 B` intermediate buffer allocations).
- Structured output records (`RecordMake` / `TupleMake`) emitted directly into the downstream consumer are scalarized into SSA registers by inter-procedural SROA (`UMP-3A`) — eliminating struct heap boxing too.
- Error boundaries (`#badEncoding`, `#truncated`, `else` handlers), `@fuel(n)` counts, and `@cryptosafe` barriers are strictly preserved and independently checked by `zed-verify`.

**Before (clean modular 3-stage codec + consumer — zero manual loop fusion):**

<pre><code><b>type</b> Frame = { tag: <b>int</b>, payload_sum: <b>int</b> };

decode_hex(raw: <b>Bytes</b>) -&gt; <b>Bytes</b> = ...;        <i>// Stage 1: 2-to-1 byte decoder</i>
parse_frames(buf: <b>Bytes</b>) -&gt; [Frame] = ...;   <i>// Stage 2: N-to-1 TLV struct parser</i>
sum_tagged(fs: [Frame], want: <b>int</b>) -&gt; <b>int</b> =  <i>// Stage 3: direct consumer</i>
  (fs.where(f -&gt; f.tag == want).map(f -&gt; f.payload_sum) &gt;&lt; (+)) <b>else</b> <b>#empty</b> -&gt; <b><i>@sentinel</i></b> 0;

process_wire(raw: <b>Bytes</b>, want: <b>int</b>) -&gt; <b>int</b> =
  sum_tagged(parse_frames(decode_hex(raw)), want);</code></pre>

**After (certified Law M6 + `UMP-3A` SROA — 1 allocation-less `Theta`, `0 B` heap):**

<pre><code><i>// Compiler composes Stage 1 ▷ Stage 2 ▷ Stage 3 into one flat register-only loop:</i>
<i>//   - No intermediate Bytes buffer for decode_hex</i>
<i>//   - No intermediate [Frame] array or boxed Frame records</i>
<i>//   - Raw input bytes stream directly into (tag, payload_sum, total) registers</i></code></pre>

### Default Optimization Policy (Maximum Optimization Always On; Opt-Off for Debugging)

Zed enables **maximum optimization by default** across `zedc run`, `zedc build`, `zedc test`, JIT, and AOT (`MiddleEndLevel::Release` + `OptLevel::Speed` + full algebraic reasoning, static verification, Perceus elision, SROA, and multi-carrier UMP fusion). Allocation elision and UMP rewrites are disabled **only** when optimization is explicitly turned off (e.g., `--opt off` / `MiddleEndLevel::Off` for step-level debugging or differential oracle comparison).

### Why Modular Zed Beats Idiomatic C Without Manual Memory Management

In C, separating `build_indexed_scores` from `sum_scores` or `gen_candidates` from `first_over` forces heap allocation (`malloc`/hash-table buckets or a temporary array) unless the programmer manually fuses both functions into a single monolithic loop. Under the UMP, authors keep clean, composable, independently testable functions while the compiler certifies and lowers the cross-function boundary into register-only loops (`0 B` heap) or unconditional `rc == 1` in-place reuse.

---

## Part IV — Zero-Trust Certification, Formal Proofs, Poisoned-Heap Oracle & SMT Fuzzing (`UMP-6A/B/C`)

An unsound uniqueness claim causes use-after-free or silent aliased mutation; an unsound map-fusion claim silently drops or double-counts colliding keys. Every UMP transformation is therefore **strictly fail-closed** behind four independent defense layers:

### 4.1 Tiny-TCB Layer-1 Verifiers (`zed-verify` + Selfhost Mirrors)

`zed-verify` has **zero dependency** on `zed-opt`, `zed-stage`, or `zed-codegen`. It independently re-verifies framed BLAKE3 certificates (`MEMORY_PLAN_HASH_TAG = "zed.zir.memory_plan.v1"`) in $`O(V + E)`$ linear time and returns `Grade::Proved` only when every invariant holds:

- `crates/zed-verify/src/memory_plan_check.rs` (`build_memory_plan_cert`, `verify_memory_plan_cert`) — mirrored in `zed/selfhost/verify/memory_plan_check.zed`. Re-checks linear ownership credit `1`, absence of unguarded `Dup` prior to unique consumption, `Gamma`/`Theta` join soundness, and non-escaping `StackLocal`/`RegionArena` bounds.
- `crates/zed-verify/src/rc_spec_check.rs` & `crates/zed-verify/src/rc_spec_iso.rs` (`build_rc_spec_cert`, `verify_rc_spec_cert`) — mirrored in `zed/selfhost/verify/rc_spec_check.zed`. Verifies structural clone isomorphism, call-site ownership seeding, and inductive invariance of every `UMP-2` clone.
- `crates/zed-verify/src/interproc_sroa_check.rs` (`verify_interproc_sroa_cert`) — mirrored in `zed/selfhost/verify/interproc_sroa_check.zed`, `sroa_check.zed`, & `sroa_check_codec.zed` — verifies inter-procedural parameter and multi-branch return SROA field flattening certificates.
- `crates/zed-verify/src/carrier_codec_cert.rs` (`CARRIER_CODEC_CERT_TAG = "zed.verify.carrier_codec_fuse.v1"`, `verify_carrier_codec_cert`) — mirrored in `zed/selfhost/verify/carrier_codec_cert.zed` & `carrier_codec_cert_check.zed` — independently verifies Law M5/M6 multi-carrier and multi-stage codec fusion, strict non-escape, left-to-right fallible error order (`ElseHandle`), `@fuel`, and `@cryptosafe` isolation in $`O(V + E)`$ linear time.

### 4.2 Machine-Checked UMP Theorems in Lean 4 (`2,241` Total Kernel Theorems)

`verify/lean/ZedVerify.lean` (`Lean 4.36.0`, `lean --trust=0 -DwarningAsError=true`, **`2,241` theorems**, **`2,241/2,241` `#guard_msgs in #print axioms` guards**, **`0` `sorry`**, **`0` custom axioms**, gated by pure-Zed `zedc kernel-gate` with 28 bypass patterns & 14 tamper self-tests) formally verifies the UMP memory model, SROA, zero-alloc constant-stack codec fusion, `@sentinel` / `OutcomeDisjointRestitution` & bounded `byte_at`/`char_at` totality, Rideau–Leroy `regalloc_verify`, boundary-only NaN canonicalization, PLDI-2025 Labeled Union-Find (`x = y + c`), post-link `@stack` SCC certification, and Waves 5–14+ fast-path optimizations (see [Verification](Verification)):

- **`ZedVerify.UnifiedMemoryPlan` & `UnifiedMemoryPlanPart2` / `Part3`:** `StaticCard` semilattice laws (`join_comm`, `join_assoc`, `join_idem`), non-forgery (`unique_not_forged_from_dynamic`, `unique_not_forged_from_knownShared`, `borrowed_forbids_mutation`), elision soundness (`unique_cow_elision_eq`, `unique_drop_elision_eq`, `unique_reuse_elision_eq`, `knownShared_drop_preserves_live`), polyvariant specialization (`polyvariant_spec_preserves_eval`), Laws M1–M4 (`map_distinct_keys_stream_fold_eq`, `map_last_write_wins_query_eq`, `map_homomorphic_agg_eq`, `map_to_map_pipeline_eq`, `set_idempotent_fold_eq`, `state_machine_product_fusion_eq`), `RegionArena` bulk-drop isolation (`region_arena_bulk_drop_preserves_external`), and poisoned-heap oracle soundness (`poison_oracle_accepts_unique`, `poison_oracle_rejects_aliased`).
- **SROA, Stack, Residual & Codec Namespaces:** `ZedVerify.MemoryPlanStack`, `ZedVerify.DropResidualMask`, `ZedVerify.GammaTupleSplitTree`, `ZedVerify.InterprocSroa`, `ZedVerify.CarrierCodecFusion`, and `ZedVerify.BuffaCodecLaws`.
- **Wave 5–8 Proofs (`<= 955`):** `OutcomeDisjointRestitution` (generalized `rc == 2 -> rc == 1` restitution across disjoint outcome arms), `SmallBytesRegPack`, `StrictIeeeUnroll4`, `FlatSlabBorrowedRetain`, `WaveP2bFlatMutBce`, `HwFloorCeilTrunc`, `AdStrictIeeeCse`, `BiMapInvolutionSubtype`, `LoopRecordSroa`, `UmpRecordTreeReuse`, `DualLayerOwnDemandBorrow`, `LivePatchEpochBatch`, and `MlPushdownFusion`.
- **Wave 9–13 Proofs (`955 -> 1,327`):** `NestedRecordThetaSroa`, `InlineSmallStrSliceSplit`, `LemireFastModCmov`, `MlirRuntimeBoundsCap`, `UnionReuseOwnedPromotion`, `HeartbeatDequeWavefront`, `IntDomainHullSpanUnion`, `DbspEmptyDeltaMonotonic`, `LineIndexBimapSoundness`, `MutMethodForm23Bisim`, `CrossFnStreamFusion`, `TwoAxisSpecSoundness`, `StdlibPushdownEquiv`, `SwarTextScanSoundness`, `Slicing8Crc32Deflate`, `RecordWithSroaBisim`, `Stage1ConcatLinear`, `CodecGrammarZeroAlloc`, `SelfhostFixpointWheeler`, `InnerLicmAffineIvSr`, `CryptosafeHoistSwarAscii`, `StrSplitJoinStreaming`, `Unroll4TailPerceusRc`, `StaticStrEqRodata`, `BytesConcatPerceusGrowth`, `BiMapInvUfcsFold`, `DirectArrayCollOps`, `FlatMapRobinHoodFast`, `PVecPopPushUnique`, `ThetaUnpackMultiLevel`, and `ZirTextCodecLinear`.
- **Wave 14+ Proofs (`1,327 -> 2,241`):** **Rideau–Leroy `regalloc_verify`**, **boundary-only NaN canonicalization** (`F64NanCanonSinkSound`), **PLDI-2025 Labeled Union-Find (`x = y + c`)**, **post-link `@stack` SCC certification**, `SentinelRestitutionSound`, `StrByteCharTotalitySound`, `CrossReprTryReuseSound`, `NestedLoopSroaSound`, `CodecFuseElseSound`, `QsbrEpochGraceSound`, `BigintDirectLimbSound`, `NicheSlabAndMcuFixedSound`, `FlatSlabBucketReuseSound`, `CombinedCertLocalRc`, `SsaThetaElseHandleSound`, `CrossProcBorrowSound`, `DeadElseCowBounds`, `SmallArraySroaSound`, and `Ump8CarrierCodecFuse`.

### 4.3 Poisoned-Heap `rc == 1` Runtime Oracle (`ZED_RT_ASSERT_UNIQUE=1`)

In the runtime heap module (`crates/zed-rt/src/heap_unique_drop.rs` and pure-Zed `zed/selfhost/rt/`), enabling `ZED_RT_ASSERT_UNIQUE=1` (or `RtHeap::set_assert_unique_poison(true)`) activates a runtime uniqueness oracle on every elided site (`zed_rt_drop_unique`, `zed_rt_assert_unique`, and all 6 `UMP-1B-SHIMS`). Every supposedly `Unique` object is dynamically checked for `rc == 1 && !atomic`: any aliased (`rc >= 2`) or atomically promoted (`RC_ATOMIC_BIT`) header deterministically increments `unique_poison_trips()` (`zed_rt_unique_poison_trips`) and rejects the operation instead of silently corrupting memory.

### 4.4 Adversarial SMT Concolic + Differential + Forgery Fuzzing (`UMP-6A`)

`crates/zed-opt/tests/ump_adversarial_fuzz.rs` and the pure-Zed mirror `zed/selfhost/tests/ump_smt_fuzz_test.zed` (plus Core-0 PMU scaling benches `ump_smt_fuzz_pmu_bench.zed` and `ump_smt_fuzz_pmu_neg_bench.zed`) stress the UMP continuously:

- **2-Adic `QF_BV` / `QF_LIA` Key-Collision Witnesses:** Synthesizes modular wraparound and colliding-key counterexamples ($`f(i_1) = f(i_2)`$ with $`i_1 \neq i_2`$) to verify Laws M1, M2a, and M3 never miscompile colliding keys.
- **512-Module 4-Way Differential Parity:** Compares `zed-kernel` (unoptimized semantic oracle) == Pre-UMP JIT == Post-UMP JIT == Stripped AOT ELF with `live_objects() == 0` and `unique_poison_trips() == 0`.
- **730-Forgery Certificate Fuzzing & Waves 2–4 4-Way SMT Fuzzers:** Mutates `StaticCard`, elision bitmasks, clone entries, and BLAKE3 digests (`100%` rejected fail-closed), reinforced by Wave 2 (132-program 4-way opt), Wave 3 (160-program UMP/SROA/BCE/ParFork/Tarjan), and Wave 4 (160-program codec/protobuf/grammar/`SmallBytes`) SMT fuzzers (see [Verification](Verification)).

### 4.5 Strict Isolation Guarantees

The UMP enforces hard non-interference boundaries where elision or specialization is forbidden:

- **`@cryptosafe` (DOIT / DIT / `Zkt`):** Zero secret-dependent specialization or elision; `drop_unique` preserves constant-time secret zeroization before freeing (formally proved in `ZedVerify.MOpCryptosafe`, 8 theorems).
- **`@fuel(n)` Determinism:** State-machine early-stop fusion (Law M4) never alters exact fuel accounting.
- **`@memoized`:** Memoized values remain conservatively shared across cache boundaries.
- **Atomic `SharePlan` (`RC_ATOMIC_BIT`):** Values promoted for cross-thread sharing never receive non-atomic `Unique` elision.
- **Stack-Resident Synthetic RC Slots:** Non-escaping stack `FrameCallable` closures (`RC_FRAME_IMMORTAL = u64::MAX` in `ssa_lower_frame.rs`) and stack-resident fast-loop buffers (`STACK_UNIQ_RC = 1 << 30` in `ssa_fast_loop_stack.rs`) are explicitly excluded from heap `drop_unique` / `free` paths.

---

## Part V — Architecture & Implementation Map

| Phase | Spec Section | Rust Implementation (`ZedPL/zedc`) | Selfhost Mirror (`zed/selfhost/`) | Verifier & Lean 4 Proof | Benchmarks / Tests |
| --- | --- | --- | --- | --- | --- |
| **UMP-0** | §1–§2 | Normative Chapter 5.10 spec & baseline Perceus/`cross_fn_fuse` audit | Architecture baseline (`10-unified-memory-plan.md`) | Spec & trust-boundary contract | Baseline gap audit |
| **UMP-1A** | §4.1 | `crates/zed-zir/src/memory_plan{,_eval,_ops,_rc,_ctrl}.rs` | `zir/memory_plan{,_eval,_ctrl,_ops,_rc,_arena}.zed` | `zed-verify::memory_plan_check` (`verify/memory_plan_check.zed`), `UnifiedMemoryPlan` | `ump_memory_plan_cert_{soundness,pmu}.rs` |
| **UMP-1B / RT** | §4.3 | `crates/zed-rt/src/heap_unique_drop.rs` | Runtime C-ABI (`zed_rt_drop_unique`, `zed_rt_assert_unique`) | `UnifiedMemoryPlan` (`unique_*_elision_eq`), `UnifiedMemoryPlanPart2` (`poison_oracle_*`) | Poisoned-heap `ZED_RT_ASSERT_UNIQUE=1` suite |
| **UMP-1B-SHIMS** | §4.3 | `crates/zed-codegen/src/rt_ump_fast{,_shims}.rs`, `rt_symbols.rs`, `rt_archive_src.rs` | `codegen/rt_ump_fast.zed` | `UmpRtSymbols` + poisoned-heap oracle | `ump_fast_shims_{soundness,pmu}.rs` (Core-0 PMU, `0 B` heap) |
| **UMP-2** | §4.2 | `crates/zed-opt/src/rc_specialize/{mod,analyze,clone,profit}.rs` | `opt/rc_specialize/`, `verify/rc_spec_check.zed` | `zed-verify::{rc_spec_check, rc_spec_iso}`, `polyvariant_spec_preserves_eval` | `ump_rc_specialize_{soundness,pmu,cov*}.rs` |
| **UMP-3A / 3B** | §3.3 | `crates/zed-opt/src/{interproc_sroa/,loop_record_sroa.rs,certify_inline_sroa.rs}`, `ssa_fast_loop_stack.rs`, `ssa_lower_frame.rs` | `opt/{interproc_sroa/,loop_record_sroa.zed,certify_inline_sroa.zed}`, `verify/{interproc_sroa_check,sroa_check*}.zed` | `interproc_sroa_field_flatten_eq`, `region_arena_bulk_drop_preserves_external` | SROA & stack-escape soundness/PMU tests |
| **UMP-4 / 5** | §3.1–§3.2 | `crates/zed-opt/src/cross_fn_fuse/{role_scan,hoist*,lower,simplify}.rs` | `opt/fuse/guards_region.zed`, `opt/hoist/region.zed` | `UnifiedMemoryPlan` (M1/M2a/M3), `UnifiedMemoryPlanPart2` (M2b/M2c/M4) | Cross-function fusion & state-machine product suites |
| **UMP-6A/B/C** | §5 | `crates/zed-opt/tests/ump_adversarial_fuzz.rs`, `verify/lean/ZedVerify.lean` | `tests/ump_smt_fuzz_{test,pmu_bench,pmu_neg_bench}.zed` | Dedicated UMP & Wave 5–14+ Lean 4 theorems (**`2,241` total**, `2,241/2,241` guards, `0` `sorry`, `0` custom axioms, `--trust=0`, `v4.36.0`) + Waves 1–7 SMT fuzzers | Core-0 `ZED_BENCH_REQUIRE_PMU=1` gate |
| **UMP-7** | §5.3 | End-to-end AOT & JIT verification (`ZedPL/zed-benchmarks`) | Pure-Zed benchmark drivers | 4-way differential parity + `BytesExpectation::ExpectZero` | 14 C11-baseline benchmarks in [`ZedPL/zed-benchmarks`](https://github.com/ZedPL/zed-benchmarks) |
| **UMP-8** | §3.4 | `crates/zed-opt/src/{carrier_fuse,codec_fuse,stream_bridge}/`, `jit_config.rs` | `opt/{carrier_fuse*,codec_fuse*,stream_bridge*}.zed` | `zed-verify::carrier_codec_cert` (`verify/carrier_codec_cert*.zed`, `Grade::Proved`) | Multi-carrier & multi-stage allocation-less codec suites vs. C11 + `--opt off` gate |

### Post-UMP-8 Codegen, Zero-Alloc Constant-Stack Codecs & Runtime Waves (`#111`–`7d782618b`)

*(Verified pre-optimization-blitz Core-0 hardware-PMU baselines below; post-opt-blitz pure-Zed benchmarks will refresh these numbers once the optimization blitz completes.)*

Building directly on `UMP-1..UMP-8`, the latest optimization waves on `ZedPL/zedc` `main` close the remaining register-placement, reuse, and multicore-dispatch gaps:

- **`#111` Multi-Level Nested-Record `Theta` SROA + Loop-Depth Hot Inlining (`118.59x` Physika integrator speedup):** Recursively scalar-replaces nested loop-carried structs into unboxed SSA registers while prioritizing hot inner-loop callees.
- **`#112` Cold-Path Splitting + Inline 112-Bit Register `SmallStr`/`SmallBytes` Slicing (`12.33x`):** Splits cold allocation/error stubs off hot blocks and slices `<= 14 B` inline `SmallStr`/`SmallBytes` values directly in 112-bit register lanes with zero heap allocation.
- **`#113` Lemire `fastmod` + `bv_peephole` + Branchless CMOV Widening:** Replaces hot integer remainders with 2-instruction Lemire `fastmod` (`-26.9%` instructions), 26 Lean-proved `bv_peephole` identities, overflow-elided small-int arithmetic (`-33.7%`), and branchless CMOV lowering.
- **`#115` Algebraic-Union Tree Reuse Pool (`0` extra heap bytes) & `#owned` Promotion:** Reclaims dead algebraic-union shells into a zero-allocation reuse pool paired with dual-layer OWN/DEMAND Perceus borrow inference and `#owned` promotion.
- **`#117` Serial `ParBool` Fast Path (`42.53x`) + 64B Cache-Padded `HeartbeatDeque` + Zero-Copy Tiled Wavefront:** Eliminates fork overhead on small/short-circuiting `ParBool` evaluations (`42.53x`), pads `HeartbeatDeque` work-stealing slots to 64-byte cache lines, and dispatches 2D affine recurrences through zero-copy tiled wavefront kernels.
- **Extended Multi-Level `Theta` Unpacking, Inner-Loop LICM & Affine IV Strength Reduction (`f17cb1b`, `3b9c8ec`):** Unpacks deeper loop-carried state and hoists loop-invariant expressions (`6.39x` speedup, `0 B` heap) alongside 2D vector/SLP plans and an RC rollback guard.
- **Zero-Alloc Constant-Stack Codecs, SWAR & Streaming Strings (`104eb5e`, `14288c4`, `95fbf2f`, `226085a`):** Zero-realloc replay/merkle/persist codecs, safe SWAR text/archive/value codecs with slicing-by-8 CRC32, hoisted length fast paths & SWAR `AsciiOnly` scans with `@cryptosafe` guards, `20.9x` DBSP empty-delta noop, and streaming `StrJoin`/`rope_split_inner` (`7.36x` less heap, `1.9x` faster).
- **Unique-Owner Container Fast Paths (`#142`, `a1456e2`):** Specialized `RC == 1` in-place mutation fast paths across `FlatMap`, `PMap`, `PVec`, and `PAM`.

### Multi-Stage `stream_fuse`, Direct-Array Lowering & Resolver Fast Paths (`#143`–`#151`)

- **Multi-Stage `stream_fuse` Push-Pull & Short-Circuit Pipeline Fusion (`#151`, `37992fc`):** Fuses multi-stage producer/transform/short-circuit consumer chains into single zero-allocation register loops (**`7.07x` speedup**, `0 B` intermediate heap), independently verified by a tiny-TCB `zed-verify` certificate checker (`stream_fuse_check`).
- **Direct-Array Collection Lowering (`#144`, `185be11`):** Skips redundant `SeqOrderedValues` -> `PamSeq` materialization on known-`Array` receivers, giving **`O(1)` `0 B` `first`/`last`**, **`0 B` `fold`**, and **`18.06x` faster `O(N)` `ArrayPush` `flatMap`**.
- **`BiMap .inv` UFCS Precedence & Constant Folding (`#143`, `45235dc`) + `O(1)` `ScopeStack` (`#145`, `188056d`):** Resolves `BiMap .inv` ahead of UFCS shadowing with compile-time constant folding, and upgrades `zed-resolve` with an `O(1)` undo-trail `ScopeStack`, `O(log F)` foreign lookup, CSR `scope_edges`, and zero-alloc export hashing.

### Rattle & Rain Memory, Telemetry, Stack-Depth & Parallel UMP Upgrades

Extending `UMP-1..UMP-8` and `#111..#151`, the latest pure-Zed compiler packages harden memory layout, visibility, and multi-core determinism end-to-end:

- **14-Byte Inline SSO `Word` Codec (`zed/selfhost/codegen/nan_and_sso/sso_word.zed`):** Packs `0..=14`-byte UTF-8 strings (`tag::SMALL_STR = 6`) and byte sequences (`tag::SMALL_BYTES = 7`) directly inside Zed's 16-byte `Word` (bytes `2..8` in `Word.tag`, bytes `0..8` in `Word.payload`, zero-padded trailing lanes) with **zero heap allocation**, **zero Perceus RC traffic**, and exact $`O(1)`$ 2-word equality — falling back cleanly to heap ropes/buffers at `>= 15` bytes.
- **SIMD Tag-Window `FlatMap` & Radix-16 Persistent `PMapBTree` (`zed/selfhost/ds/fast_tables/`):** Hybrid 16-slot SIMD tag-window `FlatMap` (SwissTable control-byte window + F14 1-bit home-bucket overflow-mark) supporting **`87.5%` (`7/8`) max load factor with zero tombstones** (`swiss_f14_map.zed`), alongside a cache-line-packed **radix-16 persistent `PMapBTree`** (`16` keys per node, asymmetric right-edge split, Graefe right-edge bulk loading `btree_from_sorted`, and iterative `RC == 1` flat-arena updates in `kary_btree.zed`).
- **Structured `OptFallback` Telemetry Ledger (`zedc opt-audit`, `zed/selfhost/opt/fallback_ledger/`):** Records every declined memory or optimization fast path across 11 typed `FallbackLoss` classes (`#onePass`, `#unsimplified`, `#partlySimplified`, `#plainFrame`, `#unspecialized`, `#sharedRc`, `#outgrown`, `#calledExternal`, `#boundsDynamic`, `#simdDeclined`, `#fusionDeclined`) in canonical deterministic sort order so parallel worker merges are bit-identical and regressions fail CI via `--max-fallbacks` / `--strict` or appear inline as LSP inlay hints.
- **Generation-Stamped Per-Worker Scratch Arenas, Rideau–Leroy `regalloc_verify`, Pettis–Hansen PGO Layout & Post-Link `@stack` SCC Certification:** Pure-Zed 3-tier unified-ABI x86-64/ARM64 backends (`zed/backend/{x64_full,arm64_full}/tier_codegen/`) combine Rideau–Leroy `regalloc_verify` translation validation, Pettis–Hansen PGO hot/cold layout, and generation-stamped worker scratch arenas reused across functions with zero heap churn, while `zed/backend/link/stack_and_frames/` proves exact worst-case linked byte stack depth via Lean-checked post-link `@stack` SCC certification across direct + indirect/closure call graphs + verified `TerminationCert` bounded SCC recursion depths (rejecting unbounded cycles, `@stack(bytes: N)` breaches, and `8 MiB` overflows with exact witness call chains).
- **Deterministic Parallel UMP & Perceus RC Planning (`jobs=1 == jobs=N`):** Parallel RC liveness, insertion, verification, and release pass scheduling (`zed/selfhost/driver/par_pipeline/` + `zed/selfhost/ds/par_exec/`) produces bit-identical ordered `RegionRcSummary` tables and SHA-256 ELF binaries across `ZED_COMPILE_JOBS=1` and `ZED_COMPILE_JOBS=N`.

**Architectural Blueprints Powered by UMP & `S0` PE:**

- [`docs/CORE_MINIMIZATION_STDLIB_PUSHDOWN.md`](https://github.com/ZedPL/zedc/blob/main/docs/CORE_MINIMIZATION_STDLIB_PUSHDOWN.md) (§9.2 — shrinking ZIR `PrimOp` `129 -> ~52` and pushing `~46,500+` LOC into pure-Zed `zed/prelude/` & `ZedPL/libzed` via `S0` PE + UMP with zero heap or speed regression).
- [`docs/TWO_AXIS_COMPILER_SPECIALIZATION.md`](https://github.com/ZedPL/zedc/blob/main/docs/TWO_AXIS_COMPILER_SPECIALIZATION.md) (§10.0 — specializing `CompilerBuild = HostSpec × CompilerTargetProfile` with zero `#ifdef` and `0 B` pruned backends/linkers/CLI subsystems).
