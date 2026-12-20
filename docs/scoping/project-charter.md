# Project charter — CyberAudit360

> Version 1.0 — 2026-12-20 — Status: validated by Maria (project owner)

## Problem

In most organizations, the information needed for an IT audit is scattered across spreadsheets,
documents, screenshots, e-mails and action lists. This makes it hard to see the overall risk level,
to trace decisions (who decided what, based on which evidence) and to follow up corrective actions.

## Goal

Build a secure, multi-organization, traceable web application to run IT audit engagements and manage
the related risks, from scoping the mission to following up recommendations.

## Target users

| Profile | What they expect from the tool |
|---|---|
| Audit manager | Create missions, assign the team, approve findings and the report |
| Auditor | Assess controls, upload evidence, write findings and risks |
| Action owner (business, IT) | See assigned actions and prove they are done |
| CISO, risk management, executives | View dashboards and reports |
| Organization administrator | Manage members and roles within their organization |

## Main features (V1)

1. Organizations strictly isolated from one another, users and roles.
2. Audit missions: objective, scope, criteria, dates, team, lifecycle.
3. Asset inventory with owner, criticality and dependencies (manual entry and CSV import).
4. Control library, control assessments, findings and private evidence.
5. Risk register with a 5×5 matrix (inherent, residual and target risk) and a versioned methodology.
6. Risk treatment and action plan (owner, due date, status, proof of completion).
7. Dashboard and KPIs, comments, due-date notifications.
8. Audit log of sensitive actions and PDF report.
9. Methodology assistant (chatbot) with no access to organization data.

## Demo context

**Nordalys Bank**, a **fictitious** retail bank. Demo mission: audit of privileged access management on
the core banking system. All data (names, assets, people) is invented.

## Limits and assumptions

- The scoring method is an internal teaching method, versioned, to be approved by the audit manager.
- Frameworks are not assumed to apply: the auditor selects the relevant criteria.
- The report supports decision-making. It is neither a legal opinion nor a certification.
- Attachments are limited in size and type; executables are rejected.
- No real data, secrets or credentials in the repository or the demo.

## Success criteria

| Criterion | How it is verified |
|---|---|
| Tenant isolation | Automated tests: a user of organization A can neither read nor modify anything in B |
| Server-side permissions | Automated tests per role (allowed / denied) |
| Traceability | Every sensitive action writes a dated, attributed audit log entry |
| End-to-end flow | Demo: mission → assets → controls → findings → risks → actions → PDF report |
| Explainable scores | Every risk score shows the rule and methodology version used |
| Operability | `docker compose up` starts the app; backup and restore are tested |

## Schedule

Sunday 20 to Saturday 26 December 2026, in 9 milestones (M0 to M8). See the GitHub milestones.
