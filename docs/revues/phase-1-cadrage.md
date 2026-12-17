# Revue de phase 1 — Cadrage

- Date : 2026-12-17
- Participants : Louis (décideur), Claude
- Issue : #7

Une revue de phase sert à deux choses : vérifier que la phase a produit ce qu'elle devait
(les livrables et le critère de sortie), et améliorer la façon de travailler avant la phase suivante (la rétrospective).

## Livrables

| Livrable | Document | Statut |
|----------|----------|--------|
| Mise en place du dépôt et du suivi | [`process.md`](../process.md), [`CLAUDE.md`](../../CLAUDE.md) | Accepté |
| Fiche vision | [`vision.md`](../produit/vision.md) | Accepté |
| Personas | [`personas.md`](../produit/personas.md) | Accepté comme proto-personas |
| Benchmark | [`benchmark.md`](../produit/benchmark.md) | Accepté, test en main à faire |
| Périmètre du MVP et indicateurs | [`mvp.md`](../produit/mvp.md) | Accepté, 3 questions ouvertes |

## Décisions prises

| Décision | Où elle est écrite |
|----------|--------------------|
| Le dépôt est la source de vérité, le suivi se fait dans GitHub | [ADR 0001](../tech/adr/0001-depot-source-de-verite.md) |
| Le design se fait dans Claude Design, pas Figma | [ADR 0002](../tech/adr/0002-outil-de-design.md) |
| Vision : garder sans effort la mémoire de ses concerts et la retrouver en quelques secondes | Fiche vision |
| 4 principes produit : saisie sans corvée, tes concerts d'abord, sobre, pensé pour l'utilisateur | Fiche vision |
| Tous styles musicaux, pas de billetterie, pas de réseau social, pas de découverte en v1 | Fiche vision |
| Thomas, le collectionneur, est le persona principal | Personas |
| Positionnement : retrouver un concert en quelques secondes (B), rien de bloqué sur ses souvenirs (D) | Benchmark |
| MVP : recherche instantanée, saisie rapide, import CSV, export ; photos en Should | Périmètre du MVP |

## Ce qui reste ouvert

Reporté, avec la phase où on le traitera :

| Sujet | Phase |
|-------|-------|
| Entretiens utilisateurs, pour valider les personas et les hypothèses (#10) | 2 — UX |
| Faut-il un compte dès le premier usage ? | 2 — UX |
| Import Setlist.fm plutôt que, ou en plus de, l'import CSV ? | 2 — UX |
| Test en main de 3 apps concurrentes, par Louis | Avant la fin de la phase 2 |
| Stockage des photos, et donc photos en Must ou en Should | 6 — Architecture |
| Mesure des indicateurs dans le respect du RGPD | 6 — Architecture |

## Critère de sortie

> Louis peut expliquer le produit en deux phrases : quoi, pour qui, pourquoi.

La réponse de Louis, sans relire la fiche vision :

> « Une app pour retrouver tous ses concerts en quelques secondes. »

**Analyse.** Le *quoi* est net, et c'est exactement la promesse B du positionnement : la vision est intégrée.
Il manque le *pour qui* (les fans qui vont souvent en concert, tous styles) et le *pourquoi nous*
(sans effort, et rien de bloqué sur ses souvenirs). Une seconde phrase est attendue pour valider le critère.

## Rétrospective

Format « ce qui a marché, ce qui a coincé, ce qu'on change ».

**Ce qui a marché**
- Les ateliers par petits blocs de questions : rapides, et chaque réponse a nourri un livrable.
- Chaque décision est écrite et datée, avec son origine.
- Le benchmark a révélé un marché encombré avant qu'on investisse dans le design, au lieu d'après.

**Ce qui a coincé**
- **Cinq PR empilées** : difficile à relire, et la fusion s'est faite de haut en bas.
  Le contenu est bien arrivé sur `main`, mais l'ordre aurait pu tout mélanger.
- **Les issues ne se sont pas fermées seules** : le mot-clé « Ferme » n'est pas reconnu par GitHub.
- **Les statuts des documents** sont restés « proposé » après fusion.

**Ce qu'on change** (déjà inscrit dans `CLAUDE.md` et le modèle de PR)
- Au plus 2 PR ouvertes à la fois, fusionnées au fil de l'eau.
- Mot-clé anglais dans les PR : `Closes #12`.
- Le statut passe à « accepté » dans la PR, avant fusion.
- La suppression automatique des branches après fusion est activée sur le dépôt.

## Ce que la phase 1 a fait pratiquer

- **PO** : vision produit (*Product Vision Board*), *elevator pitch*, principes produit, MoSCoW.
- **UX** : proto-personas et anti-personas (Lean UX), hypothèses à vérifier.
- **PM** : benchmark concurrentiel, positionnement, indicateurs de succès et *North Star*.
- **Suivi** : milestones, issues, PR comme validation, ADR.

## Suite : phase 2 — UX

Objectif : chaque story du MVP a un parcours et un écran.

1. Entretiens utilisateurs (#10), en parallèle des autres livrables.
2. User stories priorisées, tirées des Must et Should du MVP.
3. Parcours utilisateurs des moments clés : ajouter un concert, retrouver un concert, importer son tableur.
4. Architecture de l'information : les écrans et la navigation.
5. Wireframes basse fidélité, dans Claude Design.
