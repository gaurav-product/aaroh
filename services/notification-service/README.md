# Notification Service
**Owner:** Engineering · **Store:** MongoDB · **Status:** Not started

## Purpose
Reminders and non-crisis messaging.

## Responsibilities
- Practice reminders
- Check-in prompts
- Appointment notifications

## Constraints
- **Never used for crisis follow-up.** The crisis protocol explicitly does not pursue a user.
- Notification content must not contain Tier 3 data — a lock-screen preview is not a private channel.
- Frequency caps required. Aaroh's north star metric deliberately avoids engagement; notifications must not quietly optimize for it.

## Not this service's job
Crisis communication of any kind.

## Related
- [`services/README.md`](../README.md)
- [`docs/engineering/architecture/system-architecture.md`](../../docs/engineering/architecture/system-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
