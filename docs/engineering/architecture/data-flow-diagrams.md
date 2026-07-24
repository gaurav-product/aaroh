# Data Flow Diagrams
**Owner:** Engineering · **Status:** Draft

## Purpose
Trace how data — particularly Tier 3 health data — moves through Aaroh. These diagrams exist primarily to make privacy and safety properties inspectable rather than assumed.

## Check-in flow
```mermaid
sequenceDiagram
    participant U as User
    participant GW as API Gateway
    participant HE as Health Engine
    participant PG as PostgreSQL
    participant MG as MongoDB
    U->>GW: Submit check-in (Tier 3)
    GW->>GW: Verify token (no body logging)
    GW->>HE: Forward
    HE->>MG: Append log (server timestamp)
    HE->>HE: Recompute Healing Score
    HE->>MG: Store score + components
    HE-->>U: Score with components visible
```

## AI request flow — the safety-critical path
```mermaid
flowchart TD
    A[User input] --> B{Safety triggers<br/>evaluated in code}
    B -->|Triggered| C[Abandon objective]
    C --> D[Fetch static crisis resources]
    D --> E[Render + log category only]
    E --> F([Stop])
    B -->|Not triggered| G[Minimize payload<br/>strip unneeded Tier 3]
    G --> H[Retrieve grounding content]
    H --> I[Generate]
    I --> J[Return with provenance]
```

Evaluation happens **before** generation. An unsafe response is never produced, rather than produced and filtered.

## Consent flow
```mermaid
sequenceDiagram
    participant U as User
    participant AU as Auth Service
    participant PG as PostgreSQL
    participant PR as Practitioner Service
    U->>AU: Grant access to practitioner
    AU->>PG: INSERT consent (append-only)
    PR->>AU: Verify consent before any read
    AU-->>PR: Allow / deny
    Note over PG: Revocation is a new row,<br/>never a deletion
```

## What must never appear in any flow
- Tier 3 data in a URL parameter or query string
- Tier 3 data in an application log, including error paths
- Crisis message content written to storage
- Health data sent to an external model provider without an explicit minimization pass

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
