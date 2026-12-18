# Glossaire de l'audit SI et de la gestion des risques

> Chaque terme a une définition simple et un exemple chez **Nordalys Banque** (banque fictive).
> Ce vocabulaire est utilisé tel quel dans l'application, la documentation et le rapport.

## Les acteurs et le cadre

| Terme | Définition | Exemple |
|---|---|---|
| **Audit SI** | Démarche structurée qui collecte et examine des informations pour évaluer si un système respecte des critères définis. | Audit de la gestion des accès privilégiés au core banking. |
| **GRC** | Gouvernance, Risque, Conformité : pratiques pour piloter obligations, risques et contrôles. | Le comité des risques suit le registre des risques SI chaque trimestre. |
| **Commanditaire** | Personne ou instance qui demande l'audit et reçoit le rapport. | La direction des risques de Nordalys Banque. |
| **Audité** | Entité ou personne dont l'activité est examinée. | L'équipe d'exploitation informatique. |
| **Mission d'audit** | Intervention délimitée : objectif, périmètre, critères, équipe, dates, livrables. | « Accès privilégiés 2026 », du 5 au 23 janvier. |
| **Périmètre** | Ce qui est examiné (systèmes, processus, sites, période) et ce qui ne l'est pas. | Comptes admin du core banking, de l'annuaire et des bases, sur 12 mois. |
| **Critère** | Règle ou exigence à laquelle on compare la situation observée. | « Les droits admin sont revus chaque trimestre » (politique interne). |
| **Référentiel** | Ensemble organisé de critères (norme, politique, cadre de bonnes pratiques). | ISO/IEC 27002, politique de sécurité interne. |

## Ce qu'on protège et ce qui menace

| Terme | Définition | Exemple |
|---|---|---|
| **Actif** | Élément qui a de la valeur pour l'organisation. | Le core banking, la base clients, l'annuaire, la procédure d'habilitation. |
| **Propriétaire d'actif** | Personne responsable de l'actif et des décisions de risque le concernant. | Le directeur des opérations pour le core banking. |
| **Criticité** | Importance de l'actif pour l'activité (souvent selon disponibilité, intégrité, confidentialité). | Core banking : criticité 5/5. |
| **Menace** | Cause potentielle d'un événement indésirable. | Un administrateur malveillant, un hameçonnage, une panne. |
| **Vulnérabilité** | Faiblesse qui peut être exploitée ou déclencher un incident. | Des comptes admin jamais revus, un compte partagé. |

## Le risque

| Terme | Définition | Exemple |
|---|---|---|
| **Risque** | Effet de l'incertitude sur les objectifs ; ici, un scénario évalué par sa vraisemblance et son impact. | Fraude interne via un compte admin non revu. |
| **Scénario de risque** | Récit « cause → événement → conséquences » sur un actif. | Un ex-employé garde un accès admin → modifie des plafonds → pertes financières. |
| **Vraisemblance** | Chance que le scénario se produise, notée de 1 (rare) à 5 (très probable). | 3 — possible. |
| **Impact** | Gravité des conséquences, notée de 1 (négligeable) à 5 (critique). | 5 — critique (pertes, régulateur, réputation). |
| **Score** | Vraisemblance × impact, de 1 à 25. | 3 × 5 = 15. |
| **Niveau** | Classe du score : faible (1-4), modéré (5-9), élevé (10-16), critique (17-25). | 15 → élevé. |
| **Risque inhérent** | Risque avant prise en compte des contrôles existants. | 4 × 5 = 20, critique. |
| **Risque résiduel** | Risque qui subsiste avec les contrôles en place. | 3 × 5 = 15, élevé. |
| **Risque cible** | Niveau visé après le plan de traitement. | 2 × 5 = 10, élevé mais acceptable par la direction. |
| **Appétence au risque** | Niveau de risque que l'organisation accepte de prendre. | La banque n'accepte aucun risque critique sur les paiements. |
| **Traitement** | Décision face au risque : réduire, éviter, transférer/partager ou accepter. | Réduire : revue trimestrielle des accès + coffre-fort de mots de passe. |
| **Acceptation du risque** | Décision formelle de garder un risque, par une personne habilitée, justifiée et datée, avec réexamen. | Le directeur des risques accepte un risque modéré pour 6 mois. |

## Contrôler et prouver

| Terme | Définition | Exemple |
|---|---|---|
| **Contrôle** | Mesure qui réduit un risque ou vérifie le respect d'une exigence. | Revue trimestrielle des comptes admin, MFA. |
| **Contrôle préventif / détectif / correctif** | Empêche l'incident / le repère / en limite les effets. | MFA / alerte sur connexion admin la nuit / restauration de sauvegarde. |
| **Évaluation de contrôle** | Test d'un contrôle avec méthode et conclusion : conforme, partiellement conforme, non conforme, non évalué, non applicable. | Revue des accès : partiellement conforme (2 trimestres sur 4). |
| **Test de conception / d'efficacité** | Le contrôle est-il bien pensé ? / fonctionne-t-il réellement dans la durée ? | La procédure existe (conception) mais n'est pas appliquée (efficacité). |
| **Preuve** | Information vérifiable conservée pour étayer une conclusion. | Compte rendu daté de la revue, extrait de configuration expurgé. |
| **Échantillonnage** | Tester une partie représentative d'une population au lieu du tout. | 25 comptes admin tirés au hasard sur 180. |
| **Constat** | Ce que l'auditeur a observé en comparant la situation au critère, appuyé sur une preuve. | « 7 comptes admin sur 25 appartiennent à des personnes parties. » |
| **Non-conformité** | Écart démontré par rapport à une exigence applicable. | Revue trimestrielle non réalisée au T2 et au T3. |
| **Recommandation** | Action proposée pour corriger une faiblesse ou réduire un risque. | Automatiser la désactivation des comptes au départ RH. |

## Suivre et rendre compte

| Terme | Définition | Exemple |
|---|---|---|
| **Plan d'action** | Actions décidées, avec responsable, échéance et statut. | 4 actions, à terminer avant le 31/03/2027. |
| **Preuve de réalisation** | Élément qui montre qu'une action est faite. | Export de l'annuaire après nettoyage. |
| **Indicateur (KPI)** | Mesure définie par une formule, suivie dans le temps. | % d'actions en retard = actions en retard / actions ouvertes. |
| **Journal d'audit (piste d'audit)** | Enregistrement horodaté et attribué des actions sensibles, non modifiable. | « 12/01 14:03, A. Benali a modifié le score du risque R-07. » |
| **Restitution** | Présentation des résultats aux audités, validation des faits, recueil des désaccords. | Réunion de clôture avec le RSSI et l'exploitation. |
| **Rapport d'audit** | Document final : périmètre, méthode, résultats, limites, recommandations, plan d'action. | Rapport PDF généré par CyberAudit360. |

## Termes techniques du projet

| Terme | Définition |
|---|---|
| **Multi-tenant** | Plusieurs organisations (tenants) partagent la même application, avec des données strictement isolées. |
| **RBAC** | Contrôle d'accès par rôles : les permissions dépendent du rôle de l'utilisateur dans l'organisation. |
| **Séparation des tâches** | Une même personne ne doit pas réaliser et valider la même action. |
