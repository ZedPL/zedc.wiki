# Command-Line Options (`zedc`, `zedi`, `zedsh`)

Complete reference for the 3-binary **`zedpl`** toolchain — **`zedc`** (compiler, verifier, formatter, test/PMU runner, LSP & MCP server), **`zedi`** (*"Jedi"* — standalone interpreter, JIT script runner & REPL), and **`zedsh`** (interactive & scripting shell) — covering every global switch, subcommand, flag, portable path rule, and environment variable.

- **Related pages:** [Home](Home) · [Features](Features) · [Language Guide](Language-Guide) · [Tooling & MCP](Tooling-and-MCP) · [Installing Zed (`INSTALL.md`)](https://github.com/ZedPL/zedc/blob/main/INSTALL.md)
- **Portable Unix-structured paths on Windows:** All Zed path arguments and runtime port paths use Unix `/` separators (`/c/work/app.zed` ↔ `\\?\C:\work\app.zed`, `//server/share/a.zed` ↔ `\\?\UNC\server\share\a.zed`, relative `a/b` ↔ `a\b`). Raw `\`, `..` traversal, forbidden Win32 characters, trailing `.`/space, and DOS device names (`CON`, `NUL`, `COM0..9`, `LPT0..9`) fail closed with `#invalidPath`.
- **Top-level formatting shorthand:** `zedc --format [--check] <PATH>`, `zedc --format=<PATH>`, `zedc --check --format <PATH>`, and `zedc --check --format=<PATH>` normalize directly to `zedc fmt [--check] <PATH>`.

---

## 1. The Three Binaries

| Binary | Role | Typical Invocations |
| --- | --- | --- |
| **`zedc`** | Full compiler, verifier, formatter, test/PMU runner, LSP server, and MCP `2024-11-05` server | `zedc build`, `zedc check`, `zedc run`, `zedc test`, `zedc fmt`, `zedc cover`, `zedc lsp`, `zedc mcp install` |
| **`zedi`** (*"Jedi"*) | Standalone interpreter, JIT script runner, and interactive REPL | `zedi` (REPL), `zedi -e '<expr>'`, `zedi [--interp] <script.zed> [args...]`, `zedi -` (stdin) |
| **`zedsh`** | Interactive and scripting shell (`/etc/shells`-compatible) | `zedsh`, `zedsh -c '<code...>'`, `zedsh <script.zed> [args...]` |

### `zedi` Switches

| Switch | Description |
| --- | --- |
| `-e`, `--eval <EXPR>` | Evaluate a single Zed expression or snippet and print the result. |
| `--interp` | Execute via the reference kernel interpreter instead of JIT compilation. |
| `--batch` | Suppress interactive REPL prompts (for piped/scripted sessions). |
| `--json` | Emit structured JSON output. |
| `-` | Read program source from `stdin`. |
| `-h`, `--help` / `-V`, `--version` | Print usage help or version. |

### `zedsh` Switches

| Switch | Description |
| --- | --- |
| `-c <CODE>` | Execute inline Zed shell code and exit. |
| `-i` | Force interactive shell mode. |
| `-l`, `--login` | Start as a login shell (`/etc/shells` integration). |
| `--interp` | Execute via the reference kernel interpreter instead of JIT compilation. |
| `--json` | Emit structured JSON output. |
| `-h`, `--help` / `-V`, `--version` | Print usage help or version. |

---

## 2. `zedc` Global Switches

Global switches may appear before or after the subcommand name.

| Switch | Values / Default | Applies To | Description |
| --- | --- | --- | --- |
| `-h`, `--help` | — | All commands | Print usage help for `zedc` or a subcommand. |
| `-V`, `--version` | — | Top-level | Print the `zedc` version. |
| `--target <TARGET>` | `cpu` (default), `wasm`, `gpu`, `c-library`, or cross-target triple (`x86_64-linux`, `aarch64-linux`, `x86_64-macos`, `aarch64-macos`, `x86_64-windows`, `aarch64-windows`, `wasm32-wasip1` / `wasm32-wasi`, plus standard GNU/musl/Darwin/MSVC aliases) | `build`, `run` | Select compilation target class or zero-SDK cross-compilation triple. |
| `--backend <BACKEND>` | `pure-zed`, `cranelift`, `mlir-llvm`, `wami` | `build`, `run` | Select codegen backend (fail-closed; no silent fallback). |
| `--gpu-backend <DEVICE>` | `cuda`, `spirv` | `build`, `run` (`--target gpu`) | Emit CUDA PTX or validated Vulkan SPIR-V. |
| `--wasi` | flag (default for `--target wasm`, conflicts with `--standalone`) | `build`, `run` | Build or run a WASI Preview 1 command module. |
| `--standalone` | flag (conflicts with `--wasi`) | `build` (`--target wasm`) | Build a standalone core WebAssembly module (browser / custom host). |
| `--emit-obj` | flag | `build` | Emit a relocatable native `.o` object file without linking. |
| `--debug-nan-origin` | flag | `run`, `build` | Record the first numerical node producing an IEEE-754 NaN. |
| `--pgo-generate[=<DIR>]` | optional path | `build` (`--backend mlir-llvm`) | Emit LLVM PGO instrumentation. |
| `--pgo-use <PATH>` | `.profdata` path | `build` (`--backend mlir-llvm`) | Optimize output with a merged PGO profile. |
| `--format` / `--format=<PATH>` | top-level shorthand | Top-level | Shorthand for `zedc fmt [--check] <PATH>`. |

---

## 3. Core Build, Run, Check & Format Subcommands

### `zedc run <FILE> [OPTIONS] [-- <ARGS>...]`

| Switch | Values / Default | Description |
| --- | --- | --- |
| `--opt <LEVEL>` | `release` (default), `off`, `debug`, `fast`, `speed` | Optimization & middle-end level (`off` disables middle-end & proof opts for debugging). |
| `--no-proof-opts` | flag | Disable proof-driven lowering optimizations. |
| `--deny-warnings` | flag | Promote all compiler warnings to fatal errors. |
| `--interp` | flag | Run through the unoptimized reference kernel interpreter. |
| `--diff-interp` | flag | Differentially verify JIT output against the reference interpreter. |
| `--stack-limit <N>` | `4096` | Maximum recursion call depth. |
| `--verify-pins` | flag | Enforce strict BLAKE3 `@hash` import and `zed.pins` verification. |
| `--remarks <CAT>` | `none`, `all`, `opt`, `reuse`, `tailcall`, `reactive` | Emit structured compiler optimization remarks. |
| `--replay-record <PATH>` / `--replay-log <PATH>` | path | Record or deterministically replay external port I/O offline. |
| `--mock-ports` / `--mock-spec <PATH>` | flag / path | Run against an in-memory deterministic `MockPortHost`. |
| `--max-steps <N>` / `--max-wall-ms <MS>` / `--max-heap-bytes <B>` | integer | Override deterministic step, wall-time, or heap-memory budgets. |
| `--single-core` / `--no-threads` / `--freestanding` | flags | Specialize target to serial cooperative execution (`0 B` thread pool). |

### `zedc build <FILE> [OPTIONS]`

| Switch | Values / Default | Description |
| --- | --- | --- |
| `-o`, `--output <PATH>` | path | Output binary, object, Wasm module, or library path. |
| `--opt <LEVEL>` | `release` (default), `off`, `debug`, `fast`, `speed` | Optimization level. |
| `--strip` | flag | Strip symbol tables and debug sections (`< 1 MB` standalone binaries). |
| `--no-dwarf` / `--debug` / `--debug-info` | flags | Control DWARF 5 debug metadata and debug lowering. |
| `--strict` | flag | Reject `@assume` / proof waivers and deny warnings. |
| `--deny-warnings` | flag | Promote warnings to errors. |
| `--output-mode <MODE>` | `print` (default), `silent`, `exit-code` | Standalone entrypoint result reporting mode. |
| `--cpu-tiers <SPEC>` | `multi`, or comma-separated tiers (`baseline`, `v2+`, `v3`, `v3+`, `crypto`, `v4`, `v4+`, `sve2`, `simd128`, `rv64gc_zbb_zkt`) | Multi-versioned CPU microarchitecture dispatch. |
| `--c-library` | flag | Emit a C-ABI static/shared library exposing `@export` declarations. |
| `--single-core` / `--no-threads` / `--freestanding` | flags | Specialize away threads/schedulers at compile time (`S0`). |
| `--verify-pins` / `--remarks <CAT>` / `--json` | options | Verify BLAKE3 pins, emit optimization remarks, or emit JSON summary. |

### `zedc check <FILE> [OPTIONS]`

Static parser, resolver, set-theoretic type, refinement-domain, unit, taint, `@sentinel`, `@cryptosafe`, and warning verification without codegen.

- Flags: `--deny-warnings`, `--strict`, `--verify-pins`, `--json`, `--dot-assign`.

### `zedc fmt [OPTIONS] <PATH>...`

Canonical zero-drift 4-space, 110-column formatter (`CanonFmt`).

- Flags: `--check` (exit non-zero on formatting drift without writing), `--stdout` (print formatted output), `--json`.

### `zedc pin <FILE> [OPTIONS]`

Generate or verify BLAKE3 content-addressed `zed.pins` lockfiles (`--check`, `--update`, `--json`).

---

## 4. Testing, Benchmarking, Simulation & Profiling

| Command | Key Flags & Description |
| --- | --- |
| `zedc test <FILE>` | Run inline `test { ... }` and `@test` / `test_*` suites. Flags: `--filter <PAT>`, `--trials <N>`, `--seed <S>`, `--distrust` (boundary probing), `--hostile` (6 hostile OS profiles), `--fault-all` (bounded multi-fault site exploration), `--mutate` / `--max-mutants <N>`, `--bench` / `--require-pmu`, `--no-cache`, `--cache-dir <DIR>`, `--replay-only`, `--deny-warnings`, `--json`. |
| `zedc bench <FILE>` | Run `1× → 8×` asymptotic scaling benchmarks (`RetiredInstructions` + exact heap bytes). Flags: `--require-pmu` (fail closed without hardware PMU), `--size <N>`, `--runs <N>`, `--json`. |
| `zedc sim <FILE>` | Run the VOPR deterministic fault-injection simulator with torn-write WAL VFS and zero-leak oracle. Flags: `--jobs <N>`, `--seeds <N>`, `--seed <S>`, `--shrink` (emit 1-minimal `ZED_SIM_TRACE`), `--faults <SPEC>`, `--json`. |
| `zedc profile <FILE>` | Run the Quartz multi-core critical-path profiler (`dt / active_workers`, `alone` vs `busy`). Flags: `--chrome-trace <PATH>`, `--json`. |
| `zedc cover <FILE>` | Static reachability and failure-atom coverage report (`--workspace`, `--min-pct <N>`, `--json`). |
| `zedc trace <FILE>` / `zedc replay <LOG>` / `zedc live-debug <FILE>` | Inspect loop `::frames` traces, deterministically replay recorded port logs, or step with time-travel `Replay`/`Continue`. |

---

## 5. Inspection, Proofs, Caching & Auditing

| Command | Key Flags & Description |
| --- | --- |
| `zedc proof --audit <SYMBOL> --no-cache` | Cache-bypassing transitive trust-closure audit reporting `#pureProved`, `#assumed`, `#foreign`, and manifest grants (`--strict`, `--json`; also `proof check`, `proof update`, `proof inspect`). |
| `zedc kernel-gate [--self-test] [--json]` | Verify Lean 4 `--trust=0` baseline manifest locks, scan 28 forbidden bypass patterns, and run tamper self-tests. |
| `zedc cache [status \| gc]` | Inspect or prune the global content-addressed bounded-LRU build cache (`$ZED_CACHE_DIR`): `zedc cache gc --max-bytes <N> [--json]`. |
| `zedc opt-audit` (alias `opt-ledger`) | Inspect the optimizer fallback ledger across 11 typed `FallbackLoss` classes (`--pass <P>`, `--fn <F>`, `--max-fallbacks <N>`, `--strict`, `--json`). |
| `zedc targets [--json]` | List supported native, WebAssembly, and GPU targets and active backend matrix. |
| `zedc ports <FILE> [--json]` | Audit declared and reachable capability ports (`PortCaps`). |
| `zedc mem <FILE>` / `zedc size <FILE>` / `zedc inspect <FILE>` | Inspect Perceus RC/ownership plans, binary size breakdown, or lowered ZIR/AST. |
| `zedc check-exe <BIN> <SRC> [--json]` | Audit standalone binaries (`< 1 MB` stripped, `0` compiler symbols, `0` host RPATHs, `0` RWX segments). |
| `zedc abi dump\|bindings <FILE>` | Emit C11/C++11 ABI headers (`--header`) or foreign binding metadata. |
| `zedc info [--json]` | Print compiler version, target host, and capability metadata. |

---

## 6. Agent, Semantic Search & Refactoring Commands

| Command | Key Flags & Description |
| --- | --- |
| `zedc mcp install` | **One-command OS-aware MCP setup:** detects installed AI agent harnesses on Linux, macOS, and Windows (Claude Code, Codex CLI, Gemini CLI, Google Antigravity, Cursor, Windsurf, Claude Desktop, VS Code / GitHub Copilot, OpenCode, Cline, Roo Code), safely merges the `zed` MCP server config without overwriting existing settings, prints every updated harness directory, and reminds you to restart your agent harnesses. Flags: `--dry-run`, `--root <DIR>`, `--binary <PATH>`, `--json`. |
| `zedc mcp [--once] [--root <DIR>]` | Serve the 20-tool Model Context Protocol (`2024-11-05`) server over stdio (plus `--symbol <NAME>` / `--unit <ID>` workspace queries). |
| `zedc lsp [--max-width <N>] [--once] [--live-patch]` | Serve the Language Server Protocol over stdio with RP-DAG incremental file watching (`lsp watch`). |
| `zedc query <FILE>` | Structural & semantic queries: `--ast-match <PAT>` (`${var:kind}` slots, `--slots-json`, `--where-json`, `--kind <K>`, `--root <DIR>`), `--sig-match <SIG>`, `--holes`, `--refs <NAME>`, `--calls <NAME>`, `--uses-port <PORT>`, `--type <SIG>` (`--pure`, `--no-writes`), `--by-hash <HEX>`, `--duplicates`, `--relevant-laws <TARGET>`, `--json`. |
| `zedc audit --idioms <PATH>` | Run the 10-rule AST idiom & style auditor (`--dry-run`, `--fix`, `--sarif`, `--json`). |
| `zedc dev <FILE> [--json]` | Unified check/diagnostics/types snapshot for editors and agents. |
| `zedc view <FILE>` / `zedc edit <FILE>` / `zedc rewrite <PAT> <FILE>` | Hash-guarded atomic semantic edits (`--expect-hash`, `--replace-decl`, `--rename`, `--add-param`) and proof-checked AST rewrites (`--to`, `--verify-equiv`, `--apply`). |
| `zedc diff <OLD> <NEW>` | Alpha-invariant semantic diff with `--impact`, `--dry-run`, `--compat`, and `capability_escalation` auditing. |
| `zedc merge-driver <BASE> <OURS> <THEIRS>` | Declaration-level Git 3-way semantic merge driver. |
| `zedc doc <FILE>` | Generate HTML/Markdown docs and run doctests (`--out <DIR>`, `--test`, `--markdown`, `--document-private`, `--strict-links`, `--no-cache`, `--json`). |
| `zedc explain [--json] <CODE>` | Offline lookup across all 400 cataloged diagnostic codes. |
| `zedc spec <FILE>` / `zedc context <FILE> --budget <N>` | Extract compiler-verified signatures (`zedc.spec.v1`) and token-budgeted dependency digests. |
| `zedc skill [--full] [TOPIC]` / `zedc skills` | Print the embedded authoring prompt or list embedded skill topics. |
| `zedc repl` / `zedc kernel` | Interactive JIT REPL (`--batch`, `--json`, `--stack-limit <N>`) or Jupyter-compatible execution kernel (`--connection-file <PATH>`, `--once`). |

---

## 7. Environment Variables

| Variable | Effect |
| --- | --- |
| `ZED_COMPILE_JOBS` | Parallel worker count for deterministic `jobs=1 == jobs=N` compilation (`1..=256`). |
| `ZED_PROFILE_PHASES` | Set to `1` for per-phase wall-time and peak RSS telemetry on `stderr`. |
| `ZED_CACHE_DIR` | Root directory for the global content-addressed bounded-LRU build cache (default: `$XDG_CACHE_HOME/zed`). |
| `ZED_VERDICT_CACHE_DIR` | Directory for cached pure test/doc verdicts. |
| `ZED_LIBZED_DIR` | Path override for resolving `import libzed.*` packages. |
| `ZED_THREADS` / `ZED_RT_WORKERS` | Runtime parallel worker thread count (`1` runs serial fast path). |
| `ZED_BENCH_REQUIRE_PMU` | Set to `1` to fail closed if hardware PMU counters are unavailable. |
| `ZED_SIM_TRACE` | Compact hex `FaultMask` from `zedc sim --shrink` for 1-minimal replay. |
| `ZED_RT_ASSERT_UNIQUE` | Set to `1` to assert `rc == 1` at runtime on every uniquely-owned operation. |
| `ZED_CUDA_ARCH` | Override CUDA SM target architecture for `--target gpu --gpu-backend cuda`. |
| `ZED_FFI_LIB_PATH` | Additional search path for `@foreign` shared libraries. |
| `SOURCE_DATE_EPOCH` | Pin deterministic timestamps (e.g. `0`) for reproducible builds. |
