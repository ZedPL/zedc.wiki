# Tooling & LSP-Backed MCP Server (`zedc`)

> Complete guide to `zedc`'s developer tooling, canonical formatter, checked documentation engine, and the **19-tool LSP-backed MCP `2024-11-05` server** (`zedc mcp`), synced to [`ZedPL/zedc`](https://github.com/ZedPL/zedc) `7d782618b`.

---

## 1. LSP-Backed MCP `2024-11-05` Server (`zedc mcp`)

`zedc mcp` speaks **Model Context Protocol `2024-11-05`** over stdio (`initialize`, `tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list`, `prompts/get`), giving both editors and coding agents deterministic, compiler-verified semantic access to Zed workspaces without shelling out or scraping prose.

```bash
zedc mcp
```

### 1.1 The 19 MCP Tools (7 Core + 12 `lsp_*` Semantic Tools)

| Category | Tool Name | Purpose |
| --- | --- | --- |
| **Core (7)** | `dev` | Unified check/build/run/test development entrypoint for a workspace or file |
| **Core (7)** | `explain` | Offline $`O(1)`$ lookup across all **393** cataloged diagnostic codes (`crates/zed-diag/src/diag_catalog*.rs`) |
| **Core (7)** | `skills` | Lists and queries embedded compiler authoring skills and domain guidelines |
| **Core (7)** | `ports` | Audits declared and reachable `PortCaps` capabilities for a module or package |
| **Core (7)** | `cover` | Static reachability and failure-atom coverage analysis |
| **Core (7)** | `patch_apply` | Verified, syntax- and type-checked patch application with atomic rollback |
| **Core (7)** | `skill_prompt` | Serves the full embedded Zed authoring prompt (`design/ZED_AUTHORING_PROMPT.md`) |
| **LSP (12)** | `lsp_diagnostics` | Compiler-exact diagnostics with spans, severity, codes, and quick-fix hints |
| **LSP (12)** | `lsp_hover` | Resolved set-theoretic type, facet, unit, effect, and `ZedDoc` hover info |
| **LSP (12)** | `lsp_definition` | Jump-to-definition across local declarations, imports, and `libzed` modules |
| **LSP (12)** | `lsp_references` | Workspace-wide exact symbol reference search |
| **LSP (12)** | `lsp_document_symbols` | Structured outline of declarations, structs, methods, and grammars in a file |
| **LSP (12)** | `lsp_workspace_symbols` | Cross-workspace symbol search |
| **LSP (12)** | `lsp_completions` | Type- and scope-aware completion candidates (including UFCS and `#atom` completions) |
| **LSP (12)** | `lsp_inlay_hints` | Inferred refinement domains, units, ownership modes, and loop readout types |
| **LSP (12)** | `lsp_code_actions` | Compiler-verified refactors and diagnostic quick fixes |
| **LSP (12)** | `lsp_rename_preview` | Scope-safe multi-file symbol rename preview before committing edits |
| **LSP (12)** | `lsp_format` | Zero-drift `CanonFmt(DotAssign)` formatting (`2`-space indent, `<= 110` cols) |
| **LSP (12)** | `lsp_semantic_tokens` | Exact semantic token stream for syntax highlighting and AST-aware tooling |

### 1.2 MCP Resources & Prompts

- **Resources (`resources/list`, `resources/read`):**
  - `zed://prompt/authoring` — serves [`design/ZED_AUTHORING_PROMPT.md`](https://github.com/ZedPL/zedc/blob/main/design/ZED_AUTHORING_PROMPT.md) verbatim.
  - `zed://skills/index` — index of embedded compiler authoring skill topics.
  - `zed://skills/<topic>` — topic-specific authoring rules and verified idioms.
- **Prompts (`prompts/list`, `prompts/get`):**
  - `zed-authoring` — injects the canonical Zed authoring specification prompt.
  - `zed-skill` (argument: `topic`) — injects a targeted embedded skill topic from `zed://skills/index`.

---

## 2. Essential `zedc` CLI Commands

Every `zedc` command supports deterministic JSON output (`--json`) and enforces `DotAssign` canonical syntax (`--dot-assign`):

| Command | Purpose |
| --- | --- |
| `zedc fmt <file.zed>` / `zedc fmt --check <file.zed>` | Auto-formats `.zed` files in place (`CanonFmt(DotAssign)`: `2`-space indent, `<= 110` cols, packed consecutive top-level imports, canonical punning `x:`) and verifies structural AST equality before atomic write. |
| `zedc check --deny-warnings --dot-assign <file.zed>` | Full static type, refinement-domain, facet, taint, `@cryptosafe`, and `W_UNUSED_VALUE` / `W_REDUNDANT_SELF_NEXT_ASSIGN` checking (1 file per call). |
| `zedc doc --test --document-private --strict-links --dot-assign` | Compiles and executes ```` ```zed ```` doctests and enforces zero unresolved `[sym]` cross-links across `//!` and `///` doc comments. |
| `zedc skill --full [--json]` | Prints the embedded authoring prompt (`zedc.skill.v1`). |
| `zedc explain --json <CODE>` | Offline $`O(1)`$ lookup across all **393** cataloged diagnostic codes. |
| `zedc spec <file> --dot-assign --json` | Extracts compiler-verified signatures, effects, capabilities, and contracts (`zedc.spec.v1`). |
| `zedc context <file> --budget <N> --dot-assign --json` | $`O(V + E)`$ BFS token-budgeted dependency digest (`zedc.context.v1`). |
| `zedc diff <old> <new> --json --dry-run --dot-assign` | $`\alpha`$-invariant semantic diff with **`capability_escalation`** authority auditing and deterministic external effect-plan preview. |
| `zedc query <file> --holes --json --dot-assign` | Enumerates every typed `?` hole (`E_TYPED_HOLE`) with expected types, sorted subtype-compatible candidates, and verified repairs. |
| `zedc test <file> [--distrust] [--hostile] [--fault-all] [--bench --require-pmu]` | Deterministic property trials, boundary probing, 6-profile hostile environment checks, bounded exhaustive multi-fault site exploration, and hardware-PMU scaling. |
| `zedc bench <file> --require-pmu --dot-assign` | Hardware-PMU `1x -> 8x` scaling gate (Core-0 pinned, `RetiredInstructions` + heap allocation + fail-closed negative controls). |
| `zedc check-exe <binary> <source-or-zir> --dot-assign --json` | Audits standalone AOT executables (`< 1 MB`, `0` compiler symbols, `0` host RPATHs, `0` RWX segments, `zedc.check_exe.v1`). |
| `zedc cover` / `zedc live-debug` / `zedc repl` / `zedc lsp` | Static reachability & failure-atom coverage, time-travel `Replay`/`Continue` & `--debug-nan-origin`, interactive multi-line JIT REPL (`MultiLineBuffer`), and stdio LSP server. |

---

## 3. Diagnostic, Span & Benchmark Tooling Performance

Recent compiler-tooling optimizations (`a4fbb89`) keep interactive LSP, MCP, and PMU feedback loops fast even on large workspaces:

- **PMU Session Reuse (`4.96x`):** Reuses hardware performance counter file descriptors across repeated Core-0 `zed-benchkit` measurements instead of reopening `perf_event_open` per trial.
- **`LineIndex` ASCII Block Scan (`1.94x`):** Scans source buffers in wide word-aligned ASCII blocks for $`O(n)`$ line/column indexing in `zed-span` and LSP position translation.
- **JSON & Text Diagnostic Rendering (`1.66x`) & BiMap Catalog Parity:** Eliminates intermediate allocations in `zed-diag` rendering and verifies 1-to-1 BiMap parity across all 393 diagnostic codes.

---

## Further Reading

- **[Language Guide](Language-Guide)** — Surface syntax, loop readouts, `inst*.method()`, `BiMap`, `struct ... grammar`, and packed imports.
- **[Verification](Verification)** — `1,327` Lean 4 theorems, `22/22` closed Rust crates, 4-way differential parity, and adversarial SMT fuzzing.
- **[Bootstrapping](Bootstrapping)** — Running `zedc` `v0.0.1` across all 6 native targets + `wasm32-wasip1` and verifying the hermetic fixpoint.
- **[Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing)** — Adversarial testing with `zedc test` and pure-Zed `libzed.fuzz_smt` / `libzed.smt`.
