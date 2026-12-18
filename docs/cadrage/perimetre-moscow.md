# Périmètre V1 — priorisation MoSCoW

> Must = indispensable · Should = important · Could = bonus · Won't = exclu de la V1, par décision.

| Priorité | Fonctionnalité | Milestone |
|---|---|---|
| Must | Authentification, sessions protégées | M1 |
| Must | Organisations isolées (multi-tenant), membres et rôles | M1, M2 |
| Must | Missions d'audit et leur cycle de vie | M2 |
| Must | Inventaire des actifs | M3 |
| Must | Registre des risques, matrice 5×5, méthode versionnée | M5 |
| Must | Traitement des risques et plan d'action | M6 |
| Must | Journal d'audit | M1 → M7 |
| Must | Rapport PDF | M7 |
| Should | Bibliothèque de contrôles, évaluations, constats, preuves privées | M4 |
| Should | Commentaires et notifications d'échéance | M6 |
| Should | Tableau de bord avancé et indicateurs (KPI) | M7 |
| Could | Import CSV des actifs | M3 |
| Could | Modèles de référentiels, historique comparatif | M4, M7 |
| Could | Assistant méthodologique (chatbot, base locale ou Ollama) | M7 |
| Won't | Pentest intégré | — |
| Won't | Scanner automatique de vulnérabilités | — |
| Won't | IA qui décide du niveau de risque | — |
| Won't | Certification automatique | — |

## Pourquoi ces exclusions

- **Pentest intégré :** c'est une autre activité que l'audit (exploiter des failles), qui exige un cadre
  légal et des autorisations formelles. L'outil organise l'audit, il ne teste pas les systèmes.
- **Scanner automatique :** des outils spécialisés existent ; l'application reçoit des constats saisis et
  prouvés par l'auditeur au lieu de dupliquer ces outils.
- **IA qui décide du risque :** contraire au principe de validation humaine. Chaque score doit être
  explicable (qui, sur quelle preuve, selon quelle règle). Le chatbot reste un aide méthodologique.
- **Certification automatique :** seul un organisme habilité certifie. Le rapport aide à décider ; il
  n'atteste de rien.

Ordre de sacrifice si le planning glisse : import CSV avancé, puis notifications e-mail, puis chatbot.
Ne sont jamais sacrifiés : l'isolation des organisations, les tests de permissions et le rapport PDF.
