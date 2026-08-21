# Architecture

```mermaid
flowchart LR
    U[Creator] --> UI[Conversation UI]
    UI --> G[Agent Gateway]
    G --> O[Case Orchestrator]
    O --> S[Session and Draft Store]
    O --> P[Policy and Consent Gate]
    O --> M[Material Service]
    O --> C[Deterministic Cost Tool]
    O --> A[Provider Adapter Interface]
    M --> B[Encrypted Object Store]
    A --> D[Delivery Manifest]
    P -. controls .-> A
    D --> UI
    O --> L[Audit Log]
```

## Separation of responsibility

- The model extracts candidate fields, asks focused questions, drafts summaries, and requests tools.
- The orchestrator owns state transitions and versioning.
- The policy gate validates consent, required fields, risk flags, and adapter permissions.
- The material service scans, fingerprints, stores, and binds files without exposing raw contents unnecessarily.
- Provider adapters are replaceable and return normalized results.
- The delivery layer displays only verified backend status.

## Privacy boundary

Creative works can contain unpublished and commercially sensitive material. A production deployment should use data minimization, encryption, scoped access, malware scanning, retention controls, deletion workflows, and explicit model-training opt-out by default.
