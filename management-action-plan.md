# Management action plan — Northbridge Components Ltd (fictional)

Agreed in response to the mock audit in `audit-report.md`. Owners and dates
are fictional and illustrate how findings become tracked remediation.

| ID | Action | Owner | Due | Evidence of completion | Re-test |
| --- | --- | --- | --- | --- | --- |
| F-01 | HR-triggered leaver checklist; same-day disablement; monthly enabled-account review; first quarterly recertification for finance/customer data | IT Lead with HR | 31 Jan 2027 | Checklist in use; review sign-offs; recertification record | Sample next 10 leavers; confirm disablement within 1 business day |
| F-02 | Quarterly restore tests (file, mailbox, server image); recovery runbook; offline/immutable backup copy | IT Lead | 28 Feb 2027 | Restore test log with timings; runbook; backup configuration | Witness or re-perform one restore |
| F-03 | Named admin accounts for support staff; shared account vaulted for break-glass; privileged-action logging reviewed weekly | IT Lead | 31 Jan 2027 | Account list; vault record; review log | Inspect logs for shared-account use |
| F-04 | Managed update policy with deadlines; monthly patch-compliance report; portal maintenance window agreed | IT Lead | 28 Feb 2027 | Policy; first compliance report ≥95% within 30 days | Sample 20 endpoints again |
| F-05 | Mandatory escalation flag for High/Critical incidents; weekly exception report; tabletop exercise | Operations Director with IT Lead | 31 Mar 2027 | Ticketing configuration; exception reports; tabletop notes | Sample next 15 incidents for escalation evidence |
| F-06 | Supplier access converted to approved-on-request with MFA; quarterly supplier-access review | IT Lead | 31 Jan 2027 | Access configuration; approval records | Inspect access log for unapproved sessions |
| F-07 | Asset inventory reconciled to endpoint-protection and purchasing records; owner recorded at issue | IT Support | 28 Feb 2027 | Reconciled inventory; spot-check record | Physical sample of 15 assets |

## Tracking rhythm
- **Weekly:** IT Lead updates the findings register (`findings-register.csv`); overdue actions escalate to the Operations Director.
- **Monthly:** One-page progress summary to management: actions closed, overdue, residual risk.
- **At due date + 30 days:** Independent re-test of High/Medium findings using fresh samples — evidence of operating effectiveness, not screenshots of intent.
- **Closure rule:** A finding closes only when the control has operated for a full cycle (e.g. one month of leaver reviews) and re-testing passes. Otherwise it stays open with a revised date agreed by management.

## Residual risk statement
Until F-01 and F-02 close, management accepts a temporarily elevated risk of
unauthorised access by former staff and of extended outage after a major
incident. Compensating measures in the interim: weekly manual leaver check by
IT and HR, and an immediate single-folder restore test to validate backup
integrity ahead of the full programme.
