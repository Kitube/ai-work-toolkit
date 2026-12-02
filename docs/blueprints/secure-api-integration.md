# Blueprint: Secure API Integration (Outbound / Inbound)

Generic reference pattern for connecting an internal service to an external or cross-zone API under strict compliance and DLP boundaries.

## Quick-Copy Prompt

```text
Act as a Principal Systems Architect. Adapt this Secure API Integration blueprint to my concrete internal constraints.

Internal Context:
- Internal System: [INTERNAL_SYSTEM]
- External / Partner API: [EXTERNAL_API]
- Data Classification: [PII_OR_CONFIDENTIALITY_LEVEL]
- Network / Proxy Policy: [NETWORK_CONSTRAINTS]
- Volume & SLA: [REQUESTS_PER_DAY_AND_LATENCY]

Baseline Pattern:
- Dedicated integration boundary (no direct DB-to-API coupling)
- Strict payload allowlisting & schema validation before egress
- Short-lived / scoped credentials, no secrets in logs
- Idempotency keys + bounded retries + dead-letter handling

Deliverables:
1. Concrete component & data-flow breakdown
2. Payload minimization & redaction rules
3. Failure-handling matrix (4xx, 5xx, timeout, rate limit)
4. Top 5 security & audit checks before go-live
```

## Architecture Overview

```mermaid
flowchart LR
    Core["Internal System"] --> Adapter["Integration Adapter"]
    Adapter --> Policy["Schema & Egress Filter"]
    Policy --> Proxy["Corporate Proxy / Gateway"]
    Proxy --> Ext["External API"]
    Adapter --> DLQ["Dead-Letter / Audit Log"]
```

## Key Trade-offs

| Pattern | Pros | Cons | Best Fit |
| :--- | :--- | :--- | :--- |
| **Synchronous REST** | Simple debugging, immediate feedback | Caller blocks on upstream outages | User-triggered lookups, low volume |
| **Async Queue + Worker** | Resilient to rate limits & downtime, clean retries | Added queue/state component | Batch syncs, webhooks, non-blocking jobs |
| **Scheduled Pull (Polling)** | Zero inbound firewall/port exposure | Polling delay | Strict corporate perimeters |

## Follow-up Prompts (for small context windows)

```text
Design the exact retry, circuit-breaker, and idempotency strategy for [INTERNAL_SYSTEM] -> [EXTERNAL_API] assuming occasional 429 and 503 responses.
```

```text
Write a compact data-minimization table listing which fields may leave [INTERNAL_SYSTEM], which must be hashed/masked, and which must be blocked.
```
