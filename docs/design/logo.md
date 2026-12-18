# Logo

- Statut : accepté à la fusion de la PR
- Date : 2026-12-18
- Issue : #28
- Décision : **combinaison des pistes 1 et 2** (Louis)
- Canevas : [Moshstory — Logo](https://claude.ai/artifact/PPgXLcYS8Uc9FUapdfyA9J) (Claude Design, privé, compte de Louis)

## Méthode

1. Partir de l'idée de Louis (règle de la phase 3) : **la foule**.
2. Explorer plusieurs pistes dans la direction du moodboard (Sérigraphie), chacune montrée sur fond sombre,
   sur papier, et en icône à 180, 60 et 32 px. **L'icône à 32 px est le test le plus dur** : un logo qui ne tient
   pas en petit ne tient pas sur un écran d'accueil.
3. Itérer sur les retours, puis choisir.

**Contrainte fixée avant de dessiner** : pas de main cornue ni de clichés metal. Le logo doit parler à tous les fans
de live, comme la signature « Toutes tes histoires de concert ».

## Les pistes

| Piste | Idée | Pour | Contre |
|-------|------|------|--------|
| 1 · Bras levés | La foule à contre-jour devant le disque rouge | Fidèle à l'idée de Louis | Des traits seuls ne se lisent pas comme des personnes (retour de Louis) |
| 2 · Bousculade | Les lettres bousculées forment la foule, le O est le disque | Simple à décliner | L'icône (un M) ne montre pas la foule |
| 3 · Main levée | Une main ouverte dans le projecteur | Lisible en petit, geste universel | Une main seule, pas une foule |

## Décision : la combinaison des pistes 1 et 2

**Retour de Louis** : « 1 est pas trop mal mais difficile de reconnaître quelqu'un qui lève les bras. »

La foule a été redessinée avec les quatre indices qui font reconnaître une silhouette humaine : une tête, des épaules,
des bras en V, des mains. Trois personnes à des hauteurs différentes, celle du centre devant, donnent la profondeur.
Le mot vient de la piste 2 : lettres bousculées, O rouge en écho au disque.

## Les éléments

| Élément | Fichier | Usage |
|---------|---------|-------|
| Symbole | [`logo/symbole.svg`](logo/symbole.svg) | Trois silhouettes devant le disque rouge. À partir de 96 px. |
| Icône d'app | [`logo/icone.svg`](logo/icone.svg) | La foule de dos : trois têtes et épaules, sans bras, devant le disque. Écran d'accueil, 48 à 512 px. |
| Favicon | [`logo/favicon.svg`](logo/favicon.svg) | Même motif que l'icône. Onglet du navigateur, 16 à 32 px. |
| Mot | Typographie | MOSHSTORY en Big Shoulders Display Black, lettres décalées et inclinées, O en rouge scène. |

**Un logo se décline par taille, il ne se réduit pas** : en dessous de 96 px, les bras levés deviennent illisibles,
on n'en garde que la foule : des têtes et des épaules, plus grosses.

### Correction de l'icône et du favicon (revue de phase 3)

La première version gardait une seule silhouette, bras en V. Dans l'en-tête du carnet, à 34 px, les deux bras autour
de la tête se lisaient comme **une main cornue**, ce que la contrainte de départ écartait. Le défaut ne se voyait pas
sur la planche du logo, où l'icône était montrée seule.

Trois pistes ont été testées en situation (en-tête sombre et clair, onglet à 16 px, écran d'accueil) sur le
[canevas](https://claude.ai/artifact/PPgXLcYS8Uc9FUapdfyA9J), planche « Correction · favicon » :
la foule de dos, un poing levé, le M penché. **Louis a retenu la foule de dos**, pour l'icône comme pour le favicon :
sans aucun bras, aucune lecture en main n'est possible, et c'est toujours le public vu de la fosse.

### Le mot bousculé

Chaque lettre de MOSHSTORY est inclinée et décalée verticalement, toujours de la même façon :

| Lettre | M | O | S | H | S | T | O | R | Y |
|--------|---|---|---|---|---|---|---|---|---|
| Rotation (degrés) | −7 | 0 | −4 | 6 | −9 | 4 | −5 | 8 | −3 |
| Décalage (px à 76 px de corps) | 4 | −10 | 2 | −6 | 8 | −4 | 6 | −8 | 3 |

Seul le premier O est rouge. Le mot sera vectorisé (lettres converties en tracés) avec la charte, pour ne plus
dépendre de la police.

## Règles d'usage

- **Couleurs** : rouge scène `#FF3D2E` pour le disque, encre `#141210` pour les silhouettes. Sur fond encre,
  les silhouettes prennent la couleur du fond : elles se découpent dans la lumière.
- **Ne pas** : changer la couleur du disque, ajouter un contour ou une ombre, déformer, redresser les lettres du mot.
- **Réserve à suivre** : un symbole qui bouge et un mot qui bouge, c'est deux mouvements. Si l'ensemble paraît chargé
  à l'usage, le mot bousculé sera réservé aux grands formats et un mot droit accompagnera le symbole dans l'app.
  À vérifier avec la charte (#29).
