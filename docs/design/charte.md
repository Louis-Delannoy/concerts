# Charte graphique

- Statut : accepté à la fusion de la PR
- Date : 2026-12-18
- Issue : #29
- Source : [moodboard](moodboard.md) (direction Sérigraphie), [logo](logo.md), [plateforme de marque](marque.md)
- Canevas : [Moshstory — Charte](https://claude.ai/artifact/6jxp14eKdESULFKLb4jju7) (Claude Design, privé, compte de Louis)

Une charte graphique fixe **les règles** de l'identité : couleurs, typographie, formes. Elle n'est pas encore le
design system (phase 4), qui transformera ces règles en composants réutilisables et en code. Sa valeur est d'éviter
qu'on redécide la couleur d'un bouton à chaque écran.

## Choix de Louis

Règle de la phase 3 : Louis propose avant Claude.

- **Thème clair** : sur papier crème, comme l'affiche.
- **Seconde couleur** : un **jaune passe**, celui des bracelets et des passes backstage, pour l'à venir.
- **Formes mixtes** : boutons et puces en pilule, cartes et champs à coins carrés.

Le thème sombre reste le thème par défaut (choix du moodboard).

## Couleurs

Chaque couleur est un **jeton** (*design token*) : un rôle nommé, avec une valeur par thème. L'interface utilise le
rôle (« accent »), jamais la valeur. Changer de thème revient à changer les valeurs, pas les écrans.

| Jeton | Sombre | Clair | Rôle | Contraste du texte sur le fond (sombre / clair) |
|-------|--------|-------|------|-------------------------------------------------|
| `fond` | `#141210` encre | `#F2E8D5` papier | Fond de l'app | — |
| `surface` | `#1E1B18` | `#FBF6EC` | Cartes, champs | — |
| `bordure` | `#3A352F` | `#C9BBA0` | Séparateurs, contours | décor |
| `texte` | `#F2E8D5` | `#141210` | Texte principal | 15,4:1 / 15,4:1 |
| `texte-2` | `#CFC5B3` carton | `#4A433B` | Texte secondaire | 10,9:1 / 8,0:1 |
| `discret` | `#8C8478` | `#5A5148` | Indications, exemples de saisie | 5,1:1 / 6,4:1 |
| `accent` | `#FF3D2E` rouge scène | `#B8231A` | Actions, liens, texte rouge | 5,3:1 / 5,3:1 |
| `passe` | `#F5C518` | `#F5C518` | À venir, badges (en fond) | fond seulement |

Le seuil visé est **WCAG 2.2 niveau AA** : 4,5:1 pour le texte courant, 3:1 pour le grand texte (24 px et plus).
Tous les ratios ont été calculés, pas estimés. Sur `surface`, `discret` sombre descend à 4,6:1 : il passe encore.

### Trois règles qui découlent des calculs

1. **Le thème clair a son propre rouge.** Le rouge scène sur papier ne fait que 2,9:1. Sur fond clair, le texte et les
   liens rouges prennent `#B8231A`. Le rouge scène reste pour les fonds (bouton +, carte de rappel, logo), dans les
   deux thèmes.
2. **Sur le rouge scène, le texte est toujours encre** (5,3:1). Papier sur rouge : 2,9:1, interdit.
3. **Le jaune passe est un fond, jamais un texte** (1,3:1 sur papier). Il porte du texte encre (11,5:1).

## Typographie

Deux familles, libres (Google Fonts, licence SIL Open Font) :

- **Big Shoulders Display** crie, comme une affiche : titres, dates, chiffres. Jamais sous 20 px.
- **Barlow** parle : tout le reste.

| Style | Famille et graisse | Taille / interligne | Usage |
|-------|--------------------|---------------------|-------|
| `affiche` | Big Shoulders 900, capitales | 56 / 0,9 | Grands chiffres (statistiques) |
| `titre-1` | Big Shoulders 900, capitales | 40 / 1 | Titre d'écran |
| `titre-2` | Big Shoulders 800 | 28 / 1,1 | Titre de carte (« Alors, c'était comment ? ») |
| `titre-3` | Big Shoulders 800, capitales, +0,04 em | 20 / 1,2 | Section de liste (« À venir », « 2026 ») |
| `corps-fort` | Barlow 600 | 17 / 1,3 | Titre de ligne (« Gojira + 2 à l'Aéronef ») |
| `corps` | Barlow 400 | 16 / 1,45 | Texte courant, saisie |
| `secondaire` | Barlow 400, `texte-2` | 14 / 1,4 | Lieu, ville, détails |
| `étiquette` | Barlow 600, capitales, +0,12 em | 13 | Libellés de champs |

Tailles en px, pour un téléphone. **Les champs de saisie font 16 px au moins** : en dessous, Safari sur iPhone zoome
la page quand on touche le champ.

## Formes

- **Ce qui se touche est rond, ce qui se lit est carré.** Boutons et puces : pilule. Cartes et champs : 4 px.
- **Espacements** par pas de 4 : 4, 8, 12, 16, 24, 32, 48.
- **Zones tactiles** de 44 px au moins (recommandation Apple et WCAG 2.5.8).
- **Icônes** au trait de 2 px, bouts ronds, sur une grille de 24 px.

## Composants de base

Ce sont des esquisses, pas encore le design system : ils servent à tester les règles.

| Composant | Règle |
|-----------|-------|
| Bouton principal | Pilule rouge scène, texte encre. Un seul par écran. |
| Bouton secondaire | Pilule à contour `texte`, fond transparent. |
| Bouton texte | Texte `accent`, sans fond (« Plus tard »). |
| Bouton + | Rond de 64 px, rouge scène, seul élément flottant de l'app. |
| Champ | Fond `surface`, contour `bordure`, 48 px de haut ; contour `accent` de 2 px quand il est actif. |
| Puces d'appréciation | Claque, Énorme, Bon, Bof, Raté. Choisie : rouge plein, texte encre. |
| Part du set vue | Segments Entier, ¾, ½, ¼, Pas vu. Choisi : fond `texte`, texte `fond`. |
| Badge | Pilule ; « À venir » en jaune passe. |
| Ligne de concert | Carte `surface` ; date en Big Shoulders, sur jaune passe pour un concert à venir. |

## Application aux wireframes

Critère de sortie de l'issue : la charte appliquée au carnet et à l'ajout. Trois écrans sur le canevas :

- **Carnet, sombre et clair.** C'est le même composant avec l'autre thème : c'est la preuve que les jetons suffisent.
  Le rappel « Alors, c'était comment ? » devient une carte rouge scène, la seule tache de couleur forte de l'écran.
- **Ajouter un concert.** L'écran règle deux leçons des [wireframes](../ux/wireframes.md) :
  - leçon 1 : trois raccourcis de date au lieu de quatre (« Année seule » passe dans « Autre date… ») ;
  - leçon 2 : l'appréciation se donne en un geste, par des puces sur la ligne du set. Les libellés courts de la
    [marque](marque.md) le permettent : cinq puces tiennent sur la largeur d'un téléphone.

## Ce qui reste ouvert

- **Le mot bousculé et le mot droit** (réserve du [logo](logo.md)) : sur les écrans, seul le symbole apparaît, avec
  le titre de l'écran. La question reviendra pour l'écran d'accueil et la page publique.
- **La texture trame** (moodboard) n'est pas encore utilisée. Elle reste réservée aux grands visuels, jamais sous du texte.
- **Les captures** de la charte sont dans [`captures/charte/`](captures/charte/) ; celles du moodboard et du logo
  restent à exporter.
- **Le favicon** se lisait comme une main cornue dans l'en-tête du carnet : il est redessiné (la foule de dos, voir le
  [logo](logo.md)). Les captures montrent encore l'ancien.
