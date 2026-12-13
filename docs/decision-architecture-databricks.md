# Décision d'architecture : un workspace Databricks, trois environnements

**Statut :** adoptée
**Projet :** BI unifié SAP-DMS
**Décideur :** Resp. BI

## Contexte

Le projet nécessite trois environnements (développement, test, production). La pratique de référence est un workspace Databricks par environnement. Sur Azure Databricks, chaque workspace implique ses propres clusters, accès, secrets et ressources associées, donc plus de coûts et d'administration.

## Décision

Un **seul workspace**, avec une séparation par **dossiers Git** et par **catalogues Unity Catalog**.

| Environnement | Dossier (`Shared/bi/`) | Branche Git | Catalogue |
|---|---|---|---|
| Développement personnel | `dev_<prenom>` | `feature/*` | dev |
| Développement partagé | `bi_dev` | `develop` | dev |
| Test | `bi_test` | `release/*` | test |
| Production | `bi_prod` | `main` | prod |

Chaque catalogue contient les schémas `1-bronze_schema`, `2-silver_schema` et `3-gold_schema`. Catalogue dev : `1-dwh_kf_dev`. Catalogues test et prod : *noms à compléter*.

## Raison

Réduire les coûts et la charge d'administration tout en gardant une séparation des environnements par les droits et les données.

## Mesures de compensation

- Droits par dossier : écriture dans les dossiers de développement, **Pull** seulement dans `bi_dev`, `bi_test`, `bi_prod`.
- Droits par catalogue : écriture en dev, lecture seule en test, écriture en prod réservée à un service principal.
- Aucun nom de catalogue en dur dans le code : paramètre `env`.
- Jobs de production exécutés par un service principal, sur des job clusters.
- Secrets séparés par environnement (un scope par environnement).
- Politique de cluster et alerte de budget Azure.
- Revue trimestrielle des accès.

## Limites acceptées

- Les administrateurs du workspace voient tous les environnements.
- Clusters, paramètres et secrets restent partagés : l'isolation repose sur des droits correctement posés, pas sur une séparation physique.

## Condition de révision

Passer à un workspace par environnement si l'une de ces situations se présente :
- une exigence d'audit ou de conformité impose la séparation physique de la production ;
- l'équipe ou le périmètre grandit au point que les droits deviennent difficiles à maintenir ;
- un incident montre un risque réel d'impact de Dev sur Prod.

Le code étant versionné dans Git et paramétré par `env`, ce changement consiste à recréer les dossiers dans les nouveaux workspaces, sans réécrire de code.
