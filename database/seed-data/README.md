# Seed Data
**Owner:** Engineering

## Purpose
Synthetic data for local development and testing.

## Hard rule
**Synthetic only.** Not real user data, and not anonymized real data — anonymization of health records is notoriously reversible when combined with other datasets, and a seed file is the least controlled artifact in the repository.

## Contents
- Synthetic user profiles
- Synthetic health logs spanning enough range to exercise the Healing Score, including the below-threshold case where **no score** should be produced
- A copy of the real content library and crisis resources (Tier 0 — safe)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
