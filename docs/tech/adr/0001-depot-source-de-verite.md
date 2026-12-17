# ADR 0001 — Le dépôt git comme source de vérité, GitHub Projects pour le suivi

- Statut : accepté (fusion de la PR, 17/12/2026)
- Date : 2026-12-17

## Contexte

Le projet suit un workflow produit complet (cadrage → UX → design → dev), mené à deux :
Louis décide, Claude propose et produit. Les échanges ont lieu dans des sessions Claude Code
qui ne partagent pas leur mémoire. Il faut un suivi clair, qui tienne quand le projet grossit.

## Décision

- Toute la documentation produit, design et technique vit en Markdown dans le dépôt (`docs/`).
- Le suivi se fait dans GitHub : issues, milestones (une par phase), labels, et un GitHub Project en Kanban.
- La validation passe par les pull requests : un livrable est validé quand Louis fusionne sa PR.
- `CLAUDE.md` résume le contexte et les règles pour chaque nouvelle session.

## Alternatives écartées

- **Project claude.ai** : pratique pour discuter, mais ne touche ni aux fichiers, ni à git, ni à Figma.
  Ferait doublon avec le dépôt.
- **Notion / Linear** : très bons outils, mais un outil de plus à synchroniser avec le code.
  On pourra y passer si le projet prend une dimension d'équipe.

## Conséquences

- L'historique des décisions est versionné avec le code et relisible.
- Le dépôt étant public, aucune donnée personnelle ne doit y entrer.
- Les maquettes restent dans l'outil de design (voir ADR 0002) : `docs/design/` en garde les liens et les décisions.
