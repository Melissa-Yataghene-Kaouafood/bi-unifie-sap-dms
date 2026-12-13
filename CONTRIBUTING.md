# Règles de contribution

Ce document décrit comment contribuer au dépôt **bi-unifie-sap-dms**. Le détail pas à pas (commandes, Databricks, erreurs fréquentes) est dans [docs/guide-git-databricks.md](docs/guide-git-databricks.md).

## 1. Principe

Chaque tâche du planning est traitée dans **sa propre branche**, relue par un collègue via une **Pull Request (PR)**, puis intégrée dans `develop`. Personne ne pousse directement sur `main` ou `develop`.

## 2. Workflow d'une tâche

1. Se placer sur `develop` et la mettre à jour : `git switch develop` puis `git pull`.
2. Créer la branche de la tâche : `git switch -c feature/<ID>-<nom>` (ex. `feature/E1.1-connecteur-sap`).
3. Travailler, puis commiter par petites unités cohérentes.
4. Pousser la branche : `git push -u origin feature/<ID>-<nom>`.
5. Ouvrir une Pull Request vers `develop`.
6. Après relecture et approbation, fusionner la PR.
7. Supprimer la branche (locale et distante) et mettre à jour `develop`.

## 3. Nommage

| Élément | Format | Exemple |
|---|---|---|
| Branche de tâche | `feature/<ID>-<nom-en-minuscules>` | `feature/E1.4-mesures-dax-sap` |
| Branche de release | `release/vX.Y` | `release/v1.0` |
| Branche de correction urgente | `hotfix/<nom>` | `hotfix/correction-total-ventes` |
| Commit | `type(ID): description` | `feat(E1.1): connecteur SAP` |
| Table Databricks | `bronze_*`, `silver_*`, `gold_*` en snake_case | `silver_sales_in` |

Types de commit : `feat` (nouveauté), `fix` (correction), `chore` (maintenance, structure), `docs` (documentation).

## 4. Pull Request

**Une PR doit contenir :**
- un titre au format `type(ID): description` ;
- une courte description : ce qui change, pourquoi, comment le vérifier ;
- l'ID de la tâche du planning ;
- une capture d'écran ou un résultat de test si le changement est visible (rapport, mesure DAX, table Gold).

**Règles :**
- Au moins **1 relecteur** différent de l'auteur approuve la PR.
- Une PR reste petite et centrée sur une seule tâche.
- L'auteur corrige les remarques dans la même branche, puis redemande une relecture.
- Les PR vers `main` viennent uniquement de `release/*` ou de `hotfix/*`.

**Le relecteur vérifie :**
- le code ou le rapport fait bien ce que la tâche demande ;
- le nommage respecte les conventions ;
- aucun secret ni donnée réelle n'est présent ;
- les totaux et contrôles prévus dans le planning sont documentés.

## 5. Ce qui ne doit jamais être commité

- Mots de passe, tokens, chaînes de connexion SAP/DMS/Databricks.
- Fichiers de données réelles (`.csv`, `.xlsx`, `.parquet`) hors `docs/`.
- Fichiers `.env`, fichiers temporaires Office (`~$*`), sauvegardes `.pbix.bak`.

En cas de secret commité par erreur : **le révoquer immédiatement** (nouveau token, nouveau mot de passe), puis prévenir le Resp. BI. Supprimer le fichier d'un commit suivant ne suffit pas, il reste dans l'historique.

## 6. Environnements et dossiers Databricks

Le projet utilise **un seul workspace Databricks**, avec **trois dossiers Git** et **trois catalogues Unity Catalog** (voir `docs/decision-architecture-databricks.md`).

| Environnement | Dossier Databricks | Branche | Catalogue | Modification directe |
|---|---|---|---|---|
| Développement personnel | `Shared/bi/dev_<prenom>` | `feature/*` | catalogue dev | Oui : c'est là qu'on développe |
| Dev partagé | `Shared/bi/bi_dev` | `develop` | catalogue dev | Non : **Pull** uniquement |
| Test | `Shared/bi/bi_test` | `release/*` | catalogue test | Non : **Pull** uniquement |
| Production | `Shared/bi/bi_prod` | `main` | catalogue prod | Non : **Pull** uniquement |

Règles :
- Chaque développeur a **son propre dossier** `dev_<prenom>` (Git folder avec sparse checkout `databricks`) et **son propre credential GitHub** (*Settings, Linked accounts*).
- Dans le credential, l'identifiant est le **nom d'utilisateur GitHub**, pas l'e-mail. Le token expire : noter la date de renouvellement.
- Le dossier `dev_<prenom>` reste sur `develop` entre deux tâches. Pour chaque tâche : **Pull**, **Create branch** `feature/<ID>-<nom>`, développer, **Commit & Push**, puis PR sur GitHub.
- Après le merge d'une PR, un **Pull** met à jour `bi_dev`.
- Le code ne contient **jamais de nom de catalogue en dur** : un paramètre `env` (dev, test, prod) choisit le catalogue.

Toute promotion vers Test ou Prod suit le planning (tâches « Promotion Test » et « Promotion Prod ») et prévoit un plan de rollback.

## 7. Protection des branches

Sur `main` et `develop` :
- Pull Request obligatoire ;
- 1 approbation minimum ;
- push direct interdit.

> Si le plan GitHub du dépôt ne permet pas d'imposer ces règles techniquement, elles s'appliquent par discipline d'équipe.

## 8. Rôles

| Rôle | Responsabilités dans le dépôt |
|---|---|
| Resp. BI | Gère les accès, les protections de branches, les promotions Test et Prod |
| Data Analyst | Développe les notebooks Databricks (`databricks/`) |
| Business Analyst | Développe le modèle sémantique et les rapports (`powerbi/`), la documentation métier |

## 9. En cas de problème

Consulter la section « Erreurs fréquentes » du guide, puis demander au Resp. BI.
