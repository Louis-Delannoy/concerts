# Processus du projet

## Les phases

On pose la **structure** (UX) avant l'**apparence** (identité, UI) : on ne dessine pas une charte
pour des écrans qu'on ne connaît pas encore.

| # | Phase | Rôle principal | Livrables | Critère de sortie |
|---|-------|----------------|-----------|-------------------|
| 1 | Cadrage | PO / PM | Fiche vision, personas, benchmark, périmètre MVP, indicateurs de succès | Louis peut expliquer en 2 phrases quoi, pour qui, pourquoi |
| 2 | UX | UX designer | User stories priorisées, parcours, architecture de l'information, wireframes basse fidélité | Chaque story du MVP a un parcours et un écran |
| 3 | Identité | Directeur artistique | Nom, positionnement, moodboard, logo, charte (couleurs, typo, ton) | Charte validée, testée sur 2 wireframes |
| 4 | Design system | UI designer | Tokens (couleurs, typo, espacements, clair/sombre), composants documentés (Claude Design) | Tous les composants des wireframes existent |
| 5 | Maquettes | UI designer | Écrans haute fidélité, prototype cliquable, retours de 2-3 testeurs | Retours de test traités |
| 6 | Architecture | Tech lead | Stack, hébergement, auth, modèle de données, RGPD, CI — en ADR | ADR validés, dépôt de code initialisé |
| 7 | Dev MVP | Dev | Sprints, tests, mise en ligne bêta | Stories du MVP livrées et en ligne |

## Le suivi

- **GitHub Project** « Concerts » : tableau Kanban (À faire → En cours → En revue → Fait).
- **Milestones** : une par phase.
- **Issues** : un livrable ou une user story chacune.
- **Pull requests** : chaque livrable arrive en PR. Louis relit, commente, puis fusionne pour valider.
- **Revue de phase** : en fin de phase, une issue « Revue de phase N » récapitule les livrables
  et les décisions. Sa fermeture ouvre la phase suivante.

### Labels

- Phase : `phase:1-cadrage`, `phase:2-ux`, `phase:3-identite`, `phase:4-ds`, `phase:5-maquettes`, `phase:6-archi`, `phase:7-dev`
- Type : `type:livrable`, `type:story`, `type:decision`, `type:bug`, `type:question`

## Outils

- **Dépôt git** : source de vérité (doc et code).
- **Claude Design** (artifacts claude.ai) : identité, design system, maquettes. Chaque artifact est référencé dans `docs/design/`. Voir l'[ADR 0002](tech/adr/0002-outil-de-design.md).
- **Claude Code** : une session par phase ou par chantier. `CLAUDE.md` donne le contexte à chaque nouvelle session.
