# ADR 0002 — Claude Design comme outil de design

- Statut : accepté
- Date : 2026-12-17
- Décideur : Louis

## Contexte

Les phases 3 à 5 (identité, design system, maquettes) demandent un outil de design.
Le standard du métier est Figma. Mais avec l'offre gratuite, Claude n'a droit qu'à 20 appels par mois
au serveur MCP de Figma, ce qui est trop peu pour produire un design system ou des maquettes.
Il faudrait un siège Full en offre Professional (16 $/mois).

## Décision

Tout le design se fait dans **Claude Design** (types d'artifact « Design System » et « Design » de claude.ai) :
- identité et pistes exploratoires ;
- design system : tokens et composants en HTML/CSS, avec aperçus réels ;
- maquettes et prototype cliquable.

Chaque livrable de design est un artifact claude.ai. Son lien et les décisions qu'il porte
sont consignés dans `docs/design/`, et validés par PR comme le reste.

## Alternatives écartées

- **Figma (Professional, siège Full)** : standard du métier et contrôle fin,
  mais payant, et l'apprentissage de l'outil lui-même n'est pas un objectif du projet.
- **Mélange** (Claude Design pour explorer, Figma pour le design system et les maquettes) :
  apprentissage complet du rôle de designer UI, au prix de deux outils à synchroniser.

## Conséquences

- Pas de coût supplémentaire.
- Le design system est déjà du code : moins d'écart entre maquette et produit au moment du dev.
- Les fichiers vivent dans claude.ai, pas dans un format qu'un designer externe reprendrait facilement.
  Si un designer rejoint le projet, on réévaluera.
- Louis pratique le rôle de directeur artistique (il dirige, valide, arbitre)
  plus que celui de designer UI qui manipule l'outil.
