# Rust Core (sequencescope-core)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ALGORITHMS.md](https://github.com/reeper316099/SequenceScope/blob/main/ALGORITHMS.md)
- [Cargo.toml](https://github.com/reeper316099/SequenceScope/blob/main/Cargo.toml)
- [DATA-SOURCES.md](https://github.com/reeper316099/SequenceScope/blob/main/DATA-SOURCES.md)
- [INTERVIEW.md](https://github.com/reeper316099/SequenceScope/blob/main/INTERVIEW.md)
- [crates/sequencescope-core/src/alphabet.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/alphabet.rs)
- [crates/sequencescope-core/src/error.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/error.rs)
- [crates/sequencescope-core/src/fasta.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/fasta.rs)
- [crates/sequencescope-core/src/lib.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/lib.rs)
- [crates/sequencescope-core/src/matrices.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/matrices.rs)
- [crates/sequencescope-core/src/scoring.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/scoring.rs)
- [crates/sequencescope-core/src/types.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/types.rs)
- [src-tauri/src/compute.rs](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/compute.rs)
- [src-tauri/src/dto.rs](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/dto.rs)

</details>



The `sequencescope-core` crate is the standalone bioinformatics engine for SequenceScope, implemented entirely in Rust with zero UI dependencies [crates/sequencescope-core/src/lib.rs:1-10](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/lib.rs#L1-L10). Serving as the algorithmic backbone of the application, it provides deterministic, high-performance routines for sequence validation, pairwise and multiple sequence alignment, evolutionary distance estimation, phylogenetic tree reconstruction, bootstrap resampling, and randomized significance testing. 

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["SequenceParsing"]
        B["PairwiseAlignment"]
        C["PhylogeneticTreeBuilding"]
        D["MultipleSequenceAlignment"]
    end
    subgraph "CodeEntitySpace"
        E["sequencescope_core::fasta::parse_fasta"]
        F["sequencescope_core::pairwise::fill_matrix_cancellable"]
        G["sequencescope_core::upgma::upgma / nj::neighbor_join"]
        H["sequencescope_core::msa::progressive_align"]
    end
    A --> E
    B --> F
    C --> G
    D --> H
```
Sources: [crates/sequencescope-core/src/lib.rs:11-31](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/lib.rs#L11-L31), [crates/sequencescope-core/src/fasta.rs:153-155](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/fasta.rs#L153-L155), [crates/sequencescope-core/src/pairwise.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/pairwise.rs), [crates/sequencescope-core/src/upgma.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/upgma.rs), [crates/sequencescope-core/src/nj.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/nj.rs), [crates/sequencescope-core/src/msa.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/msa.rs)

For details on the workspace layout, see [Cargo.toml:1-5](https://github.com/reeper316099/SequenceScope/blob/main/Cargo.toml#L1-L5). The following sub-topics summarize the core modules and algorithms.

## 2.1. Sequence Foundations: Alphabets, FASTA, Scoring Matrices

The sequence foundations module governs alphabet detection, residue validation, robust FASTA parsing, and substitution matrix compilation. It handles DNA, RNA, and protein alphabets alongside IUPAC ambiguity codes, ensuring input cleanliness without silently dropping invalid records [crates/sequencescope-core/src/alphabet.rs:1-32](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/alphabet.rs#L1-L32). The FASTA parser generates structured issues (`FastaIssue`) for malformed headers, duplicate identifiers, or unexpected characters [crates/sequencescope-core/src/fasta.rs:36-84](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/fasta.rs#L36-L84). Substitution matrices such as BLOSUM45, BLOSUM62, and BLOSUM80 are embedded at compile time from NCBI specification files and verified against SHA-256 checksums [crates/sequencescope-core/src/matrices.rs:1-31](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/matrices.rs#L1-L31).

For details, see [Sequence Foundations: Alphabets, FASTA, Scoring Matrices](2.1-Sequence-Foundations-Alphabets-FASTA-Scoring-Matrices).

```mermaid
graph TD
    TextInput["RawFASTAString"] --> ParseFasta["fasta::parse_fasta"]
    ParseFasta --> DetectAlpha["alphabet::detect_alphabet"]
    DetectAlpha --> ValidateRes["alphabet::find_invalid"]
    ValidateRes --> ScoreMatrix["matrices::get_matrix"]
```
Sources: [crates/sequencescope-core/src/fasta.rs:153-155](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/fasta.rs#L153-L155), [crates/sequencescope-core/src/alphabet.rs:92-106](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/alphabet.rs#L92-L106), [crates/sequencescope-core/src/matrices.rs:110-126](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/matrices.rs#L110-L126)

## 2.2. Pairwise Alignment

Pairwise alignment implements global (Needleman–Wunsch) and local (Smith–Waterman) dynamic programming algorithms supporting both linear gap models and affine gap penalties (Gotoh's algorithm with states `M`, `X`, and `Y`) [ALGORITHMS.md:26-46](https://github.com/reeper316099/SequenceScope/blob/main/ALGORITHMS.md#L26-L46). Computations execute safely with memory-bounded DP tables, strict enumeration caps (`MAX_ENUMERATED_ALIGNMENTS`) for co-optimal traceback paths, and independent re-scoring verification helpers [src-tauri/src/compute.rs:29-57](https://github.com/reeper316099/SequenceScope/blob/main/src-tauri/src/compute.rs#L29-L57).

For details, see [Pairwise Alignment](2.2-Pairwise-Alignment).

Sources: [ALGORITHMS.md:26-51](https://github.com/reeper316099/SequenceScope/blob/main/ALGORITHMS.md#L26-L51), [crates/sequencescope-core/src/pairwise.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/pairwise.rs)

## 2.3. Distances and Phylogenetic Trees

Distance calculations support uncorrected fractional p-distances, Jukes–Cantor DNA models, and Poisson protein correction models, incorporating explicit gap policies (pairwise deletion versus gaps-as-differences) and saturation bounds [ALGORITHMS.md:66-70](https://github.com/reeper316099/SequenceScope/blob/main/ALGORITHMS.md#L66-L70). Phylogenetic tree construction implements UPGMA (average linkage) and Neighbor-Joining (NJ) algorithms, accompanied by Newick format serialization/parsing, tree traversal utilities, and Robinson–Foulds tree comparison metrics [crates/sequencescope-core/src/lib.rs:15-28](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/lib.rs#L15-L28).

For details, see [Distances and Phylogenetic Trees](2.3-Distances-and-Phylogenetic-Trees).

Sources: [ALGORITHMS.md:66-80](https://github.com/reeper316099/SequenceScope/blob/main/ALGORITHMS.md#L66-L80), [crates/sequencescope-core/src/distance.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/distance.rs), [crates/sequencescope-core/src/upgma.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/upgma.rs), [crates/sequencescope-core/src/nj.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/nj.rs)

## 2.4. Multiple Sequence Alignment and Conservation

Multiple sequence alignment (MSA) uses progressive alignment strategies guided by hierarchical tree topologies derived from pairwise distance matrices [crates/sequencescope-core/src/msa.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/msa.rs). It executes profile-profile dynamic programming to merge sequence profiles iteratively and computes site-by-site conservation metrics across alignment columns [crates/sequencescope-core/src/lib.rs:14-20](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/lib.rs#L14-L20).

For details, see [Multiple Sequence Alignment and Conservation](2.4-Multiple-Sequence-Alignment-and-Conservation).

Sources: [crates/sequencescope-core/src/msa.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/msa.rs), [crates/sequencescope-core/src/conservation.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/conservation.rs)

## 2.5. Randomness, Bootstrap and Numeric Parity

To evaluate statistical significance and tree robustness, this module incorporates seeded pseudorandom number generators (`rng.rs` using sfc32), permutation shuffle significance tests, column-resampling bootstrap tree algorithms, and JavaScript-compatible numeric semantics (`jsnum.rs`) [crates/sequencescope-core/src/lib.rs:13-31](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/lib.rs#L13-L31). Cross-verification utilities (`verify.rs`) ensure bit-for-bit parity against historical TypeScript implementation outputs [crates/sequencescope-core/src/lib.rs:31](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/lib.rs#L31).

For details, see [Randomness, Bootstrap and Numeric Parity](2.5-Randomness-Bootstrap-and-Numeric-Parity).

Sources: [crates/sequencescope-core/src/rng.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/rng.rs), [crates/sequencescope-core/src/bootstrap.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/bootstrap.rs), [crates/sequencescope-core/src/verify.rs](https://github.com/reeper316099/SequenceScope/blob/main/crates/sequencescope-core/src/verify.rs)

---
