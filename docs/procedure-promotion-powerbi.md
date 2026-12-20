# Procédure de promotion Power BI (manuelle)

Les workspaces `KF-BI-Dev`, `KF-BI-Test` et `KF-BI-Prod` sont alimentés **à la main** depuis Power BI Desktop, car la licence Pro ne permet ni liaison Git ni Deployment pipeline. Règle de base : **le même fichier PBIP, issu de la bonne branche, publié dans chaque environnement**. On ne modifie jamais un modèle entre Test et Prod, seulement ses paramètres.

## Qui publie où

| Cible | Branche source | Qui publie |
|---|---|---|
| `KF-BI-Dev` | `develop` ou `feature/*` | Le développeur |
| `KF-BI-Test` | `release/*` | Resp. BI |
| `KF-BI-Prod` | `main`, après validation métier | Resp. BI |

## Étapes de publication

1. Dans Git : `git switch <branche>` puis `git pull`.
2. Ouvrir le projet PBIP dans Power BI Desktop (`powerbi/<projet>/...`).
3. Vérifier le paramètre du catalogue Databricks (dev, test ou prod). Il ne doit jamais être écrit en dur dans les requêtes.
4. **Publier** vers le workspace cible, dans le dossier du projet.
5. Dans le workspace, ouvrir les **paramètres du modèle sémantique** : régler le paramètre du catalogue et les identifiants de connexion à Databricks.
6. Lancer une **actualisation** et attendre sa fin sans erreur.
7. Contrôler les totaux de référence (voir la checklist de la tâche).

## Contrôles avant la Prod

- [ ] Validation métier écrite en Test (email ou commentaire de PR)
- [ ] Release mergée dans `main` et tag posé
- [ ] Totaux Test identiques aux totaux attendus
- [ ] Plan de rollback : republier le fichier PBIP du tag précédent
- [ ] Publication hors période de clôture mensuelle des primes

## Rôles dans les workspaces

| Workspace | Resp. BI | Data Analyst, Business Analyst | Métier, Direction |
|---|---|---|---|
| Dev | Admin | Contributor | Aucun accès |
| Test | Admin | Viewer | Viewer pour la recette |
| Prod | Admin | Viewer | Partage par rapport ou audience |

## Points de vigilance

- Un modèle publié depuis le mauvais fichier ou la mauvaise branche écrase la version précédente : toujours vérifier la branche avant d'ouvrir le PBIP.
- Si la liaison Git ou un pipeline devient disponible (capacité Premium, PPU ou Fabric), remplacer cette procédure par la promotion automatique.
