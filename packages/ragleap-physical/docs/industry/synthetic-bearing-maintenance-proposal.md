# Synthetic bearing-maintenance experiment — proposed scope

Status: working proposal for [#1151](https://github.com/ragleap/ragleap-core/issues/1151), awaiting maintainer feedback. AI-assisted work. Simulation only; invented numbers, not a validated machine model, safety certification, maintenance recommendation or remaining-useful-life estimate.

## Boundaries

Use the existing `Column`, `CsvSpec` and `FakeCsvReplayAdapter` to replay generated telemetry. The factory must preserve the adapter's observe-only behavior: no targets, rejected apply/dry_run, existing stop behavior and strict CSV validation. No network, real equipment, new dependencies, or changes to envelope.py, bridge.py, tools.py, mcp_server.py or observation.py. The package must work with Python 3.10+. Keep the ground-truth wear, labels and synthetic maintenance events separate from observation inputs.

## Proposed experiment

Generate 120 samples at one-minute intervals per run from a seeded standard-library PRNG. Scenarios: healthy, progressive wear, benign load shift, measurement spikes, and weak wear. In the wear scenarios an invented maintenance event resets latent wear at sample 95. Observe vibration velocity (m/s) and dimensionless load (1), units already accepted by the observation schema. Temperature is excluded rather than silently assigning an unsupported unit. All bounds and coefficients are toy-model assumptions, not industrial safety limits.

A positive label means latent wear reaches 0.65 now or within the next five samples. Exclude the final five samples of each run from scoring. Predictions must be causal. Compare a raw threshold and a load-adjusted moving-average trend score. Tune both on seeds 0–9 using pooled F1, then report held-out seeds 100–129, five scenarios per seed, including per-scenario confusion matrices and negative results. The load correction is known from the invented generator, so this is an optimistic toy setting. No trained ML model is claimed. Row scores are correlated; event-level metrics and uncertainty estimates are future work.

## Preliminary independent evidence

Baseline inspected: `ecb9f85098b29c4a70fb8aa8ec21856349f9b5d3`. The independent feasibility prototype was run outside the upstream package (Python 3.13.5, pytest 9.0.2 in the original experiment). 24 tests passed and seven deliberate mutations were detected. A fresh rerun reproduced all 24 passes and the same benchmark JSON byte for byte; all seven mutations were again detected.

| Method | TP | FP | FN | Precision | Recall | F1 | FPR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Threshold | 2430 | 317 | 170 | 88.46% | 93.46% | 90.89% | 2.16% |
| Trend | 2474 | 1052 | 126 | 70.16% | 95.15% | 80.77% | 7.18% |

150 held-out runs, 17,250 scored rows. Trend improves recall but worsens pooled F1 and spike-related false positives. Do not tune on the held-out results. Report the negative outcome as well as favorable comparisons.

## Acceptance plan (not yet qualified)

- Package generator and observe-only replay factory; no public API changes beyond the approved scope.
- Test deterministic generation, timestamp and measurement bounds, label separation, causal scoring, maintenance resets, and disjoint seed accounting.
- Verify replay observations, no command path, refusal at Observe and Control capability levels, stop/clear-stop, malformed and out-of-range input rejection, and end-of-data behavior using the actual upstream adapter.
- Run deliberate-break checks on each new limit/invariant, recording the test that fails; no changes to upstream protected source for the submitted contribution.
- Run package tests and applicable CI checks on the locked baseline and candidate; record versions, commands, outputs, skips and negative results in a short reproducible report.

The independent prototype is not an upstream integration test. Actual adapter execution, upstream regression and complete mutation coverage remain unverified. Implementation and final file layout are subject to maintainer feedback.
