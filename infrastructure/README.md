# Infrastructure
**Owner:** DevOps · **Status:** Not provisioned

## Purpose
Everything needed to run Aaroh: infrastructure as code, containers, orchestration, and pipelines.

| Path | Contents |
|---|---|
| [`terraform/`](./terraform) | Cloud resources as code |
| [`docker/`](./docker) | Service container definitions |
| [`kubernetes/`](./kubernetes) | Orchestration manifests |
| [`ci-cd/`](./ci-cd) | Pipeline configuration and deploy scripts |

## Non-negotiables
1. **No secrets in this repository.** Ever. A secret in a commit is a P0 requiring immediate rotation, not just deletion.
2. All infrastructure is code. No console-only changes — an undocumented production resource is a resource nobody can rebuild at 3am.
3. **The crisis path must survive infrastructure failure.** Static crisis resources ship in client bundles precisely so no deployment problem can leave a distressed user with nothing.
4. Production deploys are gated — see [`cd-production.yml`](../.github/workflows/cd-production.yml). That gate is deliberate.

## Data residency
`ASSUMPTION — VALIDATION REQUIRED:` health data for Indian users likely needs to remain in India under the DPDP Act. This determines region selection and must be confirmed before provisioning anything. Citation tracker item 5.9.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
