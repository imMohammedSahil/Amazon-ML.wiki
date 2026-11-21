# Model Ensemble & Calibration

The inference system combines gradient boosted decision trees optimized specifically for precision-heavy **Macro F0.5** evaluation.

---

## 1. Ensemble Architecture

```mermaid
flowchart TD
    Vector["40-Dim Pairwise Feature Vector"]
    LGBM["LightGBM Classifier<br/>Fast Histogram Tree Building"]
    CAT["CatBoost Classifier<br/>Ordered Boosting & Symmetric Trees"]
    Ensemble["Weighted Soft Voting Ensemble<br/>Calibrated Probability Output"]
    Threshold["Precision Decision Boundary<br/>Threshold: 0.58 &bull; Margin: 0.88"]
    Selection["Top-K Candidate Allocation<br/>Max 2 Satellites per Registry"]

    Vector --> LGBM
    Vector --> CAT
    LGBM --> Ensemble
    CAT --> Ensemble
    Ensemble --> Threshold
    Threshold --> Selection
```

---

## 2. Macro F0.5 Calibration Strategy

The Amazon ML Challenge evaluates performance using the **Macro F0.5 score**:

$$\beta = 0.5 \implies F_{0.5} = \frac{(1 + 0.5^2) \cdot \text{Precision} \cdot \text{Recall}}{0.5^2 \cdot \text{Precision} + \text{Recall}} = \frac{1.25 \cdot \text{P} \cdot \text{R}}{0.25 \cdot \text{P} + \text{R}}$$

Because precision is weighted twice as heavily as recall ($F_{0.5}$ prioritizes $\text{Precision} > \text{Recall}$):
1. **Decision Threshold (0.58)**: Shifted upward from the default $0.50$ baseline to filter out marginal candidates.
2. **Relative Margin Ratio (0.88)**: Secondary candidates must reach at least $88\%$ of the leading candidate's confidence to prevent ambiguity.
3. **Singleton Anchor Protection**: Source 1 anchors with no true matching satellite records receive empty prediction sets, avoiding zero-score penalties on false positives.
