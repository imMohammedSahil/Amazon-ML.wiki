# Pairwise Feature Engineering

The feature extraction layer constructs high-dimensional pairwise vectors capturing linguistic, geographic, and syntactic alignment across candidate records.

---

## 1. Metric Hierarchy

```mermaid
flowchart TD
    Candidate["Candidate Pair (S1, S2/S3)"]

    subgraph Linguistic ["Linguistic & Phonetic Metrics"]
        JW["Jaro-Winkler Similarity (Root Name & Address)"]
        TS["Token Sort & Token Set Ratios"]
        PR["Partial String Ratio"]
    end

    subgraph Spatial ["Spatial & Syntactic Metrics"]
        PIN["Postal / PIN Code Match Flag"]
        Street["Street Number Parity & Conflict Penalties"]
        Country["Country Invariance Validation"]
    end

    subgraph Composite ["Interaction Features"]
        Cross["Cross-Script Transliteration Indicator"]
        Confidence["Weighted Physical Address Confidence"]
    end

    Candidate --> Linguistic
    Candidate --> Spatial
    Candidate --> Composite
```

---

## 2. Core Feature Manifest

| Feature Index | Dimension Name | Evaluation Logic | Target Objective |
| :--- | :--- | :--- | :--- |
| **$X_0$** | `exact_name_match` | Binary equality on normalized entity name | High-precision anchor match |
| **$X_1$** | `jaro_winkler_name` | Jaro-Winkler similarity on legal-stripped root | Character transpositions |
| **$X_2$** | `token_sort_name` | Levenshtein token sort ratio on name | Word reordering invariance |
| **$X_3$** | `token_set_name` | Intersection token set ratio on name | Substring insertion robustness |
| **$X_4$** | `partial_ratio_name` | Best-matching substring similarity | Abbreviation detection |
| **$X_5$** | `jaro_winkler_addr` | Jaro-Winkler metric on standardized address | Street name misspellings |
| **$X_6$** | `token_sort_addr` | Token sort ratio on address string | Address component shuffling |
| **$X_7$** | `token_set_addr` | Token set ratio on address string | Additional address details |
| **$X_8$** | `street_num_match` | Binary match on street/building numbers | Physical premise identity |
| **$X_9$** | `street_num_conflict`| Negative penalty flag for differing street numbers | Disambiguating same-street units |
| **$X_{10}$** | `pin_code_match` | Binary equality on postal/PIN codes | Spatial locality verification |
| **$X_{11}$** | `country_consistency`| Strict country equality flag | Elimination of cross-border noise |
| **$X_{12}$** | `translit_indicator` | $\text{TokenSort}_{addr} \ge 0.70 \land \text{Digits} == 1$ | Resolving Indic vs Latin text |
| **$X_{13}$** | `interaction_score` | Non-linear composite cross-feature product | Tree split enhancement |
| **$X_{14}$** | `address_confidence` | Weighted linear combination of spatial keys | Address reliability scoring |
