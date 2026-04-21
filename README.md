# VaultVision Risk Methodology

This repo documents **how VaultVision scores risk for Hyperliquid vaults**. It
exists so that anyone — depositors, vault leaders, auditors, or critics — can
read the formula, argue with it, reproduce it, and file issues when something
looks wrong.

Live site: [vaultvision.tech](https://vaultvision.tech)

---

## What's in here

| File | Purpose |
| --- | --- |
| [`METHODOLOGY.md`](METHODOLOGY.md) | The full scoring model: inputs, formulas, bucket thresholds, weights |
| [`CHANGELOG.md`](CHANGELOG.md) | Every material change to the formula, dated, with rationale |

## TL;DR

Every vault gets a **0–100 risk score** (higher = riskier) composed of four
weighted components:

| Component | Weight | What it measures |
| --- | --- | --- |
| **Performance risk** | 35% | 30-day return volatility + worst single day |
| **Drawdown risk** | 25% | Max peak-to-trough drop over 30 days |
| **Liquidity risk** | 25% | TVL size + TVL volatility (crowding / run-risk) |
| **Confidence risk** | 15% | Data quality tier + history completeness |

Score is then bucketed:

- **0–33** → `low`
- **34–66** → `moderate`
- **67–100** → `high`

The exact step functions for each sub-component are in `METHODOLOGY.md`.
Nothing is proprietary — if you want to reproduce it, you can.

## Principles

1. **No black boxes.** Every number you see on vaultvision.tech maps to a
   deterministic function defined in this repo.
2. **Conservative defaults when data is missing.** A vault with no 30-day
   history does not get a "safe" score by default — it gets a mid-to-high
   placeholder until we have enough observations.
3. **Public versioning.** When we change a threshold or weight, it lands in
   `CHANGELOG.md` with the date, the diff, and why.
4. **Signal boundaries stay disclosed.** "Real" vs "derived" vs "simulated"
   data is surfaced on the site and flows into the confidence component — we
   do not silently synthesize history.

## Reporting issues

If a score on vaultvision.tech looks wrong to you:

- Open a GitHub issue on this repo with the vault address, the score you see,
  and what you think it should be (plus why).
- Or tag [@VaultVision](https://twitter.com/VaultVision) on X.

We respond publicly.

## Not financial advice

Risk scores are a **relative ranking tool**, not a safety guarantee. A "low"
vault can still lose money. Do your own research, and never deposit more than
you can afford to lose.
