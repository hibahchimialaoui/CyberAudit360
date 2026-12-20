# Glossary — IT audit and risk management

> Each term has a plain definition, its French equivalent and an example at **Nordalys Bank** (fictitious).
> This vocabulary is used consistently in the application, the documentation and the report.

## Actors and framework

| Term | French | Definition | Example |
|---|---|---|---|
| **IT audit** | Audit SI | Structured process that collects and examines information to assess whether a system meets defined criteria. | Audit of privileged access to the core banking system. |
| **GRC** | GRC | Governance, Risk and Compliance: practices to steer obligations, risks and controls. | The risk committee reviews the IT risk register every quarter. |
| **Audit sponsor** | Commanditaire | Person or body that requests the audit and receives the report. | Nordalys Bank's risk management department. |
| **Auditee** | Audité | Entity or person whose activity is examined. | The IT operations team. |
| **Audit mission (engagement)** | Mission d'audit | Bounded engagement: objective, scope, criteria, team, dates, deliverables. | "Privileged access 2026", 5–23 January. |
| **Scope** | Périmètre | What is examined (systems, processes, sites, period) and what is not. | Admin accounts on core banking, directory and databases, over 12 months. |
| **Criterion** | Critère | Rule or requirement the observed situation is compared against. | "Admin rights are reviewed every quarter" (internal policy). |
| **Framework** | Référentiel | Organized set of criteria (standard, policy, good-practice framework). | ISO/IEC 27002, internal security policy. |

## What we protect and what threatens it

| Term | French | Definition | Example |
|---|---|---|---|
| **Asset** | Actif | Anything of value to the organization. | Core banking, customer database, directory, access request procedure. |
| **Asset owner** | Propriétaire d'actif | Person accountable for the asset and its risk decisions. | Head of operations for core banking. |
| **Criticality** | Criticité | Importance of the asset to the business (often based on availability, integrity, confidentiality). | Core banking: criticality 5/5. |
| **Threat** | Menace | Potential cause of an unwanted event. | A malicious administrator, phishing, a power outage. |
| **Vulnerability** | Vulnérabilité | Weakness that can be exploited or trigger an incident. | Admin accounts never reviewed, a shared account. |

## Risk

| Term | French | Definition | Example |
|---|---|---|---|
| **Risk** | Risque | Effect of uncertainty on objectives; here, a scenario rated by likelihood and impact. | Internal fraud through an unreviewed admin account. |
| **Risk scenario** | Scénario de risque | "Cause → event → consequences" story on an asset. | A former employee keeps admin access → changes limits → financial losses. |
| **Likelihood** | Vraisemblance | How likely the scenario is, rated 1 (rare) to 5 (almost certain). | 3 — possible. |
| **Impact** | Impact | Severity of consequences, rated 1 (negligible) to 5 (critical). | 5 — critical (losses, regulator, reputation). |
| **Score** | Score | Likelihood × impact, from 1 to 25. | 3 × 5 = 15. |
| **Level** | Niveau | Score band: low (1–4), moderate (5–9), high (10–16), critical (17–25). | 15 → high. |
| **Inherent risk** | Risque inhérent | Risk before considering existing controls. | 4 × 5 = 20, critical. |
| **Residual risk** | Risque résiduel | Risk remaining with current controls. | 3 × 5 = 15, high. |
| **Target risk** | Risque cible | Level aimed for after the treatment plan. | 2 × 5 = 10, high but accepted by management. |
| **Risk appetite** | Appétence au risque | Level of risk the organization is willing to take. | The bank accepts no critical risk on payments. |
| **Treatment** | Traitement | Decision on a risk: reduce, avoid, transfer/share or accept. | Reduce: quarterly access review + password vault. |
| **Risk acceptance** | Acceptation du risque | Formal decision to keep a risk, by an authorized person, justified, dated and with a review date. | The CRO accepts a moderate risk for 6 months. |

## Controls and evidence

| Term | French | Definition | Example |
|---|---|---|---|
| **Control** | Contrôle | Measure that reduces a risk or checks compliance with a requirement. | Quarterly admin account review, MFA. |
| **Preventive / detective / corrective control** | Contrôle préventif / détectif / correctif | Prevents the incident / detects it / limits its effects. | MFA / alert on night-time admin login / backup restore. |
| **Control assessment** | Évaluation de contrôle | Test of a control with a method and a conclusion: compliant, partially compliant, non-compliant, not assessed, not applicable. | Access review: partially compliant (2 quarters out of 4). |
| **Design / operating effectiveness test** | Test de conception / d'efficacité | Is the control well designed? / Does it actually work over time? | The procedure exists (design) but is not applied (effectiveness). |
| **Evidence** | Preuve | Verifiable information kept to support a conclusion. | Dated minutes of the review, redacted configuration extract. |
| **Sampling** | Échantillonnage | Testing a representative subset instead of the whole population. | 25 admin accounts picked at random out of 180. |
| **Finding** | Constat | What the auditor observed when comparing the situation to the criterion, backed by evidence. | "7 of 25 admin accounts belong to people who have left." |
| **Non-conformity** | Non-conformité | Demonstrated gap against an applicable requirement. | Quarterly review not performed in Q2 and Q3. |
| **Recommendation** | Recommandation | Proposed action to fix a weakness or reduce a risk. | Automate account deactivation when HR records a departure. |

## Follow-up and reporting

| Term | French | Definition | Example |
|---|---|---|---|
| **Action plan** | Plan d'action | Decided actions, with owner, due date and status. | 4 actions, due by 2027-03-31. |
| **Proof of completion** | Preuve de réalisation | Item showing an action is done. | Directory export after clean-up. |
| **KPI** | Indicateur | Measure defined by a formula and tracked over time. | % overdue actions = overdue actions / open actions. |
| **Audit log (audit trail)** | Journal d'audit (piste d'audit) | Time-stamped, attributed, tamper-resistant record of sensitive actions. | "01/12 14:03, A. Benali changed the score of risk R-07." |
| **Closing meeting** | Restitution | Presentation of results to auditees, validation of facts, record of disagreements. | Closing meeting with the CISO and operations. |
| **Audit report** | Rapport d'audit | Final document: scope, method, results, limits, recommendations, action plan. | PDF report generated by CyberAudit360. |

## Technical terms used in the project

| Term | French | Definition |
|---|---|---|
| **Multi-tenant** | Multi-tenant | Several organizations (tenants) share the same application with strictly isolated data. |
| **RBAC** | RBAC | Role-based access control: permissions depend on the user's role in the organization. |
| **Segregation of duties** | Séparation des tâches | The same person must not both perform and approve the same action. |
