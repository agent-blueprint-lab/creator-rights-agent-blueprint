# Creator Rights Agent Blueprint

English | [简体中文](README.zh-CN.md)

A platform-neutral reference design for a conversational workflow that helps creators organize authorship claims, version history, supporting materials, consent, and submission readiness.

This repository is a technical blueprint. It does **not** register rights, issue certificates, verify ownership, connect to a real provider, or provide legal advice.

## Reference flow

1. Identify the creator's goal and work category.
2. Collect the minimum claim and rights-holder information.
3. Create a versioned draft.
4. Generate a user-reviewable declaration.
5. Build a work-specific creation-stage checklist.
6. Receive and bind materials inside the conversation workflow.
7. Estimate cost inputs through a deterministic tool.
8. Preview every submission field.
9. Require explicit confirmation before submission.
10. Deliver only real backend results.

## Repository map

- `docs/architecture.md`: separation of model, policy, storage, and adapters.
- `docs/workflow.md`: state machine and confirmation boundaries.
- `prompts/system-policy.md`: minimal orchestration policy.
- `schemas/rights-case.schema.json`: portable case schema.
- `schemas/material.schema.json`: material metadata and binding schema.
- `examples/demo-case.json`: synthetic literary-work example.
- `tests/scenarios.md`: functional and safety test set.

Chinese translations are available through `README.zh-CN.md` and the linked `*.zh-CN.md` documents. JSON Schema field names remain in English so implementations use one stable contract.

## Design principles

- A claim is user-provided information, not a verified legal conclusion.
- Uploaded content is never treated as proof of ownership by the model alone.
- Draft creation, material binding, pricing, submission, and delivery are backend tools.
- Submission requires a complete preview and explicit confirmation tied to a version.
- Demo mode never invents a certificate, digest, submission receipt, or status.
- Sensitive files are minimized, encrypted, access-controlled, and retention-limited in production.

## Non-goals

- Legal advice, dispute resolution, or infringement determination.
- Automatic publication of a user's private work.
- Training a model on uploaded creative content without separate explicit consent.
- Connecting to a specific rights registry or certification provider.

## License

MIT. See `LICENSE`.
