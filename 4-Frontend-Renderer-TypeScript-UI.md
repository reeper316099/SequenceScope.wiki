# Frontend Renderer (TypeScript UI)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/main.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/main.ts)
- [src/shared/types.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/shared/types.ts)
- [src/styles/base.css](https://github.com/reeper316099/SequenceScope/blob/main/src/styles/base.css)
- [src/styles/tokens.css](https://github.com/reeper316099/SequenceScope/blob/main/src/styles/tokens.css)
- [src/ui/aboutView.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/aboutView.ts)
- [src/ui/detailsPanel.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/detailsPanel.ts)
- [src/ui/learnMsa.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/learnMsa.ts)
- [src/ui/learnView.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/learnView.ts)
- [src/ui/scoringPanel.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/scoringPanel.ts)
- [tests/unit/ui-pure.test.ts](https://github.com/reeper316099/SequenceScope/blob/main/tests/unit/ui-pure.test.ts)
- [tests/unit/ui-trees-pure.test.ts](https://github.com/reeper316099/SequenceScope/blob/main/tests/unit/ui-trees-pure.test.ts)
- [tsconfig.test.json](https://github.com/reeper316099/SequenceScope/blob/main/tsconfig.test.json)

</details>



The `src/` directory contains the frontend renderer for SequenceScope, built as a single-page TypeScript application. It provides an interactive educational lab interface comprising a desktop-like shell, view router, visualization canvases, and domain controls. The UI communicates with the Rust backend through Tauri's IPC bridge, ensuring all heavy bioinformatics calculations execute safely off the main thread.

For details on IPC communication and shared domain types, see [Backend Client Layer and Shared Types](4.1-Backend-Client-Layer-and-Shared-Types). For pairwise alignment and dynamic programming matrix visualizations, see [Align View and Matrix Visualization](4.2-Align-View-and-Matrix-Visualization). For phylogenetic distance matrices, tree explorers, and multiple sequence alignments, see [Distances, Trees and MSA Views](4.3-Distances-Trees-and-MSA-Views). For interactive tutorials, bundled examples, and application state management, see [Learn Mode, Examples, About and State](4.4-Learn-Mode-Examples-About-and-State). For project file serialization and styling tokens, see [Project I/O, Export and Styling](4.5-Project-I-O-Export-and-Styling).

```mermaid
graph TD
    subcode["Code Entity Space"]
    main["src/main.ts"] --> align["src/ui/alignView.ts"]
    main --> dist["src/ui/distancesView.ts"]
    main --> trees["src/ui/treesView.ts"]
    main --> msa["src/ui/msaView.ts"]
    main --> learn["src/ui/learnView.ts"]
    main --> examples["src/ui/examplesView.ts"]
    main --> about["src/ui/aboutView.ts"]
    main --> store["src/ui/dataStore.ts"]
    
    classDef default stroke:#333,fill:#fff;
```
*Figure 1: View routing and bootstrapping in [src/main.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/main.ts).*

Sources: [src/main.ts:1-156](https://github.com/reeper316099/SequenceScope/blob/main/src/main.ts#L1-L156)

---

## 4.1 Backend Client Layer and Shared Types

The frontend interacts with the Rust backend through an abstraction layer located in [src/backend](https://github.com/reeper316099/SequenceScope/blob/main/src/backend) and [src/tauri](https://github.com/reeper316099/SequenceScope/blob/main/src/tauri). Shared TypeScript interfaces and Zod validation schemas in [src/shared/types.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/shared/types.ts) guarantee type safety across the IPC boundary. The preload script exposes a restricted API object (`window.sequenceScope`) to the renderer, enforcing capability-based security.

For comprehensive documentation, see [Backend Client Layer and Shared Types](4.1-Backend-Client-Layer-and-Shared-Types).

Sources: [src/shared/types.ts:1-256](https://github.com/reeper316099/SequenceScope/blob/main/src/shared/types.ts#L1-L256), [src/main.ts:5-8](https://github.com/reeper316099/SequenceScope/blob/main/src/main.ts#L5-L8)

---

## 4.2 Align View and Matrix Visualization

The Alignment View ([src/ui/alignView.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/alignView.ts)) serves as the primary workspace for pairwise sequence comparison. It integrates the scoring parameter panel ([src/ui/scoringPanel.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/scoringPanel.ts)), sequence input forms, statistical summary cards, statistical significance shuffle panels, and an interactive dynamic programming matrix renderer ([src/ui/matrixCanvas.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/matrixCanvas.ts)).

For comprehensive documentation, see [Align View and Matrix Visualization](4.2-Align-View-and-Matrix-Visualization).

```mermaid
graph TD
    subcode["Code Entity Space"]
    av["src/ui/alignView.ts"] --> sp["src/ui/scoringPanel.ts"]
    av --> mc["src/ui/matrixCanvas.ts"]
    av --> mg["src/ui/matrixGeometry.ts"]
    av --> dp["src/ui/detailsPanel.ts"]
    
    classDef default stroke:#333,fill:#fff;
```
*Figure 2: Component composition within the Alignment workspace.*

Sources: [src/ui/scoringPanel.ts:1-161](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/scoringPanel.ts#L1-L161), [src/ui/detailsPanel.ts:1-81](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/detailsPanel.ts#L1-L81)

---

## 4.3 Distances, Trees and MSA Views

The phylogenetic and multiple sequence alignment modules handle multi-sequence analysis. [src/ui/distancesView.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/distancesView.ts) computes and displays distance matrices, [src/ui/treesView.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/treesView.ts) renders interactive phylogenetic trees using customizable layouts ([src/ui/treeLayout.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/treeLayout.ts)), and [src/ui/msaView.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/msaView.ts) coordinates progressive multiple sequence alignments.

For comprehensive documentation, see [Distances, Trees and MSA Views](4.3-Distances-Trees-and-MSA-Views).

Sources: [tests/unit/ui-trees-pure.test.ts:1-148](https://github.com/reeper316099/SequenceScope/blob/main/tests/unit/ui-trees-pure.test.ts#L1-L148)

---

## 4.4 Learn Mode, Examples, About and State

Educational views, including [src/ui/learnView.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/learnView.ts), [src/ui/examplesView.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/examplesView.ts), and [src/ui/aboutView.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/aboutView.ts), provide embedded tutorials, interactive MathML formula evaluations, and curated biological benchmarks. Application state, undo/redo history, and reactive data stores are managed via modules like [src/ui/model.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/model.ts), [src/ui/dataStore.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/dataStore.ts), and [src/ui/history.ts](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/history.ts).

For comprehensive documentation, see [Learn Mode, Examples, About and State](4.4-Learn-Mode-Examples-About-and-State).

Sources: [src/ui/aboutView.ts:1-87](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/aboutView.ts#L1-L87), [src/ui/learnView.ts:1-169](https://github.com/reeper316099/SequenceScope/blob/main/src/ui/learnView.ts#L1-L169), [tests/unit/ui-pure.test.ts:1-138](https://github.com/reeper316099/SequenceScope/blob/main/tests/unit/ui-pure.test.ts#L1-L138)

---

## 4.5 Project I/O, Export and Styling

Project serialization, parsing, and export routines reside in [src/io](https://github.com/reeper316099/SequenceScope/blob/main/src/io). The user interface styling system relies on CSS design tokens ([src/styles/tokens.css](https://github.com/reeper316099/SequenceScope/blob/main/src/styles/tokens.css)), base normalization ([src/styles/base.css](https://github.com/reeper316099/SequenceScope/blob/main/src/styles/base.css)), and modular component stylesheets.

For comprehensive documentation, see [Project I/O, Export and Styling](4.5-Project-I-O-Export-and-Styling).

Sources: [src/main.ts:2-4](https://github.com/reeper316099/SequenceScope/blob/main/src/main.ts#L2-L4), [src/styles/tokens.css:1-23](https://github.com/reeper316099/SequenceScope/blob/main/src/styles/tokens.css#L1-L23), [src/styles/base.css:1-8](https://github.com/reeper316099/SequenceScope/blob/main/src/styles/base.css#L1-L8)

---
