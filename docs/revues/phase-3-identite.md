# Revue de phase 3 — Identité

- Statut : accepté à la fusion de la PR
- Date : 2026-12-18
- Participants : Louis (décideur), Claude
- Issue : #30

## Livrables

| Livrable | Document | PR |
|----------|----------|----|
| Nom : Moshstory | [`nom.md`](../design/nom.md) | #32 |
| Plateforme de marque et ton | [`marque.md`](../design/marque.md) | #33 |
| Moodboard : direction Sérigraphie | [`moodboard.md`](../design/moodboard.md), [canevas](https://claude.ai/artifact/JqZE8WKjktYcnemfm4ASDm) | #34 |
| Logo : la foule et le mot bousculé | [`logo.md`](../design/logo.md), SVG dans [`logo/`](../design/logo/), [canevas](https://claude.ai/artifact/PPgXLcYS8Uc9FUapdfyA9J) | #35 |
| Charte graphique | [`charte.md`](../design/charte.md), [captures](../design/captures/charte/), [canevas](https://claude.ai/artifact/6jxp14eKdESULFKLb4jju7) | #36 |

## Critère de sortie

> Charte validée, testée sur 2 wireframes.

**Rempli.** La charte est fusionnée et appliquée au carnet (thèmes sombre et clair) et à
l'ajout de concert. Les captures sont dans le dépôt :

| Carnet sombre | Carnet clair | Ajouter un concert |
|---------------|--------------|--------------------|
| ![Carnet, thème sombre](../design/captures/charte/carnet-sombre.png) | ![Carnet, thème clair](../design/captures/charte/carnet-clair.png) | ![Ajouter un concert](../design/captures/charte/ajout.png) |

**Un défaut trouvé et corrigé pendant la revue : le favicon se lisait comme une main cornue.** Vu en petit dans
l'en-tête du carnet (captures ci-dessus), la silhouette aux bras en V devenait deux pointes autour d'une tête ronde :
la main du metal (🤘), justement ce que la contrainte du logo écartait. Le défaut n'était pas visible sur la planche du
logo, où l'icône était montrée seule. Trois pistes ont été testées en situation ; Louis a retenu **la foule de dos**
(trois têtes et épaules, sans bras) pour l'icône et le favicon. Détail dans le [logo](../design/logo.md).
Les captures montrent encore l'ancien favicon : elles gardent la trace du défaut.

## Décisions prises

| Décision | Où elle est écrite |
|----------|--------------------|
| Le nom : Moshstory ; Pitstales examiné puis écarté | Nom |
| Signature : « Toutes tes histoires de concert » | Plateforme de marque |
| Personnalité : complice, brut, précis, chaleureux | Plateforme de marque |
| Appréciations : Claque, Énorme, Bon, Bof, Raté ; part vue : Entier, ¾, ½, ¼, Pas vu | Plateforme de marque |
| Direction visuelle Sérigraphie, thème sombre par défaut | Moodboard |
| Logo : trois silhouettes bras levés devant le disque rouge, mot bousculé ; pas de main cornue | Logo |
| Icône et favicon : la foule de dos, sans bras (correction de la revue) | Logo |
| Un logo se décline par taille : symbole, icône, favicon | Logo |
| Thème clair sur papier crème, avec son propre rouge pour le texte (#B8231A) | Charte |
| Seconde couleur : le jaune passe, pour l'à venir, en fond seulement | Charte |
| Formes mixtes : ce qui se touche est rond, ce qui se lit est carré | Charte |
| Appréciation en un geste (puces sur la ligne du set), trois raccourcis de date | Charte, écran d'ajout |

## Ce qui reste ouvert

| Sujet | Quand |
|-------|-------|
| Mot bousculé ou mot droit selon le format (réserve du logo) | Phase 5, écran d'accueil |
| Texture trame du moodboard, pas encore utilisée | Phase 5, grands visuels |
| Captures du moodboard et du logo (seule la charte est exportée) | Avec la revue de phase 4 |
| Dépôt des domaines, recherche de marques (INPI, EUIPO), comptes sociaux | Avant un lancement public |
| Entretiens utilisateurs (#10) et test en main de 3 apps concurrentes | Phase 5 |

## Rétrospective

**Ce qui a marché** (choix de Louis)
- **Proposer d'abord.** La règle issue de la phase 2 a tenu : Moshstory, la foule, le papier crème et le jaune passe
  viennent de Louis. Chaque livrable partait de son idée, Claude la développait.
- **Voir plusieurs pistes.** Les canevas à trois pistes (moodboard, logo) permettent de choisir en comparant,
  plutôt que d'approuver ou de refuser une seule proposition.
- **L'itération du logo.** Le retour « difficile de reconnaître quelqu'un » a mené à une question de perception
  (quels indices font reconnaître une silhouette) et à un meilleur dessin.

**Ce qui a coincé**
- Rien de notable pour Louis.
- Côté Claude : les PR parallèles touchaient toutes l'index `docs/design/README.md` ; Louis a dû résoudre le conflit
  du logo. Et le défaut du favicon n'a été vu qu'à l'export : la planche du logo le montrait seul, pas dans un écran.
  Il a été corrigé dans la revue.

**Ce qu'on change**
- **Tester un élément dans son contexte, pas seulement seul.** Un logo, une icône, une couleur se jugent dans un
  écran réel. En phase 4, chaque composant est montré dans au moins un écran.
- **Mettre l'index à jour dans la revue de phase**, plus dans chaque PR de livrable : il n'y a plus de conflit.

## Ce que la phase 3 a fait pratiquer

- **Naming** : familles de noms (descriptif, évocateur, inventé, détourné), vérification des domaines par RDAP.
- **Plateforme de marque** : personnalité, grille « est / n'est pas », règles d'écriture, lexique de l'interface.
- **Moodboard** : directions visuelles comparées, choix d'une direction et de ce qu'on en garde.
- **Logo** : test à 32 px, déclinaison par taille, contraintes posées avant de dessiner, itération sur retour.
- **Charte** : jetons de couleur, contrastes WCAG calculés, échelle typographique, règles de formes, application
  à des écrans réels.

## Suite : phase 4 — Design system

Objectif : transformer la charte en pièces réutilisables, documentées et prêtes pour le code. Critère de sortie :
tous les composants des wireframes existent.

1. Inventaire des composants (#37).
2. Jetons de design : JSON source et variables CSS, thèmes clair et sombre (#38).
3. Composants de base : boutons, champs, puces, segments, badges, icônes (#39).
4. Composants composés : ligne de concert, carte de rappel, bloc set, en-tête, recherche, menu, états vides (#40).
5. Documentation du design system, dans Claude Design et dans `docs/design/` (#41).
6. Revue de phase 4 (#42).

