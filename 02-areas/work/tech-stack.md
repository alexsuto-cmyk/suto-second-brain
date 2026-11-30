---
type: area
status: active
updated: 2026-11-30
tags: [systems, tools, crm, telephony, sales]
---

# Tech stack — customer-facing systems

| System | Category | Used by | Purpose |
|---|---|---|---|
| **Salesforce** | CRM | Company-wide | System of record for customers and accounts. |
| **Aircall** | Inbound telephony | Support, Collections | Handles inbound customer calls. |
| **Salesloft** | Sales engagement | Sales | Outbound cadence work. |

## Notes

- Salesforce is the hub; Aircall and Salesloft activity presumably syncs into it (to confirm).
- Aircall = inbound (Support + Collections). Salesloft = outbound (Sales cadences).

## Open questions

- [ ] Are Aircall calls logged to Salesforce automatically? To which objects (Task, Case, Account)?
- [ ] Does Collections use any outbound dialer, or only Aircall?
- [ ] Which Salesloft activities sync back to Salesforce?
- [ ] Owners/admins for each system.
