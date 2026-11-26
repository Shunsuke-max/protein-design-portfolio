# AI-driven Protein Design

[日本語](README.md) | English

**Computational protein design workflows and scientifically grounded hypothesis testing.**

This portfolio documents my computational protein design work for the Open Track of the [Anthropic × Adaptyv Protein Design Competition 2026](https://proteinbase.com/competitions/anthropic-adaptyv-2026). Focusing on oncology and delivery-relevant targets (**EGFR, TfR1, and KRAS G12D pMHC**), I structured problem formulation from literature and public PDB structures, integrated multi-model design and evaluation pipelines, and systematically tracked computational failure modes and scientific limitations.

---

## 1. Motivation & Focus

Studying pharmacy and life sciences sparked my interest in applying AI not only to analyze known biomolecules, but also to design novel functional proteins. In *de novo* protein design, however, **generating sequences with high predicted confidence is fundamentally different from achieving experimental binding and biological function**.

Rather than treating generative models as black boxes, this project prioritized three pillars:

1. **Scientific Problem Formulation**: Translating biological requirements (conditional binding, mutation specificity) from literature and experimental structures into explicit computational criteria.
2. **Multi-Model Pipeline Integration**: Combining distinct backbone generation, inverse folding, and structure prediction models in reproducible notebooks.
3. **Failure-Mode & Uncertainty Tracking**: Recording timeouts, design-vs-prediction mismatches, and evaluation boundaries alongside successful runs.

---

## 2. Computational Design & Evaluation Workflow

```mermaid
flowchart TD
    A["1. Problem Formulation<br/>(Target, Conditional / Specificity Criteria)"] --> B["2. Literature & Public Structure (PDB) Review<br/>(Epitopes, Complexes, Mutation Sites)"]
    B --> C["3. Backbone Generation & Sequence Design<br/>(RFdiffusion3 / RFD4-Proteina / ProteinMPNN / LigandMPNN)"]
    C --> D["4. Independent Structure Prediction & Re-evaluation<br/>(AlphaFold 3 / Boltz-2 / RF3)"]
    D --> E["5. Structural Fidelity, Interface & Uncertainty Audit<br/>(Confidence Metrics, Contact Consistency, Design Alignment)"]
    E --> F["6. Provenance, Failure Logs & Scope Documentation"]
    F -. "Independent Experimental Validation (Wet Lab)" .-> G["Binding Affinity, Selectivity & Function"]
```

---

## 3. Challenge-by-Challenge Approach & Key Learnings

| Challenge | Official Design Goal | Computational Approach | Key Learnings & Technical Takeaways |
| :--- | :--- | :--- | :--- |
| **[01: EGFR](https://proteinbase.com/competitions/anthropic-adaptyv-2026/challenges/egfr)** | Conditional binding | Synthesized structural criteria from PDB/literature; built generation-to-prediction evaluation workflows | Distinguished computational structural fidelity from conditional biological function; established disciplined logging for compute timeouts and incomplete stages. |
| **[04: TfR1](https://proteinbase.com/competitions/anthropic-adaptyv-2026/challenges/tfr1)** | Conditional binding | Executed computational design, structure-prediction evaluation, and submission documentation prep | Analyzed discrepancies between intended binding geometry and predicted complex structures, documenting candidate quality risks and model boundaries. |
| **[05: KRAS G12D pMHC](https://proteinbase.com/competitions/anthropic-adaptyv-2026/challenges/pmhc)** | Mutation-specific binding | Built research/learning notebooks to study emerging protein design models | Clarified that single-point mutation selectivity (G12D vs. WT) cannot be inferred from generation alone and requires explicit counter-screen evaluation and wet-lab validation. |

---

## 4. Core Evaluation Principles

| Dimension | Approach |
| :--- | :--- |
| **Problem Formulation** | Separate biological target goals from observable *in silico* proxy metrics |
| **Model Roles & Biases** | Clearly separate backbone generation (RFdiffusion family), sequence design (ProteinMPNN / LigandMPNN), and structure prediction (AlphaFold 3 / Boltz-2 / RF3) |
| **Reproducibility** | Track compute environment, parameters, execution logs, and provenance |
| **Failure Management** | Treat timeouts and design-prediction mismatches as diagnostic signals rather than hiding them |

---

## 5. Models & Environment

- **Biomolecular Design & Structure Prediction**: RFdiffusion3, RFD4-Proteina, ProteinMPNN, LigandMPNN, AlphaFold 3, Boltz-2, RF3 (scope varies by challenge)
- **Compute & Tooling**: Python, Jupyter Notebook, Google Colab, GPU
- **References**: Public structural databases (PDB), peer-reviewed literature, official model documentation

---

## 6. Scientific Scope & Disclosure

- **Prediction vs. Experimental Proof**: Predicted structures, confidence scores, and computational contacts do not prove experimental binding affinity, selectivity, efficacy, or safety.
- **Current Status**: This portfolio reflects computational workflow development, evaluation, and submission preparation. Confirmed final submission status, experimental selection, binding assays, or rankings are not claimed at the time of writing.
- **Scope & Attribution**: Designed sequences, exact run parameters, candidate coordinates, and execution notebooks are withheld. This is an independent personal project and does not imply endorsement, selection, or awards from Anthropic or Adaptyv.
