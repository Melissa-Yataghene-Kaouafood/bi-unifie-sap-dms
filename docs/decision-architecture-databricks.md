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

---

# CI/CD : GitHub Actions

**Statut :** adoptée
**Tâche du planning :** 0.12

## Décision

Les pipelines CI/CD utilisent **GitHub Actions**, et non Azure DevOps comme prévu au départ dans le planning. La ligne 0.12 devient : « Configuration des pipelines CI/CD GitHub Actions (Dev → Test → Prod) ».

## Raisons

- Le dépôt est déjà sur GitHub : un seul outil à administrer, pas de connexion supplémentaire à maintenir.
- Le déploiement Databricks (mise à jour des dossiers Git et des jobs) s'automatise bien depuis GitHub Actions.

## Périmètre

| Partie | Automatisation |
|---|---|
| Databricks (notebooks, jobs) | Automatisée par GitHub Actions |
| Power BI | **Manuelle** (licence Pro), voir `procedure-promotion-powerbi.md` |

## Principes retenus

| Événement GitHub | Action |
|---|---|
| PR vers `develop` | Contrôles automatiques (syntaxe, nommage, recherche de secrets) |
| Merge dans `develop` | Mise à jour du dossier `bi_dev` |
| Push sur `release/*` | Mise à jour du dossier `bi_test` |
| Merge dans `main` | Mise à jour du dossier `bi_prod`, **après approbation** du Resp. BI |

- Un seul workspace Databricks : « déployer » signifie mettre à jour les dossiers Git `bi_dev`, `bi_test` et `bi_prod` sur la bonne branche, puis les jobs, avec le paramètre `env` qui choisit le catalogue.
- Les accès à Databricks se font par un **service principal**, jamais par un token personnel. Les secrets sont stockés dans des **environnements GitHub** distincts (dev, test, prod).

## Points à vérifier avant la mise en place

- Les règles d'approbation d'un environnement GitHub (relecteur obligatoire pour la Prod) dépendent du plan GitHub pour un dépôt privé.
- Les exécuteurs GitHub doivent pouvoir joindre le workspace Databricks (pas de restriction réseau bloquante côté Azure).
- Un service principal Databricks doit être créé, avec des droits limités par environnement.

## Condition de révision

Revenir à Azure DevOps ou en ajouter un si l'entreprise l'impose pour l'ensemble de ses projets, ou si les pipelines Power BI exigent un outil que GitHub Actions ne couvre pas.
