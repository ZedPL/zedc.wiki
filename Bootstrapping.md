# Installing & Bootstrapping Zed (`zedc`, `zedi`, `zedsh`)

This guide provides crystal-clear, reproducible instructions for both everyday builders and independent security auditors, organized from one-command installation to full from-scratch genesis verification:

1. **Install signed [`zedc`](Command-Line-Options) (compiler/LSP/MCP), [`zedi`](Zedi-and-Zedsh) (*"Jedi"* — interpreter, JIT script runner, and REPL), and [`zedsh`](Zedi-and-Zedsh) (typed shell) across all 16 cross-platform channels** (including **Omarchy & Arch Linux** via `.pkg.tar.zst` packages on GitHub Releases and `omacom/omarchy-pkgs`) or **self-rebuild `zedc` from prebuilt 6-target native + WASI release binaries** (zero Rust toolchain required).
2. **Cross-compile standalone programs across 9/9 Cross-OS × Cross-ISA CI targets** — Linux/macOS/Windows (`x86_64`/`aarch64`, with Unix-structured Windows paths `/c/...` & `//srv/sh/...`), QEMU (`aarch64`/`riscv64`), and WASI Preview 1 (`wasm32-wasi`) — with zero external platform SDKs via Zed's 3-tier unified-ABI x86-64/ARM64 backends (`regalloc_verify` + Pettis–Hansen PGO layout), `S0` `target_os()`/`target_isa()`/`TargetSpec` guard tree-shaking (`0 B` unselected OS/ISA branches, strings, and platform adapters), and pure-Zed linkers (`zedc_full` native ELF64 `build` down to `568 B`).
3. **Run the 146-module pure-Zed selfhost verification, benchmark, and parity suites** (`PortCaps = []`) plus deterministic `jobs=1 == jobs=N` parallel compilation (`ZED_COMPILE_JOBS`), Quartz critical-path profiling (`zedc profile`), and the global bounded-LRU build cache (`$ZED_CACHE_DIR`).
4. **Bootstrap from scratch from the retired legacy Rust genesis compiler (`rust-bootstrap-v0.1`)**, verifying the hermetic bit-identical **`stage1 -> stage2 == stage3` fixpoint (`7.57s` / `4.53 MB` stripped, `2.96×` faster & `5.00×` smaller vs. Cranelift-Speed `stage1` `22.41s` / `22.69 MB`, bit-identical SHA-256)**, Wheeler Diverse Double-Compiling (DDC) equivalence (`zedc verify-fixpoint`), and Lean 4 (`--trust=0`, **`2,241` theorems**, `0` `sorry`, `0` custom axioms) proof-kernel soundness (`zedc kernel-gate`).

- **Compiler Repository:** <https://github.com/ZedPL/zedc>
- **Standard Library:** <https://github.com/ZedPL/libzed>
- **Interactive Docs & Playground:** <https://zedpl.org/>
- **Companion Wiki Guides:** [Features](Features) · [Partial Evaluation](Partial-Evaluation) · [Tooling & MCP](Tooling-and-MCP) · [Motivations & Design Philosophy](Motivations-and-Design-Philosophy-Behind-Zed)

---

## 1. Installing `zedpl` (16 Channels) & Self-Rebuilding `zedc` from Prebuilt Release Binaries (Zero Rust Toolchain)

Zed releases ship **multi-call signed binaries** — **`zedc`** (compiler / LSP / MCP), **`zedi`** ("Jedi" — interpreter, JIT script runner, interactive REPL), and **`zedsh`** (shell) — packaged across **16 cross-platform installation channels** strictly after all **9/9 Cross-OS × Cross-ISA CI** (Linux/macOS/Windows `x86_64`+`aarch64`, QEMU `aarch64`+`riscv64`, `wasm32-wasi`) gates pass, with **macOS Developer ID signing (`org.zedpl.zedc`, `org.zedpl.zedi`, `org.zedpl.zedsh`) & Apple notarization**, **Windows Authenticode signing**, **SLSA provenance**, and a deterministic `SHA256SUMS.txt` manifest:

```bash
# Universal SHA-256-verified installers (Linux / macOS & Windows PowerShell)
curl -fsSL https://zedpl.org/install.sh | sh
# irm https://zedpl.org/install.ps1 | iex

# Cross-platform package managers (all 16 channels ship multi-call zedc, zedi, and zedsh):
brew install zedpl/tap/zedpl                                           # Homebrew (macOS / Linux)
scoop bucket add zedpl https://github.com/ZedPL/scoop-bucket && scoop install zedpl  # Scoop (Windows)
winget install ZedPL.Zed                                               # WinGet (Windows)
choco install zedpl                                                    # Chocolatey (Windows)
omarchy pkg add zedpl-bin                                              # Omarchy (omacom/omarchy-pkgs; registers /usr/bin/zedsh)
# Arch Linux / Omarchy (install `.pkg.tar.zst` from GitHub Releases via `sudo pacman -U`, or via `omacom/omarchy-pkgs`):
sudo pacman -Sy zedpl-bin                                              # Direct pacman repo (Arch AUR deferred/paused while sign-ups remain closed)
sudo dnf copr enable zedpl/zedpl && sudo dnf install zedpl             # Fedora / EPEL COPR
nix profile install github:ZedPL/zedc                                  # Nix flake (apps.{zedc,zedi,zedsh})
npm install -g @zedpl/cli                                              # npm (+ 6 native platform packages)
uv tool install zedpl                                                  # PyPI native wheels (or pipx install zedpl)
mise use asdf:ZedPL/asdf-zedpl                                         # mise / asdf
docker run --rm ghcr.io/zedpl/zedpl:latest --version                   # Docker / GHCR multi-arch OCI
code --install-extension zedpl.zed-language-server                     # VS Code Marketplace (& Open VSX)
# Plus APT/RPM (.deb / .rpm) & tar.xz/zip/WASI bundles on GitHub Releases, and CI action `ZedPL/setup-zed@v0.9.0`.
```

| # | Target ID | Published Release Archive & Standalone Seed | Binary Format & ABI |
| --- | --- | --- | --- |
| 1 | `x86_64-linux` | `zedpl-v0.9.0-x86_64-linux.tar.xz` (`zedc-x86_64-linux`) | ELF64 (`W^X`), SysV AMD64 |
| 2 | `aarch64-linux` | `zedpl-v0.9.0-aarch64-linux.tar.xz` (`zedc-aarch64-linux`) | ELF64 (`W^X`), AAPCS64 Linux (native + QEMU verified; `riscv64` QEMU verified) |
| 3 | `x86_64-macos` | `zedpl-v0.9.0-x86_64-macos.tar.xz` (`zedc-x86_64-macos`) | Mach-O 64 + chained fixups + Developer ID `org.zedpl.*` notarization, SysV AMD64 |
| 4 | `aarch64-macos` | `zedpl-v0.9.0-aarch64-macos.tar.xz` (`zedc-aarch64-macos`) | Mach-O 64 + chained fixups + Developer ID `org.zedpl.*` notarization, Apple ARM64 (`x18` reserved) |
| 5 | `x86_64-windows` | `zedpl-v0.9.0-x86_64-windows.zip` (`zedc-x86_64-windows.exe`) | PE32+ / COFF + IAT + SEH + Authenticode + Unix paths (`/c/...`, `//srv/sh/...`), Win64 x64 |
| 6 | `aarch64-windows` | `zedpl-v0.9.0-aarch64-windows.zip` (`zedc-aarch64-windows.exe`) | PE32+ / COFF ARM64 + IAT + SEH + Authenticode + Unix paths (`/c/...`, `//srv/sh/...`), Windows ARM64 (`x18` TEB) |
| 7 | `wasm32-wasip1` (`wasm32-wasi`) | `zedc-wasm32-wasi.wasm` | Wasm32 WASI Preview 1 (`wasi_snapshot_preview1`) |
| — | Linux Packages & Checksums | `zedpl_0.0.1_{amd64,arm64}.deb`, `zedpl-0.0.1-1.{x86_64,aarch64}.rpm`, `SHA256SUMS.txt` | nFPM `.deb`/`.rpm` + SHA-256 manifest & SLSA provenance |

### 1.1 Download & Verify the Prebuilt Release Binary

Download the release artifact for your platform (plus `SHA256SUMS.txt` and optionally `zedc-wasm32-wasi.wasm`) from [`ZedPL/zedc` Releases](https://github.com/ZedPL/zedc/releases) and verify its cryptographic digest before executing:

```bash
# Verify downloaded release artifact(s) against SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt --ignore-missing

# Make the native binary executable (Linux / macOS) and inspect version & targets
chmod +x zedc-x86_64-linux
./zedc-x86_64-linux --version
./zedc-x86_64-linux info --json
./zedc-x86_64-linux targets

# Optional: validate and run the universal portable WASI compiler binary
wasm-validate zedc-wasm32-wasi.wasm
wasmtime run zedc-wasm32-wasi.wasm version
```

### 1.2 Path A: Self-Rebuild `zedc` from Pure-Zed Source via Native Seed Binary

With any prebuilt native `zedc` binary (and a standard C99 `cc` for the temporary C99 bootstrap OS/I/O shim `zed/selfhost/stage1_driver/rt_shim.c`), rebuild `zedc` directly from pure-Zed source and verify a **bit-identical self-compilation fixpoint (`zedc_next == zedc_verify`)** with **zero Rust toolchain**:

```bash
git clone https://github.com/ZedPL/zedc.git
git clone https://github.com/ZedPL/libzed.git
cd zedc
git checkout v0.9.0

mkdir -p build/rebuild/{dir_a,dir_b,out}
cp -R zed/selfhost zed/backend build/rebuild/dir_a/
cp -R zed/selfhost zed/backend build/rebuild/dir_b/

# 1. Hermetically compile pure-Zed source from dir_a using the prebuilt seed `zedc`
env -i PATH=/nonexistent SOURCE_DATE_EPOCH=0 \
  /path/to/zedc-x86_64-linux emit-obj \
  build/rebuild/dir_a/selfhost/stage1_driver/main.zed \
  build/rebuild/out/zedc_next.o

cc -O2 -g0 -no-pie -Wl,--build-id=none -s \
  build/rebuild/out/zedc_next.o zed/selfhost/stage1_driver/rt_shim.c \
  -lm -o build/rebuild/out/zedc_next

# 2. Hermetically recompile from distinct path dir_b using freshly built `zedc_next`
env -i PATH=/nonexistent SOURCE_DATE_EPOCH=0 \
  ./build/rebuild/out/zedc_next emit-obj \
  build/rebuild/dir_b/selfhost/stage1_driver/main.zed \
  build/rebuild/out/zedc_verify.o

cc -O2 -g0 -no-pie -Wl,--build-id=none -s \
  build/rebuild/out/zedc_verify.o zed/selfhost/stage1_driver/rt_shim.c \
  -lm -o build/rebuild/out/zedc_verify

# 3. Verify byte-for-byte identity across both relocatable `.o` and linked executables
cmp -s build/rebuild/out/zedc_next.o build/rebuild/out/zedc_verify.o
cmp -s build/rebuild/out/zedc_next   build/rebuild/out/zedc_verify
sha256sum build/rebuild/out/zedc_next build/rebuild/out/zedc_verify
```

### 1.3 Path B: Universal Portable Bootstrap via `zedc-wasm32-wasi.wasm`

When bringing up `zedc` on an OS distribution or environment without a preinstalled native `zedc` binary — or to perform an independent **Wheeler Diverse Double-Compiling (DDC)** cross-check against a native host binary — execute `zedc-wasm32-wasi.wasm` under any WASI Preview 1 runtime (`wasmtime`) to emit the initial object file, then complete the native fixpoint verification:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
wasm-validate zedc-wasm32-wasi.wasm

# 1. Emit the initial native object file from the sandboxed WASI compiler
wasmtime run --dir=. zedc-wasm32-wasi.wasm emit-obj \
  build/rebuild/dir_a/selfhost/stage1_driver/main.zed \
  build/rebuild/out/zedc_from_wasi.o

cc -O2 -g0 -no-pie -Wl,--build-id=none -s \
  build/rebuild/out/zedc_from_wasi.o zed/selfhost/stage1_driver/rt_shim.c \
  -lm -o build/rebuild/out/zedc_from_wasi

# 2. Confirm bit-identical convergence with the native self-compiled binary
cmp -s build/rebuild/out/zedc_from_wasi.o build/rebuild/out/zedc_verify.o
cmp -s build/rebuild/out/zedc_from_wasi   build/rebuild/out/zedc_verify
```

---

## 2. Cross-Compiling Across 6 Native Targets + WASI, 3-Tier Unified-ABI Backends & Parallel Builds

Self-hosted `zedc` embeds declarative 6-profile ABI specifications (`zed/backend/abi/`), `S0`-specialized OS/ISA adapters (`zed/lib/arch/`), **3-tier unified-ABI x86-64 and ARM64 backends** (`zed/backend/{x64_full,arm64_full}/tier_codegen/`), a **concrete post-link stack-depth verifier + `"ZDW5"` DWARF5 inlined-frame sidecar** (`zed/backend/link/stack_and_frames/`), a unified multi-target codegen bridge (`zed/selfhost/codegen/pipeline_full/`), and built-in pure-Zed 7-target binary linkers (`zed/backend/link/`: ELF64, Mach-O 64 with ad-hoc SHA-256 `LC_CODE_SIGNATURE`, PE32+ with synthesized OS DLL import tables and SEH `.pdata`/`.xdata`, and Wasm32 WASI Preview 1). Cross-compiling requires **zero external platform SDKs** (no Xcode SDK, no `codesign`, no Windows SDK, no `link.exe`, and no `wasm-ld`):

- **3-Tier Unified-ABI x86-64 & ARM64 Codegen (`#baseline`, `#quick`, `#o3`) + Pettis–Hansen PGO Layout:** All three compilation tiers share the exact same SysV AMD64 / AAPCS64 ABI and register-passing conventions while separating optimization fuel caps (`#quick`, `#o3`), **Rideau–Leroy `regalloc_verify`** $`O(N \log N)`$ register-allocation translation validation (`check_alloc` / `arm64_validate_alloc`, mechanized in Lean 4), **Pettis–Hansen PGO layout** (hot/cold block and function placement), post-lowering `MOp` `Meets` safety verification, **post-link `@stack` SCC certification**, and generation-stamped per-worker scratch arenas (zero per-function reallocation). Any function exceeding its fuel budget or failing allocation/verification falls back automatically and deterministically per-function to certified `#baseline` with structured `TierTelemetry`.
- **Deterministic Multi-Core Parallel Compilation (`ZED_COMPILE_JOBS`, `jobs=1 == jobs=N`):** Zero-lock ordered parallel compilation across parsing, release middle-end passes, Perceus RC analysis/verification, and codegen (mirrored 1-to-1 in pure Zed `zed/selfhost/ds/par_exec/` + `zed/selfhost/driver/par_pipeline/`) cuts full `stage1_driver` compilation down to **`2m 18.6s`** with a **`5.09x` codegen `cg.define` speedup** while guaranteeing **bit-for-bit identical SHA-256** ZIR alpha-hashes, DWARF5 `.o` objects, and linked standalone ELF executables across `jobs=1` and `jobs=N` (`ZED_COMPILE_JOBS=1` vs. `4`/`16`).
- **Single Global Bounded-LRU Build Cache (`$ZED_CACHE_DIR`, `zedc cache`):** Content-addressed `.zedi` caching (`zed/selfhost/driver/global_cache/`) with strict `total_bytes <= max_bytes` deterministic `(last_used_tick, key)` eviction, public export-signature early cutoff, and fail-closed corruption invalidation keeps warm compiles and `libzed` prelude reuse instant (`zedc cache` / `zedc cache gc --max-bytes <N>`).
- **Binary-Level FFI Static Constructor Ban (`zed/selfhost/verify/ffi_ctor_and_sig/`):** Foreign objects and static `ar` archives are scanned fail-closed at link time to reject non-empty `.init_array`/`.preinit_array`/`.ctors`/`.fini_array`/`.dtors`, Mach-O `__mod_init_func`/`__mod_term_func`, and PE `.CRT$X*`/TLS constructor sections (honoring `isolate: true` and explicit manifest waivers), paired with deterministic `-MMD` transitive C-header BLAKE3-256 pinning.

```bash
ZEDC=./zedc-x86_64-linux
SRC=zed/corpus/01-word-count.zed
mkdir -p build/cross

for target in \
  x86_64-linux aarch64-linux \
  x86_64-macos aarch64-macos \
  x86_64-windows aarch64-windows; do
  "$ZEDC" build --dot-assign --target "$target" --strip --no-dwarf "$SRC" \
    -o "build/cross/app-$target"
done

"$ZEDC" build --dot-assign --target wasm32-wasip1 --wasi "$SRC" \
  -o build/cross/app-wasm32-wasi.wasm

wasm-validate build/cross/app-wasm32-wasi.wasm
wasmtime run build/cross/app-wasm32-wasi.wasm
```

### Standalone Binary Hygiene & Cross-Host Bit-Identity

```bash
# Audit standalone executable hygiene (< 1 MB, 0 leaked compiler syms, 0 RPATH, 0 RWX)
"$ZEDC" check-exe build/cross/app-x86_64-linux "$SRC"
readelf -d build/cross/app-x86_64-linux   # verify zero DT_RPATH / DT_RUNPATH
readelf -S build/cross/app-x86_64-linux   # verify zero .debug_* sections
readelf -l build/cross/app-x86_64-linux   # verify zero RWX PT_LOAD & non-exec GNU_STACK
```

- **Strict `< 1 MB` ceiling, `S0` Guard Tree-Shaking & `568 B` Pure-Zed Native ELF64 `build`:** Compile-time `S0` folding of `target_os()`, `target_isa()`, and `TargetSpec` guards erases **100% of unselected OS/ISA branches, strings, and platform adapters to `0 B` per binary**. Every stripped standalone user executable stays strictly below `1,000,000` bytes (`< 1 MB`) with `0` leaked compiler symbols, `0` host `DT_RPATH`/`DT_RUNPATH` entries, `0` DWARF debug bytes, and `live_objects() == 0` on exit — and pure-Zed **`zedc_full` native ELF64 `build`** emits standalone `x86_64-linux` executables down to **`568 B`** (`0` `PT_INTERP`, `0` `DT_NEEDED`).
- **Cross-host bit-identity:** Because `--target <target_id>` constructs a pure `S0` `TargetSpec` containing zero host paths or timestamps, compiling the same pure-Zed workspace for any target triple produces identical SHA-256 and BLAKE3 digests on Linux, macOS, Windows, and WASI hosts.

---

## 3. Running the Pure-Zed Selfhost Verification, Benchmark & Parity Suites (146 Modules)

Zed ships a **15-part, 95-module pure-Zed verification suite**, a **15-module selfhost benchmark suite**, an **11-module gap-closure suite**, and a **25-module pre-retirement parity suite** (**146 modules total**, `PortCaps = []`, zero Rust test harness) executed natively by the zero-GC exact Perceus RC self-hosted compiler (`146 MB` peak RSS) before publication:

| Suite Directory | Modules | Focus Areas |
| --- | ---: | --- |
| `zed/tests/selfhost_suite/` | 7 | Core semantics, types/subtyping/polymorphism, collections/DBSP/parallelism, text & binary grammars, physical units & autodiff (`grad`/`jvp`/`vjp`/`hvp`), benchmark kernels |
| `zed/tests/selfhost_suite_part2/` | 6 | 15-format GPU/CPU floats & sub-byte ints, staging/PE/records, security taint & `@cryptosafe`, net/stdlib codecs, ML libs smoke, 7-target linkers & binary formats |
| `zed/tests/selfhost_suite_part3/` | 6 | Closures/HOFs/recursion, collection laws & immutability, control flow & primed loops, single-`else` failure handling & contracts, exact math & intervals, UTF-8 strings & ropes |
| `zed/tests/selfhost_suite_part4/` | 6 | Compression & crypto test vectors, graph & tree algorithms, linear algebra & numerical methods, parsing & serialization stress, symbolic algebra & units, wavefront DP & parallel folds |
| `zed/tests/selfhost_suite_part5/` | 5 | Binary TCP/IP grammars, bitvector domains & peepholes, compat diff & trace replay, GPU numeric emulation, ML (softmax/attention/GGUF) & HTTP/HPACK/WebSocket end-to-end |
| `zed/tests/selfhost_suite_part6/` | 6 | Fast unboxed carriers (`FlatI64`/`FlatF64`/`SmallString`), wavefront DP recurrences, 15-format GPU floats & sub-byte ints, 7-target ABIs/linkers, `MOp` verification & microarch tiers, codecs |
| `zed/tests/selfhost_suite_part7/` | 6 | Universal PE unification, symbolic/unit calculus, DBSP frames & reactivity, live evolution & scope graphs, dataframes/VFS/codecs, crypto/TLS & HDL/MCU |
| `zed/tests/selfhost_suite_part8/` | 6 | C-parity fast ops, SMT float & bitvector peepholes, backend superopt & ICF, net protocols & tooling, loop generations & primed reads, symbolic units & binary grammars |
| `zed/tests/selfhost_suite_part9/` | 7 | `arch` platform intrinsics, cross-target linkers, ABI/regalloc/scheduler, `HttpArena` networking, GPU FP/int types, DBSP wavefronts, C-parity & superopt |
| `zed/tests/selfhost_suite_part10/` | 6 | End-to-end selfhost lowering, codegen/ABI parity, optimizer & verification regressions, stdlib/runtime invariants |
| `zed/tests/selfhost_suite_part11/` | 6 | Constant-divisor Euclidean fastdiv & bitvector peepholes, horizontal SLP vectorization & `@cryptosafe`, 7-target CLI triples, low-float CPU emulation, Z3 domains, oracle & `libzed` rebind |
| `zed/tests/selfhost_suite_part12/` | 8 | Flat-vector tag completeness, SCC contification, byte-fast & LICM lowering, wavefront edges, symbolic unit calculus, low-float/sub-byte ints, 7-target CLI triples & negative controls |
| `zed/tests/selfhost_suite_part13/` | 7 | Domain-guided arithmetic/congruence/e-graph laws, `Gamma` branch refinement & `Theta` LICM, boxed-int/match-skip & stack-fast workloads, archive/range regressions & fail-closed negative controls |
| `zed/tests/selfhost_suite_part14/` | 6 | `FlatF64`/`Bytes` fast paths & `Theta` loop-builder preallocation, small-helper inlining & scalar tuple/record returns, algebraic/bitwise e-graph rule replay, arch/PE selfhost closure |
| `zed/tests/selfhost_suite_part15/` | 7 | LSP JSON-RPC/hover/completion, `CanonFmt` & ZedDoc parity, agent query/edit & dirty-cone, package manifest & capability lattice, diagnostic spans & error recovery, design/wiki nomenclature audit, and cross-function stateful fusion parity |
| `zed/tests/selfhost_bench_suite/` | 15 | Scaling & performance benchmarks (`b01`–`b08`, `b10`–`b15`, `zedc bench --dot-assign --size 64`) plus `b09_negative_controls.zed` |
| `zed/tests/pure_zed_gap_closure/` | 11 | Pure-Zed selfhost CLI, runtime, and backend gap-closure tests (`t01`–`t11`, `PortCaps = []`) |
| `zed/tests/pure_zed_pre_retire_parity/` | 25 | Pre-retirement Rust-vs-pure-Zed compiler parity and regression suites |

Run all 146 pure-Zed verification, benchmark, and parity modules with strict warning denial and zero test caching:

```bash
ZEDC=./zedc-x86_64-linux
ran=0
for dir in \
  zed/tests/selfhost_suite \
  zed/tests/selfhost_suite_part2 \
  zed/tests/selfhost_suite_part3 \
  zed/tests/selfhost_suite_part4 \
  zed/tests/selfhost_suite_part5 \
  zed/tests/selfhost_suite_part6 \
  zed/tests/selfhost_suite_part7 \
  zed/tests/selfhost_suite_part8 \
  zed/tests/selfhost_suite_part9 \
  zed/tests/selfhost_suite_part10 \
  zed/tests/selfhost_suite_part11 \
  zed/tests/selfhost_suite_part12 \
  zed/tests/selfhost_suite_part13 \
  zed/tests/selfhost_suite_part14 \
  zed/tests/selfhost_suite_part15 \
  zed/tests/selfhost_bench_suite \
  zed/tests/pure_zed_gap_closure \
  zed/tests/pure_zed_pre_retire_parity; do
  matched=0
  for suite in "$dir"/*.zed; do
    [ -f "$suite" ] || continue
    "$ZEDC" check --deny-warnings --dot-assign "$suite"
    "$ZEDC" test --no-cache --dot-assign "$suite"
    matched=$((matched + 1))
    ran=$((ran + 1))
  done
  test "$matched" -gt 0 || { echo "ERROR: no .zed files found in $dir"; exit 1; }
done
for suite in zed/tests/selfhost_bench_suite/b0[1-8]_*.zed \
  zed/tests/selfhost_bench_suite/b1[0-5]_*.zed; do
  "$ZEDC" bench --dot-assign --size 64 "$suite"
done
echo "Passed all $ran pure-Zed selfhost verification and benchmark modules."
```

On bare-metal Linux hosts with hardware performance monitoring counters exposed, append `--require-pmu` under `taskset -c 0` to enforce deterministic `RetiredInstructions` and `CountingAllocator` `1x -> 8x` asymptotic scaling assertions.

---

## 4. Bootstrapping from Scratch via the Retired Rust Genesis Compiler (`rust-bootstrap-v0.1`)

Compiled executables are **never** committed to Git history. Once the Rust bootstrap host (`crates/`) is retired from `main`, the complete Rust genesis compiler (`stage0`) remains permanently preserved in [`ZedPL/zedc`](https://github.com/ZedPL/zedc) at the immutable tag **`rust-bootstrap-v0.1`** (and the initial sealed self-hosted compiler chain at **`zed0-v0.1`**), allowing anyone to audit and reproduce the entire self-hosted `zed0` chain from readable Rust and C99 source code without trusting any prebuilt binary.

| Anchor Tag | Role |
| --- | --- |
| `rust-bootstrap-v0.1` | Retired Rust bootstrap compiler (`stage0` / `zedc-Rust`) — update the single `RUST_BOOTSTRAP_SHA` line below to the final `rust-bootstrap-v0.1` commit hash at retirement |
| `zed0-v0.1` | Initial sealed self-hosted `stage2 == stage3` Wheeler-DDC compiler chain |

```bash
# Pre-retirement placeholder SHA
# (update this single line when cutting the final `rust-bootstrap-v0.1` tag)
RUST_BOOTSTRAP_SHA=96d04e55267b5d28ba0c5eeb716d9fdf40fb6660
```

### 4.1 Prerequisites & Checking Out `rust-bootstrap-v0.1`

- **Rust toolchain:** The exact channel pinned in `rust-toolchain.toml` at `rust-bootstrap-v0.1` (`nightly-2026-11-18` with `rustfmt`, `clippy`, and `llvm-tools`).
- **Linux linker tools:** `lld` and a C99 compiler (`cc`) for linking `zed/selfhost/stage1_driver/rt_shim.c`.
- **Optional formal-proof & digest tools:** `lean` (Lean 4 for `--trust=0` proof-kernel verification), `b3sum` (BLAKE3-256), `wabt` (`wasm-validate`), and `wasmtime`.

```bash
git clone https://github.com/ZedPL/zedc.git
git clone https://github.com/ZedPL/libzed.git
cd zedc

# Pull and check out the immutable retired Rust bootstrap tag, then verify its commit SHA
git fetch --tags origin
git checkout rust-bootstrap-v0.1
test "$(git rev-parse HEAD)" = "$RUST_BOOTSTRAP_SHA"
```

### 4.2 Build `stage0` (`zedc-Rust`) & Audit Lean 4 Proof Kernel Soundness

Point `ZED_LIBZED_DIR` at the sibling `libzed` checkout and build the locked `stage0` release binary:

```bash
export ZED_LIBZED_DIR="$(cd ../libzed && pwd)"
cargo build --release --locked -p zedc

build/cargo/release/zedc --version
build/cargo/release/zedc info --json
```

Verify formatting, strict 22-package 6-layer acyclic legacy Rust bootstrap DAG hygiene (**`22/22` legacy Rust bootstrap packages closed** at `>= 95.00%` unrounded R/F/L coverage prior to retirement, mirrored by **`23/23` pure-Zed `zed/backend` packages sealed** at `>= 95%` real coverage), and machine-checked Lean 4 certificate verifier soundness (**`2,241` verified kernel theorems**, `2,241/2,241` `#guard_msgs in #print axioms` guards, `0` `sorry`, `0` custom axioms, `lean --trust=0 -DwarningAsError=true`, `v4.36.0` — including Rideau–Leroy `regalloc_verify`, boundary-only NaN canonicalization, PLDI-2025 Labeled Union-Find `x = y + c`, and post-link `@stack` SCC certification — guarded by pure-Zed `zedc kernel-gate` with 28 bypass patterns & 14 tamper self-tests; see [Verification](Verification)):

```bash
cargo fmt --all -- --check
cargo run --offline -p xtask -- check-dag
cargo run --offline -p xtask -- check-lean-gate
lean --trust=0 -DwarningAsError=true verify/lean/ZedVerify.lean
# Pure-Zed verification gates (post-stage1 / release binary)
zedc kernel-gate --self-test --json
zedc proof --audit main --no-cache --json
zedc verify-fixpoint --json
```

### 4.3 Compile `stage1` (`zedc-Zed`) from `stage0` (Deterministic Parallel Build: `2m 18.6s`, `jobs=1 == jobs=N`)

Use `stage0` (`zedc-Rust`) to type-check and compile the pure-Zed self-hosting compiler (`zed/selfhost/stage1_driver/main.zed`, `zed/backend/x64_full/`, and `zed/selfhost/{span,intern,hash,ds,syntax}/`) into the genesis self-hosted binary `stage1`. With deterministic multi-core compilation (`ZED_COMPILE_JOBS`, achieving a **`5.09x` codegen `cg.define` speedup**), full release `stage1_driver` compilation completes in **`2m 18.6s`** while guaranteeing **bit-identical SHA-256 ELF output** across `ZED_COMPILE_JOBS=1` and `ZED_COMPILE_JOBS=N`:

```bash
mkdir -p build/bootstrap/{dir_a,dir_b,out}
cp -R zed/selfhost zed/backend build/bootstrap/dir_a/
cp -R zed/selfhost zed/backend build/bootstrap/dir_b/

build/cargo/release/zedc check --deny-warnings --dot-assign \
  zed/selfhost/stage1_driver/main.zed

ZED_COMPILE_JOBS=16 build/cargo/release/zedc build --dot-assign --strip --no-dwarf --opt release \
  zed/selfhost/stage1_driver/main.zed -o build/bootstrap/out/stage1
```

`stage1` is compiled by the host Rust compiler (`stage0`) and is expected to differ bit-for-bit from self-compiled `stage2`.

### 4.4 Verify the Hermetic `stage1 -> stage2 == stage3` Fixpoint

Every self-compilation step executes under a completely cleared environment (`env -i PATH=/nonexistent SOURCE_DATE_EPOCH=0`) from two distinct source directory paths (`dir_a` vs. `dir_b`) to prove zero ambient tool dependency, zero timestamp leakage, and zero host-path leakage:

```bash
# Stage 1 compiles the pure-Zed compiler from dir_a -> stage2.o -> stage2
env -i PATH=/nonexistent SOURCE_DATE_EPOCH=0 \
  ./build/bootstrap/out/stage1 emit-obj \
  build/bootstrap/dir_a/selfhost/stage1_driver/main.zed \
  build/bootstrap/out/stage2.o

cc -O2 -g0 -no-pie -Wl,--build-id=none -s \
  build/bootstrap/out/stage2.o \
  zed/selfhost/stage1_driver/rt_shim.c \
  -lm -o build/bootstrap/out/stage2

# Stage 2 compiles the identical pure-Zed compiler from dir_b -> stage3.o -> stage3
env -i PATH=/nonexistent SOURCE_DATE_EPOCH=0 \
  ./build/bootstrap/out/stage2 emit-obj \
  build/bootstrap/dir_b/selfhost/stage1_driver/main.zed \
  build/bootstrap/out/stage3.o

cc -O2 -g0 -no-pie -Wl,--build-id=none -s \
  build/bootstrap/out/stage3.o \
  zed/selfhost/stage1_driver/rt_shim.c \
  -lm -o build/bootstrap/out/stage3

# Both relocatable `.o` files and stripped executables must match byte-for-byte
cmp -s build/bootstrap/out/stage2.o build/bootstrap/out/stage3.o
cmp -s build/bootstrap/out/stage2   build/bootstrap/out/stage3
sha256sum build/bootstrap/out/stage2.o build/bootstrap/out/stage3.o \
          build/bootstrap/out/stage2   build/bootstrap/out/stage3
b3sum build/bootstrap/out/stage2.o build/bootstrap/out/stage3.o \
      build/bootstrap/out/stage2   build/bootstrap/out/stage3
```

Verified pure-Zed `zedc_full` self-compilation fixpoint (`x86_64-linux`):

| Stage / Artifact | Self-Compile Time | Stripped Binary Size | Verification |
| --- | ---: | ---: | --- |
| Cranelift-Speed `stage1` (host `stage0` bootstrap) | `22.41s` | `22.69 MB` | Distinct host-compiled genesis compiler |
| **Pure-Zed `stage2 == stage3`** (`stage2 -> stage3` self-compilation) | **`7.57s`** (**`2.96×` faster**) | **`4.53 MB`** (**`5.00×` smaller**) | **Bit-identical SHA-256** (`stage2.o == stage3.o` & `stage2 == stage3`) |

*(Historical pre-cut minimal-driver `zed0-v0.1` anchor: `stage1` `6,869,832 B` / `72.57s` → `stage2 == stage3` `1,349,776 B`, SHA-256 `e1d02d6d0fefad357b18f9c9381240a1b7ef7c5134dac4b340bd83252b053288`, BLAKE3 `8838ba2074fa83174181470ea408d2393b238c7155d89f7d591b77d3fcc1efd7`.)*

Once `stage3` is verified bit-identical to `stage2`, check out `main` (or a release tag) and use `stage3` via **Section 1.2** above to advance forward through any post-retirement pure-Zed commits with zero Rust toolchain.

### 4.5 Wheeler Diverse Double-Compiling (DDC) Verification

To defeat self-reproducing Trusting-Trust compiler backdoors, compile two genuinely distinct genesis binaries (`stage1_A` with `--opt release` + `ld.lld`, and `stage1_B` with `--opt debug` + the system `cc` linker — or `zedc-wasm32-wasi.wasm` under `wasmtime`), hermetically compile the pure-Zed compiler source with each, and verify convergence:

```bash
# Build diverse genesis binary stage1_B (unoptimized middle-end / distinct codegen path)
build/cargo/release/zedc build --dot-assign --opt debug \
  zed/selfhost/stage1_driver/main.zed -o build/bootstrap/out/stage1_B

# Confirm the two genesis binaries are genuinely distinct (`stage1 != stage1_B`)
! cmp -s build/bootstrap/out/stage1 build/bootstrap/out/stage1_B

# Hermetically compile stage2_B from stage1_B
env -i PATH=/nonexistent SOURCE_DATE_EPOCH=0 \
  ./build/bootstrap/out/stage1_B emit-obj \
  build/bootstrap/dir_b/selfhost/stage1_driver/main.zed \
  build/bootstrap/out/stage2_B.o

cc -O2 -g0 -no-pie -Wl,--build-id=none -s \
  build/bootstrap/out/stage2_B.o \
  zed/selfhost/stage1_driver/rt_shim.c \
  -lm -o build/bootstrap/out/stage2_B

# Verify bit-for-bit convergence (`stage2 == stage2_B`)
cmp -s build/bootstrap/out/stage2.o build/bootstrap/out/stage2_B.o
cmp -s build/bootstrap/out/stage2   build/bootstrap/out/stage2_B
```

---

## 5. Trusting-Trust Bootstrap Chain & Breaking-Change Migration Ledger

To defend permanently against Ken Thompson's *"Reflections on Trusting Trust"* attack — even years after the Rust bootstrap compiler is retired and regardless of future language, syntax, IR, ABI, or CLI evolution — `ZedPL/zedc` enforces an **unbroken stepping-stone bootstrap chain** starting from the archived Rust genesis compiler (`rust-bootstrap-v0.1`):

### 5.1 Stepping-Stone Invariant

1. **No binary-only leaps:** Every pure-Zed `zedc` release (and every breaking language, grammar, ABI, CLI, or self-hosting change on `main`) MUST compile cleanly from its immediate predecessor stepping-stone compiler `step_{k-1}` without requiring any prebuilt binary downloaded from the internet.
2. **Mandatory bridge commits for breaking changes:** Whenever a future change introduces new syntax, semantics, or runtime ABI features that the compiler itself will later adopt, the change lands in two ordered commits (with a pinned tag `bootstrap-step-N` on the bridge):
   - **Commit A (compiler support):** Written strictly in the language subset accepted by `step_{k-1}`, teaching `zedc` to compile the new feature. Building Commit A with `step_{k-1}` and verifying its hermetic `stage2 == stage3` fixpoint yields `step_k`.
   - **Commit B (compiler adoption / breaking removal):** Uses the new feature or removes deprecated legacy syntax/behavior inside `zed/selfhost/**` and `zed/backend/**`, compiled by `step_k`.
3. **Zero-trust replay from genesis:** Walking every row in the ledger below from Step `0` (`rust-bootstrap-v0.1`) to Step `N` (`HEAD`) deterministically reproduces the exact modern `zedc` binary from audited source code alone, verifiable at any step via Wheeler Diverse Double-Compiling (Section 4.5).

### 5.2 Complete Migration Ledger (`rust-bootstrap-v0.1` → Modern `zedc`)

> **Status:** Pre-retirement staging. Upon executing the Rust retirement commit (`v0.0.1`), exact immutable Git commit SHAs and hermetic `stage2 == stage3` SHA-256 / BLAKE3-256 digests will be pinned in Steps `0` and `1`, and every subsequent breaking change will append a new row.

| Step | Tag / Anchor | Parent Seed | Breaking / Migration Changes | Exact Rebuild Command | Hermetic Fixpoint (`stage2 == stage3`) |
| --- | --- | --- | --- | --- | --- |
| `0` | `rust-bootstrap-v0.1` *(archived at retirement)* | Rust host (`cargo --locked`) | Genesis Rust bootstrap host (`stage0`) compiling the initial pure-Zed self-hosting compiler (`stage1 -> stage2 == stage3`). | See **Section 4.2–4.5** (`cargo build --release --locked -p zedc` + hermetic `stage1 -> stage2 == stage3` + Wheeler DDC). | *Pinned at Rust retirement cut (pre-cut anchor `zed0-v0.1`: `e1d02d6d...`, `1,349,776 B`).* |
| `1` | `v0.0.1` *(pure-Zed genesis)* | Step `0` (`stage3`) | Rust compiler (`crates/`, `Cargo.toml`, `Cargo.lock`) retired from `main`; canonical 2-space indentation (`CANON_INDENT_WIDTH = 2`, `<= 110` cols) & packed consecutive top-level imports; first-class bijective maps (`K <-> V`); single-`else` multi-arm failure syntax. | See **Section 1.2** (`env -i PATH=/nonexistent SOURCE_DATE_EPOCH=0 ./stage3 emit-obj ...` -> `zedc_v0.0.1` fixpoint). | *Pinned at `v0.0.1` tag release (`SHA256SUMS.txt` + `BLAKE3SUMS`).* |
| `N` | `bootstrap-step-N` *(append on every future breaking change)* | Step `N-1` | Document exact breaking syntax/semantic/ABI/CLI delta, bridge commit SHA (Commit A) and adoption commit SHA (Commit B), and any updated CLI flags. | `env -i PATH=/nonexistent SOURCE_DATE_EPOCH=0 ./zedc_step_{N-1} emit-obj ...` (plus `stage2 == stage3` check). | *Exact `stage2.o == stage3.o` & binary SHA-256 / BLAKE3-256.* |

---

## Post-Retirement Architecture Blueprints & Related Guides

- [`docs/CORE_MINIMIZATION_STDLIB_PUSHDOWN.md`](https://github.com/ZedPL/zedc/blob/main/docs/CORE_MINIMIZATION_STDLIB_PUSHDOWN.md) (§9.2 — shrinking ZIR `PrimOp` `129 -> ~52` and pushing `~46,500+` LOC out of the compiler core into `zed/prelude/` and `ZedPL/libzed` via `S0` PE + UMP).
- [`docs/TWO_AXIS_COMPILER_SPECIALIZATION.md`](https://github.com/ZedPL/zedc/blob/main/docs/TWO_AXIS_COMPILER_SPECIALIZATION.md) (§10.0 — specializing every `zedc` binary along `CompilerBuild = HostSpec × CompilerTargetProfile` with zero `#ifdef` and `0 B` pruned backends/linkers/CLI subsystems).
- **[Verification](Verification)** — **`2,241` zero-trust Lean 4 theorems** (`0` `sorry`, `0` custom axioms), pure-Zed `kernel_gate` & `proof_audit`, `22/22` closed legacy Rust bootstrap packages, `23/23` sealed pure-Zed backend packages, 9/9 Cross-OS × Cross-ISA CI, and Waves 1–7 adversarial SMT fuzzing.
- **[Tooling & MCP](Tooling-and-MCP)** — **20-tool** LSP-backed MCP `2024-11-05` server, AST search (`zedc query --ast-match`), global LRU cache (`zedc cache`), `zedc opt-audit`, `zedc sim`, `zedc profile`, and CLI verification commands.
