# Multi-Pass Candidate Blocking

Candidate blocking partitions entities into buckets to eliminate infeasible match pairs without sacrificing true positive recall.

---

## 1. Candidate Generation Topology

```mermaid
flowchart TD
    Anchor["Anchor Entity Record (Source 1)"]
    Satellite["Satellite Records (Source 2 / Source 3)"]

    Pass1["Pass 1: Exact Name + Standardized Country"]
    Pass2["Pass 2: Suffix-Stripped Root + Country"]
    Pass3["Pass 3: Street Number Digits + 4-Char Prefix + Country"]
    Pass4["Pass 4: Postal Code + 3-Char Prefix + Country"]

    Anchor --> Pass1
    Satellite --> Pass1
    Anchor --> Pass2
    Satellite --> Pass2
    Anchor --> Pass3
    Satellite --> Pass3
    Anchor --> Pass4
    Satellite --> Pass4

    Union["Deduplicated Candidate Pairs Pool (K &le; 35)"]
    Pass1 --> Union
    Pass2 --> Union
    Pass3 --> Union
    Pass4 --> Union
```

---

## 2. Invariant Rules

1. **Strict Country Isolation**:
   - Analysis of 7.64M ground truth training links established that 100.0% of valid matches share identical country assignments.
   - Candidates across mismatched countries are discarded unconditionally prior to feature extraction.

2. **Postal Code Match Rate**:
   - 93.2% of ground truth pairs share identical 6-digit (India) or 5-digit (US/France) postal codes.
   - Used as high-confidence blocking keys alongside string prefix anchors.

3. **Multiplicity Pruning**:
   - Exactly 63.0% of true entities resolve to 3–4 satellites (split ~2 from Source 2 and ~2 from Source 3).
   - Dynamic capping at $K \le 35$ bounds memory consumption while retaining $>98.5\%$ candidate recall.
