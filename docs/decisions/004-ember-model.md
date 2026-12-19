# ADR 004 — Muse Ember 1.1 replaces Muse Spark 1.3 Contributor

Date: 2026-12-07. Status: accepted (operator-directed model swap).

## Decision

Live Muse inference uses Meta `muse-ember-1.1` (base
`https://api.meta.ai/v1`, credential `META_API_KEY`) instead of the
retired `muse-spark-1.3-contributor`. SAM 3.1 is unchanged. The swap is
the default in `backend/providers/meta_muse.py` (`META_MUSE_MODEL_ID`)
and `backend/config/settings.py` (`VCC_META_MUSE_MODEL`); the env var
still overrides without a code change, and restoring Spark is a
one-variable change.

## Consequences and open verification

- Every ledger row records the exact model ID, so Spark-era and
  Ember-era executions stay distinguishable by `model_id`.
- Pricing is UNVERIFIED for Ember: the USD rates (input 0.10, output
  0.20 per 1M) are carried over from Spark, and
  `META_MUSE_PRICING_VERSION` is bumped to
  `meta-ember-2026-12-07-unverified` so estimates never masquerade as
  verified Ember billing. Verify rates against Meta's published
  pricing before relying on spend-cap estimates for live runs.
- No evaluation has been run for this swap. Per Rule D, run the fixed
  eval set against Spark (baseline) and Ember (candidate) on identical
  cases before claiming parity or improvement; record per-case outputs
  and costs under `evals/results/`.
- Historical records are unchanged: past migrations, CHANGELOG
  entries, eval results, and PR #2/#6 notes still name the models that
  actually ran.
