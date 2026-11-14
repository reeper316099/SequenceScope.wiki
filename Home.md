# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/release.yml](https://github.com/reeper316099/SequenceScope/blob/main/.github/workflows/release.yml)
- [ALGORITHMS.md](https://github.com/reeper316099/SequenceScope/blob/main/ALGORITHMS.md)
- [DATA-SOURCES.md](https://github.com/reeper316099/SequenceScope/blob/main/DATA-SOURCES.md)
- [INTERVIEW.md](https://github.com/reeper316099/SequenceScope/blob/main/INTERVIEW.md)
- [README.md](https://github.com/reeper316099/SequenceScope/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md)

</details>



SequenceScope is an offline desktop teaching lab designed for exploring biological sequence alignment, distance calculations, and phylogenetic tree reconstruction [README.md:1-3](https://github.com/reeper316099/SequenceScope/blob/main/README.md#L1-L3). Built as a desktop application using Tauri 2, it encapsulates a high-performance bioinformatics engine written in Rust behind a TypeScript user interface [docs/ARCHITECTURE.md:1-6](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L1-L6). The application operates entirely offline and makes no network requests [README.md:3](https://github.com/reeper316099/SequenceScope/blob/main/README.md#L3), [docs/ARCHITECTURE.md:5](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L5).

### Diagram: System Architecture Overview

```mermaid
graph TD
  UI["TypeScript Renderer UI (src/)"] -->|IPC Invoke & Channel| Shell["Tauri Native Shell (src-tauri/)"]
  Shell -->|Direct Function Calls| Core["Bioinformatics Engine Core (crates/sequencescope-core/)"]
```
Sources: [docs/ARCHITECTURE.md:13-38](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L13-L38), [docs/ARCHITECTURE.md:40-47](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L40-L47)

---

## 1.1. Architecture at a Glance

The codebase follows a strict three-tier layout [docs/ARCHITECTURE.md:40-47](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L40-L47):
1. **Core Crate ([crates/sequencescope-core](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core))**: A pure Rust library containing all bioinformatics algorithms (pairwise alignment, scoring matrices, shuffle significance, tree builders, progressive multiple sequence alignment) with no dependencies on Tauri [docs/ARCHITECTURE.md:33-37](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L33-L37), [docs/ARCHITECTURE.md:48-64](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L48-L64).
2. **Tauri Shell (`src-tauri`)**: A thin native shell layer handling command registration, input validation, worker thread dispatch, job cancellation, and native window menus [docs/ARCHITECTURE.md:26-31](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L26-L31), [docs/ARCHITECTURE.md:66-79](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L66-L79).
3. **Renderer UI (`src`)**: A TypeScript user interface rendering visualizations to HTML5 canvases and managing application state without UI frameworks [docs/ARCHITECTURE.md:14-24](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L14-L24), [docs/ARCHITECTURE.md:81-99](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L81-L99).

Data flow between the TypeScript frontend and the Rust core is handled via Tauri IPC invocations and asynchronous streaming channels [docs/ARCHITECTURE.md:20-24](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L20-L24).

For details, see [Architecture at a Glance](1.1-Architecture-at-a-Glance).

### Diagram: IPC and Command Execution Flow

```mermaid
sequenceDiagram
  participant UI as "TypeScript UI (src/backend/api.ts)"
  participant Shell as "Tauri Command Layer (src-tauri/src/commands.rs)"
  participant Core as "Rust Core Engine (crates/sequencescope-core/)"
  UI->>Shell: "Invoke command (e.g., align)"
  Shell->>Shell: "Validate input (src-tauri/src/validate.rs)"
  Shell->>Core: "Execute algorithm computation"
  Core-->>Shell: "Return raw bytes / DTOs (src-tauri/src/dto.rs)"
  Shell-->>UI: "Stream results back via Channel<T>"
```
Sources: [docs/ARCHITECTURE.md:66-70](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L66-L70), [docs/ARCHITECTURE.md:93-97](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L93-L97)

Sources: [docs/ARCHITECTURE.md:1-110](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L1-L110)

---

## 1.2. Getting Started and Developer Workflow

Developer workflows require Node.js (v22+) and a stable Rust toolchain [.github/workflows/release.yml:26-28](https://github.com/reeper316099/SequenceScope/blob/main/.github/workflows/release.yml#L26-L28). Standard operations are driven by npm scripts encompassing typechecking, linting, testing, and bundling [README.md:52-56](https://github.com/reeper316099/SequenceScope/blob/main/README.md#L52-L56), [.github/workflows/release.yml:45-53](https://github.com/reeper316099/SequenceScope/blob/main/.github/workflows/release.yml#L45-L53). Contributions adhere to strict formatting standards (`cargo fmt`, `clippy -D warnings`, Prettier, ESLint) verified continuously by GitHub Actions workflow pipelines [README.md:55](https://github.com/reeper316099/SequenceScope/blob/main/README.md#L55), [.github/workflows/release.yml:1-76](https://github.com/reeper316099/SequenceScope/blob/main/.github/workflows/release.yml#L1-L76).

For details, see [Getting Started and Developer Workflow](1.2-Getting-Started-and-Developer-Workflow).

Sources: [README.md:52-56](https://github.com/reeper316099/SequenceScope/blob/main/README.md#L52-L56), [.github/workflows/release.yml:1-77](https://github.com/reeper316099/SequenceScope/blob/main/.github/workflows/release.yml#L1-L77)

---

## 1.3. Rust Migration History

All computational algorithms were initially implemented in TypeScript before being ported to Rust to guarantee strict typing, performance, and security [README.md:52-54](https://github.com/reeper316099/SequenceScope/blob/main/README.md#L52-L54), [docs/ARCHITECTURE.md:91-92](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L91-L92). Parity with the original TypeScript implementation was established and verified using 12 frozen reference output files located in [tests/fixtures/parity](https://github.com/reeper316099/SequenceScope/blob/main/tests/fixtures/parity), validating scores, DP matrices, trees, and floating-point outputs bit-for-bit [README.md:52-54](https://github.com/reeper316099/SequenceScope/blob/main/README.md#L52-L54). Historical migration logs and checkpoint records are maintained under [docs/rust-migration](https://github.com/reeper316099/SequenceScope/blob/main/docs/rust-migration) [README.md:52-54](https://github.com/reeper316099/SequenceScope/blob/main/README.md#L52-L54), [docs/ARCHITECTURE.md:8-9](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L8-L9).

For details, see [Rust Migration History](1.3-Rust-Migration-History).

Sources: [README.md:52-54](https://github.com/reeper316099/SequenceScope/blob/main/README.md#L52-L54), [docs/ARCHITECTURE.md:8-9](https://github.com/reeper316099/SequenceScope/blob/main/docs/ARCHITECTURE.md#L8-L9)

---
