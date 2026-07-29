# Advanced-Algorithm
Review for Optimal resizable arrays

---

## Update Log

### 2026-07-18
- **Paper**: Robert E. Tarjan, Uri Zwick — "Optimal resizable arrays"
- **Notes**:
  - Proof of a resizable array of size N using only N +O(√N) space with O(1) time per operation is best possible
  - Amortized cost of grow: (1+α)/α; shrink: 1/α (for strategy that grows by factor 1+α, shrinks by 1/(1+α))
  - HAT explanation

### 2026-07-29
- **Notes**:
  - Universal relization (O(rN^{1/r}), O(N^{1-1/r})) for r >= 2 
- **Review**:
  - Update Review version one without correctness proof and superiority proof

### 2026-07-30
- **Review**:
  - Update Review version two
  - Add original tex file