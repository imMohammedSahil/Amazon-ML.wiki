# Amazon ML Technical Documentation

Systems engineering and architecture reference for **Amazon ML Challenge 2026: Multi-Source Business Entity Resolution** — a high-throughput machine learning record linkage system resolving 1.73M anchor business entities across heterogeneous data registries.

---

## 1. System Overview

```mermaid
flowchart TD
    subgraph Ingestion ["Stage 1: Multi-Source Ingestion"]
        S1["Source 1: Anchor Entities<br/>1,732,544 Reference Records"]
        S2["Source 2: Satellite Registry A<br/>Heterogeneous Business Profiles"]
        S3["Source 3: Satellite Registry B<br/>Multilingual Business Registry"]
        Pre["Vectorized Preprocessor<br/>Polars &bull; Unicode Normalization &bull; Phonetic Keys"]
        S1 --> Pre
        S2 --> Pre
        S3 --> Pre
    end

    subgraph Blocking ["Stage 2: Candidate Blocking"]
        Passes["23-Pass Equi-Join Engine<br/>O(N &times; M) &rarr; O(K &times; N), K &le; 35"]
        Filter["Strict Country & Spatial Pinning<br/>100% Invariance Enforcement"]
        Pre --> Passes
        Passes --> Filter
    end

    subgraph Modeling ["Stage 3: Pairwise Inference"]
        Features["Feature Extractor<br/>15/40-Dim Pairwise Metric Vector"]
        GBDT["Ensemble Classifiers<br/>LightGBM &bull; CatBoost &bull; Scikit-learn"]
        Filter --> Features
        Features --> GBDT
    end

    subgraph Decision ["Stage 4: Decision & Calibration"]
        Calibrate["Macro F0.5 Calibration<br/>Threshold: 0.58 &bull; Margin Ratio: 0.88"]
        Output["Entity Resolution Output<br/>High-Precision Matching Links"]
        GBDT --> Calibrate
        Calibrate --> Output
    end
```

---

## 2. Benchmark Performance

| Evaluation Metric | Offline Holdout | Public Leaderboard | Target Optimization |
| :--- | :--- | :--- | :--- |
| **Macro F0.5 Score** | **0.7779** | **0.7616** | Precision-weighted metric |
| **Precision** | **84.04%** | **83.12%** | High penalty on false linkages |
| **Recall** | **68.49%** | **67.85%** | Candidate coverage post-blocking |
| **Throughput** | **1.73M Entities in < 45m** | **Batch Scale** | Vectorized Polars & RapidFuzz |

---

## 3. Subsystem Index

- [[Pipeline-Architecture]] — Modular data contracts, vectorized execution, and multi-stage workflow.
- [[Candidate-Blocking]] — 23-pass equi-join candidate generator and scale-reduction pruning.
- [[Feature-Engineering]] — Pairwise string distance metrics, postal codes, and transliteration invariants.
- [[Model-Ensemble]] — LightGBM/CatBoost architectures, probability calibration, and singleton rejection.
- [[Security-Governance]] — Python CodeQL AST analysis, Dependabot automation, and CI workflows.
