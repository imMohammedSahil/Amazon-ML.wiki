# Pipeline Architecture & Data Flow

The entity resolution pipeline is structured as a decoupled multi-stage system processing 1.73M records through vectorized transformations.

---

## 1. Modular Execution Topology

```mermaid
flowchart LR
    A["Raw Ingestion<br/>S1 / S2 / S3 TSVs"] --> B["Stage 1: Preprocessing<br/>Clean Names & Digits"]
    B --> C["Stage 2: Candidate Blocking<br/>Multi-Pass Hash Joins"]
    C --> D["Stage 3: Feature Engineering<br/>Pairwise NumPy Matrix"]
    D --> E["Stage 4: Ensemble Inference<br/>GBDT Probability Scoring"]
    E --> F["Stage 5: Decision Layer<br/>Top-K & Threshold Filter"]
```

---

## 2. Pipeline Stages

### Stage 1: Preprocessing
- **Unicode Canonical Decomposition**: NFKD normalization mapping accented and multi-script characters to base forms.
- **Legal Suffix Sanitization**: Deterministic regex stripping of corporate forms (`Inc`, `LLC`, `Pvt Ltd`, `GmbH`, `SA`).
- **Phonetic & Spatial Key Extraction**: Extracting leading street numbers, PIN/postal codes, and normalized country identifiers.

### Stage 2: Candidate Blocking
- Compresses the $O(N \times M)$ cartesian search space ($>3 \times 10^{12}$ pairs) down to $O(K \times N)$ with $K \le 35$ candidate pairs per entity.
- Generates candidate pairs through exact, phonetic, and spatial hash joins.

### Stage 3: Vectorized Feature Generation
- Extracts pairwise linguistic similarity metrics (Jaro-Winkler, Levenshtein Token Sort/Set ratios via RapidFuzz C++ bindings).
- Constructs compact memory-aligned 32-bit floating point feature matrices.

### Stage 4: Supervised Ensemble Scoring
- Dual-tree gradient boosting ensemble (LightGBM and CatBoost) trained on ground-truth links.
- Evaluates similarity likelihood with monotonic probability calibration.

### Stage 5: Decision Layer
- Precision-optimized decision boundary applying a strict $0.58$ threshold and $0.88$ relative margin rule to eliminate false positives on singleton anchors.
