# V1 scope — MoSCoW prioritization

> Must = essential · Should = important · Could = nice to have · Won't = excluded from V1, by decision.

| Priority | Feature | Milestone |
|---|---|---|
| Must | Authentication, protected sessions | M1 |
| Must | Isolated organizations (multi-tenant), members and roles | M1, M2 |
| Must | Audit missions and their lifecycle | M2 |
| Must | Asset inventory | M3 |
| Must | Risk register, 5×5 matrix, versioned methodology | M5 |
| Must | Risk treatment and action plan | M6 |
| Must | Audit log | M1 → M7 |
| Must | PDF report | M7 |
| Should | Control library, assessments, findings, private evidence | M4 |
| Should | Comments and due-date notifications | M6 |
| Should | Advanced dashboard and KPIs | M7 |
| Could | CSV asset import | M3 |
| Could | Framework templates, comparative history | M4, M7 |
| Could | Methodology assistant (chatbot, local knowledge base or Ollama) | M7 |
| Won't | Built-in penetration testing | — |
| Won't | Automated vulnerability scanner | — |
| Won't | AI that decides the risk level | — |
| Won't | Automated certification | — |

## Why these exclusions

- **Built-in pentesting:** a different activity from auditing (exploiting weaknesses), which requires a
  legal framework and formal authorization. The tool organizes the audit; it does not test systems.
- **Automated scanner:** specialized tools already exist; the app records findings entered and backed by
  evidence from the auditor instead of duplicating them.
- **AI deciding the risk level:** contradicts the human-validation principle. Every score must be
  explainable (who, based on which evidence, with which rule). The chatbot is only a methodology helper.
- **Automated certification:** only an accredited body can certify. The report supports decisions; it
  attests nothing.

If the schedule slips, features are dropped in this order: advanced CSV import, then e-mail
notifications, then the chatbot. Never dropped: tenant isolation, permission tests and the PDF report.
