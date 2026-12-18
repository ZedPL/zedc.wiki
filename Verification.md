# Formal Verification, Crate Closure & Adversarial SMT Fuzzing

> End-to-end verification architecture of [`ZedPL/zedc`](https://github.com/ZedPL/zedc) (`7d782618b`): **`1,327` zero-trust Lean 4 theorems**, **`22/22` Rust bootstrap crates closed at `>= 95.00%`**, sealed tiny-TCB certificate replay (`zed-verify`), permanent 4-way differential parity, poisoned-heap `ZED_RT_ASSERT_UNIQUE=1` + Core-0 PMU scaling, and **Waves 1–7 adversarial SMT fuzzing**.

---

## 1. Zero-Trust Lean 4 Formal Proof Kernel (`1,327` Theorems)

All core certificate replay rules, optimization soundness laws, UMP memory-model invariants, and ISA-generic `MOp` machine-code lowering proofs are mechanized in [`verify/lean/ZedVerify.lean`](https://github.com/ZedPL/zedc/blob/main/verify/lean/ZedVerify.lean) and audited under **Lean 4 `v4.36.0`** with **`lean --trust=0 -DwarningAsError=true`**:

| Metric (`verify/lean/baseline.lock`) | Verified Value |
| --- | --- |
| **Machine-checked theorems** | **`1,327`** |
| **`#guard_msgs in #print axioms` guards** | **`1,327`** (`100%` axiom-audited; zero `sorryAx`, zero `Lean.ofReduceBool`, zero custom axioms) |
| **Formal definitions (`def`/`structure`/`inductive`/`abbrev`)** | **`1,358`** |
| **`sorry` / `admit` count** | **`0`** |
| **Anti-cheating baseline lockfile (`xtask check-lean-gate`)** | `verify/lean/baseline.lock` (SHA-256 locks over theorem, definition, and axiom-guard sets) |

```bash
cargo run --offline -p xtask -- check-lean-gate
lean --trust=0 -DwarningAsError=true verify/lean/ZedVerify.lean
```

### Proof Coverage Across Compiler Layers & Optimization Waves

- **Core Certificate Replay & Type/IR Semantics:** Farkas / Gomory–Chvátal linear replay, `verifyTraceOrderCert`, `verifyBilinearCert` exact-integer bilinear contractions, `verifyProofArtifact` container/interface-pinned reuse invariants, Scope Graph & Per-Symbol Cutoff, `DbspBilinear`, `MOpLayer` + `@cryptosafe` DOIT/DIT/`Zkt` trace-obliviousness, `SingleElseSemantics`, `LrMemoGen`, `Float15Overflow`, `TiledWavefront`, and `x64_full`/`arm64_full` encoder, displacement, bounds-guard, pow2-rem, and `RFLAGS`/`NZCV` `CMOV`/`CCMP` laws.
- **UMP & Waves 5–8 (`<= 955`):** `UnifiedMemoryPlan` (`Part 1–3`), `MemoryPlanStack`, `DropResidualMask`, `GammaTupleSplitTree`, `InterprocSroa`, `CarrierCodecFusion`, `BuffaCodecLaws`, `OutcomeDisjointRestitution`, `SmallBytesRegPack`, `StrictIeeeUnroll4`, `FlatSlabBorrowedRetain`, `WaveP2bFlatMutBce`, `HwFloorCeilTrunc`, `AdStrictIeeeCse`, `BiMapInvolutionSubtype`, `LoopRecordSroa`, `UmpRecordTreeReuse`, `DualLayerOwnDemandBorrow`, `LivePatchEpochBatch`, and `MlPushdownFusion`.
- **Wave 9 (`955 -> 1,039`, +84 theorems):** `NestedRecordThetaSroa`, `InlineSmallStrSliceSplit`, `LemireFastModCmov`, `MlirRuntimeBoundsCap`, `UnionReuseOwnedPromotion`, `HeartbeatDequeWavefront`, and `IntDomainHullSpanUnion`.
- **Wave 10 (`1,039 -> 1,111`, +72 theorems):** `DbspEmptyDeltaMonotonic`, `LineIndexBimapSoundness`, `MutMethodForm23Bisim`, `CrossFnStreamFusion`, `TwoAxisSpecSoundness`, and `StdlibPushdownEquiv`.
- **Wave 11 (`1,111 -> 1,183`, +72 theorems):** `SwarTextScanSoundness`, `Slicing8Crc32Deflate`, `RecordWithSroaBisim`, `Stage1ConcatLinear`, `CodecGrammarZeroAlloc`, and `SelfhostFixpointWheeler`.
- **Wave 12 (`1,183 -> 1,255`, +72 theorems):** `InnerLicmAffineIvSr`, `CryptosafeHoistSwarAscii`, `StrSplitJoinStreaming`, `Unroll4TailPerceusRc`, `StaticStrEqRodata`, and `BytesConcatPerceusGrowth`.
- **Wave 13 (`1,255 -> 1,327`, +72 theorems):** `BiMapInvUfcsFold`, `DirectArrayCollOps`, `FlatMapRobinHoodFast`, `PVecPopPushUnique`, `ThetaUnpackMultiLevel`, and `ZirTextCodecLinear`.

---

## 2. `22/22` Rust Bootstrap Crates Closed (`>= 95.00%`) & Selfhost Audit

The Rust genesis workspace (`crates/`) is partitioned into a **strictly acyclic 6-layer DAG** enforced mechanically by `cargo run -p xtask -- check-dag`:

| Layer | Crates | Role |
| --- | --- | --- |
| **Layer 0** | `zed-span`, `zed-intern`, `zed-hash`, `zed-num`, `zed-diag`, `zed-ds` | Zero-dependency foundation primitives |
| **Layer 1** | `zed-syntax`, `zed-kernel`, `zed-domains` | Grammar/AST, 7-generator definitional kernel, 12 polynomial abstract domains |
| **Layer 2** | `zed-types`, `zed-resolve`, `zed-check` | Set-theoretic types, scope resolution, static checker |
| **Layer 3** | `zed-zir`, `zed-stage`, `zed-opt`, `zed-verify` | ZIR, 5-tier PE staging, untrusted optimizer, **sealed independent verifier** |
| **Layer 4** | `zed-rt`, `zed-codegen`, `zed-driver`, `zedc` | Standalone Perceus runtime, codegen, compilation driver, CLI/LSP/MCP |
| **Layer 5** | `zed-benchkit`, `xtask` | Core-0 hardware-PMU scaling harness & workspace hygiene gates |

- **`22/22` Rust crates closed:** Every production file across all 22 crates meets **`>= 95.00%` unrounded Regions, Functions, and Lines coverage** under consolidated `--all-features` `cargo llvm-cov`, `#![forbid(unsafe_code)]` where safe, zero `unwrap()`/`expect()`/`panic!()` on untrusted input, `<= 500` LOC/file, and `<= 80` LOC per production function.
- **Pure-Zed `zed/selfhost/` Lockstep Audits:** Self-hosted pure-Zed packages (`zed/selfhost/{syntax,verify,check,cli,tooling}` and `zed/selfhost/zir` Part A — 310 files) are audited with $`O(n)`$ string joins (`[Utf8String]` + `.concat(sep)`), `RC = 1` in-place reuse, zero magic-number clusters, and lockstep Core-0 hardware-PMU suites.

---

## 3. Sealed Tiny-TCB Verifier (`zed-verify`) & 4-Way Differential Parity

- **Architectural Isolation:** `zed-verify` sits at Layer 3 with **zero dependency** on `zed-domains`, `zed-check`, `zed-opt`, `zed-stage`, or `zed-codegen`. It independently replays `LinearCert` (Farkas / Gomory–Chvátal), `BilinearCert`, `FPTaylor` error-bound proofs, 10-constructor `Proof` terms, `MemoryPlanCert`, `RcSpecCert`, `InterprocSroaCert`, `CarrierCodecCert`, `StreamFuseCert` (`#151`), and BLAKE3 ZIR hash chains in $`O(|\text{cert}|)`$ time, aborting compilation fail-closed (`VerifyError`) on any mismatch.
- **Permanent 4-Way Differential Oracle:** Every corpus and fuzz program is cross-checked for bit-exact equality across four execution paths:
  1. `zed-kernel` (unoptimized definitional interpreter)
  2. Pre-PE / Pre-opt JIT
  3. Post-PE / Post-opt JIT
  4. Standalone stripped AOT ELF (`< 1 MB`, `0` leaked compiler symbols, `0` host `DT_RPATH`/`DT_RUNPATH`, `0` RWX segments)
  - Extended to 5-way parity on WebAssembly (`wasmtime` + V8 `node`) and 6-tier parity across MLIR/LLVM + CUDA/Vulkan GPUs.

---

## 4. Runtime Uniqueness Oracle & Core-0 Hardware-PMU Scaling

- **Poisoned-Heap Oracle (`ZED_RT_ASSERT_UNIQUE=1`):** Every UMP-elided unique operation dynamically verifies `rc == 1 && !atomic` and asserts exact `live_objects() == 0` teardown with `unique_poison_trips() == 0`.
- **Core-0 Pinned Hardware-PMU Scaling (`ZED_BENCH_REQUIRE_PMU=1`):** Executed via `taskset -c 0 cargo test --profile bench-test ... -- --test-threads=1`, measuring hardware `RetiredInstructions` across `1x -> 8x` input scaling (`<= 9.0x` preferred, `< 10.5x` hard cap for $`O(n)`$; `<= 1.5x` for $`O(1)`$), `BytesExpectation::{MustAllocate, ExpectZero}`, and **fail-closed negative controls** (deliberately quadratic or allocating probes that must fail the gate).

---

## 5. Adversarial SMT & 4-Way Differential Fuzzing (Waves 1–7)

Beyond built-in `zedc test` (`--trials`, `--distrust`, `--mutate`, `--fault-all`, `--hostile`) and pure-Zed `libzed.fuzz_smt` / `libzed.smt` (see [Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing)), `ZedPL/zedc` runs dedicated adversarial 4-way SMT fuzzer waves:

| Wave | Scope | Programs / Checks |
| --- | --- | --- |
| **Wave 1 (`UMP-6A`)** | `ump_adversarial_fuzz.rs` + `ump_smt_fuzz_test.zed` | 2-adic `QF_BV`/`QF_LIA` key-collision witnesses, **512-module** 4-way differential parity (`live_objects() == 0`, `unique_poison_trips() == 0`), and **730-forgery** certificate mutation suite (`100%` rejected fail-closed) |
| **Wave 2 (`20c88a8`)** | Optimizer 4-way SMT fuzzer | **132-program** 4-way differential optimizer fuzzer + `BUG-W2-01` regression reproducer |
| **Wave 3 (`ab3936d`)** | UMP / SROA / BCE / ParFork / Tarjan SMT fuzzer | **160-program** 4-way differential fuzzer targeting UMP elision, nested-record SROA, bounds-check elision, `ParFork`, and Tarjan SCC |
| **Wave 4 (`4d72ed1`)** | Codec / Protobuf / Grammar / `SmallBytes` SMT fuzzer | **160-program** 4-way differential fuzzer targeting `struct ... grammar`, zero-alloc protobuf/wire codecs, and inline 112-bit `SmallBytes` slicing |
| **Wave 7 (`20adf6d`)** | SROA / `SmallStr` / `FastMod` / `ScopeStack` SMT fuzzer | **76-program** 4-way differential fuzzer + Core-0 PMU suite (`fuzz_wave7_sroa_smallstr_fastmod_*`) |

---

## Further Reading

- **[Unified Memory Plan](Unified-Memory-Plan)** — `UMP-0..UMP-8` memory planner, constant-stack codecs, and Lean 4 UMP proofs.
- **[Fuzzing & Concolic Testing](Fuzzing-and-Concolic-Testing)** — Practical guide to `zedc test`, `libzed.fuzz_smt`, and pure-Zed `libzed.smt`.
- **[Bootstrapping](Bootstrapping)** — Hermetic `stage1 -> stage2 == stage3` fixpoint, `rust-bootstrap-v0.1` ledger, and Wheeler DDC.
- **[Tooling & MCP](Tooling-and-MCP)** — CLI verification gates and the 19-tool LSP-backed MCP `2024-11-05` server.
