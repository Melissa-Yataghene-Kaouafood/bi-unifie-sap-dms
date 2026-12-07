Bash
cat << 'EOF' > README.md
# BI Unifié SAP-DMS (IN SAP + Historique DMS, OUT DMS)

## Stratégie de branches (GitFlow)
- `main` : Production (référence stable déployée en Prod)
- `develop` : Intégration et recette / Test
- `feature/<id>-<nom>` : une branche par tâche ou lot (ex. `feature/E1.1-connecteur-sap`)
- `release/vX.Y` : stabilisation avant mise en production
- `hotfix/<nom>` : correction urgente sur `main`

## Conventions
- Branches : minuscules avec tirets (`feature/E1.1-connecteur-sap`)
- Commits : `feat(ID): ...`, `fix(ID): ...`, `chore(ID): ...`
- Tables Databricks : `snake_case` (`bronze_*`, `silver_*`, `gold_*`)
EOF