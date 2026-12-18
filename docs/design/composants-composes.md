# Composants composés

- Statut : accepté à la fusion de la PR
- Date : 2026-12-18
- Issue : #40
- Source : [inventaire des composants](inventaire-composants.md), [composants de base](composants-base.md), [jetons](jetons.css)
- Canevas : [Moshstory — Composants](https://claude.ai/artifact/8T3JTVsA4K6gbBEAF9vUqe), sous les atomes (Claude Design, privé, compte de Louis)

Les **molécules** (C15 à C26) et les **organismes** (C27 à C36) de l'inventaire, plus le manque C39 (aucun résultat).
Ils sont construits avec les atomes : aucune couleur, taille ou forme nouvelle, seulement des assemblages.

## Choix de Louis

| Question | Choix | Conséquence |
|----------|-------|-------------|
| Où s'ouvre la confirmation (C32) ? | **Panneau du bas** | Le même panneau que le sélecteur de date : un seul motif pour tout ce qui passe par-dessus un écran. Les boutons sont à portée du pouce. |
| Forme du menu | **Écran entier** | Comme dans les wireframes. Assemblé sans composant nouveau : en-tête C28 « menu » et lignes C22. |
| Image de l'état vide (C34) | **Le symbole en grand** | Le logo sert d'illustration : rien à dessiner en plus, et la marque est là dès le premier lancement. |
| Voile derrière un panneau | **Un jeton `--ms-voile`** | Ajouté à [`jetons.css`](jetons.css) dans cette PR (primitive `encre-60`, rôle `voile`). Les 12 planches n'ont plus aucune couleur en dur, sauf l'icône et le favicon, qui gardent des couleurs fixes hors de l'app. |

## Les planches

| Planche | Composants | Contenu |
|---------|------------|---------|
| Lignes | C19 à C22, C24, C25 | Ligne de concert (passé, à venir, année seule, festival ; appui, focus), de résultat, de set, de menu, d'import, de classement |
| Recherche | C15 à C18, C23, C33, C39 | Recherche fermée et en saisie, suggestions de lieu, raccourcis de date, filtres actifs, compteurs, aucun résultat |
| Cartes | C26, C30, C31, C34, C35 | État vide, carte de rappel, proposition de compte, bandeau, section « Plus » |
| Écrans | C28, C29, C36 | Les 4 en-têtes, la liste du carnet, le graphique par année |
| Panneaux | C27, C32, menu | Bloc set, confirmation en panneau du bas, menu en écran entier |

## Ce que l'assemblage a montré

- **Le menu n'a demandé aucun composant nouveau.** C'est le but de l'atomic design : plus on monte, plus on assemble
  et moins on dessine. Un écran qui réclame un composant inédit est un signal : soit l'inventaire a un trou, soit
  l'écran s'écarte du système.
- **Il manquait un jeton**, le voile. Le système ne se voit complet qu'en l'utilisant : c'est la règle de la
  rétrospective de la phase 3 (tester chaque élément dans un vrai écran).
- **Les filtres actifs (C18) ont un fond `texte`**, comme un segment choisi, pour ne pas les confondre avec les puces
  de choix : un filtre se retire, une puce se choisit.

## Règles d'usage

- **Une ligne se touche sur toute sa largeur** et mène à une seule destination. Dans une ligne de set, seul le nom
  de l'artiste est un lien.
- **La liste du carnet** : à venir d'abord, puis les années du plus récent au plus ancien. 96 px de marge en bas : le
  bouton + ne cache jamais la dernière ligne (leçon 6 des wireframes).
- **Suggestions** (C16) : les valeurs connues d'abord, avec leur nombre de concerts, pour éviter les doublons ;
  créer reste possible, en dernier.
- **Aucun résultat** (C39) : l'impasse devient un raccourci, « Ajouter ce concert » ouvre l'ajout pré-rempli.
- **Bandeau ou message bref** : le message bref (C37) dit ce qui vient de se passer ; le bandeau (C26), ce qui reste
  vrai (pas de compte).
- **Cartes** (C30, C31) : une seule à la fois, au-dessus de la liste. La proposition de compte n'apparaît jamais au
  premier lancement.
- **Confirmation** (C32) : le titre pose la question, le texte dit ce qui sera perdu, le bouton répète l'action
  (« Supprimer le concert », jamais « OK »). Le focus va sur « Annuler » à l'ouverture. Retirer un set dans l'ajout
  ne demande pas de confirmation : rien n'est encore enregistré.
- **Graphique** (C36) : la valeur est écrite sur chaque barre, et une description complète est donnée aux lecteurs
  d'écran. Les données des planches sont inventées.

## Ce qui reste

- **La documentation du design system** : issue #41.
- **Les captures** du canevas, à exporter à la revue de phase (#42).
