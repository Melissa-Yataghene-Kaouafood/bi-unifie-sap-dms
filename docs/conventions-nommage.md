# Conventions de nommage

**Tâche du planning :** 0.7
**Portée :** tous les projets BI (Git, Databricks, Power BI), à commencer par SAP-DMS
**Responsable du document :** Resp. BI

Les règles marquées **(décidé)** ont été arrêtées pendant la mise en place. Celles marquées **(proposé)** sont à valider une fois, puis elles deviennent la règle.

## 1. Principes généraux

1. Minuscules, sans accent ni espace dans tout ce qui est technique (branches, tables, colonnes, notebooks, jobs). Séparateurs : `_` pour les noms de données, `-` pour les noms de branches et de workspaces.
2. Le nom dit **ce que c'est**, **d'où ça vient** et **à quel niveau** (couche, environnement). Pas d'abréviation obscure, pas de `test2` ni de `final_v3`.
3. Un identifiant de tâche du planning (`E1.1`, `0.4`) figure dans les branches et les commits.
4. Aucune valeur d'environnement écrite en dur (nom de catalogue, de workspace) dans le code : on utilise le paramètre `env`.

## 2. Git et GitHub

| Élément | Convention | Exemple | Statut |
|---|---|---|---|
| Dépôt | `bi-<projet>` en minuscules | `bi-unifie-sap-dms` | décidé |
| Branche de tâche | `feature/<ID>-<nom>` | `feature/E1.1-ingestion-sap` | décidé |
| Branche de release | `release/vX.Y` | `release/v0.1` | décidé |
| Branche de correction urgente | `hotfix/<nom>` | `hotfix/correction-total-ventes` | décidé |
| Branches permanentes | `main` (Prod), `develop` (Dev) | | décidé |
| Commit | `type(ID): description` | `feat(E1.1): connecteur SAP` | décidé |
| Types de commit | `feat`, `fix`, `chore`, `docs` | | décidé |
| Tag de version | `vX.Y` posé sur `main` | `v1.0` | décidé |
| Titre de PR | Même format que le commit | `feat(E1.1): connecteur SAP` | décidé |

## 3. Databricks

### 3.1 Environnements

| Élément | Convention | Exemple | Statut |
|---|---|---|---|
| Workspace | Un seul, partagé | | décidé |
| Dossier de développement | `Shared/bi/dev_<prenom>` | `dev_melissa` | décidé |
| Dossiers d'environnement | `Shared/bi/bi_dev`, `bi_test`, `bi_prod` | | décidé |
| Paramètre d'environnement | `env` avec les valeurs `dev`, `test`, `prod` | | décidé |

### 3.2 Catalogues et schémas

| Environnement | Catalogue | Statut |
|---|---|---|
| dev | `1_dwh_kf_dev` | décidé |
| test | `2_dwh_kf_test` | décidé |
| prod | `3_dwh_kf_prod` | décidé |

Schémas, **identiques dans les trois catalogues** (décidé) :

| Couche | Schéma |
|---|---|
| Bronze | `1_bronze_schema` |
| Silver | `2_silver_schema` |
| Gold | `3_gold_schema` |

**Règle SQL :** ces noms **commencent par un chiffre**. Par prudence, on les écrit **toujours entre accents graves**, ce qui évite toute erreur de syntaxe :

```sql
SELECT * FROM `1_dwh_kf_dev`.`1_bronze_schema`.bronze_sap_ventes_in
```

Les noms ne contiennent que des lettres, des chiffres et des tirets du bas (`_`), jamais de tiret `-`.

Dans le code, le catalogue vient du paramètre `env` et ne s'écrit jamais en dur.

### 3.3 Tables

| Couche | Format | Exemple | Statut |
|---|---|---|---|
| Bronze | `bronze_<source>_<objet>` | `bronze_sap_ventes_in`, `bronze_dms_ventes_out`, `bronze_dms_ventes_in_hist` | décidé |
| Silver | `silver_<objet>` | `silver_ventes_in`, `silver_ventes_out`, `silver_clients` | décidé |
| Gold | `gold_<sujet_metier>` | `gold_stock_theorique`, `gold_ecoulement`, `gold_primes` | décidé |

- Noms en `snake_case`, au singulier ou au pluriel de façon cohérente (pluriel pour les tables de ventes).
- Le préfixe de couche est **toujours présent**, même si le schéma l'indique déjà, pour qu'une table reste identifiable sans son chemin complet.

### 3.4 Colonnes

| Type | Convention | Exemple | Statut |
|---|---|---|---|
| Colonnes métier | `snake_case`, sans accent | `code_client`, `date_facture`, `quantite_cartons` | proposé |
| Montants | Suffixe de la devise ou de l'unité | `montant_da`, `quantite_cartons` | proposé |
| Dates | Préfixe `date_` | `date_livraison` | proposé |
| Identifiants | Préfixe `id_` ou `code_` | `id_distributeur`, `code_article` | proposé |
| Indicateurs vrai/faux | Préfixe `est_` | `est_historique` | proposé |

**Colonnes techniques du Bronze** (décidé), ajoutées à chaque ligne, préfixées par `_` :

| Colonne | Contenu |
|---|---|
| `_source_system` | `SAP` ou `DMS` |
| `_source_file` | Nom du fichier ou de la requête d'origine |
| `_ingestion_ts` | Date et heure du chargement |
| `_batch_id` | Identifiant du lot, pour rejouer ou annuler |

### 3.5 Notebooks, jobs, volumes, secrets

| Élément | Convention | Exemple | Statut |
|---|---|---|---|
| Notebook | Même nom que la table qu'il produit | `bronze_sap_ventes_in` | proposé |
| Notebook utilitaire | `util_<objet>` | `util_reconciliation` | proposé |
| Dossier de notebooks | Un dossier par couche dans `databricks/` | `databricks/bronze/` | décidé |
| Job (workflow) | `<projet>_<couche>_<objet>_<frequence>` | `sapdms_bronze_sap_daily` | proposé |
| Volume de dépôt de fichiers | `landing_<source>` dans le schéma Bronze | `landing_sap`, `landing_dms` | proposé |
| Scope de secrets | `bi-<env>` | `bi-dev`, `bi-test`, `bi-prod` | proposé |
| Clé de secret | `<source>-<usage>` | `sap-user`, `dms-password` | proposé |

En-tête obligatoire de chaque notebook : objectif, source, couche, tâche du planning, auteur.

## 4. Power BI

| Élément | Convention | Exemple | Statut |
|---|---|---|---|
| Workspace | `KF-BI-<Env>` | `KF-BI-Dev`, `KF-BI-Test`, `KF-BI-Prod` | décidé |
| Dossier de projet dans le workspace | Nom du projet | `SAP-DMS` | décidé |
| Dossier de projet dans le dépôt | `powerbi/<projet>/` en minuscules | `powerbi/sap-dms/` | décidé |
| Modèle sémantique | `sm_<projet>_<sujet>` | `sm_sapdms_ventes` | décidé |
| Rapport | `<Projet> - <Rapport>` | `SAP-DMS - Pilotage IN OUT` | décidé |
| Format de fichier versionné | PBIP, jamais `.pbix` | | décidé |

### Dans le modèle sémantique

| Élément | Convention | Exemple | Statut |
|---|---|---|---|
| Tables de dimension | `dim_<objet>` | `dim_client`, `dim_article`, `dim_date` | proposé |
| Tables de faits | `fact_<objet>` | `fact_ventes_in`, `fact_ventes_out` | proposé |
| Table de mesures | `_Mesures` | | proposé |
| Mesures | Nom lisible en français avec l'unité | `Ventes IN (cartons)`, `Stock théorique` | proposé |
| Paramètre de catalogue | `p_catalogue` | | proposé |
| Paramètre de schéma | `p_schema_gold` | | proposé |

Les mesures sont centralisées dans le modèle, jamais dans les rapports. Les tables importées viennent **uniquement de la couche Gold**.

## 5. Dépôt et documentation

| Élément | Convention | Exemple | Statut |
|---|---|---|---|
| Documents dans `docs/` | `kebab-case`, en minuscules | `guide-git-databricks.md` | décidé |
| Décisions d'architecture | `decision-<sujet>.md` | `decision-architecture-databricks.md` | décidé |
| Procédures | `procedure-<sujet>.md` | `procedure-promotion-powerbi.md` | décidé |
| Fichiers de mapping | `mapping-<source>-<cible>.xlsx` dans `docs/` | `mapping-sap-sales-in.xlsx` | proposé |

## 6. Checklist avant de valider un nom

- [ ] Minuscules, sans accent ni espace (sauf les noms de rapports Power BI)
- [ ] Dans les noms de données, uniquement `_`, pas de tiret `-`
- [ ] Le préfixe de couche ou le préfixe de type est présent
- [ ] Le nom indique la source quand c'est une table Bronze
- [ ] L'ID de la tâche figure dans la branche et dans le commit
- [ ] Aucun nom de catalogue ou de workspace écrit en dur dans le code

## 7. Évolution des conventions

Toute modification passe par une Pull Request sur ce document, relue par le Resp. BI. Les règles **(proposé)** deviennent **(décidé)** après validation, et la page « organisation » du document de démarrage est mise à jour en même temps.
