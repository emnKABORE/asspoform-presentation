# ASSPOform

Logiciel de bureau (Windows) de gestion de la formation pour une structure de santé et médico-social : plan de formation, budget CIFA, calendrier, formations obligatoires, démarches OPCO, ventilation pour la comptabilité et rapport de direction.

Ce dépôt est une **présentation** : il ne contient ni le code, ni aucune donnée réelle. Toutes les captures utilisent des **données entièrement fictives**.

## Fonctionnalités

- **Plan de formation et CIFA** : budget, report, coûts pédagogiques, salaires et charges, frais annexes, montant pris en charge, reste à charge, remboursement obtenu.
- **Calendrier et sessions** : inscriptions, convocations, salles et réservations.
- **Formations obligatoires** : échéances calculées selon la durée de validité, alertes par paliers, suivi des échues et des jamais suivies.
- **Démarches OPCO** : dossiers par étape, relances, paiements reçus et rapprochement.
- **Ventilation pour la comptabilité** : par salarié (établissement, montant, remboursement, date), export Excel et PDF au logo.
- **Rapport direction** : synthèse en une page, graphiques, obligatoires par établissement, OPCO, comparaison avec l'année précédente. Affichage dans le logiciel, export PDF et Excel.
- **Statistiques** par établissement, service, métier, type de formation, mois.

## Sécurité et traçabilité

- Deux profils : un responsable formation et deux assistants au maximum, avec droits distincts et passation.
- Mots de passe hachés, verrouillage après inactivité, blocage temporaire après échecs de connexion.
- Journal d'audit chaîné par empreintes avec contrôle d'intégrité (toute modification d'une ligne passée est détectable).
- Sauvegardes automatiques (copie quotidienne, instantanés horaires).
- Fonctionnement hors ligne : aucune donnée n'est envoyée hors du poste.

## Technique

Application Electron (JavaScript), base SQLite locale, graphiques en SVG sans bibliothèque externe.

## Captures (données fictives)

| | |
|---|---|
| ![Tableau de bord](docs/captures/01-tableau-de-bord.png) | ![Plan et CIFA](docs/captures/02-plan-et-cifa.png) |
| Tableau de bord | Plan et CIFA |
| ![Obligatoires](docs/captures/05-obligatoires.png) | ![Démarches OPCO](docs/captures/06-demarches-opco.png) |
| Formations obligatoires et échéances | Démarches OPCO |
| ![Comptabilité](docs/captures/08-comptabilite-par-salarie.png) | ![Rapport direction](docs/captures/09-rapport-direction.png) |
| Ventilation pour la comptabilité | Rapport direction |

Exemple d'export : [rapport de direction en PDF](docs/Rapport_direction_2027_exemple.pdf) (données fictives).

Les autres écrans (calendrier, salariés, statistiques) sont dans [docs/captures](docs/captures).

## Auteur

Emery KABORE, juriste RGPD.

Le code source n'est pas public.
