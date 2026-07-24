# Terraform
**Owner:** DevOps

## Purpose
Cloud resources defined as code.

## Conventions
- One module per logical grouping (networking, data stores, compute)
- Separate state per environment; never share state between staging and production
- `*.tfvars` are gitignored; commit `*.tfvars.example` instead
- Every resource tagged with environment and data tier

## Blocked
Region and provider selection is **BLOCKED** on the data-residency question in [`infrastructure/README.md`](../README.md). Provisioning in the wrong region is expensive to undo.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
