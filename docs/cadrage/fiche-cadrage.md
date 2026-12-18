# Fiche de cadrage — CyberAudit360

> Version 1.0 — 20/12/2026 — Statut : à valider par Maria (porteuse du projet)

## Problème

Dans une organisation, les informations utiles à un audit SI sont dispersées : fichiers Excel, documents,
captures, e-mails, listes d'actions. On perd la vision d'ensemble du niveau de risque, la traçabilité des
décisions (qui a décidé quoi, sur quelle preuve) et le suivi des mesures correctives.

## Objectif

Développer une application web sécurisée, multi-organisations et traçable, pour piloter des missions
d'audit SI et gérer les risques associés, du cadrage de la mission jusqu'au suivi des recommandations.

## Public cible

| Profil | Ce qu'il attend de l'outil |
|---|---|
| Responsable d'audit | Créer les missions, affecter l'équipe, valider les constats et le rapport |
| Auditeur | Évaluer les contrôles, déposer les preuves, rédiger constats et risques |
| Responsable d'action (métier, IT) | Voir les actions qui lui sont affectées et prouver leur réalisation |
| RSSI, direction des risques, direction | Consulter les tableaux de bord et les rapports |
| Administrateur d'organisation | Gérer les membres et les rôles de son organisation |

## Fonctions principales (V1)

1. Organisations isolées les unes des autres, utilisateurs et rôles.
2. Missions d'audit : objectif, périmètre, critères, dates, équipe, cycle de vie.
3. Inventaire des actifs avec propriétaire, criticité et dépendances (saisie et import CSV).
4. Bibliothèque de contrôles, évaluations, constats et preuves privées.
5. Registre des risques avec matrice 5×5 (risque inhérent, résiduel, cible) et méthode versionnée.
6. Traitement des risques et plan d'action (responsable, échéance, statut, preuve de réalisation).
7. Tableau de bord et indicateurs, commentaires, notifications d'échéance.
8. Journal d'audit des actions sensibles et rapport PDF.
9. Assistant méthodologique (chatbot) sans accès aux données des organisations.

## Contexte de démonstration

**Nordalys Banque**, banque de détail **fictive**. Mission de démonstration : audit de la gestion des
accès privilégiés au système bancaire central. Toutes les données (noms, actifs, personnes) sont inventées.

## Limites et hypothèses

- La méthode de cotation est une méthode pédagogique interne, versionnée, à faire approuver par le
  responsable de mission.
- Les référentiels ne sont pas présumés applicables : l'auditeur choisit les critères pertinents.
- Le rapport est une aide à la décision. Ce n'est ni un avis juridique, ni une certification.
- Les pièces jointes sont limitées en taille et en type ; les exécutables sont refusés.
- Aucune donnée réelle, aucun secret ni identifiant dans le dépôt ou la démo.

## Critères de réussite

| Critère | Comment on le vérifie |
|---|---|
| Isolation des organisations | Tests automatisés : un utilisateur de l'organisation A ne lit ni ne modifie rien de B |
| Permissions côté serveur | Tests automatisés par rôle (autorisé / interdit) |
| Traçabilité | Chaque action sensible crée une entrée datée et attribuée dans le journal d'audit |
| Parcours complet | Démo : mission → actifs → contrôles → constats → risques → actions → rapport PDF |
| Explicabilité des scores | Chaque score de risque affiche la règle et la version de méthode utilisées |
| Exploitabilité | `docker compose up` démarre l'application ; sauvegarde et restauration testées |

## Calendrier

Du dimanche 20 au samedi 26 décembre 2026, en 9 milestones (M0 à M8). Voir le plan détaillé dans les
milestones GitHub du dépôt.
