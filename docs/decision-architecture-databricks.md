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

Chaque catalogue contient les schémas `1_bronze_schema`, `2_silver_schema` et `3_gold_schema`. Catalogues : `1_dwh_kf_dev` (dev), `2_dwh_kf_test` (test), `3_dwh_kf_prod` (prod).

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

---

# Power BI : trois workspaces partagés entre projets

**Statut :** adoptée

## Décision

Trois workspaces Power BI, **communs à tous les projets BI** de l'entreprise : `KF-BI-Dev`, `KF-BI-Test` et `KF-BI-Prod`. Chaque projet a son **dossier** dans chaque workspace (ici `SAP-DMS`).

| Workspace | Usage | Branche source de la publication | Catalogue Databricks |
|---|---|---|---|
| `KF-BI-Dev` | Développement | `develop` ou `feature/*` | dev |
| `KF-BI-Test` | Recette métier | `release/*` | test |
| `KF-BI-Prod` | Production | `main` | prod |

## Licence et conséquences

Licence **Power BI Pro** : pas de capacité Premium, Premium Per User ou Fabric.
- Pas de liaison Git du workspace : les fichiers PBIP sont versionnés dans le dépôt, depuis Power BI Desktop.
- Pas de Deployment pipeline : la promotion Dev, Test, Prod est **manuelle** (voir `procedure-promotion-powerbi.md`).
- Chaque lecteur a besoin d'une licence Pro.
- À vérifier : taille maximale d'un modèle importé et nombre d'actualisations par jour, qui peuvent imposer le DirectQuery vers les tables Gold.

## Conventions d'objets

| Objet | Convention | Exemple |
|---|---|---|
| Workspace | `KF-BI-<Env>` | `KF-BI-Dev` |
| Dossier de projet | Nom du projet | `SAP-DMS` |
| Modèle sémantique | `sm_<projet>_<sujet>` | `sm_sapdms_ventes` |
| Rapport | `<Projet> - <Rapport>` | `SAP-DMS - Pilotage IN OUT` |

## Limites acceptées

- Les droits sont partagés entre projets : un Contributor de `KF-BI-Dev` voit tous les projets. Un projet sensible (primes) peut justifier un workspace dédié ou des droits au niveau du rapport.
- Avec Pro, un workspace publie en pratique une seule App : en Prod, partager les rapports directement ou par audience.

## Condition de révision

Passer à une capacité Premium, PPU ou Fabric si le volume des modèles, le nombre de lecteurs ou le besoin d'automatisation (CI/CD de Power BI) l'exigent.
