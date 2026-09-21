# Auditor Verification Runbook

This guide is designed for independent auditors, technical committees, and evaluators to verify the repository's functional claims in clean environments.

## 1. Quick Verification (< 2 seconds)

Execute the 60-test deterministic acceptance gate:

```bash
git clone https://github.com/kavehs87/MY3PAI-Governed-AI-Core.git
cd MY3PAI-Governed-AI-Core
make verify
```

Expected output ends with:

```text
60 passed
```

## 2. Hermetic Docker Verification

To eliminate local environment contamination:

```bash
docker compose up --build --exit-code-from test-runner
```

Expect `test-runner-1 exited with code 0` (verified: 60 passed inside the container).

## 3. Comprehensive Property Tests & Ledger Replay

Execute the full 75-test suite, including Hypothesis property fuzzing and the 10,000-record financial ledger replay audit:

```bash
make test
```

## 4. Performance & k6 Latency Reproduction

Verify gateway latency percentiles and sub-50ms revocation cutoff:

```bash
make benchmark
```

Results are exported to `evidence/benchmarks/k6_results.json`. Reference run (2026-09-21, localhost): p95 0.59ms @ 200 RPS, 0.45ms @ 500 RPS, 0.50ms @ 1000 RPS; failure rate 0.0; 8/8 revocations blocked immediately.

## 5. Claims Ledger Inspection

Every architectural and performance claim is cross-referenced in:

* `evidence/claims.csv` (columns: `claim_id`, `claim`, `verified_by`, `artifact`, `result`)
* `evidence/runs/<run-id>/` containing `decisions.json`, `trace.json`, `events.ndjson`, `build_manifest.json`, and `statement.txt` for the run that produced the claims
