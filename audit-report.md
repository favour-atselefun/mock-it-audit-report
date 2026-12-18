# Internal IT Audit Report — Northbridge Components Ltd (fictional)

**Status:** Mock audit for portfolio purposes. The organisation, people,
evidence and dates are fictional. No real audit opinion is expressed.

| | |
| --- | --- |
| Audit area | IT general controls & information security |
| Period covered | 1 August – 31 October 2026 (fictional) |
| Criteria | ISO/IEC 27001:2022 Annex A themes; NIST CSF 2.0 functions |
| Prepared by | Favour Gbubemi Atselefun (mock exercise) |
| Overall opinion | **Limited assurance** — core controls exist but operate inconsistently; remediation required before customer assurance review |

## Executive summary
Northbridge (fictional, 85 staff) has the foundations of a sensible control
environment: MFA on email, endpoint protection, a documented backup routine
and an incident log. However, testing found that several controls do not
operate consistently in practice. Leavers retained access in 3 of 10 sampled
cases, backups had not had a successful full restore test in over a year, and
High-severity incidents were not always escalated. None of the findings
require large spend; they require ownership, routine and evidence. Seven
findings are raised: 1 High, 4 Medium, 2 Low.

## Scope and approach
In scope: identity and access management, privileged and supplier access,
endpoint protection and patching, backup and recovery, logging and incident
response, security awareness, and asset inventory. Out of scope: financial
audit, physical security beyond server-room access, and application code
review of the customer portal.

Approach: document inspection (policies, configurations, registers),
sample-based testing (10 leavers, 10 joiners, 15 incidents, 20 endpoints),
and interviews with IT, HR and Finance leads. Risk ratings use likelihood ×
impact (High / Medium / Low) with rationale stated per finding.

---

## Findings

### F-01 — Leavers retain system access (High)
- **Criteria:** ISO 27001 A.5.18 (access rights), A.6.5 (termination responsibilities); NIST PR.AA.
- **Condition:** In a sample of 10 leavers (Aug–Oct 2026), 3 accounts remained enabled 14–41 days after leaving, including one with access to the finance share.
- **Cause:** Leaver process relies on a manager emailing IT; no HR-triggered checklist or periodic access review.
- **Consequence:** Former staff could access customer drawings and pricing; customer assurance failure; data-protection exposure.
- **Recommendation:** HR-triggered leaver checklist with same-day disablement, monthly enabled-account review against HR records, and quarterly access recertification for finance/customer data.
- **Management action / owner / due:** Implement checklist and first recertification — IT Lead with HR — 31 January 2027.

### F-02 — Backups run but restores are untested (Medium)
- **Criteria:** ISO 27001 A.8.13 (information backup); NIST PR.DS, RC.RP.
- **Condition:** Nightly backups report success, but the last documented full restore test was 14 months ago; one sampled restore of a single folder took two days due to unclear procedure.
- **Cause:** Backup success is monitored; recovery is assumed.
- **Consequence:** Ransomware or server failure could mean extended outage despite "successful" backups.
- **Recommendation:** Quarterly restore tests (file, mailbox, full server image), documented recovery runbook, and one offline/immutable copy.
- **Management action / owner / due:** First restore test and runbook — IT Lead — 28 February 2027.

### F-03 — Shared administrator account in daily use (Medium)
- **Criteria:** ISO 27001 A.5.15/A.8.2 (access control, privileged access); NIST PR.AA.
- **Condition:** A single shared local-admin account is used by three IT/support staff; actions cannot be attributed to an individual.
- **Cause:** Convenience; no individual admin accounts provisioned.
- **Consequence:** No accountability, weakens incident investigation and audit trail.
- **Recommendation:** Individual named admin accounts, shared account disabled or vaulted for break-glass only, privileged actions logged and reviewed.
- **Management action / owner / due:** Provision named accounts, vault shared credential — IT Lead — 31 January 2027.

### F-04 — Patch lag on endpoints and one internet-facing service (Medium)
- **Criteria:** ISO 27001 A.8.8 (technical vulnerabilities); NIST ID.RA, PR.PS.
- **Condition:** Of 20 sampled endpoints, 6 were >30 days behind on OS security updates; the customer-portal server was two patch cycles behind.
- **Cause:** Updates rely on users restarting; no compliance reporting or maintenance window for the portal.
- **Consequence:** Known vulnerabilities remain exploitable, including on an internet-facing system.
- **Recommendation:** Managed update policy with deadlines and restart enforcement, monthly patch-compliance report, agreed portal maintenance window.
- **Management action / owner / due:** Policy and first compliance report — IT Lead — 28 February 2027.

### F-05 — Incident escalation inconsistent for High-severity incidents (Medium)
- **Criteria:** ISO 27001 A.5.24–A.5.26 (incident management); NIST DE.AE, RS.MA.
- **Condition:** In a sample of 15 incidents, 2 High-severity incidents showed no escalation record or management notification.
- **Cause:** Escalation depends on individual judgement; no mandatory field or exception report.
- **Consequence:** Serious incidents may not get timely decisions, resources or customer/regulator notification.
- **Recommendation:** Mandatory escalation flag for High/Critical, weekly exception report to the operations director, incident-response runbook tested by tabletop exercise.
- **Management action / owner / due:** Flag, report and tabletop — Operations Director with IT Lead — 31 March 2027.

### F-06 — Supplier remote access always-on, no MFA evidence (Low)
- **Criteria:** ISO 27001 A.5.19–A.5.22 (supplier relationships); NIST PR.AA, GV.SC.
- **Condition:** A machinery supplier has always-on remote access to one production PC; MFA could not be evidenced.
- **Cause:** Access granted for a past project and never reviewed.
- **Consequence:** Third-party route into the network without current business need or strong authentication.
- **Recommendation:** Time-bound, approved-on-request access with MFA; quarterly supplier-access review.
- **Management action / owner / due:** Convert to on-request access — IT Lead — 31 January 2027.

### F-07 — Asset inventory incomplete (Low)
- **Criteria:** ISO 27001 A.5.9 (inventory of assets); NIST ID.AM.
- **Condition:** Inventory missing an estimated 10% of endpoints, including two laptops issued in the period; owners not recorded for shared devices.
- **Cause:** Inventory updated manually at purchase, not at issue/return.
- **Consequence:** Patching, encryption and leaver-recovery controls cannot be assured over unknown assets.
- **Recommendation:** Reconcile inventory to endpoint-protection and purchasing records; record owner at issue; quarterly spot checks.
- **Management action / owner / due:** Reconciliation complete — IT Support — 28 February 2027.

## Positive observations
MFA enforced on email and remote access for staff; endpoint protection
deployed and reporting; incident log maintained with severity ratings;
security awareness training completion tracked. These foundations make the
remediation above achievable within one quarter.

## Overall opinion and follow-up
**Limited assurance.** Controls are designed adequately in most areas but do
not yet operate consistently, particularly around leavers, recovery testing
and escalation. Management actions are summarised in
`management-action-plan.md`; I recommend follow-up re-testing of F-01 and
F-05 within 30 days of their due dates, sampling fresh cases rather than
accepting screenshots as evidence.
