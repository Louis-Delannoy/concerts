# Concerts — contexte projet

Web app de suivi de concerts (passés et à venir), destinée à tout le monde.
Le projet est aussi un exercice d'apprentissage pour Louis, développeur de métier :
il veut pratiquer tout le workflow produit (PO, PM, UX/UI, design system, dev).

## Rôles

- **Louis** : décideur. Il valide chaque livrable. Rien n'est considéré comme acquis sans sa validation.
- **Claude** : propose, rédige, produit, et explique le *pourquoi* de chaque pratique
  (c'est un projet d'apprentissage : nommer la méthode utilisée, ses alternatives et ses limites).

## Règles de travail

- Langue : français pour la doc, les issues, les PR et les messages de commit.
- Le dépôt est la source de vérité. Toute décision vit dans `docs/`, pas dans une conversation.
- Une phase ne commence que lorsque la précédente est validée (voir `docs/process.md`).
- Chaque livrable = une issue GitHub, une branche, une pull request. Louis valide en fusionnant.
- Ne jamais fusionner une PR soi-même. Ne jamais pousser directement sur `main`.
- Dans les PR, lier l'issue avec un mot-clé anglais (`Closes #12`) : GitHub ne reconnaît pas « Ferme ».
- Éviter d'empiler les PR : au plus 2 PR ouvertes à la fois, à fusionner au fil de l'eau.
- Un document soumis en PR porte le statut « accepté à la fusion de la PR » : fusionner vaut acceptation. Pendant la relecture, la PR fait foi.
- Phase 3 (identité) : Louis fait une proposition avant Claude sur chaque livrable, au moins sur un point.
- Les designs validés sont exportés en captures dans `docs/design/` : le dépôt reste la source de vérité.
- Une décision structurante = un ADR dans `docs/tech/adr/` (ou `docs/produit/decisions/` pour le produit).
- Le dépôt est **public** : aucune donnée personnelle (emails, vraies listes de concerts d'utilisateurs, secrets).

## Conventions

- Branches : `<type>/<sujet-court>` — types : `docs`, `design`, `feat`, `fix`, `chore`, `setup`.
- Commits : [Conventional Commits](https://www.conventionalcommits.org/fr/) en français (`docs: ajoute la fiche vision`).
- Issues : un label `phase:*` et un label `type:*` (voir `docs/process.md`), rattachées au milestone de la phase.

## Où trouver quoi

- `docs/process.md` : phases, critères de sortie, suivi.
- `docs/produit/` : vision, personas, benchmark, user stories, périmètre MVP.
- `docs/ux/` : parcours, architecture de l'information, wireframes.
- `docs/design/` : identité, charte, design system, liens vers les artifacts Claude Design (ADR 0002 : pas de Figma).
- `docs/tech/` : architecture, ADR.
- `legacy/artifact-v0/` : premier prototype (artifact claude.ai, décembre 2026). Référence fonctionnelle, pas une base de code.

## Ce que fait le prototype v0 (référence fonctionnelle)

- Concerts (nom, année ou date, ville) avec leur programmation (artistes).
- Chaque set : points = part du set vue (1 entier, 0,75, 0,5, 0,25, 0) et une appréciation parmi
  Super en live / Concert excellent / Performance excellente / Son dégueu / Nul / 20.
- Classement des artistes par points, concerts par année, section « À venir ».
