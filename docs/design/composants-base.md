# Composants de base

- Statut : accepté à la fusion de la PR
- Date : 2026-12-18
- Issue : #39
- Source : [inventaire des composants](inventaire-composants.md), [jetons](jetons.css)
- Canevas : [Moshstory — Composants](https://claude.ai/artifact/8T3JTVsA4K6gbBEAF9vUqe) (Claude Design, privé, compte de Louis)

Les **atomes** de l'inventaire (C01 à C14), plus les manques qui en relèvent (C37, C38, C40, C41, C42) : chacun avec
ses variantes, tous ses états et ses règles d'accessibilité.

## Choix de Louis

| Question | Choix | Conséquence |
|----------|-------|-------------|
| Sous quelle forme ? | **Canevas seulement** | Pas de code dans cette phase : l'écriture des composants (framework, façon d'écrire le CSS) se décide en phase 6. |
| Icônes | **Une bibliothèque libre** | Tracés au style de Lucide (licence ISC) : trait de 2 px, bouts ronds, grille de 24, notre règle exacte. La bibliothèque précise et son intégration se choisissent en phase 6. |
| Sélecteur de date | **Sur mesure** | Aux couleurs de la charte, avec les trois modes en un composant. Plus de travail d'accessibilité qu'un calendrier natif (voir plus bas). |

## Les jetons, testés en vrai

Le canevas charge le fichier [`jetons.css`](jetons.css) : aucune couleur ni taille n'est écrite en dur dans les
planches, tout passe par `var(--ms-…)`. La bande « thème clair » de la planche des boutons applique
`data-theme="clair"` à des composants identiques : le thème change sans toucher aux composants. C'est la preuve que
les jetons suffisent.

## Les planches

| Planche | Composants | Contenu |
|---------|------------|---------|
| Boutons | C01 à C04 | 3 variantes (principal, secondaire, texte) × 5 états ; bouton icône, bouton +, lien de retour ; thème clair |
| Champs | C05 à C07, C38 | Champ : vide, rempli, focus, erreur, désactivé, avec aide ; zone de texte ; case à cocher |
| Puces | C08 à C11, C14 | Raccourcis de date, appréciations, part du set vue, badges, titres de section |
| Icônes | C12, C13 | 14 icônes et leurs tailles ; logo (symbole, icône, favicon) |
| Retours | C37, C41 | Messages brefs (confirmation, problème) ; barre de progression, roue, bouton en chargement |
| Listes | C42 | Liste déroulante fermée et ouverte ; boutons radio |
| Date | C40 | Sélecteur en trois modes : jour, année seule, plusieurs jours |

## Les états, une seule règle pour tous

| État | Règle | Pourquoi |
|------|-------|----------|
| Appui | Assombri, enfoncé d'un pixel | Le doigt cache le bouton : le retour doit se voir autour |
| Focus | Anneau de 2 px couleur `focus`, décalé de 2 px | Navigation au clavier (WCAG 2.4.7) ; à l'intérieur pour les segments collés |
| Désactivé | Opacité 40 % | WCAG n'exige pas de contraste pour un contrôle inactif ; à n'utiliser que si la raison est visible |
| Chargement | Une roue remplace le libellé, la largeur ne bouge pas | Rien ne saute dans l'écran |
| Erreur | Contour épais `accent`, message dessous avec une icône | Jamais la couleur seule |
| Choisi | Puces : fond `accent-fond`, texte `sur-accent`. Segments : fond `texte`, texte `fond` | Un seul « choisi » dans toute l'app |

## Règles d'usage

- **Un seul bouton principal par écran.** Le reste en secondaire ou en texte.
- **Les actions dangereuses** (supprimer) sont des boutons texte, suivis d'une confirmation (décision de l'inventaire).
- **Un champ a toujours un libellé visible**, jamais le seul exemple grisé, qui disparaît à la saisie. 16 px au moins.
- **L'erreur dit quoi faire** (« Ajoute au moins un artiste »), pas ce qui ne va pas, et elle est reliée au champ
  (`aria-describedby`).
- **Quel contrôle pour un choix unique** : des puces pour un choix rapide et visuel (date, appréciation), des boutons
  radio pour peu d'options qui demandent une explication (format d'export), une liste déroulante pour beaucoup
  d'options (colonnes d'un tableur).
- **Les messages brefs** restent 4 secondes, au-dessus du bouton +, avec une action au plus. Problème : rôle `alert`.
- **Chargement** : rien sous une seconde ; une roue au-delà ; une barre avec des chiffres quand l'avancement est connu.
- **Une icône seule dans un bouton a un `aria-label`** ; à côté d'un texte, elle est décorative.
- **Mouvement** : avec le réglage « réduire les animations », la roue s'arrête et les messages apparaissent sans glisser.

## Le sélecteur de date sur mesure

Un seul composant pour les trois cas de l'ajout, ouvert en panneau depuis « Autre date… » :

- **Jour** : une grille de mois. Aujourd'hui est cerclé, le jour choisi est plein : deux formes, pas deux couleurs.
- **Année seule** : une grille d'années, pour les vieux concerts dont on a oublié la date. Le concert est rangé en fin
  d'année dans le carnet.
- **Plusieurs jours** : on touche le premier jour, puis le dernier ; les jours entre les deux forment une bande.

Le prix du sur-mesure, à tenir en phase 7 :
- chaque jour est un bouton nommé en entier (« 12 décembre 2026 ») ;
- les flèches du clavier passent d'un jour à l'autre, Page suivante change de mois ;
- « Saisir au clavier » ouvre un simple champ de date, la porte de sortie pour qui ne peut pas utiliser la grille ;
- le tout sera testé au lecteur d'écran (VoiceOver, TalkBack).

## Ce qui reste

- **Les composants composés** (C15 à C36, C39) : issue #40.
- **Les captures** du canevas, à exporter dans `docs/design/captures/` avec celles des autres livrables de la phase.
