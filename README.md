# Suivi atelier — Workshop production tracking

> Application de gestion de production utilisée chaque jour dans l'atelier de carrosserie frigorifique de **TUNICOLD** (Tunisie).
> *Production-tracking web app used daily in a refrigerated truck-body workshop.*

![Tableau de bord administrateur](docs/at-tableau.jpg)

> ℹ️ **Dépôt vitrine.** Le code source est privé, car il appartient à l'entreprise. Les captures ci-dessous viennent de l'application réelle, avec des **données fictives**.
> *Showcase repository: the source code is private (company property). Screenshots show the real app with sample data.*

## Le besoin

Dans l'atelier, chaque camion frigorifique passe entre les mains de plusieurs techniciens (réparation de cabine, résine, soudure). Avant l'application, le suivi se faisait sur papier. Il était impossible de savoir quelles cabines étaient en cours, quelles réparations étaient faites, combien de matière était consommée, quels camions revenaient pour un défaut, ni de calculer une prime juste.

## La solution

| Côté technicien (téléphone) | Côté administration |
|---|---|
| Ouvre une **fiche par cabine** : matricule du camion, client, types de réparation | **Tableau de bord** : production du jour, cabines en cours, en attente, à reprendre |
| **Photo AVANT obligatoire** à l'ouverture, **photo APRÈS obligatoire** à la fin | Suivi des **matières consommées**, avec **seuils par cabine** (ex. résine en grammes) |
| Journal de travail partiel commenté, réparations cochées au fur et à mesure | **Retours / réclamations** : un camion qui revient est rattaché à sa fiche d'origine |
| Matricule déjà connu : historique affiché, choix « Retour » ou « Autre réparation » | **Rémunération** : salaire fixe + prime par cabine − pénalités de retour, clôture mensuelle |
| Correction possible pendant 7 jours, suppressions tracées avec motif | Gestion des techniciens, départements, clients, types de réparation |

La traçabilité (qui a fait quoi, quand, avec quelles preuves) suit les principes de l'**ISO 9001**.

## Captures

| Fiche cabine : photos avant / après | Rémunération | Écran du technicien |
|---|---|---|
| ![Fiche cabine](docs/at-fiche.jpg) | ![Rémunération](docs/at-remuneration.jpg) | ![Mobile](docs/at-mobile.jpg) |

## Technique

- **Next.js** (App Router, Server Actions) · **React** · **TypeScript** strict
- **Prisma** + **SQLite**, sauvegardes de la base (`VACUUM INTO`, 14 copies conservées)
- Authentification par comptes (admin / technicien), mots de passe hachés (**scrypt**), sessions signées révocables
- Photos stockées hors du dossier public, servies après contrôle de session, type de fichier vérifié par ses premiers octets
- Tests automatisés du calcul de la paie (`node --test`)
- Interface responsive pensée pour le téléphone du technicien
- ≈ 7 000 lignes de TypeScript

## Mon rôle

Pilotage de bout en bout : recueil des besoins auprès des techniciens et de la direction, définition des modules, développement, tests, mise en service et évolutions continues.

---

**Wrida Khriji** · Ingénieure en Technologies Avancées
[Portfolio](https://wridakhriji-wq.github.io) · [LinkedIn](https://www.linkedin.com/in/wrida-khriji-465916253)
