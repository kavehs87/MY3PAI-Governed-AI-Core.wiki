# Regulatory Compliance Mapping

This specification maps code modules directly to the requirements of the **EU Artificial Intelligence Act (Regulation 2024/1689)** and **GDPR (Regulation 2016/679)**.

| Regulatory Article | Legal Requirement | Technical Implementation in MY3PAI Core |
| :--- | :--- | :--- |
| **EU AI Act Art. 14** | Human Oversight (HITL) for high-risk AI operations | Mandatory `Human Review` state (`src/policy/gateway.py`); holding-queue routing and auditable ticket creation (`schemas/policy.py`: `ReviewerEntry`). |
| **EU AI Act Art. 53(1)(c)** | General-Purpose AI model copyright transparency and opt-out compliance | Pre-ingestion validation pipeline (`src/training/admission.py`); mandate verification including usage-constraint scope; cryptographic Merkle manifest freezing. |
| **GDPR Art. 17** | Right to Erasure / Revocation of Processing Consent | Runtime connector quarantine (`src/connectors/registry.py`); synchronous withdrawal cutting off retrieval without system restart. |
| **EU AI Act Art. 12** | Continuous, tamper-evident record-keeping and auditability | Monotonic, hash-chained execution traces linking requests, decisions, tool calls, and outputs (`src/records/trace.py`). |

Extended rationale with file pointers: `docs/regulatory-alignment.md` in the main repository.
