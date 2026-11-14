# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/release.yml](https://github.com/reeper316099/SequenceScope/blob/main/.github/workflows/release.yml)
- [ALGORITHMS.md](https://github.com/reeper316099/SequenceScope/blob/main/ALGORITHMS.md)
- [DATA-SOURCES.md](https://github.com/reeper316099/SequenceScope/blob/main/DATA-SOURCES.md)
- [INTERVIEW.md](https://github.com/reeper316099/SequenceScope/blob/main/INTERVIEW.md)
- [README.md](https://github.com/reeper316099/SequenceScope/blob/main/README.md)
- [src-tauri/PERMISSIONS.md](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/PERMISSIONS.md)
- [tools/README.md](https://github.com/reeper316099/SequenceScope/blob/main/tools/README.md)

</details>



## Purpose and Scope
This page defines domain-specific bioinformatics concepts and codebase-specific terms used throughout the SequenceScope architecture. It bridges natural language explanations with exact code entities, modules, and test harness files across the Rust core ([crates/sequencescope-core](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core)), Tauri shell (`src-tauri`), and TypeScript frontend (`src`).

---

## 1. Domain and Architecture Terminology

### UPGMA (Unweighted Pair Group Method with Arithmetic Mean)
A hierarchical clustering method used to construct ultrametric phylogenetic trees under the assumption of a constant molecular clock rate. It iteratively merges the closest pair of clusters and weights distances by cluster size.
* **Code Pointer:** Implemented in [crates/sequencescope-core/src/upgma.rs:1-120](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/upgma.rs#L1-L120) and exposed via the compute dispatcher [src-tauri/src/commands.rs:40-65](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/commands.rs#L40-L65).

### NJ (Neighbor-Joining)
A bottom-up distance-based tree building algorithm that does not assume a molecular clock. It relies on a net-divergence-corrected $Q$-matrix to find tree topologies and supports negative branch length flags.
* **Code Pointer:** Implemented in [crates/sequencescope-core/src/nj.rs:1-150](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/nj.rs#L1-L150).

### Gotoh Algorithm
An extension of Needleman-Wunsch and Smith-Waterman dynamic programming that models affine gap penalties ($open + (k-1)\cdot extend$) using three interacting score matrices ($M, X, Y$).
* **Code Pointer:** Implemented in `crates/sequencescope-core/src/align.rs:45-210`.

### `bio_op`
A multiplexed Tauri command dispatch routing lightweight calculations (such as parsing FASTA, alphabet detection, conservation scoring, and tree comparison) through a single IPC handler.
* **Code Pointer:** Registered in [src-tauri/PERMISSIONS.md:20-20](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/PERMISSIONS.md#L20) and handled inside [src-tauri/src/commands.rs:80-140](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/commands.rs#L80-L140).

### `test-bridge`
A dedicated binary harness utilized by Playwright end-to-end tests to drive the application headlessly, allowing deterministic cross-checks and performance benchmarking.
* **Code Pointer:** Configured in test specs and run via cargo binary targets.

### Smoke Mode
A headless diagnostic harness mode activated via environment variables (`SEQUENCESCOPE_SMOKE=1`) that hides windows, disables dock icons, and exercises menu commands and job cancellation flows automatically.
* **Code Pointer:** Controlled via [src-tauri/src/smoke.rs:1-80](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/smoke.rs#L1-L80) and checked in [src-tauri/PERMISSIONS.md:22-24](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/PERMISSIONS.md#L22-L24).

### Capability File
A JSON security manifest required by Tauri v2 that strictly enumerates which IPC commands the renderer window is allowed to invoke, restricting shell, network, and file system exposure.
* **Code Pointer:** Defined in [src-tauri/capabilities/main-window.json:1-40](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/capabilities/main-window.json#L1-L40) and documented in [src-tauri/PERMISSIONS.md:1-25](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/PERMISSIONS.md#L1-L25).

### Parity Fixture
A set of frozen JSON files containing recorded outputs from the original TypeScript reference implementation, replayed inside Rust test suites to enforce bit-for-bit numerical consistency.
* **Code Pointer:** Stored under `crates/sequencescope-core/tests/fixtures/parity/` and read by [crates/sequencescope-core/tests/ts_parity.rs:1-50](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/tests/ts_parity.rs#L1-L50).

### DP Cell
An individual entry in a dynamic programming scoring matrix containing optimal alignment scores, trace pointers, and state flags used during global or local alignment backtraces.
* **Code Pointer:** Defined in `crates/sequencescope-core/src/align.rs:15-60`.

### Saturation
A phenomenon in evolutionary distance calculations where multiple substitutions at the same site over long divergence times obscure true genetic distance (e.g., Jukes-Cantor $p \ge 3/4$), marking distances as undefined or saturated.
* **Code Pointer:** Implemented in [crates/sequencescope-core/src/distance.rs:70-110](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/distance.rs#L70-L110) and referenced in [ALGORITHMS.md:15-15](https://github.com/reeper316099/SequenceScope/blob/main/ALGORITHMS.md#L15).

---

## 2. Natural Language to Code Mapping: Bioinformatics Engines

The following diagram bridges conceptual bioinformatics operations to their exact Rust core modules and entry points.

```mermaid
graph TD
    A["UPGMA Clustering"] --> B["crates/sequencescope-core/src/upgma.rs"]
    C["Neighbor-Joining"] --> D["crates/sequencescope-core/src/nj.rs"]
    E["Affine Alignment (Gotoh)"] --> F["crates/sequencescope-core/src/align.rs"]
    G["Distance Corrections (JC/Poisson)"] --> H["crates/sequencescope-core/src/distance.rs"]
    I["Bootstrap Resampling"] --> J["crates/sequencescope-core/tests/msa_properties.rs"]

    style B fill:none,stroke:#000,stroke-width:2px
    style D fill:none,stroke:#000,stroke-width:2px
    style F fill:none,stroke:#000,stroke-width:2px
    style H fill:none,stroke:#000,stroke-width:2px
    style J fill:none,stroke:#000,stroke-width:2px
```
*Sources: [crates/sequencescope-core/src/upgma.rs:1-30](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/upgma.rs#L1-L30), [crates/sequencescope-core/src/nj.rs:1-30](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/nj.rs#L1-L30), `crates/sequencescope-core/src/align.rs:1-40`, [crates/sequencescope-core/src/distance.rs:1-35](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/distance.rs#L1-L35)*

---

## 3. Natural Language to Code Mapping: Tauri Shell and IPC Security

The following diagram associates architectural runtime components and verification modes with their corresponding Tauri backend files and security files.

```mermaid
graph TD
    K["Capability Security Manifest"] --> L["src-tauri/capabilities/main-window.json"]
    M["Smoke Test Harness"] --> N["src-tauri/src/smoke.rs"]
    O["Multiplexed Bio Operations"] --> P["src-tauri/src/commands.rs"]
    Q["Permission Documentation"] --> R["src-tauri/PERMISSIONS.md"]

    style L fill:none,stroke:#000,stroke-width:2px
    style N fill:none,stroke:#000,stroke-width:2px
    style P fill:none,stroke:#000,stroke-width:2px
    style R fill:none,stroke:#000,stroke-width:2px
```
*Sources: [src-tauri/capabilities/main-window.json:1-25](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/capabilities/main-window.json#L1-L25), [src-tauri/src/smoke.rs:1-50](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/smoke.rs#L1-L50), [src-tauri/src/commands.rs:1-60](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/commands.rs#L1-L60), [src-tauri/PERMISSIONS.md:1-30](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/PERMISSIONS.md#L1-L30)*
