# Contribution Ledger Specification

## 1. Fixed-Point Arithmetic Discipline

Floating-point operations introduce platform-dependent rounding variation. The accounting engine (`src/accounting/ledger.py`) therefore admits only integers:

* **All monetary values are integer minor units (cents).** Floats, decimals, and booleans are rejected at the validation boundary before they can reach allocation.
* **All shares are integer basis points** ($10000 = 100\%$); weight vectors must sum to exactly $10000$.
* **Banker's rounding (`ROUND_HALF_EVEN`)** applies at exactly one point: single-ratio applications such as partial refunds, with integer input and integer output.

## 2. Allocation and Replay Verification

For a revenue event with revenue $V$ (cents) split across weights $w_i$ summing to $10000$:

$$\text{floor}_i = \left\lfloor \frac{V \cdot w_i}{10000} \right\rfloor, \quad
r_i = (V \cdot w_i) \bmod 10000$$

The leftover $L = V - \sum \text{floor}_i$ cents (always fewer than the number of contributors) go to the largest remainders $r_i$, with ties broken toward the lowest index. Because the rule is total and deterministic:

$$\sum_{i=1}^N \text{Share}_i = V \quad\text{exactly, so}\quad
\text{Residual Drift} = V - \sum_{i=1}^N \text{Share}_i = 0$$

There is no treasury or remainder account: conservation is structural, not reconciled after the fact.

`ContributionLedger.replay_run` independently recomputes a run's records from raw inputs and compares serializations byte-for-byte. The acceptance suite posts 10,000 synthetic revenue events and asserts zero drift (`tests/test_accounting_replay.py`).
