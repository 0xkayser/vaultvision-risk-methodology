# Methodology Changelog

All material changes to the risk scoring formula are logged here, in reverse
chronological order. "Material" means: a weight change, a threshold change,
a new component, a removed component, or a definitional change for any input.

Format:
- **Version** — semver-ish. Major = component added/removed or weights
  rebalanced. Minor = threshold retune. Patch = clarification / doc fix.
- **Date** — ISO.
- **Change** — what.
- **Rationale** — why.
- **Impact** — directional effect on scores (which kinds of vaults move
  up / down, roughly by how much).

---

## v1.0 — 2026-04-21

**Change:** Initial public publication of methodology.

**Rationale:** VaultVision scores have been in production since beta.
Publishing the formula closes the black-box gap — anyone can reproduce the
number they see on a vault page, or file an issue if it looks wrong.

**Model:**

- Four components: performance (35%), drawdown (25%), liquidity (25%),
  confidence (15%).
- Each component is a deterministic step function; see `METHODOLOGY.md`.
- Bands: 0–33 low, 34–66 moderate, 67–100 high.

**Impact:** None — this is the existing formula, written down. Scores on
vaultvision.tech do not change with this release.

---

## Planned (not yet shipped)

These are on the roadmap. They are listed here so the direction is public
before the formula moves.

- **Contract-risk factor.** Separate sub-score per protocol based on
  audit recency, TVL-at-risk history, and time-in-production. Likely a
  new component at ~10% weight, pulling weight from confidence and
  liquidity.
- **Regime-aware smoothing.** Currently a one-day outlier drags worst-day
  score for 30 days. Planned: exponential decay with configurable
  half-life so recent weeks count more.
- **Portfolio correlation adjustment** (optional, per-user). Off by
  default; lets a logged-in user see scores adjusted for correlation with
  their existing positions.

Changes above will land here with full diffs when they ship.
