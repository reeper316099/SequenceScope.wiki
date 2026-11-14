# Testing and Validation

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/pull_request_template.md](https://github.com/reeper316099/SequenceScope/blob/main/.github/pull_request_template.md)
- [CONTRIBUTING.md](https://github.com/reeper316099/SequenceScope/blob/main/CONTRIBUTING.md)
- [docs/validation/crosscheck-biopython.json](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/crosscheck-biopython.json)
- [docs/validation/crosscheck-scipy.json](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/crosscheck-scipy.json)
- [docs/validation/perf.json](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/perf.json)
- [tsconfig.renderer.json](https://github.com/reeper316099/SequenceScope/blob/main/tsconfig.renderer.json)
- [vitest.config.ts](https://github.com/reeper316099/SequenceScope/blob/main/vitest.config.ts)

</details>



The testing and validation subsystem of SequenceScope implements a rigorous multi-tier verification strategy to guarantee algorithmic correctness, numerical parity, performance boundaries, and UI stability. Because SequenceScope serves as an offline desktop teaching lab where bioinformatics calculations must be both transparent and mathematically sound, correctness takes precedence over feature expansion [CONTRIBUTING.md:3-6](https://github.com/reeper316099/SequenceScope/blob/main/CONTRIBUTING.md#L3-L6). 

The verification framework spans low-level Rust unit and property tests, cross-language parity fixtures, Vitest-based TypeScript unit suites running against the real Rust core, Playwright end-to-end browser tests via a native test bridge, and automated cross-checks against reference implementations like Biopython and SciPy.

```
+-----------------------------------------------------------------+
                    "MultiTierTestingStrategy"                    
+-----------------------------------------------------------------+
|                                                                 |
|  [RustCoreTests]                                                |
|   ├── crates/sequencescope-core/tests/ts_parity                 |
|   ├── crates/sequencescope-core/tests/msa_properties            |
|   └── crates/sequencescope-core/tests/reference_trees           |
|                                                                 |
|  [TypeScriptUnitTests]                                          |
|   └── vitest.config.ts (tests/unit/**/*.test.ts)                |
|                                                                 |
|  [BridgeE2ETests]                                               |
|   └── tests/bridge (Playwright & test-bridge binary)            |
|                                                                 |
|  [ReferenceCrossChecks]                                         |
|   ├── docs/validation/crosscheck-biopython.json                 |
|   ├── docs/validation/crosscheck-scipy.json                     |
|   └── docs/validation/perf.json                                 |
|                                                                 |
+-----------------------------------------------------------------+
```
Sources: [CONTRIBUTING.md:3-32](https://github.com/reeper316099/SequenceScope/blob/main/CONTRIBUTING.md#L3-L32), [vitest.config.ts:1-12](https://github.com/reeper316099/SequenceScope/blob/main/vitest.config.ts#L1-L12), [docs/validation/crosscheck-biopython.json:1-87](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/crosscheck-biopython.json#L1-L87), [docs/validation/crosscheck-scipy.json:1-22](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/crosscheck-scipy.json#L1-L22), [docs/validation/perf.json:1-42](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/perf.json#L1-L42)

---

## 5.1. Rust Tests and Parity Fixtures

The core algorithmic engine under [crates/sequencescope-core](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core) is tested extensively using native Rust unit tests, property-based tests via `proptest`, and integration parity suites [CONTRIBUTING.md:32](https://github.com/reeper316099/SequenceScope/blob/main/CONTRIBUTING.md#L32). The test suite verifies sequence alphabets, scoring matrices, pairwise and multiple sequence alignments, phylogenetic tree builders, and numerical stability.

For details, see [Rust Tests and Parity Fixtures](5.1-Rust-Tests-and-Parity-Fixtures).

```
+-----------------------------------------------------------------+
                    "RustCoreTestArchitecture"                    
+-----------------------------------------------------------------+
|                                                                 |
|  [CoreCrateTests]                                               |
|   ├── crates/sequencescope-core/tests/ts_parity                 |
|   ├── crates/sequencescope-core/tests/msa_properties            |
|   ├── crates/sequencescope-core/tests/reference_trees           |
|   └── crates/sequencescope-core/tests/ported_ts_tests           |
|                                                                 |
|  [ParityFixtures]                                               |
|   └── tests/fixtures/parity/                                    |
|                                                                 |
+-----------------------------------------------------------------+
```
Sources: [CONTRIBUTING.md:32](https://github.com/reeper316099/SequenceScope/blob/main/CONTRIBUTING.md#L32)

---

## 5.2. TypeScript Unit Tests

Frontend logic, utility functions, state management helpers, and rendering models are validated using Vitest [vitest.config.ts:1-12](https://github.com/reeper316099/SequenceScope/blob/main/vitest.config.ts#L1-L12). The test runner executes unit suites defined under [tests/unit](https://github.com/reeper316099/SequenceScope/blob/main/tests/unit), incorporating global setup helpers and bridge integration utilities ([tests/helpers/bridgeGlobal.ts](https://github.com/reeper316099/SequenceScope/blob/main/tests/helpers/bridgeGlobal.ts) and [tests/helpers/bridgeSetup.ts](https://github.com/reeper316099/SequenceScope/blob/main/tests/helpers/bridgeSetup.ts)) that allow TypeScript modules to interact directly with the compiled Rust computational core [vitest.config.ts:3-11](https://github.com/reeper316099/SequenceScope/blob/main/vitest.config.ts#L3-L11).

For details, see [TypeScript Unit Tests](5.2-TypeScript-Unit-Tests).

```
+-----------------------------------------------------------------+
                    "VitestExecutionPipeline"                     
+-----------------------------------------------------------------+
|                                                                 |
|  [TestRunner]                                                   |
|   └── vitest.config.ts                                          |
|        ├── globalSetup: tests/helpers/bridgeGlobal.ts           |
|        └── setupFiles: tests/helpers/bridgeSetup.ts             |
|                                                                 |
|  [TestSuites]                                                   |
|   └── tests/unit/**/*.test.ts                                   |
|                                                                 |
+-----------------------------------------------------------------+
```
Sources: [vitest.config.ts:1-12](https://github.com/reeper316099/SequenceScope/blob/main/vitest.config.ts#L1-L12)

---

## 5.3. Playwright Bridge E2E Tests

End-to-end testing of the Tauri application shell and renderer UI is orchestrated via Playwright using a dedicated bridge configuration (`playwright.bridge.config`) and a custom compiled `test-bridge` binary. These browser specifications validate end-to-end user workflows including alignment execution, tree rendering, progressive MSA, performance thresholds, crosschecks, bundle integrity, and visual regression screenshots.

For details, see [Playwright Bridge E2E Tests](5.3-Playwright-Bridge-E2E-Tests).

```
+-----------------------------------------------------------------+
                    "PlaywrightBridgeWorkflow"                    
+-----------------------------------------------------------------+
|                                                                 |
|  [E2EHarness]                                                   |
|   ├── test-bridge (Binary)                                      |
|   └── playwright.bridge.config                                  |
|                                                                 |
|  [BridgeSpecs]                                                  |
|   └── tests/bridge/ (align, trees, msa, perf, crosscheck)       |
|                                                                 |
+-----------------------------------------------------------------+
```
Sources: [CONTRIBUTING.md:30](https://github.com/reeper316099/SequenceScope/blob/main/CONTRIBUTING.md#L30)

---

## 5.4. Reference Cross-Checks and Benchmarks

To ensure absolute scientific alignment with established bioinformatics libraries, SequenceScope maintains structured JSON cross-check artifacts against Biopython and SciPy [docs/validation/crosscheck-biopython.json:1-87](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/crosscheck-biopython.json#L1-L87), [docs/validation/crosscheck-scipy.json:1-22](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/crosscheck-scipy.json#L1-L22). Performance benchmarks (`perf.json`) track execution times, memory consumption (`peakMemoryMB`), and long task durations across heavy computational workloads such as large-scale pairwise alignments, shuffle significance testing, bootstrap resampling, and progressive multiple sequence alignments [docs/validation/perf.json:1-42](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/perf.json#L1-L42).

For details, see [Reference Cross-Checks and Benchmarks](5.4-Reference-Cross-Checks-and-Benchmarks).

```
+-----------------------------------------------------------------+
                    "ReferenceValidationArtifacts"                
+-----------------------------------------------------------------+
|                                                                 |
|  [CrossCheckArtifacts]                                          |
|   ├── docs/validation/crosscheck-biopython.json (Biopython 1.86)|
|   ├── docs/validation/crosscheck-scipy.json (SciPy 1.11.1)      |
|   └── docs/validation/perf.json (Performance Benchmarks)        |
|                                                                 |
+-----------------------------------------------------------------+
```
Sources: [docs/validation/crosscheck-biopython.json:1-87](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/crosscheck-biopython.json#L1-L87), [docs/validation/crosscheck-scipy.json:1-22](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/crosscheck-scipy.json#L1-L22), [docs/validation/perf.json:1-42](https://github.com/reeper316099/SequenceScope/blob/main/docs/validation/perf.json#L1-L42)

---
