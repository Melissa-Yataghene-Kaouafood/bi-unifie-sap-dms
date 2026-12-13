# Guide Git, GitFlow et Databricks

**Projet :** BI unifié SAP-DMS (IN SAP + historique DMS, OUT DMS)
**Public :** Resp. BI, Data Analyst, Business Analyst
**Objet :** expliquer comment travailler sur le dépôt GitHub, en local et dans Databricks, avec le résultat attendu à chaque étape.

---

## 1. Les principes en 1 minute

Le code et les rapports du projet vivent dans **un seul dépôt GitHub privé**. On ne travaille jamais directement sur les branches principales : chaque tâche du planning a **sa propre branche**, qui est relue par un collègue avant d'être intégrée.

### Les branches et les environnements

| Branche | Rôle | Environnement | Qui y pousse |
|---|---|---|---|
| `main` | Référence stable, déployée en Production | bi_prod | Uniquement via Pull Request depuis `release/*` ou `hotfix/*` |
| `develop` | Intégration des travaux terminés | bi_dev | Uniquement via Pull Request depuis `feature/*` |
| `release/vX.Y` | Stabilisation avant mise en production | bi_test | Corrections de dernière minute |
| `feature/<ID>-<nom>` | Une branche par tâche du planning | bi_dev | Le développeur de la tâche |
| `hotfix/<nom>` | Correction urgente de la Production | bi_prod | Voir section 5 |

### Le cycle d'une modification

```
Modifier  ->  git add  ->  git commit  ->  git push  ->  Pull Request  ->  Merge
(fichiers)   (zone         (historique     (GitHub)      (relecture)       (develop)
              d'attente)    local)
```

### Les conventions

- **Branches** : minuscules avec tirets, préfixées par l'ID du planning. Exemple : `feature/E1.1-connecteur-sap`.
- **Commits** : `feat(ID): ...` pour une nouveauté, `fix(ID): ...` pour une correction, `chore(ID): ...` pour le reste. Exemple : `feat(E1.1): connecteur SAP`.
- **Tables Databricks** : `snake_case`, préfixées `bronze_`, `silver_` ou `gold_`.

---

## 2. Cycle de travail standard (à répéter pour chaque tâche)

Exemple avec la tâche `E1.1`. Remplacez l'ID et le nom par ceux de votre tâche.

| # | Action | Commande | Résultat attendu |
|---|---|---|---|
| 1 | Aller sur `develop` | `git switch develop` | `Switched to branch 'develop'` |
| 2 | Récupérer la dernière version | `git pull` | `Already up to date` ou la liste des fichiers mis à jour |
| 3 | Créer la branche de la tâche | `git switch -c feature/E1.1-connecteur-sap` | `Switched to a new branch 'feature/E1.1-connecteur-sap'` |
| 4 | Travailler | Dans l'éditeur | Fichiers modifiés dans le dossier |
| 5 | Voir ce qui a changé | `git status` | Fichiers en rouge (modifiés ou non suivis) |
| 6 | Ajouter les changements | `git add .` | Aucun message. `git status` montre les fichiers en vert |
| 7 | Enregistrer | `git commit -m "feat(E1.1): connecteur SAP"` | Une ligne `[feature/... abc1234] feat(E1.1)...` avec le nombre de fichiers |
| 8 | Envoyer sur GitHub | `git push -u origin feature/E1.1-connecteur-sap` | Un lien pour ouvrir la PR. Ensuite, `git push` suffit |
| 9 | Ouvrir la Pull Request | GitHub, bouton **Compare & pull request**, base = `develop` | PR visible avec la liste des changements |
| 10 | Relecture et fusion | Un collègue relit puis clique **Merge** | PR marquée « Merged » |
| 11 | Revenir sur `develop` | `git switch develop` puis `git pull` | Vos changements sont dans `develop` |
| 12 | Nettoyer | `git branch -d feature/E1.1-connecteur-sap` puis `git push origin --delete feature/E1.1-connecteur-sap` | `Deleted branch ...` |

**Attention à la syntaxe :** `git add .` s'écrit avec un **espace** avant le point. Le point signifie « le dossier où je suis », donc placez-vous toujours à la racine du dépôt.

---

## 3. Travailler dans Databricks avec Git

Databricks propose les **Git folders** (anciennement « Repos »). Un Git folder est une copie du dépôt dans le workspace : on édite les notebooks en ligne, et on commite, pousse et tire depuis l'interface Databricks, sans quitter le navigateur.

```
GitHub (dépôt)  <-->  Git folder dans Databricks  <-->  notebooks
```

### 3.1 Mise en place (une seule fois, pour chaque membre)

| # | Action | Où | Résultat attendu |
|---|---|---|---|
| 1 | Lier GitHub à Databricks | *User Settings, Linked accounts, Git integration*. Choisir GitHub et saisir le **nom d'utilisateur GitHub** (pas l'e-mail) avec un **Personal Access Token** (portée `repo`). Un seul credential, défini par défaut | Statut « Linked », étiquette *GitHub default* |
| 2 | Créer son Git folder personnel | *Workspace, Shared, bi, Create, Git folder*. Nom `dev_<prenom>`, URL du dépôt, **Sparse checkout** avec le motif `databricks` | Le dépôt apparaît avec `databricks/bronze`, `silver`, etc. |
| 3 | Vérifier les branches | Sélecteur de branche en haut du Git folder | `develop` et `main` sont proposées |

### 3.2 Travail au quotidien dans Databricks

On travaille dans **son dossier `dev_<prenom>`**, jamais dans `bi_dev`, `bi_test` ou `bi_prod`.

| # | Action | Dans Databricks | Résultat attendu |
|---|---|---|---|
| 1 | Se mettre à jour | Sur `develop`, bouton **Pull** | Dernière version du dépôt |
| 2 | Créer la branche de la tâche | Sélecteur de branche, **Create branch**, `feature/E1.1-connecteur-sap` | Vous êtes sur la nouvelle branche |
| 3 | Travailler | Créer ou modifier les notebooks dans `databricks/bronze/...` | Fichiers marqués comme modifiés |
| 4 | Commiter et pousser | Bouton de la branche, vérifier les changements, message `feat(E1.1): ...`, **Commit & Push** | La branche apparaît sur GitHub |
| 5 | Pull Request | **Sur GitHub** : `feature/...` vers `develop`, relue puis mergée | PR « Merged » |
| 6 | Récupérer le résultat | Revenir sur `develop` dans Databricks, **Pull** | `develop` à jour dans bi_dev |

Les étapes 1 à 4 et 6 se font dans Databricks. L'étape 5 se fait toujours sur GitHub.

### 3.3 Organisation : un workspace, trois dossiers, trois catalogues

| Dossier (`Shared/bi/`) | Branche | Catalogue | Usage |
|---|---|---|---|
| `dev_<prenom>` | `feature/*` | dev | Développement de chacun |
| `bi_dev` | `develop` | dev | Référence de l'équipe, **Pull** seulement |
| `bi_test` | `release/*` | test | Recette, **Pull** seulement |
| `bi_prod` | `main` | prod | Production, **Pull** seulement |

Chaque catalogue contient les schémas `1-bronze_schema`, `2-silver_schema` et `3-gold_schema`. Les noms de schémas sont identiques partout : le même notebook tourne dans chaque environnement en changeant seulement le catalogue, choisi par un paramètre `env`. En SQL, les noms commençant par un chiffre ou contenant un tiret s'écrivent entre accents graves.

**Ne jamais modifier un notebook directement dans `bi_dev`, `bi_test` ou `bi_prod`.** Toute modification passe par une branche et une PR, sinon la traçabilité est perdue. Le déploiement automatique sera mis en place avec le CI/CD (tâche 0.12).

---

## 4. Promotions : Test puis Production

### 4.1 Passage en Test (exemple : tâche E1.7)

| Action | Commande | Résultat attendu |
|---|---|---|
| Créer la release depuis `develop` | `git switch develop`, `git pull`, `git switch -c release/v1.0` | Nouvelle branche `release/v1.0` |
| Pousser | `git push -u origin release/v1.0` | Branche visible sur GitHub, à déployer dans bi_test |
| Corriger un bug en Test | Commit directement sur `release/v1.0`, puis `git push` | Correction visible en Test |

### 4.2 Passage en Production (exemple : tâche E1.9)

| Action | Commande | Résultat attendu |
|---|---|---|
| PR `release/v1.0` vers `main` | Sur GitHub | PR relue puis mergée |
| Poser une étiquette de version | `git switch main`, `git pull`, `git tag v1.0`, `git push origin v1.0` | Tag `v1.0` visible dans *Releases* |
| Reporter dans `develop` | PR `main` vers `develop` | `develop` contient les corrections de la release |

Prévoyez toujours un **plan de rollback** avant de promouvoir en Production : revenir au tag précédent.

---

## 5. Correction urgente en Production (hotfix)

| Action | Commande | Résultat attendu |
|---|---|---|
| Partir de `main` | `git switch main`, `git pull`, `git switch -c hotfix/correction-x` | Branche `hotfix/correction-x` |
| Corriger et commiter | `git add .` puis `git commit -m "fix(ID): ..."` | Commit créé |
| PR vers `main` | Sur GitHub | Correction en Production |
| PR vers `develop` | Sur GitHub | Correction reportée en Dev, pour ne pas la perdre |

---

## 6. Règles d'or

1. **Toujours `git pull`** avant de créer une branche, pour partir de la version à jour.
2. **Une branche par tâche** du planning, nommée avec son ID.
3. **Jamais de push direct** sur `main` ou `develop`. Toujours via Pull Request.
4. **Un commit = une idée**, avec un message clair au format `feat`, `fix` ou `chore`.
5. **Aucun secret dans le dépôt** : mots de passe SAP/DMS, tokens, chaînes de connexion. Dans Databricks, utiliser les **Secrets** (secret scopes).
6. **Aucune donnée réelle** (ventes, clients, primes) dans Git. Le `.gitignore` bloque les `.csv`, `.xlsx` et `.parquet`, sauf dans `docs/`.
7. **Ne pas travailler à deux sur la même branche** en même temps, pour éviter les conflits.
8. **Le dépôt local reste hors de OneDrive** (ex. `C:\dev\bi-unifie-sap-dms`), car OneDrive peut corrompre le dossier `.git`.
9. **Notebooks au format source** (`.py`) plutôt qu'`.ipynb`, pour des comparaisons de versions lisibles.
10. **Rapports Power BI au format PBIP** (dossier de fichiers texte), bien meilleur pour Git qu'un `.pbix` binaire.

---

## 7. Commandes de secours

| Situation | Commande | Résultat attendu |
|---|---|---|
| Savoir où on en est | `git status` | Branche courante et fichiers modifiés |
| Voir l'historique | `git log --oneline` | Une ligne par commit |
| Voir toutes les branches | `git branch -a` | Branches locales et `remotes/origin/...` |
| Voir l'adresse GitHub | `git remote -v` | URL du dépôt (fetch et push) |
| Annuler un `git add` | `git restore --staged <fichier>` | Le fichier repasse en rouge |
| Jeter les modifications d'un fichier | `git restore <fichier>` | Le fichier revient à son dernier état enregistré |
| Corriger le dernier message (avant push) | `git commit --amend -m "nouveau message"` | Message remplacé |
| Chercher un secret oublié | `git grep -i -E "password\|token\|secret\|pwd"` | Aucun résultat |

---

## 8. Erreurs fréquentes

| Message ou symptôme | Cause | Solution |
|---|---|---|
| `fatal: not a git repository` | Vous n'êtes pas dans le dossier du dépôt, ou `git init` n'a pas été fait | `cd` vers la racine du dépôt, ou `git init -b main` |
| `nothing added to commit but untracked files present` | Les fichiers n'ont pas été ajoutés avant le commit | `git add .` puis recommencer `git commit` |
| `git add.` : commande introuvable | Espace manquant | Écrire `git add .` |
| `Please tell me who you are` | Nom et email Git non configurés | `git config user.name "Nom"` et `git config user.email "email"` |
| Dossier vide absent de GitHub | Git ne versionne pas les dossiers vides | Ajouter un fichier `.gitkeep` dedans |
| Mot de passe refusé au `git push` | GitHub n'accepte plus les mots de passe | Utiliser un Personal Access Token |
| `rejected ... non-fast-forward` | Le dépôt distant a des commits que vous n'avez pas | `git pull` puis `git push` |
| Push refusé sur `main` ou `develop` | Branche protégée | Passer par une branche `feature/*` et une PR |
| Databricks : `Invalid Git provider Personal Access Token credentials` | Token expiré, sans droit d'écriture, ou ancien credential par défaut | Supprimer les anciens credentials, en recréer un seul (nom d'utilisateur GitHub et token avec portée `repo`), le définir par défaut |

---

## 9. Checklist de fin de tâche

- [ ] Le travail est commité sur une branche `feature/<ID>-<nom>`
- [ ] Les messages de commit respectent `feat`, `fix`, `chore`
- [ ] Aucun secret ni donnée réelle dans les fichiers
- [ ] La Pull Request vers `develop` est ouverte, relue et mergée
- [ ] La branche `feature` est supprimée (locale et distante)
- [ ] Le planning est mis à jour : % avancé à 100 % sur la ligne de la tâche
