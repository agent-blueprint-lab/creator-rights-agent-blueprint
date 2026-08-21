# Workflow

## States

| State | Purpose |
|---|---|
| `INTAKE` | Identify goal and supported work category |
| `DETAILS` | Collect minimum work, applicant, and rights-holder claims |
| `DRAFT` | Persist a versioned case draft |
| `DECLARATION` | Generate and confirm a user declaration |
| `MATERIAL_PLAN` | Build a category-specific creation-stage checklist |
| `MATERIAL_BINDING` | Receive, validate, and bind user-selected materials |
| `ESTIMATE` | Calculate cost inputs with a deterministic tool |
| `PREVIEW` | Display every field, material, declaration, and estimate |
| `SUBMIT` | Call a provider adapter after explicit confirmation |
| `DELIVER` | Return real receipt and artifact metadata |
| `HANDOFF` | Escalate ambiguity, conflict, or unsupported cases |

## Confirmation model

Confirmation is scoped to a `draft_version`. Any change to a material, rights-holder claim, declaration, or cost input invalidates prior confirmation.

## Adapter unavailable

If no real provider adapter is configured:

- preserve the local draft if the user consented;
- mark status as `adapter_unavailable`;
- do not charge;
- do not claim submission;
- do not invent a certificate or receipt;
- provide an exportable readiness summary.

## Material handling

The model may classify material metadata, but the backend is responsible for file type validation, malware scanning, size checks, hashing, encrypted storage, and access control. The model must not infer ownership merely from possession of a file.
