# Zed Language Guide

> Authoritative quick-reference for writing idiomatic, compiler-verified Zed (`DotAssign` canonical syntax, synced to [`ZedPL/zedc`](https://github.com/ZedPL/zedc) `7d782618b`). For the full 7-part specification see [`design/README.md`](https://github.com/ZedPL/zedc/blob/main/design/README.md) and [`design/ZED_AUTHORING_PROMPT.md`](https://github.com/ZedPL/zedc/blob/main/design/ZED_AUTHORING_PROMPT.md).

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

```zed
struct Counter { n: int, step: int }

// Pure methods (no `mut`): return `Counter` (`-> S`) or `(Counter, int)` (`-> (S, R)`).
Counter.bump(d: int) -> Counter = this with { n = this.n + d };

Counter.take(d: int) -> (Counter, int) = (this with { n = this.n + d }, this.n);

// Readout 1 (Form 3): private `initial c`, bare trailing `c'` returns final state.
count_tail(k: int) -> int {
  final_c = loop i {
    initial c = Counter(n: 0, step: 2);
    while i < k;
    c*.bump(c.step);
    c'
  };
  final_c.n
}

// Readout 2 (Form 2): dot-exposed final frame (`initial .c` -> `r.c`, `.seen'`).
count_frame(k: int) -> int {
  r = loop i {
    initial .c = Counter(n: 0, step: 2);
    initial seen = 0;
    while i < k;
    old = c*.take(c.step);
    .seen' = seen + old;
  };
  r.c.n + r.seen'
}

main() -> int = count_tail(4) + count_frame(4);
```

---

## 3. First-Class Bijective Maps (`BiMap`: `K <-> V`, `K <->? V`, `.inv`) & Auto-Total Constant Maps

Zed provides first-class bidirectional maps (`BiMap`) alongside total and partial maps:

- **Types:** `K <-> V` (total bijection) and `K <->? V` (partial bijection), with `.inv` returning the exact inverse view (`V <-> K` / `V <->? K`) satisfying `m.inv.inv == m` (machine-checked in Lean 4 `BiMapInvolutionSubtype`).
- **Auto-total constant maps & zero-alloc `S0` folding:** Grouping symbolic wire/opcode/register constants into a constant map or `BiMap` lets `zed-check` prove in-domain lookups total (zero `#notFound`, zero `else` boilerplate), while universal partial evaluation ($`\mathbf{S}_0`$) folds constant-key lookups to bare immediates at compile time (`0 B` heap, zero runtime lookup).
- **Zero bare magic numbers:** Use bare `#atom`s for internal discriminants (`type LogicOp = #bic | #orn | #eon;`) and grouped maps or `BiMap`s for external numeric wire/ABI/ISA tables — never flat `PREFIX_A = 0; PREFIX_B = 1;` clusters or long `op == 30 || op == 32 || ...` disjunctions.

```zed
// Internal discriminant: bare atoms (no wire integer needed).
type LogicOp = #bic | #orn | #eon;

// Wire/ISA bidirectional table: forward lookup `OPCODE[#add]` and inverse `OPCODE.inv[1]`.
OPCODE: (#add | #sub | #mul) <-> int[1..=3] = {
  #add <-> 1,
  #sub <-> 2,
  #mul <-> 3,
};

encode(op: #add | #sub | #mul) -> int[1..=3] = OPCODE[op];
decode(code: int[1..=3]) -> #add | #sub | #mul = OPCODE.inv[code];
```

---

## 4. Embedded Bijective Grammars (`struct ... grammar`)

Rather than hand-writing ad-hoc byte scanners or text parsers, Zed lets you declare a **bijective grammar** directly on a `struct` or `type`. Through Futamura 1st projection ($`\mathbf{S}_0`$ partial evaluation) and `UMP-8` Law M6 codec fusion, grammars compile to zero-allocation, constant-stack streaming parsers and serializers (`0 B` intermediate heap):

- **Text phrase grammars:** `struct Vec3 grammar { "(" x: f64 "," y: f64 "," z: f64 ")" }` automatically derives `.parseText` and `.serializeText` (supporting `p*`, `p+`, `p?`, `p sep ","`, `alpha`, `digit`, `alnum`, `space`, `any`; nullable loops are statically rejected).
- **Exact token refinements:** `type Word = Utf8String matching grammar { alpha+ };` refines strings by exact grammar membership.
- **Binary wire grammars:** Binary facets (`with bits(1..=64)`, `with bitorder(#msb | #lsb)`, `with endian(#big | #little)`, `with length(n)`) derive `.parseBytes` and `.serializeBytes` (text and binary grammar clauses are never mixed in the same declaration; see [`zed/lib/net/tcp_ip_stack.zed`](https://github.com/ZedPL/zedc/blob/main/zed/lib/net/tcp_ip_stack.zed)).

```zed
struct Vec3 grammar {
  "(" x: f64 "," y: f64 "," z: f64 ")"
}

struct FrameHeader grammar {
  version: u8 with bits(4),
  flags: u8 with bits(4),
  length: u16 with endian(#big),
}
```

---

## 5. Single-`else` Multi-Arm Failure Handling & Set-Theoretic Types

Zed has **zero `null`**, **zero exceptions**, and **zero `Result`/`Option` wrapper ceremonies**. Failures are ordinary `#atom` values carried in set-theoretic union types (`T | #outOfBounds | #divByZero`):

- **Single-`else` multi-arm dispatch:** Handle one or more failure atoms in one `else` clause:
  - Inline: `xs[i] else #outOfBounds -> 0` or `a div b else #divByZero -> 0, #overflow -> -1`
  - Braced: `parse(s) else { #eof -> 0, #badSyntax -> -1 }`
  - Bare `else fallback` (`E_SYN_BARE_ELSE`) and chained `e else #a -> 1 else #b -> 2` (`E_SYNTAX_CHAINED_ELSE`) are statically rejected.
- **Propagate with `?.`:** `x?.field` propagates loose failure atoms without unwrapping (rejected on family data atoms declared in a `type`).
- **RC=1 in-place mutation rule:** Always bounds-check before `.set`/`.pop` and write `else #outOfBounds -> []` (never `else #outOfBounds -> xs`, which keeps a second reference to `xs` alive at `RC = 2` and defeats in-place Perceus reuse).

---

## 6. Packed Imports, `CanonFmt(DotAssign)` & `ZedDoc` Hygiene

`zedc fmt` enforces one unique, non-configurable canonical layout (`CanonFmt(DotAssign)`):

- **Packed consecutive top-level imports:** Consecutive top-level `import` declarations are packed with **no blank line** between them, followed by exactly one blank line separating the import block from subsequent top-level declarations. Use selective, acyclic package imports (`import syntax.token.{Token, TokenKind};`) and domain-qualified standard library imports (`import libzed.<domain>.<mod>;` across `core`, `math`, `algo`, `text`, `sys`, `proto`, `codec`, `vfs`) with zero wildcards.
- **Canonical layout limits:** Strictly **2 ASCII spaces** per indent (`CANON_INDENT_WIDTH = 2`), **`<= 110` columns** (`CANON_LINE_WIDTH = 110`), `<= 500` LOC/file, `<= 80` LOC/function, LF endings, flush colons (`x: int = 1;`), tight `^` (`2^32`), tight ranges (`0..<n`), tight `.` on exposed targets (`.x = e;`), and canonical punning (`Point(x:, y:)` rather than `Point(x: x, y: y)`). Always run `zedc fmt <file.zed>` rather than manual line wrapping.
- **Checked `ZedDoc` (`zedc doc --test --document-private --strict-links --dot-assign`):** Start every module with `//!`, place `///` above every top-level declaration, use `[sym]` for checked cross-links, and wrap non-link brackets (`` `[int]` ``, `` `xs[i]` ``, `` `int[0..=15]` ``) in backticks so `--strict-links` reports zero unresolved links.

```zed
import libzed.core.text;
import libzed.algo.sort;
import syntax.token.{Token, TokenKind};

/// Formats a point with canonical punning and tight range iteration.
struct Point { x: int, y: int }
```

---

## 7. Collections, `BiMap .inv`, Zero-Alloc `stream_fuse` & Direct-Array Lowering

Idiomatic collection pipelines compile directly to zero-allocation native loops without manual staging:

- **Direct-array collection lowering (`#144`):** Known-`Array` receivers bypass `SeqOrderedValues` -> `PamSeq` copies, giving **`O(1)` `0 B` `first`/`last`**, **`0 B` `fold`**, and **`18.06x` faster `O(N)` `ArrayPush` `flatMap`**.
- **Multi-stage `stream_fuse` pipelines (`#151`):** Chained push-pull and short-circuiting collection pipelines fuse into single zero-allocation register loops (**`7.07x` speedup**), certified by `zed-verify`'s tiny-TCB `stream_fuse_check`.
- **`BiMap .inv` & unique-owner containers (`#142`, `#143`, `#145`):** `BiMap .inv` resolves ahead of UFCS shadowing and constant-folds at elaboration time; `FlatMap`/`PMap`/`PVec`/`PAM` take `RC == 1` unique-owner in-place fast paths; and `zed-resolve` uses an `O(1)` undo-trail `ScopeStack` for fast incremental checks.

---

## Further Reading

- **[Zed Features](Zed-Features)** — Full catalog of Zed's partial evaluation, streaming fusion, numerics, units, AD, and 7 compilation targets.
- **[Unified Memory Plan](Unified-Memory-Plan)** — How `Theta` SROA, Perceus `RC == 1` reuse, and Law M6 codec fusion execute pure Zed with `0 B` heap.
- **[Tooling & MCP](Tooling-and-MCP)** — Using `zedc fmt`, `zedc check`, `zedc doc`, and the 19-tool LSP-backed MCP `2024-11-05` server.
- **[Verification](Verification)** — `1,327` zero-trust Lean 4 theorems, `22/22` closed Rust crates, 4-way differential parity, and adversarial SMT fuzzing.
