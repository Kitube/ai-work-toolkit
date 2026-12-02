# Blueprint: <Pattern Name>

## Quick-Copy Prompt (< 300 words)

```text
Act as a Principal Systems Architect. Adapt the following generic architecture pattern to my concrete internal requirements.

Internal Context:
- Source System: [SOURCE_SYSTEM]
- Target System: [TARGET_SYSTEM]
- Data Classification: [DATA_CLASSIFICATION]
- Auth / Network Constraints: [CONSTRAINTS]

Pattern Baseline:
- <Key architectural principle 1>
- <Key architectural principle 2>
- <Key security / reliability boundary>

Tasks:
1. Identify gaps or mismatches between the baseline and my constraints.
2. Propose a concrete component & interface breakdown.
3. List the top 3 security/compliance checks required before go-live.
```

## Architecture Overview

```mermaid
flowchart LR
    A["Client / Source"] --> B["Gateway / Boundary"]
    B --> C["Core Service"]
    C --> D["Target / Store"]
```

## Trade-offs

| Option | Pros | Cons | When to use |
| :--- | :--- | :--- | :--- |
| Option A | Simple, low latency | Tight coupling | Small, synchronous workflows |
| Option B | Decoupled, resilient | Extra moving parts | High reliability / async jobs |

## Follow-up Prompts (for small context windows)

```text
Draft the exact error-handling, retry, and idempotency rules for the interface between [SOURCE_SYSTEM] and [TARGET_SYSTEM].
```

```text
Create a compact Go-Live security & observability checklist (max 10 items) for this design.
```
