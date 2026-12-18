# Jetons de design

- Statut : accepté à la fusion de la PR
- Date : 2026-12-18
- Issue : #38
- Source : [charte](charte.md), [inventaire des composants](inventaire-composants.md)
- Fichier : [`jetons.css`](jetons.css)

## Ce qu'est un jeton

Un **jeton de design** (*design token*) est une décision de design nommée : « l'accent vaut #FF3D2E en sombre ».
Les maquettes, puis le code, utilisent le nom, jamais la valeur.

On y gagne :
- **une seule source** : changer une couleur se fait à un endroit, et tout suit ;
- **des thèmes gratuits** : le thème clair n'est qu'un autre jeu de valeurs pour les mêmes noms ;
- **un langage commun** entre design et code : « texte-2 sur surface » se dit pareil sur le canevas et dans le CSS.

## Format : des variables CSS (décision de Louis)

Les jetons sont écrits directement en **variables CSS** (*custom properties*), dans un seul fichier.

Deux formats étaient possibles :

| Format | Pour | Contre |
|--------|------|--------|
| **Variables CSS** (retenu) | Natif : le navigateur les lit sans outil ni étape de conversion. Les thèmes marchent avec un simple attribut. Le fichier sert tel quel en phase 7. | Une app native (iOS, Android) ne lit pas le CSS : il faudrait alors convertir. |
| JSON au format DTCG (W3C) | Une source pour plusieurs plateformes et pour les outils de design ; facile à traiter par programme. | Demande un outil de conversion, donc un choix technique et une dépendance de plus. |

Moshstory est une web app : aucun des besoins qui justifient le JSON ne se pose aujourd'hui. Si une app native arrive un
jour, convertir ce fichier en JSON sera simple, puisque les noms et les valeurs ne changent pas.

## Deux niveaux

| Niveau | Préfixe | Exemple | Qui l'utilise |
|--------|---------|---------|---------------|
| **Primitives** | `--ms-c-` | `--ms-c-rouge-scene: #FF3D2E` | Les jetons sémantiques, personne d'autre |
| **Sémantiques** | `--ms-` | `--ms-accent: var(--ms-c-rouge-scene)` | Les composants et les écrans |

La règle qui compte : **un composant n'utilise jamais une primitive**. Il dit `var(--ms-accent)`, pas
`var(--ms-c-rouge-scene)`. C'est ce qui permet au thème clair de passer le texte rouge en rouge sombre sans toucher
aux composants.

Un troisième niveau, des jetons par composant (`--ms-bouton-fond`), est utile dans les grands design systems où
plusieurs équipes personnalisent les mêmes composants. Pour 42 composants et deux thèmes, il ajouterait des noms sans
ajouter de décisions : on ne le crée pas.

Le préfixe `ms` (Moshstory) évite qu'une variable entre en collision avec celle d'une bibliothèque.

## Thèmes

**Sombre pour tout le monde, à la première ouverture** (décision de Louis), fidèle au « sombre d'abord » du moodboard.

- Le thème sombre est défini sur `:root` : il s'applique sans rien faire.
- Le clair s'active avec `data-theme="clair"` sur la balise `<html>`, depuis le menu.
- Le réglage clair ou sombre du téléphone n'est pas suivi.
- Chaque thème déclare aussi `color-scheme`, pour que les contrôles natifs du navigateur (cases à cocher, barres de
  défilement) prennent la bonne teinte.

## Ce que contient le fichier

| Groupe | Variables |
|--------|-----------|
| Primitives | 13 couleurs : encres, gris, papiers, rouge scène, rouge sombre, jaune passe |
| Sémantiques, par thème | 13 rôles : `fond`, `surface`, `bordure`, `texte`, `texte-2`, `discret`, `accent`, `accent-fond`, `sur-accent`, `passe`, `sur-passe`, `focus`, `voile` |
| Typographie | 2 familles ; les 8 styles de la charte en raccourci `font` (`--ms-type-titre-1`…) ; 2 interlettrages |
| Espacements | `--ms-espace-1` à `--ms-espace-12` : 4 à 48 px, le nombre est le multiple de 4 |
| Formes | `--ms-rayon-carre` (4 px), `--ms-rayon-pilule` |
| Tailles | cible tactile (44), champ (48), bouton + (64), icône (24) |
| Traits | fin (1 px), épais (2 px) |

Exemple d'usage, pour un titre d'écran :

```css
h1 {
  font: var(--ms-type-titre-1);
  text-transform: uppercase;
  color: var(--ms-texte);
}
```

### Les rôles ajoutés à la charte

La charte avait 8 couleurs par thème. Les composants de l'[inventaire](inventaire-composants.md) en demandent 5 de plus :

- **`accent` et `accent-fond` sont séparés.** En sombre, les deux valent rouge scène. En clair, le texte rouge passe
  au rouge sombre, mais le fond des boutons reste rouge scène. Un seul jeton ne pouvait pas dire les deux.
- **`sur-accent` et `sur-passe`** : la couleur du texte posé sur un fond coloré (encre dans les deux cas). La règle
  « jamais de papier sur rouge » devient un jeton, pas un souvenir.
- **`focus`** : l'anneau qui montre où l'on est au clavier. Exigence d'accessibilité (WCAG 2.4.7), absente des
  wireframes.
- **`voile`** (ajouté avec les [composants composés](composants-composes.md)) : l'encre à 60 % qui assombrit l'écran
  derrière un panneau. Même valeur dans les deux thèmes : un voile assombrit toujours. Décision de Louis : un jeton
  plutôt qu'une valeur en dur, pour que les planches n'en aient aucune.

## Vérification

Avant la PR, un script jetable a lu le fichier et vérifié :
- **qu'aucune variable n'en appelle une qui n'existe pas** ;
- **que toutes les paires de texte passent WCAG AA** (4,5:1) dans les deux thèmes, sur `fond` comme sur `surface`.
  La plus juste : `discret` sur `surface` en sombre, 4,6:1. L'anneau de focus dépasse 5:1 (3:1 requis).

Faire tourner ce contrôle automatiquement à chaque modification (dans la CI) sera un choix de la phase 6.
