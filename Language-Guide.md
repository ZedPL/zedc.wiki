# Zed Language Guide

> Authoritative quick-reference for writing idiomatic, compiler-verified Zed (`DotAssign` canonical syntax, synced to [`ZedPL/zedc`](https://github.com/ZedPL/zedc)). For the full 7-part specification see [`design/README.md`](https://github.com/ZedPL/zedc/blob/main/design/README.md), [`design/ZED_AUTHORING_PROMPT.md`](https://github.com/ZedPL/zedc/blob/main/design/ZED_AUTHORING_PROMPT.md), and [`docs/ZED_STYLE_GUIDE.md`](https://github.com/ZedPL/zedc/blob/main/docs/ZED_STYLE_GUIDE.md).

---

## 1. Loops: Form 2 Dot-Exposed vs. Form 3 Trailing Readout

Inside `loop [t] { ... }`, bare `x` **always** reads step $`t - 1`$ (the pre-update value) and `x'` defines step $`t`$ (`x' = next;`, `x' <- e;`, or `x*.m(...)`). Any statement or expression in the loop body except pre-step `while` guards (`E_GEN_PRIMED_READ`) may read `x'`, DAG-scheduled strictly after `x'` computes (cycles fail closed with `E_GEN_BREAK_CHECKPOINT_CYCLE`). Unwritten state carries forward automatically — never write `x' = x;` (`W_REDUNDANT_SELF_NEXT_ASSIGN`), and never write `x'` twice on one path (`E_DUPLICATE_NEXT_STATE_ASSIGN`).

Never mix Form 2 dot-exposure and Form 3 bare tail in the same block (`E_BLOCK_BARE_WITH_EXPOSED`). Choose one of the two readout forms:

1. **Form 3 — Bare trailing expression (no leading `.`):** Declare private `initial acc = 0;`, update `acc' = next;`, and end with a single bare tail **`acc'`** to return the **final** post-step value $`s_N`$ (or $`s_0`$ on `0` iterations).
   - **Common trap:** ending a Form 3 loop with bare `acc` returns the **penultimate** value $`s_{N-1}`$, not the final value!
2. **Form 2 — Dot-exposed final-frame record (leading `.`):** Omit any bare tail and dot-expose state either on `initial .x = e0;` (read as `r.x` — works even when `x'` is updated inside `if`/`match` branches) or on a top-level update `.x' = next;` (read as `r.x'`; nested `.x' = ...;` inside `if`/`match` fails with `E_DOT_ON_STATE_UPDATE`). Commonly extracted inline via `loop i { initial .out: [int] = []; ... out' = out.push(i); }.out` or `loop i { initial acc = 0; ... .acc' = acc + v; }.acc'`.

### `::frames` Lookback & Bounded Retention

Inside a named loop `w = loop t { ... }`, read earlier steps with proved lag $`k \ge 1`$ via `w::frames[t - k].x` and seed negative sentinels via `initial w::frames[-2].p = -1;`. Outside the loop, bound retained history with `w::frames with bound(k)` ($`O(k)`$ ring buffer; zero history is allocated unless `::frames` is demanded in runtime code). `break;` checkpoints tag skipped step fields with `#skippedByBreak`.

---

## 2. Pure Mutating Methods (`inst*.method(...)`) — Zero `mut`

Inside a method definition there is **no in-place mutation and no `mut` keyword**. Write an ordinary pure method reading `this` and returning the updated value (`this with { ... }` or `S(...)`):

- **State-only (`-> S`):** `c*.bump(d);` desugars to `c' = c.bump(d);`.
- **State + return value (`-> (S, R)`):** `old = c*.take(d);` desugars to `(c', old) = c.take(d);` (commits `result.0` as `c'`, binds `result.1` to `old`).
- **Nested paths & zero-alloc execution:** `outer.sub.c*.m(a)` and `g[j]*.m(a)` peel fields/indices, invoke `m` once on the leaf, and rebuild back to `outer'` / `g'`. Multi-level loop `Theta` SROA + hot inlining keeps fields in CPU registers (`0 B` heap), and heap-resident structs reuse dead `RC == 1` slots in place via Perceus (see [Unified Memory Plan](Unified-Memory-Plan)). Disjoint batch mutation in `for` waves (`xs*.push(v)`, `g[j]*.relax(d)`) is guarded by static injectivity proofs.

<pre><code><b>struct</b> Counter { n: <b>int</b>, step: <b>int</b> }

<i>// Pure methods (no `mut`): return `Counter` (`-&gt; S`) or `(Counter, int)` (`-&gt; (S, R)`).</i>
Counter.bump(d: <b>int</b>) -&gt; Counter = <b>this</b> <b>with</b> { n = <b>this</b>.n + d };

Counter.take(d: <b>int</b>) -&gt; (Counter, <b>int</b>) = (<b>this</b> <b>with</b> { n = <b>this</b>.n + d }, <b>this</b>.n);

<i>// Readout 1 (Form 3): private `initial c`, bare trailing `c'` returns final state.</i>
count_tail(k: <b>int</b>) -&gt; <b>int</b> {
  final_c = <b>loop</b> i {
    <b>initial</b> c = Counter(n: 0, step: 2);
    <b>while</b> i &lt; k;
    c*.bump(c.step);
    c'
  };
  final_c.n
}

<i>// Readout 2 (Form 2): dot-exposed final frame (`initial .c` -&gt; `r.c`, `.seen'`).</i>
count_frame(k: <b>int</b>) -&gt; <b>int</b> {
  r = <b>loop</b> i {
    <b>initial</b> .c = Counter(n: 0, step: 2);
    <b>initial</b> seen = 0;
    <b>while</b> i &lt; k;
    old = c*.take(c.step);
    .seen' = seen + old;
  };
  r.c.n + r.seen'
}

main() -&gt; <b>int</b> = count_tail(4) + count_frame(4);</code></pre>

---

## 3. First-Class Bijective Maps (`BiMap`: `K <-> V`, `K <->? V`, `.inv`) & Auto-Total Constant Maps

Zed provides first-class bidirectional maps (`BiMap`) alongside total and partial maps:

- **Types:** `K <-> V` (total bijection) and `K <->? V` (partial bijection), with `.inv` returning the exact inverse view (`V <-> K` / `V <->? K`) satisfying `m.inv.inv == m` (machine-checked in Lean 4 `BiMapInvolutionSubtype`).
- **Auto-total constant maps & zero-alloc `S0` folding:** Grouping symbolic wire/opcode/register constants into a constant map or `BiMap` lets `zed-check` prove in-domain lookups total (zero `#notFound`, zero `else` boilerplate), while universal partial evaluation ($`\mathbf{S}_0`$) folds constant-key lookups to bare immediates at compile time (`0 B` heap, zero runtime lookup).
- **Zero bare magic numbers:** Use bare `#atom`s for internal discriminants (`type LogicOp = #bic | #orn | #eon;`) and grouped maps or `BiMap`s for external numeric wire/ABI/ISA tables — never flat `PREFIX_A = 0; PREFIX_B = 1;` clusters or long `op == 30 || op == 32 || ...` disjunctions.

<pre><code><i>// Internal discriminant: bare atoms (no wire integer needed).</i>
<b>type</b> LogicOp = <b>#bic</b> | <b>#orn</b> | <b>#eon</b>;

<i>// Wire/ISA bidirectional table: forward lookup `OPCODE[#add]` and inverse `OPCODE.inv[1]`.</i>
OPCODE: (<b>#add</b> | <b>#sub</b> | <b>#mul</b>) &lt;-&gt; <b>int</b>[1..=3] = {
  <b>#add</b> &lt;-&gt; 1,
  <b>#sub</b> &lt;-&gt; 2,
  <b>#mul</b> &lt;-&gt; 3,
};

encode(op: <b>#add</b> | <b>#sub</b> | <b>#mul</b>) -&gt; <b>int</b>[1..=3] = OPCODE[op];
decode(code: <b>int</b>[1..=3]) -&gt; <b>#add</b> | <b>#sub</b> | <b>#mul</b> = OPCODE.inv[code];</code></pre>

---

## 4. Embedded Bijective Grammars (`struct ... grammar`)

Rather than hand-writing ad-hoc byte scanners or text parsers, Zed lets you declare a **bijective grammar** directly on a `struct` or `type`. Through Futamura 1st projection ($`\mathbf{S}_0`$ partial evaluation) and `UMP-8` Law M6 codec fusion, grammars compile to zero-allocation, constant-stack streaming parsers and serializers (`0 B` intermediate heap):

- **Text phrase grammars:** `struct Vec3 grammar { "(" x: f64 "," y: f64 "," z: f64 ")" }` automatically derives `.parseText` and `.serializeText` (supporting `p*`, `p+`, `p?`, `p sep ","`, `alpha`, `digit`, `alnum`, `space`, `any`; nullable loops are statically rejected).
- **Exact token refinements:** `type Word = Utf8String matching grammar { alpha+ };` refines strings by exact grammar membership.
- **Binary wire grammars:** Binary facets (`with bits(1..=64)`, `with bitorder(#msb | #lsb)`, `with endian(#big | #little)`, `with length(n)`) derive `.parseBytes` and `.serializeBytes` (text and binary grammar clauses are never mixed in the same declaration; see [`zed/lib/net/tcp_ip_stack.zed`](https://github.com/ZedPL/zedc/blob/main/zed/lib/net/tcp_ip_stack.zed)).

<pre><code><b>struct</b> Vec3 <b>grammar</b> {
  "(" x: <b>f64</b> "," y: <b>f64</b> "," z: <b>f64</b> ")"
}

<b>struct</b> FrameHeader <b>grammar</b> {
  version: <b>u8</b> <b>with</b> bits(4),
  flags: <b>u8</b> <b>with</b> bits(4),
  length: <b>u16</b> <b>with</b> <b>endian</b>(<b>#big</b>),
}</code></pre>

---

## 5. Explicit Error & Sentinel Handling, Static Totality, & `OutcomeDisjointRestitution`

Zed has **zero `null`**, **zero exceptions**, and **zero `Result`/`Option` wrapper ceremonies**. Failures are ordinary `#atom` values carried in set-theoretic union types (`T | #outOfBounds | #divByZero`), governed by four strict rules so errors can never be silently swallowed:

- **Single-`else` multi-arm dispatch:** Handle one or more failure atoms in one `else` clause — inline (`else #a -> v1, #b -> v2`) or braced (`else { #a -> v1, #b -> v2 }`). Bare `e else fallback` (`E_SYN_BARE_ELSE`) and chained `e else #a -> 1 else #b -> 2` (`E_SYNTAX_CHAINED_ELSE`) are statically rejected. Propagate loose failure atoms across fields with `x?.field`.
- **Disjoint domain-atom rewrites (0 warnings, omit `@sentinel`):** Rewriting a low-level failure atom to a disjoint domain failure atom requires **no** annotation (`user = users[uid] else #notFound -> #userNotFound`, `a div b else #divByZero -> #zeroDivisor`, `#outOfBounds -> #invalidIndex(i)`). Putting `@sentinel` on a disjoint failure atom emits **`W_REDUNDANT_SENTINEL`**.
- **Explicit `@sentinel` in-domain defaults (zero runtime cost):** Returning a value whose type overlaps the success type `T_ok` from a reachable failure arm is permitted with zero warnings **only** when every overlapping return leaf is marked **`@sentinel`** — directly (`xs[i] else #outOfBounds -> @sentinel -1`), parenthesized (`@sentinel (-1)`, `@sentinel (a + b)` — `@sentinel` takes zero annotation arguments), or in **double-ended conditional forms**, either per-branch (`else #outOfBounds -> if i < 0 then @sentinel -1 else @sentinel MAX`) or wrapping the whole conditional/block (`else #outOfBounds -> @sentinel if i < 0 then -1 else MAX`). Unannotated in-domain fallbacks — both in `else` arms and in degenerate identity-unwrap `match e { #outOfBounds -> 0, v -> v }` — emit **`W_SILENT_SENTINEL`** (error under `--deny-warnings`). Placing `@sentinel` outside a legal failure-handler return site fails closed with **`E_MISPLACED_SENTINEL`**.
- **Statically total bounded `byte_at` / `char_at` & relational guards:** Seven bounded `Utf8String` primitives (`from_codepoint`, `.char_at`, `.byte_at`, `.slice`, `.len`/`.count`/`.byte_len`, `.bytes`, `str_from_bytes`) erase `#outOfBounds` automatically whenever bounds hold statically:
  - `s.byte_at(i)` narrows to statically total `int[0..=255]` inside `if i >= 0 && i < s.byte_len` (or `while i < s.byte_len`) and on constant string literals with statically proved `i`.
  - `s.char_at(i)` on a constant string literal with bounded `i: int[0..<s.len]` (such as `"0123456789abcdef".char_at(n)` for `n: int[0..=15]`) narrows to statically total `Utf8String` — zero `#outOfBounds` arm and zero character `match` ladder.
  - Positive relational guards (`while i < xs.len`, `if xs.len > 0`, `while stk.len > 0`) prove `xs[i]`, `xs.set(i, v)`, and `stk.pop()` statically total with zero runtime check.
- **`RC == 1` in-place `.set` & `OutcomeDisjointRestitution`:** Prefer bounds-checking **before** `.set` (`if idx >= 0 && idx < xs.len { xs.set(idx, val) } else { xs }`), which proves `xs.set(idx, val)` statically total with `xs` uniquely owned (`RC == 1`, `O(1)` in-place update, zero `#outOfBounds` branch). When a fallible update keeps an explicit failure arm whose outcome is disjoint from the success update (e.g., `xs.set(i, v) else #outOfBounds -> @sentinel xs`), the compiler's **Generalized Outcome-Disjoint Restitution** pass (machine-checked in Lean 4 `ZedVerify.OutcomeDisjointRestitution`) restores uniqueness (`RC == 2 -> RC == 1`) so in-place reuse is preserved without CoW cloning.

<pre><code><i>// 1. Disjoint domain-atom rewrite (0 warnings, omit @sentinel)</i>
lookup_user(users: <b>int</b> -&gt;? <b>int</b>, uid: <b>int</b>) -&gt; <b>int</b> | <b>#userNotFound</b> =
  users.get(uid) <b>else</b> <b>#notFound</b> -&gt; <b>#userNotFound</b>;

<i>// 2. Explicit @sentinel in-domain default (single- and double-ended forms, 0 warnings)</i>
at_or_neg1(xs: [<b>int</b>], i: <b>int</b>) -&gt; <b>int</b> = xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> -1;

clamp_index_read(xs: [<b>int</b>], i: <b>int</b>, hi_cap: <b>int</b>) -&gt; <b>int</b> =
  xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b>if</b> i &lt; 0 <b>then</b> <b><i>@sentinel</i></b> -1 <b>else</b> <b><i>@sentinel</i></b> hi_cap;

<i>// Equivalent wrapped double-ended form:</i>
clamp_index_wrapped(xs: [<b>int</b>], i: <b>int</b>, hi_cap: <b>int</b>) -&gt; <b>int</b> =
  xs[i] <b>else</b> <b>#outOfBounds</b> -&gt; <b><i>@sentinel</i></b> <b>if</b> i &lt; 0 <b>then</b> -1 <b>else</b> hi_cap;

<i>// 3. Statically total bounded char_at / byte_at / relational loop indexing (zero else!)</i>
hex_nibble(n: <b>int</b>[0..=15]) -&gt; <b>Utf8String</b> = "0123456789abcdef".char_at(n);

sum_bytes(s: <b>Utf8String</b>) -&gt; <b>int</b> = <b>loop</b> i {
  <b>initial</b> acc = 0;
  <b>while</b> i &lt; s.byte_len;
  acc' = acc + s.byte_at(i);
  acc'
};

<i>// 4. Statically total RC == 1 in-place array update</i>
safe_set(xs: [<b>int</b>], idx: <b>int</b>, val: <b>int</b>) -&gt; [<b>int</b>] =
  <b>if</b> idx &gt;= 0 &amp;&amp; idx &lt; xs.len { xs.set(idx, val) } <b>else</b> { xs };</code></pre>

---

## 6. Packed Imports, `CanonFmt(DotAssign)` & `ZedDoc` Hygiene

`zedc fmt` enforces one unique, non-configurable canonical layout (`CanonFmt(DotAssign)`):

- **Packed consecutive top-level imports:** Consecutive top-level `import` declarations are packed with **no blank line** between them, followed by exactly one blank line separating the import block from subsequent top-level declarations. Use selective, acyclic package imports (`import syntax.token.{Token, TokenKind};`) and domain-qualified standard library imports (`import libzed.<domain>.<mod>;` across `core`, `math`, `algo`, `text`, `sys`, `proto`, `codec`, `vfs`) with zero wildcards.
- **Canonical layout limits:** Strictly **2 ASCII spaces** per indent (`CANON_INDENT_WIDTH = 2`), **`<= 110` columns** (`CANON_LINE_WIDTH = 110`), `<= 500` LOC/file, `<= 80` LOC/function, LF endings, flush colons (`x: int = 1;`), tight `^` (`2^32`), tight ranges (`0..<n`), tight `.` on exposed targets (`.x = e;`), and canonical punning (`Point(x:, y:)` rather than `Point(x: x, y: y)`). Always run `zedc fmt <file.zed>` rather than manual line wrapping.
- **Checked `ZedDoc` (`zedc doc --test --document-private --strict-links --dot-assign`):** Start every module with `//!`, place `///` above every top-level declaration, use `[sym]` for checked cross-links, and wrap non-link brackets (`` `[int]` ``, `` `xs[i]` ``, `` `int[0..=15]` ``) in backticks so `--strict-links` reports zero unresolved links.

<pre><code><b>import</b> libzed.core.text;
<b>import</b> libzed.algo.sort;
<b>import</b> syntax.token.{Token, TokenKind};

<i>/// Formats a point with canonical punning and tight range iteration.</i>
<b>struct</b> Point { x: <b>int</b>, y: <b>int</b> }</code></pre>

---

## 7. Collections, `BiMap .inv`, Zero-Alloc `stream_fuse` & Direct-Array Lowering

Idiomatic collection pipelines compile directly to zero-allocation native loops without manual staging:

- **Direct-array collection lowering (`#144`):** Known-`Array` receivers bypass `SeqOrderedValues` -> `PamSeq` copies, giving **`O(1)` `0 B` `first`/`last`**, **`0 B` `fold`**, and **`18.06x` faster `O(N)` `ArrayPush` `flatMap`**.
- **Multi-stage `stream_fuse` pipelines (`#151`):** Chained push-pull and short-circuiting collection pipelines fuse into single zero-allocation register loops (**`7.07x` speedup**), certified by `zed-verify`'s tiny-TCB `stream_fuse_check`.
- **`BiMap .inv`, SIMD tag-window `FlatMap` & radix-16 `PMapBTree` (`#142`, `#143`, `#145`):** `BiMap .inv` resolves ahead of UFCS shadowing and constant-folds at elaboration time; **SIMD tag-window `FlatMap`** (`87.5%` load factor, zero tombstones) and **radix-16 persistent `PMapBTree`** alongside `PVec`/`PAM` take `RC == 1` unique-owner in-place fast paths; and `zed-resolve` uses an `O(1)` undo-trail `ScopeStack` for fast incremental checks.

---

## 8. Shell Pipelines (`with prop: val`), Multi-Call `zedi`/`zedsh` & Cross-Platform Guard Tree-Shaking

Zed scripts execute natively via multi-call **`zedi`** ("Jedi" — JIT default, `--interp` pure interpreter, `zedi -e '<expr>'`, interactive REPL, `#!/usr/bin/env zedi`) or **`zedsh`** (`zedsh -c '<code>'`, `#!/usr/bin/env zedsh`, interactive shell). External commands and pipelines use explicit `with prop: val` routing so `stderr`, exit codes, and arguments never fail silently or word-split:

- **Single-stream `|` pipelines & `with stderr:`:** Bare `` `cmd1` | `cmd2` `` is rejected (`E_PIPE_UNHANDLED_STDERR`) until `stderr` is routed via `with stderr: #drop | #merge | m.stderr | fs["e.log"] | fs["e.log"]::append | => errVar` (plus `with cwd:`, `with env:`, `with timeout:`, `with bytes: true`, `with exit: #capture`), paired with rightward `=>` bindings/sinks.
- **Universal Unix-structured paths & `S0` guard tree-shaking:** Verified across **9/9 Cross-OS × Cross-ISA CI** (Linux/macOS/Windows `x86_64`+`aarch64`, QEMU `aarch64`+`riscv64`, `wasm32-wasi`), all Zed filesystem paths use `/` separators — on Windows hosts, `rt/win_path` transparently translates `/c/Users/alice/app.zed` ↔ `\\?\C:\Users\alice\app.zed` and UNC `//srv/sh/a.zed` ↔ `\\?\UNC\srv\sh\a.zed`. Platform-specific code branches using ordinary `target_os()`, `target_isa()`, or `TargetSpec` guards — compile-time `S0` folding type-checks every branch on every host and erases **100% of unselected OS/ISA branches, strings, and platform adapters to `0 B` per binary**.

<pre><code><i>#!/usr/bin/env zedi</i>
<i>// Multi-stage pipeline with explicit `with prop: val` routing and `=&gt;` sinks.</i>
`rg`["WARN", "src/"] <b>with</b> stderr: =&gt; rg_err
  | `sort` <b>with</b> stderr: m.stderr
  | `uniq`["-c"] <b>with</b> stderr: <b>#drop</b>
  =&gt; summary;</code></pre>

---

## 9. Whole-Codebase Typed AST Search & Idiom Audits (`zedc query --ast-match`)

Instead of brittle regex greps, Zed provides a two-phase $`O(N \log N)`$ whole-codebase structural AST and type-signature matcher shared identically across CLI (`zedc query --ast-match` / `--sig-match`), MCP (`lsp_ast_match`), and LSP (`zed/astSearch`):

- **Conflict-free typed metavariables (`${var:kind}` / `$var`):** Plain `$var` matches any node in its host position; typed, optional, and variadic slots use self-delimited `${var:kind}` (`${tag:atom}`, `${p:ident}`, `${g:expr?}`, `${...args{1..=3}}`) so `:` never collides with Zed's `x: Type`, named arguments, or `with prop: val` syntax (bare `$var:kind` is parsed as slot `$var` plus Zed token `:`).
- **Strict `$` uniqueness & `where` relations:** Every named `$` symbol must be unique (`E_PAT_DUPLICATE_SYMBOL`) so results map each `$symbol` 1-to-1 to exact `CaptureRecord` spans and inferred types (`$symbol -> CaptureRecord` JSON span map); express cross-slot equality or subtyping explicitly in `--where-json` (`same_symbol`, `same_def`, `same_ast`, `same_type`, `subtype`, `disjoint_type`, `overlaps_type`).

```bash
# Find unannotated in-domain sentinel `else` arms missing @sentinel
zedc query --root . --dot-assign --json \
  --ast-match '$expr else ${tag:atom} -> $val' \
  --slots-json '{"$val":{"lacks_annot":["sentinel"]}}' \
  --where-json '[{"overlaps_type":["$val","$expr"]}]'

# Find all 1-3 param functions taking Utf8String and returning #outOfBounds
zedc query --root . --dot-assign --json \
  --sig-match '(${...pre}, Utf8String, ${...post}) -> ${ok:type} | #outOfBounds' \
  --slots-json '{"$pre":{"max":2},"$post":{"max":2}}'

# Run the built-in 10-rule pure-Zed AST idiom & style hygiene auditor
zedc audit --idioms --dot-assign --json .
```

---

## 10. Nanosecond Monotonic Timers, Immutable `Random`, & `@refines(by:)` / `lemma(p)`

- **Low-Overhead Nanosecond Monotonic Timer & Wall Clock:** Alongside wall-clock timestamps, Zed's `Clock` port provides a low-overhead nanosecond monotonic timer mapped directly to **Linux vDSO `CLOCK_MONOTONIC`**, **macOS `CLOCK_UPTIME_RAW`**, **Windows 128-bit QPC**, and **WASI `clock_time_get`** — monotonic across NTP adjustments and specialized per target via `S0` guard tree-shaking (`0 B` unselected OS adapters).
- **Immutable Value-Threaded `Random` Object:** Because Zed forbids shared mutable global state, random generation threads an immutable `Random` value cleanly through pure functions and parallel forks:
  - **`Random.from_seed(seed)`** — deterministic **Xoshiro256++** PRNG returning `(next_rng, value)` with **`split()`** to derive independent, deterministic child generators across parallel tasks and reproducible simulations.
  - **`Random.system`** — **ChaCha20 CSPRNG** seeded from OS entropy with continuous **NIST SP 800-90B Repetition Count** and **Adaptive Proportion** entropy health monitoring, failing closed with typed **`#insufficientEntropy`**, **`#entropyHealthFailed`**, and **`#nonCryptoRng`** errors (preventing deterministic `Random.from_seed` generators from reaching cryptographic sinks).
- **`@refines(by:)` & `S0`-Erased `lemma(p)`:** Attach machine-checked refinement proofs to declarations with `@refines(by:)` and factor reusable proof obligations into `lemma(p)` helpers that are verified at compile time and erased completely at `S0` (`0 B` runtime cost).

---

## Further Reading

- **[Features](Features)** — Full two-part catalog of Zed's unified tools ([`zedc`](Command-Line-Options) compiler/LSP/MCP, [`zedi`](Zedi-and-Zedsh) interpreter/JIT/REPL, and [`zedsh`](Zedi-and-Zedsh) typed shell), 16 installation channels (including Omarchy & Arch Linux), automatic parallelization and recurrence-to-DP lowering, partial evaluation, streaming fusion, crash-isolated C FFI, numerics, units, AD, nanosecond timers, immutable `Random`, and zero-SDK Cross-OS × Cross-ISA targets.
- **[Unified Memory Plan](Unified-Memory-Plan)** — How `Theta` SROA, Perceus `RC == 1` reuse, `OutcomeDisjointRestitution`, SIMD tag-window `FlatMap`, radix-16 `PMapBTree`, and Law M6 codec fusion execute pure Zed with `0 B` heap.
- **[Tooling & MCP](Tooling-and-MCP)** — Using `zedc fmt`, `zedc check`, `zedc doc`, `zedc query --ast-match`, `zedc opt-audit`, `zedc sim`, `zedc profile`, `zedc proof --audit`, `zedc cache`, `zedi`, `zedsh`, RP-DAG dynamic-input dirty-cone LSP, and the **20-tool** LSP-backed MCP `2024-11-05` server.
- **[Verification](Verification)** — **`2,241` zero-trust Lean 4 theorems** (`2,241/2,241` axiom guards, `0` `sorry`, `0` custom axioms), `22/22` closed legacy Rust bootstrap packages, `23/23` sealed pure-Zed backend packages, 9/9 Cross-OS × Cross-ISA CI, 4-way differential parity, and adversarial SMT fuzzing.
