# BI Unifié SAP-DMS (IN SAP + Historique DMS, OUT DMS)

Projet BI qui unifie les ventes **IN** issues de SAP (avec l'historique DMS figé) et les ventes **OUT** issues du DMS, pour piloter le stock théorique, l'écoulement, la performance des distributeurs et les primes.

Architecture : **Databricks** (Bronze, Silver, Gold) puis **Power BI** (modèle sémantique et rapports).

## Structure du dépôt

```
bi-unifie-sap-dms/
├── databricks/
│   ├── bronze/                 Chargement brut (SAP, DMS)
│   ├── silver/                 Nettoyage, normalisation, Silver unifié
│   ├── gold/                   Stock théorique, écoulement, score, primes
│   └── workflows/              Orchestration (jobs)
├── powerbi/
│   └── sap-dms/                Un dossier par projet
│       ├── modele_semantique/  Modèle en étoile, mesures DAX, RLS
│       └── rapports/           Rapport Pilotage IN / OUT, rapport Primes
├── docs/                       CDC, mappings, dictionnaire de données, guides
├── CONTRIBUTING.md             Règles de contribution
└── README.md
```

## Stratégie de branches (GitFlow)

| Branche | Rôle | Environnement |
|---|---|---|
| `main` | Production : référence stable déployée en Prod | bi_prod |
| `develop` | Intégration des travaux terminés | bi_dev |
| `release/vX.Y` | Stabilisation et recette avant mise en production | bi_test |
| `feature/<id>-<nom>` | Une branche par tâche ou lot (ex. `feature/E1.1-connecteur-sap`) | bi_dev |
| `hotfix/<nom>` | Correction urgente sur `main` | bi_prod |

Les branches `main` et `develop` ne reçoivent **que** des Pull Requests.

## Conventions

- **Branches** : minuscules avec tirets, préfixées par l'ID du planning (`feature/E1.1-connecteur-sap`).
- **Commits** : `feat(ID): ...`, `fix(ID): ...`, `chore(ID): ...`, `docs(ID): ...`.
- **Tables Databricks** : `snake_case`, préfixées `bronze_`, `silver_` ou `gold_`.
- **Notebooks** : format source (`.py`) plutôt qu'`.ipynb`, pour des comparaisons de versions lisibles.
- **Power BI** : un dossier par projet dans `powerbi/`, format **PBIP** (dossier de fichiers texte) plutôt que `.pbix`, pour pouvoir versionner le modèle et les rapports.

## Règles de sécurité

- Aucun secret dans le dépôt (mots de passe SAP/DMS, tokens, chaînes de connexion). Dans Databricks, utiliser les **Secrets** (secret scopes).
- Aucune donnée réelle (ventes, clients, primes) dans Git. Le `.gitignore` bloque `.csv`, `.xlsx`, `.parquet` et `.env`.

## Documentation

- [Guide Git, GitFlow et Databricks](docs/guide-git-databricks.md)
- [Décision d'architecture](docs/decision-architecture-databricks.md)
- [Procédure de promotion Power BI](docs/procedure-promotion-powerbi.md)
- [Règles de contribution](CONTRIBUTING.md)

## Démarrage rapide

```
git clone https://github.com/<compte>/bi-unifie-sap-dms.git
cd bi-unifie-sap-dms
git switch develop
git switch -c feature/<id>-<nom>
```

Puis suivre le cycle décrit dans le guide : commit, push, Pull Request vers `develop`.

> Ne pas cloner le dépôt dans un dossier synchronisé par OneDrive : risque de corruption du dossier `.git`. Utiliser par exemple `C:\dev\`.
