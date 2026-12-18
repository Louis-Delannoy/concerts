# Jetons de design

- Statut : accepté à la fusion de la PR
- Date : 2026-12-18
- Issue : #38
- Source : [charte](charte.md), [inventaire des composants](inventaire-composants.md)
- Fichier : [`jetons.tokens.json`](jetons.tokens.json)

## Ce qu'est un jeton

Un **jeton de design** (*design token*) est une décision de design nommée et stockée comme une donnée :
« l'accent vaut #FF3D2E en sombre ». Les maquettes, puis le code, utilisent le nom, jamais la valeur.

On y gagne :
- **une seule source** : changer une couleur se fait à un endroit, et tout suit ;
- **des thèmes gratuits** : le thème clair n'est qu'un autre jeu de valeurs pour les mêmes noms ;
- **un langage commun** entre design et code : « texte-2 sur surface » se dit pareil sur le canevas et dans le CSS.

## Format : DTCG

Le fichier suit le format du **Design Tokens Community Group** (DTCG, groupe de travail du W3C), le standard que lisent
les outils de design et de conversion. Chaque jeton a une valeur (`$value`), un type (`$type`) et, si utile,
une description (`$description`). Un jeton peut pointer vers un autre : `"{color.encre}"` est un **alias**.

Choisir un standard plutôt qu'un format maison garde la porte ouverte : en phase 6, l'outil de conversion sera
choisi avec la stack, et il saura lire ce fichier sans réécriture.

Deux écarts assumés, pour la lisibilité : les couleurs sont écrites en hexadécimal (forme courte acceptée par les
outils), et les capitales des titres sont notées dans la description (le standard n'a pas de champ pour la casse).

## Trois niveaux

| Niveau | Groupe | Exemple | Qui l'utilise |
|--------|--------|---------|---------------|
| **Primitives** | `color` | `color.rouge-scene` = #FF3D2E | Les jetons de thème, personne d'autre |
| **Sémantiques** | `theme.sombre`, `theme.clair` | `theme.sombre.accent` → `color.rouge-scene` | Les composants et les écrans |
| **Composants** | — | (`bouton.fond` → `theme.*.accent-fond`) | Pas encore : on les ajoutera si un composant en a besoin |

La règle qui compte : **un écran n'utilise jamais une primitive**. Il dit « accent », pas « rouge scène ». C'est ce qui
permet au thème clair de remplacer le rouge du texte par `rouge-sombre` sans toucher aux écrans.

On s'arrête à deux niveaux pour l'instant. Un troisième niveau par composant est utile dans les grands design systems,
où plusieurs équipes personnalisent les mêmes composants ; pour 42 composants et deux thèmes, il ajouterait des
noms sans ajouter de décisions.

## Ce que contient le fichier

| Groupe | Contenu |
|--------|---------|
| `color` | 13 primitives : encres, gris, papiers, rouge scène, rouge sombre, jaune passe |
| `theme.sombre`, `theme.clair` | 12 rôles chacun : fond, surface, bordure, texte, texte-2, discret, accent, accent-fond, sur-accent, passe, sur-passe, focus |
| `font` | 2 familles (affiche, texte), 4 graisses |
| `typography` | Les 8 styles de la charte : affiche, titre-1 à titre-3, corps-fort, corps, secondaire, étiquette |
| `space` | 4, 8, 12, 16, 24, 32, 48 px (nommés par multiple de 4 : `space.4` = 16 px) |
| `radius` | carré (4), pilule (999), icône (22) |
| `size` | cible tactile (44), champ (48), bouton + (64), icône (24) |
| `border` | fin (1), épais (2) |

### Les nouveaux rôles

La charte avait 8 couleurs par thème. Les composants de l'[inventaire](inventaire-composants.md) en demandent 4 de plus :

- **`accent` et `accent-fond` sont séparés.** En sombre, les deux valent rouge scène. En clair, le texte rouge passe
  au rouge sombre, mais le fond des boutons reste rouge scène. Un seul jeton ne pouvait pas dire les deux.
- **`sur-accent` et `sur-passe`** : la couleur du texte posé sur un fond coloré (encre dans les deux cas). La règle
  « jamais de papier sur rouge » devient un jeton, pas un souvenir.
- **`focus`** : l'anneau qui montre où l'on est au clavier. Exigence d'accessibilité (WCAG 2.4.7), absente des
  wireframes.

## Thème par défaut

**Sombre pour tout le monde, à la première ouverture** (décision de Louis), fidèle au « sombre d'abord » du moodboard.
Le thème clair se choisit dans le menu. L'app ne suit pas le réglage clair ou sombre du téléphone.

## Vérification

Avant la PR, un script jetable a vérifié le fichier :
- **tous les alias pointent vers un jeton qui existe** ;
- **toutes les paires de texte passent WCAG AA** (4,5:1) dans les deux thèmes, sur `fond` comme sur `surface`.
  La plus juste : `discret` sur `surface` en sombre, 4,6:1. L'anneau de focus dépasse 5:1 (3:1 requis).

Ce contrôle a vocation à devenir automatique : un test qui tourne à chaque modification des jetons (voir plus bas).

## Reporté en phase 6

**La conversion en variables CSS** (`--ms-accent: #FF3D2E`) et son outil (script maison, Style Dictionary…) sont des
choix techniques. Ils se décident avec la stack, en ADR, comme le prévoit le [processus](../process.md). Même chose
pour le test automatique des contrastes, qui ira dans la CI. Remarque de Louis pendant ce livrable.

En attendant, les canevas Claude Design utilisent les valeurs du fichier, recopiées à la main.
