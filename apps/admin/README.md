# Admin Console
**Owner:** Engineering + Operations · **Status:** Not started

## Purpose
Internal operations surface: content management, practitioner onboarding, incident review.

## ⚠️ The main risk in this application
An admin console is where "convenient access to everything" quietly becomes standing access to users' health records. Aaroh's data classification forbids that.

**Requirements:**
- **No standing access to Tier 3 data**, including for engineers. Access is audited and time-limited.
- Every Tier 3 read is logged with the accessing identity and a stated reason.
- Content publishing routes through clinical review — the console must not allow content to go live without it.
- Crisis resource edits require a second reviewer. A typo in a helpline number is a P0.

## Functions
- Wellness content library management
- Practitioner onboarding and credential records
- Incident review (escalation counts and categories — never message content)
- Feature flag administration, including the payments gate

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
