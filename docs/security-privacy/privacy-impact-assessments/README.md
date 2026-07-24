# Privacy Impact Assessments
**Owner:** Security + Product · **Status:** None conducted

## Purpose
A per-feature assessment of privacy impact, conducted **before** the feature is built.

## When one is required
Any feature that collects new personal data, changes how existing data is used, shares data with a third party, or changes retention. In practice, most Aaroh features.

## Required sections
1. What data is collected, and its classification tier
2. Why each field is necessary — the strongest privacy control is not collecting the data
3. Who can access it, and under what authorization
4. Retention period and deletion mechanism
5. Third parties involved
6. What the user is told, and when they are told it
7. What a user can do to revoke or delete

## Standing note
`BLOCKED:` retention periods require legal review under India's DPDP Act — citation tracker item 5.9. A PIA can be drafted before that clears, but its retention section stays open.

## First PIAs needed
Onboarding and consent · Health logging · AI conversation (the external model call is the highest-exposure path) · Practitioner access · Payments (gated on M3)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
