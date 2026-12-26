# Formal Verification, Package Closure & Adversarial SMT Fuzzing

> End-to-end verification architecture of [`ZedPL/zedc`](https://github.com/ZedPL/zedc): **`2,241` zero-trust Lean 4 theorems** (`2,241/2,241` axiom-guarded, `0` `sorry`, `0` custom axioms under `--trust=0`, including Rideau–Leroy `regalloc_verify`, boundary-only NaN canonicalization, PLDI-2025 Labeled Union-Find `x = y + c`, and post-link `@stack` SCC certification), `@refines(by:)` + `S0`-erased `lemma(p)`, pure-Zed anti-cheating `kernel_gate` & `proof_audit`, **`22/22` legacy Rust bootstrap packages closed at `>= 95.00%`** & **`23/23` pure-Zed `zed/backend` packages sealed at `>= 95%`**, sealed tiny-TCB certificate replay (`zed-verify` + `verify/pipeline_full`), binary FFI `.init_array` static-constructor bans, VOPR fault simulation (`zedc sim`), Quartz critical-path tracing (`zedc profile`), **9/9 Cross-OS × Cross-ISA CI**, permanent 4-way differential parity, pure-Zed `stage2 -> stage3` self-compilation (`7.57s` / `4.53 MB` stripped, bit-identical SHA-256), deterministic `jobs=1 == jobs=N` parallel builds, poisoned-heap `ZED_RT_ASSERT_UNIQUE=1` + Core-0 PMU scaling, and **Waves 1–7 adversarial SMT fuzzing**.

---

## 1. Zero-Trust Lean 4 Formal Proof Kernel (`2,241` Theorems) & Anti-Cheating `kernel_gate`

All core certificate replay rules, optimization soundness laws, UMP memory-model invariants, `@sentinel` / `OutcomeDisjointRestitution` & bounded `byte_at`/`char_at` totality proofs, Rideau–Leroy `regalloc_verify`, boundary-only NaN canonicalization, PLDI-2025 Labeled Union-Find (`x = y + c`), post-link `@stack` SCC certification, and ISA-generic `MOp` machine-code lowering proofs are mechanized in [`verify/lean/ZedVerify.lean`](https://github.com/ZedPL/zedc/blob/main/verify/lean/ZedVerify.lean) and audited under **Lean 4 `v4.36.0`** with **`lean --trust=0 -DwarningAsError=true`**:

| Metric (`verify/lean/baseline.lock`) | Verified Value |
| --- | --- |
| **Machine-checked theorems** | **`2,241`** |
| **`#guard_msgs in #print axioms` guards** | **`2,241`** (`100%` axiom-guarded; `0` `sorry`, `0` custom axioms, zero `Lean.ofReduceBool`) |
| **`sorry` / `admit` / custom axiom count** | **`0`** |
| **Anti-cheating baseline lockfile (`zedc kernel-gate` / `xtask check-lean-gate`)** | `verify/lean/baseline.lock` (SHA-256 locks over theorem, definition, and axiom-guard sets) |

```bash
# Pure-Zed anti-cheating Lean 4 kernel gate (+ 14-case tamper self-test)
zedc kernel-gate --self-test --json
zedc proof --kernel-gate --json

# Direct Lean 4 zero-trust replay (and legacy Rust bootstrap check)
lean --trust=0 -DwarningAsError=true verify/lean/ZedVerify.lean
cargo run --offline -p xtask -- check-lean-gate
```

### Pure-Zed Anti-Cheating `kernel_gate` (`zed/selfhost/verify/kernel_gate/`)

To guarantee proof files can never silently weaken theorems, drop definitions, or smuggle soundness escapes, Zed ships a pure-Zed anti-cheating kernel gate (`zedc kernel-gate` / `zedc proof --kernel-gate`):

- **28 Forbidden Lean 4 Soundness-Escape Patterns (`bypass_scanner.zed`):** Strips Lean 4 comments (including nested `/- ... -/`), strings, interpolated strings (`s!"{...}"`), and character literals before scanning — catching guillemet escapes (`«sorry»`), split attributes (`attribute [csimp]`), `sorry`, `admit`, `sorryAx`, `axiom`, `unsafe`, `unsafeCast`, `opaque`, `partial`, `native_decide`, `Lean.ofReduceBool`, `Lean.trustCompiler`, `debug.skipKernelTC`, `lcProof`, `run_cmd`, `set_option`, `notation`, `macro`, `macro_rules`, `elab`, `noncomputable`, `#eval`, `import all`, `local instance`, and `@[implemented_by]`/`@[csimp]`/`@[extern]`/`@[init]`.
- **SHA-256 Baseline Lockfile Verification (`baseline_lock.zed`):** Enforces exact theorem count, critical `def`/`inductive` signature preservation, `#print axioms` purity (`{propext, Classical.choice, Quot.sound}` only), and manifest SHA-256 integrity against `verify/lean/baseline.lock`.
- **14-Case Automated Negative-Control Tamper Suite (`tamper_suite.zed`):** Injects 14 distinct bypass and drift mutations into a locked reference fixture and verifies `14/14` are killed fail-closed via `zedc kernel-gate --self-test`.

### Proof Coverage Across Compiler Layers & Optimization Waves

- **Core Certificate Replay & Type/IR Semantics:** Farkas / Gomory–Chvátal linear replay, `verifyTraceOrderCert`, `verifyBilinearCert` exact-integer bilinear contractions, `verifyProofArtifact` container/interface-pinned reuse invariants, Scope Graph & Per-Symbol Cutoff, `DbspBilinear`, `MOpLayer` + `@cryptosafe` DOIT/DIT/`Zkt` trace-obliviousness + `MopUnmodeledCrypto`, `SingleElseSemantics`, `LrMemoGen`, `Float15Overflow`, `TiledWavefront`, and `x64_full`/`arm64_full` encoder, displacement, bounds-guard, pow2-rem, and `RFLAGS`/`NZCV` `CMOV`/`CCMP` laws.
- **UMP & Waves 5–8 (`<= 955`):** `UnifiedMemoryPlan` (`Part 1–3`), `MemoryPlanStack`, `DropResidualMask`, `GammaTupleSplitTree`, `InterprocSroa`, `CarrierCodecFusion`, `BuffaCodecLaws`, `OutcomeDisjointRestitution`, `SmallBytesRegPack`, `StrictIeeeUnroll4`, `FlatSlabBorrowedRetain`, `WaveP2bFlatMutBce`, `HwFloorCeilTrunc`, `AdStrictIeeeCse`, `BiMapInvolutionSubtype`, `LoopRecordSroa`, `UmpRecordTreeReuse`, `DualLayerOwnDemandBorrow`, `LivePatchEpochBatch`, and `MlPushdownFusion`.
- **Waves 9–13 (`955 -> 1,327`):** `NestedRecordThetaSroa`, `InlineSmallStrSliceSplit`, `LemireFastModCmov`, `MlirRuntimeBoundsCap`, `UnionReuseOwnedPromotion`, `HeartbeatDequeWavefront`, `IntDomainHullSpanUnion`, `DbspEmptyDeltaMonotonic`, `LineIndexBimapSoundness`, `MutMethodForm23Bisim`, `CrossFnStreamFusion`, `TwoAxisSpecSoundness`, `StdlibPushdownEquiv`, `SwarTextScanSoundness`, `Slicing8Crc32Deflate`, `RecordWithSroaBisim`, `Stage1ConcatLinear`, `CodecGrammarZeroAlloc`, `SelfhostFixpointWheeler`, `InnerLicmAffineIvSr`, `CryptosafeHoistSwarAscii`, `StrSplitJoinStreaming`, `Unroll4TailPerceusRc`, `StaticStrEqRodata`, `BytesConcatPerceusGrowth`, `BiMapInvUfcsFold`, `DirectArrayCollOps`, `FlatMapRobinHoodFast`, `PVecPopPushUnique`, `ThetaUnpackMultiLevel`, and `ZirTextCodecLinear`.
- **Waves 14+ (`1,327 -> 2,241`, +914 theorems):** **Rideau–Leroy `regalloc_verify`** (translation validation of linear-scan register allocation with certified `#baseline` fallback), **boundary-only NaN canonicalization** (`F64NanCanonSinkSound`), **PLDI-2025 Labeled Union-Find (`x = y + c`)** (relational offset equivalence & transitive congruence soundness), **post-link `@stack` SCC certification** (worst-case linked byte stack depth over bounded SCCs), `SentinelRestitutionSound` (`@sentinel` & `OutcomeDisjointRestitution`), `StrByteCharTotalitySound` (bounded `byte_at`/`char_at` totality), `LoopBoundsElimForm23Sound`, `BoundedInlinerColdGuardSound`, `Int64OverflowElisionSound`, `DomRecordLenCseHoistSound`, `OnlineCarrierFuseSound`, `BvPeepholeSound`, `CrossReprTryReuseSound`, `NestedLoopSroaSound`, `CodecFuseElseSound`, `ThetaLicmFloatSound`, `KeyedGraphBacklinksSound`, `QsbrEpochGraceSound`, `BigintDirectLimbSound`, `NicheSlabAndMcuFixedSound`, `FlatSlabBucketReuseSound`, `CombinedCertLocalRc`, `SsaThetaElseHandleSound`, `CrossProcBorrowSound`, `ConstMapTupleKey`, `DeadElseCowBounds`, `FastLoop2dHeaderShift`, `InlineSmallGammaFastmath`, `SmallArraySroaSound`, `SsaSlpStrictIeeeF64`, and `Ump8CarrierCodecFuse`.

---

## 2. `@refines(by:)` + `lemma(p)`, Transitive Trust Auditor (`proof_audit`), Post-Link `@stack` SCC Verifier & Binary FFI Constructor Ban

- **`@refines(by:)` & `S0`-Erased `lemma(p)`:** Functions and invariants can attach explicit refinement proof witnesses via `@refines(by:)` and discharge intermediate mathematical facts via `lemma(p)` declarations; every `lemma(p)` is checked by the verification ladder and erased completely at `S0` (`0 B` runtime cost).
- **Cache-Bypassing Transitive Trust Auditor (`zedc proof --audit <SYMBOL> --no-cache`, `zed/selfhost/verify/proof_audit/`):** Traverses the full transitive symbol call/dependency graph from any root symbol while strictly **ignoring `DirtyCone` early-cutoff caches** and handling cycles deterministically. Verifies every node's `.zedi` export BLAKE3 digest and bound certificate digest fail-closed, renders canonical `PreSpecZir` propositions verbatim, and reports every reachable `@assume` axiom, `@foreign` FFI boundary, `zed.manifest` capability grant, and unverified waiver. Ships a **6-fault planted soundness mutation suite** (`#corruptedZediExportHash`, `#droppedAssumeEdge`, `#spoofedDirtyConeCutoff`, `#swappedCertificateHash`, `#missingCapabilityGrant`, `#cyclicWaiverHiding`) failing closed whenever kill rate drops below **`98.0%` (`9800` bps)**.
- **Post-Link `@stack` SCC Certification & DWARF5 Sidecar (`zed/backend/link/stack_and_frames/`):** Mechanized in Lean 4 and executed post-link, combining per-function concrete machine frame depths (`mop_verify.frame_depth` + ABI return-address & 16-byte alignment padding), direct and indirect/closure call target sets, and verified `TerminationCert` bounded SCC recursion depths to certify exact worst-case stack byte usage — rejecting unbounded cycles, `@stack(bytes: N)` breaches, and `8 MiB` global budget overflows fail-closed with the exact worst-case witness call chain, alongside a `"ZDW5"` ULEB128 DWARF5 sidecar resolving any machine PC to its full `DW_TAG_inlined_subroutine` stack.
- **Binary-Level FFI Static Constructor Ban & `-MMD` Header Pinning (`zed/selfhost/verify/ffi_ctor_and_sig/`):** Inspects raw linked foreign objects and static Unix `ar` archives fail-closed, rejecting any non-empty ELF64 `.init_array`/`.preinit_array`/`.ctors`/`.fini_array`/`.dtors`/`DT_INIT*`, Mach-O `__mod_init_func`/`__mod_term_func` (`S_MOD_INIT_FUNC_POINTERS`/`S_MOD_TERM_FUNC_POINTERS`), or PE/COFF `.CRT$X*`/TLS constructor/destructor sections (honoring `isolate: true` and explicit `zed.manifest` waivers), paired with deterministic `-MMD` transitive C-header BLAKE3-256 pinning and value-scoped mockable `SignalPort` + `EINTR`-safe absolute monotonic deadlines.
- **Unified Pure-Zed Fail-Closed Verification Pipeline (`zed/selfhost/verify/pipeline_full/`):** Consolidates core optimization, fusion, memory/Perceus RC, and numeric/cost certificate verification into one fail-closed pure-Zed driver (`100%` function / `98.95%` branch real coverage).

---

## 3. Package Closure: `22/22` Legacy Rust Bootstrap Packages & Sealed Pure-Zed Packages (`>= 95.00%`)

The legacy Rust bootstrap workspace (`crates/`) and its 1-to-1 pure-Zed compiler mirror (`zed/selfhost/` + `zed/backend/`) are partitioned into a **strictly acyclic 6-layer DAG** enforced mechanically by `xtask check-dag`:

| Layer | Compiler Packages (Legacy Rust Bootstrap Packages) | Role |
| --- | --- | --- |
| **Layer 0** | `span`, `intern`, `hash`, `num`, `diag`, `ds` (`zed-span`..`zed-ds`) | Zero-dependency foundation primitives |
| **Layer 1** | `syntax`, `kernel`, `domains` (`zed-syntax`, `zed-kernel`, `zed-domains`) | Grammar/AST, 7-generator definitional kernel, 12 polynomial abstract domains |
| **Layer 2** | `types`, `resolve`, `check` (`zed-types`, `zed-resolve`, `zed-check`) | Set-theoretic types, scope resolution, static checker |
| **Layer 3** | `zir`, `stage`, `opt`, `verify` (`zed-zir`, `zed-stage`, `zed-opt`, `zed-verify`) | ZIR, 5-tier PE staging, untrusted optimizer, **sealed independent verifier** |
| **Layer 4** | `rt`, `codegen`, `driver`, `zedc` (`zed-rt`, `zed-codegen`, `zed-driver`, `zedc`) | Standalone Perceus runtime, 3-tier codegen, compilation driver, CLI/LSP/MCP |
| **Layer 5** | `benchkit`, `xtask` (`zed-benchkit`, `xtask`) | Core-0 hardware-PMU scaling harness & workspace hygiene gates |

- **`22/22` legacy Rust bootstrap packages closed:** Every production file across all 22 legacy Rust bootstrap packages meets **`>= 95.00%` unrounded Regions, Functions, and Lines coverage** under consolidated `--all-features` `cargo llvm-cov`, `#![forbid(unsafe_code)]` where safe, zero `unwrap()`/`expect()`/`panic!()` on untrusted input, `<= 500` LOC/file, and `<= 80` LOC per production function.
- **Pure-Zed Package Closure (`zed/backend/` & `zed/selfhost/`):** All **`23/23` `zed/backend` packages** (including 3-tier unified-ABI x86-64/ARM64 codegen + Rideau–Leroy `regalloc_verify` + Pettis–Hansen PGO layout + post-link `@stack` SCC certification) and sealed `zed/selfhost` packages (`diag`, `intern`, `num`, `ds`, `resolve`, `types`, `syntax`, `check`, `verify`, `driver`, `rt`, `stage`, `opt`, `zir`, `codegen`, `zedc`, plus `0/5,861` `check-zero-panic` violations repo-wide) enforce strict zero-exclude **`>= 95%` real function/branch coverage**, `0` shadow tests, `0` warnings, $`O(n)`$ string joins (`[Utf8String]` + `.concat(sep)`), and `RC == 1` in-place reuse.

---

## 4. Sealed Tiny-TCB Verifier (`zed-verify`), 9/9 Cross-OS × Cross-ISA CI, 4-Way Parity & Deterministic Parallelism

- **Architectural Isolation:** `verify` (`zed-verify` / `zed/selfhost/verify/`) sits at Layer 3 with **zero dependency** on `domains`, `check`, `opt`, `stage`, or `codegen`. It independently replays `LinearCert` (Farkas / Gomory–Chvátal), `BilinearCert`, `FPTaylor` error-bound proofs, 10-constructor `Proof` terms, `MemoryPlanCert`, `RcSpecCert`, `InterprocSroaCert`, `CarrierCodecCert`, `StreamFuseCert` (`#151`), and BLAKE3 ZIR hash chains in $`O(|\text{cert}|)`$ time, aborting compilation fail-closed (`VerifyError`) on any mismatch.
- **9/9 Cross-OS × Cross-ISA CI & Permanent 4-Way Differential Oracle (`zedc verify-fixpoint` / `zed/selfhost/zedc/diff_harness/`):** Continuous CI verifies all **9 Cross-OS × Cross-ISA targets** (Linux/macOS/Windows `x86_64`+`aarch64`, QEMU `aarch64`+`riscv64`, `wasm32-wasi`, including Unix-structured Windows paths `/c/...` & `//srv/sh/...` and `S0` `target_os()`/`target_isa()`/`TargetSpec` guard tree-shaking), while every corpus and fuzz program is cross-checked for bit-exact equality across four execution paths:
  1. `kernel` (`zed-kernel` unoptimized definitional interpreter)
  2. Pre-PE / Pre-opt JIT
  3. Post-PE / Post-opt JIT
  4. Standalone stripped AOT ELF (`< 1 MB`, down to `568 B` via pure-Zed `zedc_full` native ELF64 `build`, `0` leaked compiler symbols, `0` host `DT_RPATH`/`DT_RUNPATH`, `0` RWX segments)
  - Extended to 5-way parity on WebAssembly (`wasmtime` + V8 `node`) and 6-tier parity across MLIR/LLVM + CUDA/Vulkan GPUs.
- **Pure-Zed Self-Compilation Fixpoint & Deterministic Parallelism (`jobs=1 == jobs=N`):** Pure-Zed **`stage2 -> stage3` self-compilation completes in `7.57s` (`2.96×` faster & `5.00×` smaller at `4.53 MB` stripped vs. Cranelift-Speed `stage1` `22.41s` / `22.69 MB`, bit-identical SHA-256)**, while multi-core parallel compilation (`ZED_COMPILE_JOBS`, mirrored in `zed/selfhost/ds/par_exec/` + `zed/selfhost/driver/par_pipeline/`) is verified by regression gates (`parallel_determinism.rs` & `release_schedule.zed`) proving **bit-for-bit identical SHA-256** ZIR alpha-hashes, DWARF5 relocatable `.o` objects, and linked standalone ELF binaries across `jobs=1` and `jobs=N`.

---

## 5. Runtime Uniqueness Oracle, VOPR Fault Simulation, Quartz Profiling & Core-0 Hardware-PMU Scaling

- **Poisoned-Heap Oracle (`ZED_RT_ASSERT_UNIQUE=1`):** Every UMP-elided unique operation dynamically verifies `rc == 1 && !atomic` and asserts exact `live_objects() == 0` teardown with `unique_poison_trips() == 0`.
- **VOPR Deterministic Fault-Injection Simulator (`zedc sim`, `zed/selfhost/rt/vopr_sim/`):** Multi-seed randomized fault injection over `RtPortHost`/`MockPortHost` with a durable-vs-pending torn-write WAL VFS double, event fault bitmasks, strict `live_objects() == 0 && open_resources() == 0` leak checking, `#transactional` vs `#idempotent(key)` durability verification, and 1-minimal delta-debugging trace shrinking (`shrink_fault_mask`).
- **Quartz Multi-Core Critical-Path Tracer (`zedc profile`, `zed/selfhost/rt/quartz_trace/`):** Measures $`O(n \log n)`$ sweep-line Quartz-normalized wall time (`dt / active_workers`), `alone` vs. `busy` phase attribution, and Hollingsworth longest weighted critical-path DAGs to eliminate serial Amdahl bottlenecks mechanically.
- **Core-0 Pinned Hardware-PMU Scaling (`ZED_BENCH_REQUIRE_PMU=1`):** Measures hardware `RetiredInstructions` across `1x -> 8x` input scaling (`<= 9.0x` preferred, `< 10.5x` hard cap for $`O(n)`$; `<= 1.5x` for $`O(1)`$), `BytesExpectation::{MustAllocate, ExpectZero}`, and **fail-closed negative controls** (deliberately quadratic or allocating probes that must fail the gate).

---

## 6. Adversarial SMT & 4-Way Differential Fuzzing (Waves 1–7)

Beyond built-in `zedc test` (`--trials`, `--distrust`, `--mutate`, `--fault-all`, `--hostile`), `zedc sim` (VOPR), and pure-Zed `libzed.fuzz_smt` / `libzed.smt` (see [Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing)), `ZedPL/zedc` runs dedicated adversarial 4-way SMT fuzzer waves:

| Wave | Scope | Programs / Checks |
| --- | --- | --- |
| **Wave 1 (`UMP-6A`)** | `ump_adversarial_fuzz.rs` + `ump_smt_fuzz_test.zed` | 2-adic `QF_BV`/`QF_LIA` key-collision witnesses, **512-module** 4-way differential parity (`live_objects() == 0`, `unique_poison_trips() == 0`), and **730-forgery** certificate mutation suite (`100%` rejected fail-closed) |
| **Wave 2 (`20c88a8`)** | Optimizer 4-way SMT fuzzer | **132-program** 4-way differential optimizer fuzzer + `BUG-W2-01` regression reproducer |
| **Wave 3 (`ab3936d`)** | UMP / SROA / BCE / ParFork / Tarjan SMT fuzzer | **160-program** 4-way differential fuzzer targeting UMP elision, nested-record SROA, bounds-check elision, `ParFork`, and Tarjan SCC |
| **Wave 4 (`4d72ed1`)** | Codec / Protobuf / Grammar / `SmallBytes` SMT fuzzer | **160-program** 4-way differential fuzzer targeting `struct ... grammar`, zero-alloc protobuf/wire codecs, and inline 112-bit `SmallBytes` slicing |
| **Wave 7 (`20adf6d`)** | SROA / `SmallStr` / `FastMod` / `ScopeStack` SMT fuzzer | **76-program** 4-way differential fuzzer + Core-0 PMU suite (`fuzz_wave7_sroa_smallstr_fastmod_*`) |

---

## Further Reading

- **[Unified Memory Plan](Unified-Memory-Plan)** — `UMP-0..UMP-8` memory planner, `OutcomeDisjointRestitution`, constant-stack codecs, `OptFallback` ledger, and Lean 4 UMP proofs.
- **[Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing)** — Practical guide to `zedc test`, VOPR `zedc sim`, `libzed.fuzz_smt`, and pure-Zed `libzed.smt`.
- **[Bootstrapping](Bootstrapping)** — Hermetic `stage1 -> stage2 == stage3` fixpoint, deterministic `jobs=1 == jobs=N` parallel compilation, stepping-stone bootstrap ledger, and Wheeler DDC.
- **[Tooling & MCP](Tooling-and-MCP)** — CLI verification gates (`zedc proof --audit`, `zedc kernel-gate`, `zedc opt-audit`, `zedc cache`) and the **20-tool** LSP-backed MCP `2024-11-05` server.
