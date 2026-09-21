# MY3PAI Governed AI Core — Systems Documentation

Welcome to the technical specifications and systems reference for **MY3PAI Governed AI Core (`v0.2.0-beta`)**.

This wiki provides exhaustive architectural definitions, mathematical formulations, and audit procedures intended for technical committees, regulatory auditors, and integration engineers.

## Core Reference Index

| Document | Primary Domain | Target Audience |
| :--- | :--- | :--- |
| **[[Architecture and State Machine]]** | Out-of-band evaluation, agent isolation | Systems Architects, Security Engineers |
| **[[Cryptographic Provenance and Mandates]]** | HMAC-SHA256 signatures, Merkle build manifests | Cryptographers, Data Engineers |
| **[[Contribution Ledger Specification]]** | Fixed-point math, replayable allocations | Financial Auditors, Compliance Officers |
| **[[Revocation and Quarantine Protocol]]** | Synchronous quarantine, sub-50ms cutoff | Infrastructure & Site Reliability Engineers |
| **[[Regulatory Compliance Mapping]]** | EU AI Act (Arts. 14, 53), GDPR Art. 17 | Legal Counsel, Grant Evaluators |
| **[[Auditor Verification Runbook]]** | Reproduction steps, test harnesses, k6 verification | Independent Reviewers, Due Diligence Teams |

## System Invariants

1. **Fail-Closed Gateways:** No asset interaction proceeds without explicit, unexpired, cryptographic mandate verification.
2. **Deterministic Attribution:** Zero floating-point drift in royalty and usage accounting.
3. **Hard Agent Decoupling:** Autonomous models cannot evaluate, expand, or inspect their own authorization scopes.
