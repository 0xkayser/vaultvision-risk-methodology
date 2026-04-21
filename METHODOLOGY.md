# Risk Scoring Methodology — v1.0

**Last updated:** 2026-04-21
**Status:** Production. Applied to all vaults served at vaultvision.tech.

This document specifies, in full, how VaultVision computes the risk score
shown on each vault page. Everything below is deterministic — given the same
inputs, you will get the same score.

---

## 1. Inputs

Per vault, per scoring run:

| Input | Source | Null behavior |
| --- | --- | --- |
| `volatility_30d` | stdev of daily returns over trailing 30 days | mid-risk default (see §2.1) |
| `worst_day_30d` | min daily return over 30d (negative) | mid-risk default |
| `max_drawdown_30d` | max peak-to-trough drop over 30d (positive fraction) | mid-high default (see §2.2) |
| `tvl_usd` | vault equity in USD at scoring time | assume small-TVL (risky) |
| `tvl_volatility_30d` | stdev of log(TVL_t / TVL_{t-1}) over 30d | mid-risk default |
| `quality_label` | one of `real`, `derived`, `simulated`, `demo` | assume `derived` |
| `data_points_30d` | count of valid daily observations in window | assume sparse history |

Data quality labels:

- **real** — observed on-chain / vault-API data for the full window.
- **derived** — computed from partial real data (e.g. forward-filled gaps).
- **simulated** — synthetic curve fit to known endpoints.
- **demo** — placeholder for UX / empty state; never used for ranking.

---

## 2. Component functions

Each component outputs an integer in `[0, 100]` where **higher = worse**.

### 2.1 Performance risk

Two sub-scores:

**Volatility score** (from `volatility_30d`):

| 30d σ of daily returns | Score |
| --- | --- |
| ≤ 0.3% | 10 |
| ≤ 1.0% | 25 |
| ≤ 2.0% | 45 |
| ≤ 4.0% | 65 |
| > 4.0% | 85 |

**Worst-day score** (from `|worst_day_30d|`):

| Worst daily return (abs) | Score |
| --- | --- |
| ≤ 0.5% | 10 |
| ≤ 2.0% | 35 |
| ≤ 5.0% | 65 |
| > 5.0% | 90 |

**Combined**:

```
performance_risk = 0.6 · vol_score + 0.4 · worst_day_score
```

### 2.2 Drawdown risk

From `|max_drawdown_30d|`:

| Max drawdown (abs) | Score |
| --- | --- |
| ≤ 1% | 10 |
| ≤ 5% | 35 |
| ≤ 12% | 60 |
| ≤ 25% | 80 |
| > 25% | 95 |

Null default: **60** (conservative mid-high).

### 2.3 Liquidity risk

**TVL size score** (smaller vaults are harder to exit):

| TVL (USD) | Score |
| --- | --- |
| ≥ $100M | 10 |
| ≥ $20M | 20 |
| ≥ $5M | 35 |
| ≥ $1M | 55 |
| < $1M | 75 |

**TVL volatility score** (flow stability):

| σ of log TVL changes | Score |
| --- | --- |
| ≤ 1% | 15 |
| ≤ 3% | 35 |
| ≤ 8% | 60 |
| > 8% | 85 |

**Combined**:

```
liquidity_risk = 0.7 · tvl_size_score + 0.3 · tvl_vol_score
```

### 2.4 Confidence risk

**Quality score** (by data tier):

| Label | Score |
| --- | --- |
| `real` | 10 |
| `derived` | 25 |
| `simulated` | 45 |
| `demo` | 70 |

**History score** (by data points in 30d window):

| `data_points_30d` | Score |
| --- | --- |
| ≥ 30 | 10 |
| ≥ 20 | 20 |
| ≥ 10 | 35 |
| < 10 | 55 |

**Combined**:

```
confidence_risk = 0.7 · quality_score + 0.3 · history_score
```

---

## 3. Final score

```
risk_raw = 0.35 · performance_risk
         + 0.25 · drawdown_risk
         + 0.25 · liquidity_risk
         + 0.15 · confidence_risk

risk_score = clamp(round(risk_raw), 0, 100)
```

### Bands

| Score | Band |
| --- | --- |
| 0–33 | `low` |
| 34–66 | `moderate` |
| 67–100 | `high` |

---

## 4. Weight rationale

- **Performance (35%)** — dominant because it captures what depositors
  actually experience day-to-day. Vol + worst-day together pick up both
  strategy noise and tail risk.
- **Drawdown (25%)** — redundant with performance for smooth strategies, but
  critical for strategies that are fine until they aren't (e.g. selling
  vol into a gap). Kept as its own factor.
- **Liquidity (25%)** — a vault that's $300k with volatile inflows is
  structurally fragile regardless of its returns. This is where crowding
  and exit-friction enter.
- **Confidence (15%)** — lower weight because it's not about the strategy,
  it's about *how sure we are* about the strategy. Scales up the others
  rather than competing with them.

These weights are editorial choices. If you disagree, open an issue — we
discuss and land changes in the changelog.

---

## 5. Reference implementation

The production code lives in `back.py` in the main `vaultvision/vaultvision`
repo, functions:

- `compute_performance_risk()`
- `compute_drawdown_risk()`
- `compute_liquidity_risk()`
- `compute_confidence_risk()`
- `compute_total_risk_score()`

They are pure functions of their inputs and safe to extract and reuse. If you
port the formula somewhere, please cite the commit hash so readers can
verify version parity.

---

## 6. What this score does NOT capture

We are deliberately transparent about limits:

- **Smart-contract / infrastructure risk.** A vault on a freshly audited
  protocol scores the same as one on a battle-tested protocol if their
  returns look alike. We do not have a contract-risk factor yet.
- **Counterparty / operator risk.** Leader behavior, rugs, or off-chain
  changes in strategy are not priced in.
- **Regime change.** 30 days is short. A vault that just blew up will
  carry the hit forward for ~30 days, after which the score can recover
  even if the strategy is still broken.
- **Correlation with your other positions.** Risk here is measured in
  isolation — not portfolio-adjusted.

These are known gaps. When we add factors for any of them, they land here
with a version bump.
