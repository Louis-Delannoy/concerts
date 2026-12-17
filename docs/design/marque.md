# Plateforme de marque et ton

- Statut : accepté à la fusion de la PR
- Date : 2026-12-17
- Issue : #26
- Source : [vision](../produit/vision.md), [personas](../produit/personas.md), [nom](nom.md)

La plateforme de marque fixe **qui est l'app quand elle parle** : sa promesse, sa personnalité, sa façon d'écrire.
Elle sert de référence pour chaque texte de l'interface, et plus tard pour les choix visuels (moodboard, charte).
Sans elle, chaque écran finit par parler avec une voix différente.

## Les fondations

| | |
|---|---|
| **Mission** | Que chacun garde, sans effort, la mémoire de tous les concerts qu'il a vécus. |
| **Promesse** | Retrouve n'importe quel concert en quelques secondes, pendant qu'on en parle. |
| **Principe** | Rien n'est jamais bloqué sur tes propres souvenirs. |
| **Signature** | **Toutes tes histoires de concert** (proposition, à valider) |

### La signature et la tension du nom

**Décision (Louis, 17/12/2026)** : le nom Moshstory garde son ancrage dans la fosse, et la signature ouvre à tous les styles.
La vision ne change pas : Inès, qui va en club, reste une cible.

Pistes de signature, de la plus ouverte à la plus marquée :

| Signature | Effet |
|-----------|-------|
| **Toutes tes histoires de concert** | Reprend *story* en français, « toutes » ouvre à tous les styles. Recommandée. |
| Chaque concert a son histoire | Plus poétique, moins directe sur l'usage. |
| Ta mémoire de concerts | Très claire, mais sans émotion. |

## Personnalité

**Choix de Louis** : complice, brut, précis, chaleureux.

Quatre traits, c'est beaucoup, et deux tirent en sens contraire : **brut** et **chaleureux**. On les répartit :
brut porte sur la **forme** (phrases courtes, pas de fioritures), chaleureux sur le **fond** (l'enthousiasme des souvenirs).

La grille « est / n'est pas » évite qu'un trait dérive vers son excès :

| Moshstory est… | mais n'est pas… | Ça donne… |
|----------------|-----------------|-----------|
| **Complice** : un pote qui y était aussi | familier ou lourd | « Alors, c'était comment ? » |
| **Brut** : direct, sans chichis | sec ou vulgaire | « Concert supprimé. Annuler » |
| **Précis** : fiable comme un carnet bien tenu | technique ou froid | « 3 concerts, 2,5 sets vus » |
| **Chaleureux** : la joie des bons souvenirs | niais ou survolté | « Ton premier concert est dans le carnet ! » |

## Ton : les règles d'écriture

1. **Tutoiement**, toujours.
2. **Phrases courtes.** Une idée par phrase, le verbe tôt.
3. **Le vocabulaire des concerts**, celui du [glossaire](../ux/architecture-information.md#glossaire) : carnet, concert, set, fosse, rappel.
4. **Des chiffres exacts** : « 32 concerts », jamais « des dizaines de concerts ».
5. **Pas de point d'exclamation** sauf vraie célébration (premier concert, import réussi). Pas d'emoji dans l'interface.
6. **Ne jamais juger les goûts.** On peut rire d'un son raté, jamais d'un style ou d'un artiste.
7. **Les erreurs disent quoi faire**, sans accuser : « Cette date n'existe pas. Vérifie le jour et le mois. »
8. **Pas de jargon technique** : « synchroniser », « données locales », « base » restent dans le code.

## Lexique de l'interface

| On écrit | On n'écrit pas |
|----------|----------------|
| carnet | liste, historique, base |
| concert | événement, show, date |
| set | performance, prestation |
| lieu | salle, venue |
| sauvegarder ton carnet | créer un compte (seul), synchroniser |
| sur ce téléphone uniquement | stocké localement |
| sets vus | parts de set vues, points |

## Libellés clés

### Appréciations d'un set

Les libellés du prototype (« Super en live », « Concert excellent », « Performance excellente », « Son dégueu », « Nul / 20 »)
étaient pensés pour un seul utilisateur : deux se recouvrent, et il manque les niveaux moyens.
Proposition : une **échelle de 5**, en un mot chacun, pour tenir en puces sur la ligne d'un set (un geste, cf. wireframes).

| Libellé | Sens | Ancien libellé |
|---------|------|----------------|
| **Claque** | Inoubliable, on en parle encore | Super en live |
| **Énorme** | Excellent | Concert excellent, Performance excellente |
| **Bon** | Content d'y avoir été | *(nouveau)* |
| **Bof** | Pas marquant | *(nouveau)* |
| **Raté** | Déception : son, show, ambiance | Son dégueu, Nul / 20 |

L'appréciation reste facultative. Le détail d'un raté (« son pourri ») va dans la note.
L'échelle ordonnée permettra des statistiques simples (« tes claques de l'année »).

### Part vue

| Valeur | Libellé court (puce) | Libellé long (fiche) |
|--------|----------------------|----------------------|
| 1 | Entier | Vu en entier |
| 0,75 | ¾ | Vu aux trois quarts |
| 0,5 | ½ | Vu à moitié |
| 0,25 | ¼ | Vu un quart |
| 0 | Pas vu | Pas vu (raté ou zappé) |

Le total s'écrit « **2,5 sets vus** ».

### Messages

| Moment | Texte |
|--------|-------|
| Carnet vide | **Toutes tes histoires de concert.** Commence par le dernier concert que tu as vu, ou reprends ton tableur. |
| Premier concert enregistré | Ton premier concert est dans le carnet ! |
| Concert enregistré | Concert ajouté. |
| Concert supprimé | Concert supprimé. **Annuler** |
| Rappel après un concert | Alors, c'était comment ? |
| Recherche sans résultat | Rien pour « goj ». Tu l'ajoutes ? |
| Proposition de sauvegarde | Garde tes 3 concerts à l'abri. Ils ne sont que sur ce téléphone. |
| Import réussi | 32 concerts importés ! 3 lignes ignorées, à vérifier dans ton fichier. |
| Date invalide | Cette date n'existe pas. Vérifie le jour et le mois. |
| Suppression du compte | Tous tes concerts seront effacés, pour de bon. Exporte-les d'abord si tu veux les garder. |

## Ce qui en découle pour la suite

- **Moodboard (#27)** : les quatre traits se traduisent en images. Brut et précis tirent vers une typographie franche,
  des aplats, une grille nette ; complice et chaleureux vers des photos de foule et des couleurs de scène.
- **Wireframes** : les libellés « parts de set vues » et le menu déroulant d'appréciation sont remplacés par
  « sets vus » et les puces de l'échelle, dans les maquettes (phase 5).
