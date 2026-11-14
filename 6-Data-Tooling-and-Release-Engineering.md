# Data, Tooling and Release Engineering

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/reeper316099/SequenceScope/blob/main/CHANGELOG.md)
- [docs/RELEASING.md](https://github.com/reeper316099/SequenceScope/blob/main/docs/RELEASING.md)
- [src-tauri/PERMISSIONS.md](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/PERMISSIONS.md)
- [tools/README.md](https://github.com/reeper316099/SequenceScope/blob/main/tools/README.md)

</details>



## Purpose and Scope
This page provides a high-level overview of the dataset management, offline Python reference-generation tooling, CI/CD pipeline, and repository conventions used across the SequenceScope codebase. SequenceScope bundles verified biological datasets and scoring matrices, utilizes external Python scripts in development to build test reference fixtures, and automates multi-platform builds via Tauri and GitHub Actions.

For detailed information, refer to the child pages:
- [Example Datasets and Substitution Matrices](6.1-Example-Datasets-and-Substitution-Matrices)
- [Python Reference Generation Tools](6.2-Python-Reference-Generation-Tools)
- [Build, CI and Release Pipeline](6.3-Build-CI-and-Release-Pipeline)
- [Repository Conventions and Issue Templates](6.4-Repository-Conventions-and-Issue-Templates)

Sources: [tools/README.md:1-16](https://github.com/reeper316099/SequenceScope/blob/main/tools/README.md#L1-L16), [docs/RELEASING.md:1-31](https://github.com/reeper316099/SequenceScope/blob/main/docs/RELEASING.md#L1-L31)

---

## 6.1. Example Datasets and Substitution Matrices
SequenceScope bundles standardized example FASTA files, metadata with provenance records, and standard scoring matrices (such as BLOSUM series) directly into the application and test suites. These datasets provide predictable inputs for educational demonstrations and regression testing.

For full details on dataset provenance, BLOSUM checksums, and licensing notices, see [Example Datasets and Substitution Matrices](6.1-Example-Datasets-and-Substitution-Matrices).

```mermaid
graph TD
    sub5["Natural Language Space: Dataset Provenance"]
    sub6["Code Entity Space: Bundled Data Assets"]
    
    sub5 -->|FetchedFASTA| sub6
    sub6 -->|ExamplesDirectory| D1["examples/"]
    sub6 -->|SubstitutionMatrices| D2["data/matrices/"]
    sub6 -->|LicenseNotice| D3["NOTICE"]

    style sub5 fill:none,stroke:none
    style sub6 fill:none,stroke:none
```
Sources: [tools/README.md:5-7](https://github.com/reeper316099/SequenceScope/blob/main/tools/README.md#L5-L7), [CHANGELOG.md:33-41](https://github.com/reeper316099/SequenceScope/blob/main/CHANGELOG.md#L33-L41)

---

## 6.2. Python Reference Generation Tools
To ensure the Rust core matches established mathematical standards, the repository includes a set of Python helper scripts under `tools/`. These scripts interact with Biopython and SciPy to generate test fixtures (such as pairwise alignment scores, distance references, and tree comparisons) but are strictly offline development tools and are **not** bundled into the final desktop application.

For details on setting up the local `.pylibs` environment, running alignment generation scripts like [tools/align_examples.py](https://github.com/reeper316099/SequenceScope/blob/main/tools/align_examples.py), and performing benchmark measurements via [tools/bench/measure.py](https://github.com/reeper316099/SequenceScope/blob/main/tools/bench/measure.py), see [Python Reference Generation Tools](6.2-Python-Reference-Generation-Tools).

```mermaid
graph TD
    sub1["Natural Language Space: Reference Generation Workflow"]
    sub2["Code Entity Space: Python Tools and Fixtures"]
    
    sub1 -->|FetchSequences| P1["tools/fetch_examples.py"]
    sub1 -->|AlignMAFFT| P2["tools/align_examples.py"]
    sub1 -->|GenerateReferences| P3["tools/gen_alignment_refs.py"]
    P3 -->|OutputFixtures| F1["tests/fixtures/reference/"]

    style sub1 fill:none,stroke:none
    style sub2 fill:none,stroke:none
```
Sources: [tools/README.md:1-24](https://github.com/reeper316099/SequenceScope/blob/main/tools/README.md#L1-L24)

---

## 6.3. Build, CI and Release Pipeline
Releases and automated builds are managed through Vite, Tauri, and GitHub Actions workflows. Version numbers must be strictly synchronized across project configuration files before pushing a signed release tag. 

For specifics regarding Tauri configuration, CI workflow definitions, multi-platform artifact targets (Windows, macOS universal, and Linux AppImage/deb), checksum verification, and unsigned installer warnings, see [Build, CI and Release Pipeline](6.3-Build-CI-and-Release-Pipeline).

```mermaid
graph TD
    sub3["Natural Language Space: Release Trigger and Artifacts"]
    sub4["Code Entity Space: Config and Actions"]
    
    sub3 -->|TagPush| R1["docs/RELEASING.md"]
    R1 -->|VersionSync| C1["package.json"]
    R1 -->|TauriConfig| C2["src-tauri/tauri.conf.json"]
    R1 -->|CargoConfig| C3["src-tauri/Cargo.toml"]
    C2 -->|WorkflowAction| W1[".github/workflows/release.yml"]

    style sub3 fill:none,stroke:none
    style sub4 fill:none,stroke:none
```
Sources: [docs/RELEASING.md:1-31](https://github.com/reeper316099/SequenceScope/blob/main/docs/RELEASING.md#L1-L31), [CHANGELOG.md:3-22](https://github.com/reeper316099/SequenceScope/blob/main/CHANGELOG.md#L3-L22)

---

## 6.4. Repository Conventions and Issue Templates
The codebase maintains uniform formatting, linting rules, and contribution templates to preserve code quality across the Rust backend and TypeScript frontend components.

For details on [.gitignore](https://github.com/reeper316099/SequenceScope/blob/main/.gitignore), `gitattributes`, `rustfmt`, Prettier, ESLint configurations, and issue/PR templates, see [Repository Conventions and Issue Templates](6.4-Repository-Conventions-and-Issue-Templates).

Sources: [CHANGELOG.md:1-45](https://github.com/reeper316099/SequenceScope/blob/main/CHANGELOG.md#L1-L45)

---
