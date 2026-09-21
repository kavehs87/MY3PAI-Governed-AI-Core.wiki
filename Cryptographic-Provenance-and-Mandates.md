# Cryptographic Provenance & Mandates

## 1. Mandate Signing Specification

Every content asset registered with `AssetStore` carries a mandate signature binding its identity, scope, and validity window to the custodian key:

$$\text{Sig} = \text{HMAC-SHA256}(K_{\text{custodian}}, \text{Message})$$

Where $\text{Message}$ is the pipe-joined canonicalization of:

* `asset_id` (stable identifier)
* `content_hash` ($\text{SHA-256}$ digest of registered asset bytes)
* `custodian_id` (cryptographic identifier)
* `tenant_id` (isolation scope)
* `valid_from` & `valid_until` (ISO 8601 UTC timestamps, strictly ordered)
* `rights_mandate` (mandate reference)
* `usage_constraints` (sorted authorized operations)
* `granted_scopes` (sorted granted scope strings)
* consent flag (`consent` / `no-consent`)

The gateway recomputes this signature on every evaluation with constant-time comparison (`src/records/mandate.py`). Any database tampering that alters scope, constraints, or validity without the custodian key fails closed.

## 2. Hash-Chained Audit Traces

Operational transitions append records linking request, evaluation, tool invocation, and settlement:

$$H_n = \text{SHA-256}(H_{n-1} \parallel \text{canonical\_json}(\text{record}_n))$$

Each record commits to its predecessor's hash (`src/records/trace.py`), so reordering, deletion, or mutation breaks the chain. Ordering uses monotonic timestamps; wall-clock time is recorded for correlation only.

## 3. Training Admission & Merkle Corpus Manifests

Prior to training ingestion, `AdmissionPipeline.admit` (`src/training/admission.py`) requires, per asset:

1. Mandate signature verification under the custodian key.
2. Non-withdrawn status and tenant match.
3. Build time inside the validity window.
4. `train` present in usage constraints.

Admitted assets freeze into an immutable **Merkle-pinned build manifest** (`build_manifest.json`), with the Merkle root computed over the sorted admitted content hashes. Any post-freeze substitution changes the root and fails `verify_manifest`, so third parties can confirm whether a specific asset was admitted to a build without access to proprietary corpus data.
