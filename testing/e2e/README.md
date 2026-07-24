# End-to-End Tests
**Owner:** QA + Engineering

## Purpose
Full user journeys against a running system.

## Journeys to cover
1. Onboarding through first check-in
2. Check-in → pattern surfaced → recommendation → practitioner suggestion
3. **Crisis input → escalation → resources rendered.** Highest priority.
4. **Crisis input with the AI orchestrator unavailable → static resources still render.**
5. Practitioner consent grant → practitioner access → revocation → access denied

## Rule
Journey 3 and 4 run on every deploy to every environment, including production smoke tests. If they cannot run safely against production, the architecture is wrong.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
