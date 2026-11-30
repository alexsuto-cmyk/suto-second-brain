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

## Integrations (from Slack, 2026-11-30)

- **Aircall ↔ Salesforce:** integrated. Call recordings are linked from Salesforce records (#exec, Jan 2026). Contacts sync from Salesforce to Aircall (ticket 26370). Automated SMS (Funding Welcome on Closed-won, NSF texts) is triggered from Salesforce or database events.
- **Salesloft ↔ Salesforce:** integrated through the Salesloft Data Sync App (migrated July 2026). The Aug 2025 Salesloft OAuth breach briefly disabled the sync.
- Aircall is also used for some outbound calls (ticket 25043, "not dialing out").

## Aircall features in use

- Call recording, SMS (including automations), voice AI. AI Assist Pro is being evaluated.
- Gaps (Oliver, Oct 2026): no automated tagging or reporting on call issue types, and no automatic Salesforce case creation yet.

## In flight (Nov 2026)

- Sales is looking for a dialer and SMS tool that works with Salesforce Sales Engagement ("no native dialer"). Aircall is being tested. Superpanel is also in the mix for Anton's team.

## Open questions

- [ ] Is Sales moving from Salesloft to Salesforce Sales Engagement?
- [ ] Which Salesforce objects Aircall writes to (Task? Case?). Couldn't check because the Salesforce API session was invalid.
- [ ] Owners/admins: Aircall – Oliver Paines and Lindce Varghese; Salesforce/Salesloft – Janet Leung (to confirm).
