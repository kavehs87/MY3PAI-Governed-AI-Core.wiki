# Architecture & Four-State Policy Machine

## 1. Out-of-Band Evaluation Model

In-process guardrails execute inside the agent's runtime, where prompt content can influence enforcement. `my3pai-governed-ai-core` places evaluation outside it:

* The Policy Gateway (`src/policy/gateway.py`) owns all rule material, permission stores, and signing keys. The agent runtime holds no reference to any of them.
* The gateway returns a read-only `PolicyDecision` copy. The agent cannot inspect or modify its own permissions.
* The workflow engine (`src/workflows/engine.py`) permits tool execution only for runs whose stored decision is `Allowed`. `Conditional` and `Human Review` decisions park in holding queues keyed by request ID and review ticket.

## 2. Four-State State Machine Transitions

Every request `R = (request_id, asset_id, tenant_id, action, auth_scopes, consent_tokens, prompt_text, requested_at)` evaluates to exactly one of four discrete states:

```text
              ┌────────────────────────┐
              │    Incoming Request    │
              └───────────┬────────────┘
                          │
                Mandate & Scope Check
                          │
     ┌──────────────┬─────┴──────────────┬──────────────┐
     ▼              ▼                    ▼              ▼
┌─────────┐   ┌────────────┐      ┌─────────────┐  ┌─────────┐
│ Allowed │   │Conditional │      │Human Review │  │ Blocked │
└────┬────┘   └─────┬──────┘      └──────┬──────┘  └────┬────┘
     │              │                    │              │
   Scoped        Holding              Audited        Terminal
 Execution        Queue                Queue           Halt
```

### State Definitions

* **`Allowed`**: The request satisfies all mandate constraints, tenant scopes, and purpose declarations. Grants execution strictly bounded to assessed scopes.
* **`Conditional`**: Authorized in principle, but a prerequisite is unverified — in this release, a missing consent token (`required_conditions == ("consent_token:valid",)`). Parked in a deterministic FIFO holding queue until a valid token arrives, at which point the request is re-evaluated.
* **`Human Review`**: Triggered by high-risk actions (`publish`, `train_export`, `bulk_export` under rule version `0.2.0`). Generates an audited `REV-*` escalation ticket and parks the run until a signed human decision arrives, per EU AI Act Art. 14.
* **`Blocked`**: Terminal rejection caused by mandate expiry, cross-tenant access, scope escalation, prompt-injection markers, tampered/expired/replayed consent tokens, or withdrawn rights. Produces an immutable refusal record. Any unexpected internal error also resolves to `Blocked` (fail-closed).

### Isolation Boundary

The boundary is structural, not conventional: the decision writer (gateway) and the decision consumer (workflow engine) share only the frozen `PolicyDecision` value. There is no API, flag, or prompt channel by which agent-controlled code can widen its own scope. Scope checks compare requested scopes against the mandate-bound granted set with exact string equality, and any superset request fails closed.
