# Tooling, Three Binaries (`zedc`/`zedi`/`zedsh`), AST Search, RP-DAG LSP & MCP

> Complete guide to the **`zedpl`** toolchain (**`zedc`** compiler/LSP/MCP, **`zedi`** "Jedi" interpreter/JIT/REPL, **`zedsh`** shell), one-command AI agent setup (`zedc mcp install`), whole-codebase typed AST & type-signature search (`zedc query --ast-match`), native RP-DAG incremental LSP watching, global bounded-LRU build cache (`zedc cache`), optimizer fallback, VOPR simulation, Quartz profiling & proof-trust auditors (`zedc opt-audit`, `zedc sim`, `zedc profile`, `zedc proof --audit`, `zedc kernel-gate`), VS Code extension (`zedpl.zed-language-server`), and the **20-tool LSP-backed MCP `2024-11-05` server** (`zedc mcp`), synced to [`ZedPL/zedc`](https://github.com/ZedPL/zedc).

---

## 0. Three Binaries (`zedc`, `zedi`, `zedsh`) & Quick Install

Every signed **`zedpl`** release (macOS Developer ID `org.zedpl.*` notarized, Windows Authenticode signed, SLSA provenance) installs **`zedc`**, **`zedi`**, and **`zedsh`** (see [INSTALL.md](https://github.com/ZedPL/zedc/blob/main/INSTALL.md) for all platform package managers and [Command-Line Options](Command-Line-Options) for the complete flag reference):

- **`zedc`** — compiler, formatter (`fmt`), test/bench/cover/sim/profile, AST search (`query --ast-match`), proof/cache/opt-audit tools, LSP (`zedc lsp`), and 20-tool MCP server (`zedc mcp` / `zedc mcp install`).
- **`zedi`** (*"Jedi"*) — standalone interpreter, JIT script runner, and interactive REPL: `zedi` (REPL), `zedi <script.zed> [args...]` (fast JIT default; `--interp` pure ZIR interpreter), `zedi -e '<expr>'`, `zedi -` (stdin), and `#!/usr/bin/env zedi` shebangs. See the dedicated **[`zedi` & `zedsh` Scripting & Shell Guide](Zedi-and-Zedsh)**.
- **`zedsh`** — interactive & scripting shell (`zedsh`, `zedsh -c '<code>'`, `zedsh <script.zed>`, `#!/usr/bin/env zedsh`, `-l`/`--login` `/etc/shells` support) featuring single-stream `|` pipelines with explicit `with prop: val` / `with stderr:` routing and `=>` sinks, plus Unix-structured paths (`/c/...`, `//srv/sh/...`) even on Windows. See **[`zedi` & `zedsh` (with 12 Bash-to-Zed examples)](Zedi-and-Zedsh)**.

```bash
# Linux / macOS (SHA-256 verified)          # Windows PowerShell (SHA-256 verified)
curl -fsSL https://zedpl.org/install.sh | sh  # irm https://zedpl.org/install.ps1 | iex

# Install the VS Code / Open VSX extension:
code --install-extension zedpl.zed-language-server
```

---

## 1. LSP-Backed MCP `2024-11-05` Server (`zedc mcp`)

Because Zed is a brand-new language, LLMs have little or no Zed code in their pre-training data. `zedc mcp` solves this completely by speaking **Model Context Protocol `2024-11-05`** over stdio (`initialize`, `tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list`, `prompts/get`), serving the authoritative language authoring prompt, grammar, style guide, CLI reference, and 20 live compiler & LSP semantic tools directly from the `zedc` binary.

### One-Command Auto-Install for AI Agent Harnesses

Run one command to scan your machine (OS-aware across Linux, macOS, and Windows) for installed AI coding harnesses — Claude Code, OpenAI Codex CLI, Gemini CLI, Google Antigravity, Cursor, Windsurf, Claude Desktop, VS Code / GitHub Copilot, OpenCode, Cline, and Roo Code — safely merge the `zed` MCP server entry without overwriting existing settings, and report every updated directory:

```bash
zedc mcp install
# Preview changes without writing files:
zedc mcp install --dry-run
```

Restart your agent harnesses afterward so they pick up the `zed` MCP server. Then simply tell your agent to use the `zed` MCP server to develop a project in Zed — the built-in authoring prompt guides it to read the syntax/docs, write thorough tests, and verify until zero warnings or errors remain.

*(To invoke the stdio server directly or configure harnesses manually, run `zedc mcp --root .` or see [INSTALL.md](https://github.com/ZedPL/zedc/blob/main/INSTALL.md#manual-mcp-server-configuration).)*

### 1.1 The 20 MCP Tools (7 Core + 13 `lsp_*` Semantic Tools)

| Category | Tool Name | Purpose |
| --- | --- | --- |
| **Core (7)** | `dev` | Unified check/build/run/test development entrypoint for a workspace or file |
| **Core (7)** | `explain` | Offline $`O(1)`$ lookup across all **400** cataloged diagnostic codes (`diag_catalog`) |
| **Core (7)** | `skills` | Lists and queries embedded compiler authoring skills and domain guidelines |
| **Core (7)** | `ports` | Audits declared and reachable `PortCaps` capabilities for a module or package |
| **Core (7)** | `cover` | Static reachability and failure-atom coverage analysis |
| **Core (7)** | `patch_apply` | Verified, syntax- and type-checked patch application with atomic rollback |
| **Core (7)** | `skill_prompt` | Serves the full embedded Zed authoring prompt (`design/ZED_AUTHORING_PROMPT.md`) |
| **LSP (13)** | `lsp_diagnostics` | Compiler-exact diagnostics with spans, severity, codes, and quick-fix hints |
| **LSP (13)** | `lsp_hover` | Resolved set-theoretic type, facet, unit, effect, and `ZedDoc` hover info |
| **LSP (13)** | `lsp_definition` | Jump-to-definition across local declarations, imports, and `libzed` packages |
| **LSP (13)** | `lsp_references` | Workspace-wide exact symbol reference search |
| **LSP (13)** | `lsp_document_symbols` | Structured outline of declarations, structs, methods, and grammars in a file |
| **LSP (13)** | `lsp_workspace_symbols` | Cross-workspace symbol search |
| **LSP (13)** | `lsp_completions` | Type- and scope-aware completion candidates (including UFCS and `#atom` completions) |
| **LSP (13)** | `lsp_inlay_hints` | Inferred refinement domains, failure atoms (`↑ #atom`), units, ownership modes, `OptFallback` decline notes, and loop readout types |
| **LSP (13)** | `lsp_code_actions` | Compiler-verified refactors and diagnostic quick fixes |
| **LSP (13)** | `lsp_rename_preview` | Scope-safe multi-file symbol rename preview before committing edits |
| **LSP (13)** | `lsp_format` | Zero-drift `CanonFmt(DotAssign)` formatting (`4`-space indent, `<= 110` cols) |
| **LSP (13)** | `lsp_semantic_tokens` | Exact semantic token stream for syntax highlighting and AST-aware tooling |
| **LSP (13)** | `lsp_ast_match` | Whole-codebase typed AST pattern & type-signature search backed by LSP custom request `zed/astSearch` (honoring unsaved in-memory LSP buffers) |

### 1.2 MCP Resources & Prompts

- **Resources (`resources/list`, `resources/read`):**
  - `zed://prompt/authoring` — serves [`design/ZED_AUTHORING_PROMPT.md`](https://github.com/ZedPL/zedc/blob/main/design/ZED_AUTHORING_PROMPT.md) verbatim.
  - `zed://skills/index` — index of embedded compiler authoring skill topics.
  - `zed://skills/<topic>` — topic-specific authoring rules and verified idioms.
- **Prompts (`prompts/list`, `prompts/get`):**
  - `zed-authoring` — injects the canonical Zed authoring specification prompt.
  - `zed-skill` (argument: `topic`) — injects a targeted embedded skill topic from `zed://skills/index`.

---

## 2. Whole-Codebase Typed AST & Type-Signature Search (`zedc query --ast-match`, `lsp_ast_match`, `zed/astSearch`)

Specified normatively in [`design/06-tooling-and-architecture/06-ast-pattern-and-type-signature-matching.md`](https://github.com/ZedPL/zedc/blob/main/design/06-tooling-and-architecture/06-ast-pattern-and-type-signature-matching.md) and shared identically across CLI (`zedc query --ast-match` / `--sig-match`), MCP (`lsp_ast_match`), and LSP (`zed/astSearch`, mirrored in pure Zed `zed/selfhost/driver/ast_match/`), Zed's structural search engine executes in two phases in $`O(N \log N)`$ workspace time:

1. **Conflict-free self-delimited `${var:kind}` metavariables:** Plain `$var` matches any node in its host position; kind-constrained, optional, and variadic slots use self-delimited `${var:kind}` (`${tag:atom}`, `${p:ident}`, `${op:cmp}`, `${g:expr?}`, `${...args{1..=3}}`, `${x:ident}'`, `.${f:ident}`) so `:`, `{`, `?`, and `...` never collide with Zed's `x: Type`, named arguments, `with prop: val`, `?.`, or spread syntax (bare `$var:kind` parses as slot `$var` followed by Zed token `:`, and unbraced `{`/`?`/`*`/`+` modifiers fail closed with `E_PAT_UNBRACED_MODIFIER`).
2. **All 11 grammar entry roots & strict `$` uniqueness:** Patterns compile across every production of `syntax.peg` (`expr`, `stmt`, `stmts`, `decl`, `type`, `pat`, `arm`, `else_arm`, `annot`, `unit`, `signature`, with deterministic `"auto"` root inference). Every named `$` symbol must be globally unique (`E_PAT_DUPLICATE_SYMBOL`; `$match` is reserved for the root hit) so every result maps `$symbol -> CaptureRecord` (`file`, `line`, `col`, `char_offset`, `byte_offset`, `lsp_range`, `span`, `ast_kind`, `inferred_type`, `def_location`, `file_hash`) cleanly into `patch_apply` or LSP navigation.
3. **Two-phase $`O(N \log N)`$ execution & `where` predicates:**
   - **Phase 1 (Zero type-checking):** Pre-filters `.zed` files with a single-pass lexical `StructuralFingerprint` scan and runs a stackless iterative AST matcher over BLAKE3-cached `AstArena` + `LineIndex` structures, checking `SlotKind`, `in`/`not_in`/`regex`, `has_annot`/`lacks_annot`, and Phase-1 `where` relations (`same_symbol`, `same_ast`).
   - **Phase 2 (Lazy incremental typing on surviving candidates only):** Triggered only when `kind == "signature"`, slot `type`/`pure` filters, Phase-2 `where` predicates (`same_def`, `same_type`, `subtype`, `disjoint_type`, `overlaps_type`, `in_scope_of`), or `include_types`/`include_defs` are requested.

```bash
# 1. Audit unannotated in-domain sentinel `else` arms missing @sentinel
zedc query --root . --dot-assign --json \
  --ast-match '$expr else ${tag:atom} -> $val' \
  --slots-json '{"$val":{"lacks_annot":["sentinel"]}}' \
  --where-json '[{"overlaps_type":["$val","$expr"]}]'

# 2. Audit Perceus RC == 2 `.set` CoW fallback traps
zedc query --root . --dot-assign --json \
  --ast-match '$recv.set($idx, $val) else #outOfBounds -> $fallback' \
  --where-json '[{"same_ast":["$recv","$fallback"]}]'

# 3. Audit Utf8String.byte_at identity-unwrap match boilerplate (Phase-2 type-filtered)
zedc query --root . --dot-assign --json \
  --ast-match 'match $recv.byte_at($idx) { #outOfBounds -> $def, ${p:ident} -> ${b:ident} }' \
  --slots-json '{"$recv":{"type":"Utf8String"}}' \
  --where-json '[{"same_symbol":["$p","$b"]}]'

# 4. Run the pure-Zed 10-rule AST idiom & style hygiene auditor (+ optional safe --fix)
zedc audit --idioms --dot-assign --json .
```

The pure-Zed AST idiom refactoring engine (`zed/selfhost/zedc/ast_idiom_audit/`) packages the standard whole-codebase audit rules (`#silentSwallower`, `#rc2CowTrap`, `#verboseIdentityMatch`, `#forbiddenFilterMethod`, `#missingModuleDoc`, `#missingDeclDoc`, `#over500Lines`, `#over110Cols`, `#over80FnLines`, `#flatConstCluster`) with deterministic CLI, JSON, and SARIF output plus safe non-overlapping auto-fix (`--dry-run` / `--fix`).

---

## 3. Native RP-DAG Dynamic-Input Dirty-Cone LSP AST Splicing & Outline Parser

Instead of bespoke ad-hoc editor caches, Zed's pure-Zed incremental LSP engine (`zed/selfhost/zedc/lsp_rp_watcher/`) wires workspace updates directly onto Zed's Reactive Programming (RP) DAG for **RP-DAG dynamic-input dirty-cone LSP AST splicing**:

- **Input Partitioning (`input_partition.zed`):** Separates immutable `StaticInputs` (prelude hash, syntax mode, strictness) from live dynamic `WaveEvent`s (`#disk` files and `#overlay` editor buffers), hashing per-wave inputs so **unchanged dynamic inputs incur zero recomputation** while **changed dynamic inputs** seed the minimal dirty roots.
- **Cycle-Safe Topological Dirty-Cone Transitive Closure (`dirty_cone.zed`):** Tracks `forward_deps` and `reverse_deps` in a canonical `DepGraph`, computes the exact topological reverse-dependency **dirty-cone transitive closure** (`compute_dirty_cone`) from changed dynamic inputs only, and halts downstream propagation immediately via **export-signature early cutoff** whenever a changed unit's public signature hash matches its cached signature hash.
- **Minimal AST/Symbol Splicing (`ast_splicer.zed`):** Recompiles **only** surviving dirty units in topological order, splices updated per-unit `UnitAstSlice`s into the live `LspModel` and `symbol_index` without touching unchanged units, and emits exact `SpliceTelemetry` (`unchanged_reused`, `dirty_recompiled`, `early_cutoffs`, `spliced_units`, `removed_units`).
- **Outline-First Body-Skipping Incremental Parser (`zed/selfhost/syntax/outline_inc/`):** Scans top-level declarations in one linear pass without building a full AST or token stream for skipped bodies, tracking comment-/whitespace-immune `sig_hash`, raw `body_hash`, and item-relative spans so body-only edits stay sub-100 ms.

---

## 4. Essential `zedc` CLI Commands

Every `zedc` command supports deterministic JSON output (`--json`); see [Command-Line Options](Command-Line-Options) for the complete flag reference across `zedc`, `zedi`, and `zedsh`:

| Command | Purpose |
| --- | --- |
| `zedc fmt <file.zed>` / `zedc fmt --check <file.zed>` | Auto-formats `.zed` files in place (`CanonFmt(DotAssign)`: `4`-space indent, `<= 110` cols, packed consecutive top-level imports, canonical punning `x:`) and verifies structural AST equality before atomic write. |
| `zedc check --deny-warnings --dot-assign <file.zed>` | Full static type, refinement-domain, `@sentinel` (`W_SILENT_SENTINEL` / `W_REDUNDANT_SENTINEL` / `E_MISPLACED_SENTINEL`), facet, taint, `@cryptosafe`, and `W_UNUSED_VALUE` checking. |
| `zedc doc --test --document-private --strict-links --dot-assign` | Compiles and executes ```` ```zed ```` doctests and enforces zero unresolved `[sym]` cross-links across `//!` and `///` doc comments. |
| `zedc query --ast-match <PAT>` / `--sig-match <SIG>` / `--holes` | Whole-codebase typed AST & type-signature search (`${var:kind}`, `--slots-json`, `--where-json`, `--json`) and typed `?` hole candidate enumeration (`E_TYPED_HOLE`). |
| `zedc audit --idioms [--fix \| --dry-run] [--sarif \| --json]` | Runs the 10-rule pure-Zed AST idiom and style-hygiene rulepack with optional non-overlapping safe auto-fixes. |
| `zedc proof --audit <SYMBOL> --no-cache` | **Cache-bypassing transitive trust-closure auditor** (`zed/selfhost/verify/proof_audit/`): ignores `DirtyCone` early-cutoff caches, verifies BLAKE3 `.zedi` & certificate bindings across cycles, prints canonical `PreSpecZir` propositions and every reachable `@assume`, `@foreign`, `zed.manifest` grant, and unverified waiver, and runs the 6-fault planted soundness mutation suite (`>= 98.0%` kill rate). |
| `zedc kernel-gate [--self-test]` / `zedc proof --kernel-gate` | **Anti-cheating Lean 4 kernel baseline gate** (`zed/selfhost/verify/kernel_gate/`): enforces `verify/lean/baseline.lock` SHA-256 locks, scans all **28 forbidden Lean 4 bypass patterns**, and runs the **14-case automated negative-control tamper self-test suite** (`14/14` killed fail-closed). |
| `zedc cache` / `zedc cache gc --max-bytes <N>` | Inspects, verifies, and deterministically prunes the **single global content-addressed bounded-LRU build cache** (`$ZED_CACHE_DIR`, `zed/selfhost/driver/global_cache/`): strict `total_bytes <= max_bytes` cap with deterministic `(last_used_tick, key)` eviction, `.zedi` public export-signature early cutoff, and fail-closed corruption invalidation. |
| `zedc opt-audit [--pass P] [--func F] [--max-fallbacks N] [--strict]` | Audits the structured **`OptFallback` optimizer fallback ledger** (`zed/selfhost/opt/fallback_ledger/`): reports all 11 typed `FallbackLoss` decline classes (`#onePass`, `#unsimplified`, `#partlySimplified`, `#plainFrame`, `#unspecialized`, `#sharedRc`, `#outgrown`, `#calledExternal`, `#boundsDynamic`, `#simdDeclined`, `#fusionDeclined`), hot functions, LSP inlay hints, and CI fallback budgets. |
| `zedc verify-fixpoint` | Runs the pure-Zed **3-stage hermetic fixpoint (`stage1 -> stage2 == stage3`: `7.57s` / `4.53 MB` stripped vs. Cranelift-Speed `stage1` `22.41s` / `22.69 MB`, `2.96×` faster & `5.00×` smaller, bit-identical SHA-256), Wheeler DDC, and 4-way differential parity + stripped AOT ELF hygiene harness** (`zed/selfhost/zedc/diff_harness/`). |
| `zedc sim` | Runs the **VOPR-style deterministic fault-injection simulator** (`zed/selfhost/rt/vopr_sim/`) over `RtPortHost`/`MockPortHost` with torn-write WAL VFS, zero-leak oracle (`live_objects == 0 && open_resources == 0`), and 1-minimal trace shrinking. |
| `zedc profile` | Runs the **Quartz multi-core critical-path tracer** (`zed/selfhost/rt/quartz_trace/`), computing $`O(n \log n)`$ sweep-line Quartz-normalized wall time (`dt / active_workers`), `alone` vs. `busy` phase attribution, Hollingsworth longest-path DAGs, and Chrome Trace JSON exports. |
| `zedc explain --json <CODE>` / `zedc skill --full` | Offline $`O(1)`$ lookup across all **400** cataloged diagnostic codes and full embedded authoring prompt (`zedc.skill.v1`). |
| `zedc spec` / `context` / `diff` / `check-exe` / `bench` | Compiler-verified signatures (`zedc.spec.v1`), $`O(V + E)`$ BFS token-budgeted digests (`zedc.context.v1`), $`\alpha`$-invariant semantic & `capability_escalation` diffs, standalone ELF hygiene audits (`< 1 MB`, down to `568 B` via pure-Zed `zedc_full` native ELF64 `build`, `0` compiler symbols, `0` RPATH, `0` RWX), and Core-0 hardware-PMU `1x -> 8x` scaling gates. |
| `zedc test` / `cover` / `live-debug` / `repl` / `lsp` / `mcp` | Deterministic property/mutation/fault/hostile tests, static reachability coverage, time-travel `Replay`/`Continue` & `--debug-nan-origin`, multi-line JIT REPL, RP-DAG dynamic-input dirty-cone LSP, and 20-tool MCP server. |

---

## 5. Compiler-Tooling Performance, Parallelism & Critical-Path Profiling

- **Pure-Zed Self-Compilation & Deterministic Multi-Core Builds (`ZED_COMPILE_JOBS`, `ZED_PROFILE_PHASES`):** Pure-Zed `stage2 -> stage3` self-compilation runs in **`7.57s`** (**`2.96×` faster** & **`5.00×` smaller** at **`4.53 MB`** stripped vs. Cranelift-Speed `stage1` `22.41s` / `22.69 MB`, bit-identical SHA-256), while setting `ZED_COMPILE_JOBS=N` scales parsing, middle-end release passes, Perceus RC analysis/verification, and codegen across cores with zero locks and deterministic `0..<n` index ordering — guaranteeing **bit-identical SHA-256** ZIR alpha-hashes, DWARF5 `.o` objects, and standalone ELF binaries (`jobs=1 == jobs=N`).
- **Quartz Multi-Core Critical-Path Tracer (`zedc profile`, `zed/selfhost/rt/quartz_trace/`):** Computes exact $`O(n \log n)`$ sweep-line Quartz-normalized wall time (`dt / active_workers`), `alone` vs `busy` phase attribution, and $`O((V + E) \log V)`$ Hollingsworth longest weighted critical-path DAG extraction, exporting Chrome Trace JSON for visual bottleneck inspection.
- **Global Bounded-LRU Build Cache (`$ZED_CACHE_DIR`):** Precompiled embedded prelude and cross-workspace `libzed` packages hit the content-addressed LRU disk cache with `.zedi` interface-hash early cutoff, giving instant warm compiles and $`O(\text{edited\_units})`$ incremental rebuilds.
- **Span, Diagnostic & PMU Fast Paths:** Core-0 hardware-PMU session reuse (`4.96x`), word-aligned ASCII `LineIndex` scanning (`1.94x`), zero-copy JSON/text diagnostic rendering (`1.66x`), and 1-to-1 BiMap parity across all **400** diagnostic codes.

---

## Further Reading

- **[Language Guide](Language-Guide)** — Surface syntax, explicit `@sentinel` discipline, statically total `byte_at`/`char_at`, `inst*.method()`, `BiMap`, `struct ... grammar`, nanosecond timers, immutable `Random`, `@refines(by:)` + `lemma(p)`, and packed imports.
- **[Verification](Verification)** — **`2,241` Lean 4 theorems** (`2,241/2,241` axiom guards, `0` `sorry`, `0` custom axioms), pure-Zed `kernel_gate` & `proof_audit`, `22/22` closed legacy Rust bootstrap packages, `23/23` sealed pure-Zed backend packages, 9/9 Cross-OS × Cross-ISA CI, 4-way differential parity, and adversarial SMT fuzzing.
- **[Command-Line Options](Command-Line-Options)** — Full switch, subcommand, and environment-variable reference for `zedc`, `zedi`, and `zedsh`.
- **[Features](Features)** — Complete inverted-pyramid catalog of Zed's language, compiler, verification, numeric, and hardware-target capabilities.
- **[Bootstrapping](Bootstrapping)** — Installing `zedpl`, self-rebuilding across 6 native targets + `wasm32-wasip1`, deterministic parallel builds, and verifying the hermetic fixpoint.
- **[Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing)** — Adversarial testing with `zedc test`, VOPR `zedc sim`, and pure-Zed `libzed.fuzz_smt` / `libzed.smt`.
