# Mock IT Audit Report

A complete, interview-ready mock audit: scope, criteria, evidence approach, seven findings with risk ratings, and a management action plan — for a fictional SME.

> **Honesty note:** Northbridge Components Ltd is **fictional**, and every finding, date and name in this repository is invented to demonstrate audit method. This is not client work and not a real audit opinion. It builds on my MSc Cyber Security studies at UCLan (to May 2027), BSc Software Engineering (Babcock University), incident documentation experience at Milaha, Qatar (50+ incidents tracked, Jan–Jun 2024), and my ISO 27001 / NIST CSF portfolio projects.

## Scenario
Northbridge Components Ltd is a fictional 85-person manufacturing SME in Lancashire. It holds customer drawings, supplier pricing and employee payroll data, sells through a customer portal, and is being asked by a large customer to evidence its information security controls. Management commissions an internal IT audit to find the gaps before the customer does.

## Method
1. **Scope and criteria first.** Agree what is in scope (identity and access, endpoint and patching, backup and recovery, logging and incident response, supplier access, awareness, asset management) and assess against ISO/IEC 27001:2022 Annex A themes and NIST CSF 2.0 functions — criteria an auditor can point to, not personal opinion.
2. **Evidence over assertion.** For each control: inspect the configuration or record, sample real cases (joiners/leavers, restore tests, incident tickets), and interview the owner. A policy that exists but does not operate is a finding, not a pass.
3. **Rate risk consistently.** Likelihood × impact, with rationale, so management can prioritise.
4. **Write findings that can be acted on.** Condition, criteria, cause, consequence, recommendation — plus owner and due date agreed with management.
5. **Follow up.** A management action plan with dates, and a re-test plan to verify fixes actually operate.

## Artefacts
| File | What it shows |
| --- | --- |
| [`audit-report.md`](audit-report.md) | Full mock report: executive summary, scope, criteria, approach, 7 findings, overall opinion |
| [`findings-register.csv`](findings-register.csv) | The same findings as a trackable register |
| [`management-action-plan.md`](management-action-plan.md) | Agreed actions, owners, due dates and follow-up/re-test approach |

## What I learned
- Auditing is mostly disciplined curiosity: every "we do X" needs a "show me", and sampling is how you show it fairly.
- The most common SME gaps are unglamorous — leavers' access, untested backups, shared accounts, patch lag. They are also the ones attackers use.
- A finding without an owner and a date is just an observation. The action plan is where audit creates value.
- Tone matters: report the control gap, not blame. Management fixes what it understands and owns.

## How this maps to roles
- **IT Audit (graduate):** scoping, criteria, evidence sampling, finding writing, follow-up.
- **GRC Analyst:** risk rating, control mapping to ISO 27001/NIST CSF, remediation tracking.
- **Information Security:** prioritising fixes by risk rather than by noise.
