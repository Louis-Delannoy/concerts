# Inventaire des composants

- Statut : accepté à la fusion de la PR
- Date : 2026-12-18
- Issue : #37
- Source : [wireframes](../ux/wireframes.md) (12 écrans), [charte](charte.md) (3 écrans), [architecture de l'information](../ux/architecture-information.md) (états des écrans)

## Méthode

Un **inventaire d'interface** (*interface inventory*, Brad Frost) consiste à passer chaque écran au crible et à
relever chaque élément d'interface, puis à regrouper ceux qui sont le même composant. On y gagne trois choses :

- la **liste de contrôle** de la phase 4 : son critère de sortie est « tous les composants des wireframes existent » ;
- les **doublons** : deux éléments presque pareils qu'on unifie avant de les construire ;
- les **trous** : ce que les parcours demandent mais qu'aucun écran ne montre (une erreur, un chargement, une confirmation).

Les composants sont classés selon l'**atomic design** (Brad Frost) :
- **atome** : l'élément indivisible (un bouton, un champ) ;
- **molécule** : quelques atomes qui font une chose (un champ de recherche = icône + champ + bouton) ;
- **organisme** : un bloc d'écran autonome (un en-tête, une liste de concerts).

Limite connue : la frontière entre molécule et organisme est floue. On s'en sert pour trier et pour construire dans
l'ordre (les atomes d'abord), pas comme une règle.

Chaque composant a un identifiant (C01…) pour le suivre jusqu'au code. La colonne **Charte** dit où il en est :
*dessiné* (présent sur le canevas de la charte avec ses couleurs), *wireframe* (seulement en basse fidélité),
*absent* (nulle part encore).

Écrans : E1 Carnet (normal, recherche, filtré, vide, sans compte), E2 Fiche concert, E3 Ajouter / modifier,
E4 Menu, E5 Importer, E7 Mon compte, E8 Statistiques (Should).

## Décisions prises pour l'inventaire

| Décision | Conséquence |
|----------|-------------|
| **L'ajout se fait sur un seul écran, en blocs set** (Louis) : chaque artiste ajouté devient un bloc avec ses puces d'appréciation et sa part vue. « Plus » ne garde que avec qui, note et nom. | Le jeton d'artiste et le résumé replié des wireframes disparaissent ; le bloc set (C27) les remplace. |
| **Actions dangereuses : bouton texte et confirmation** (Louis) : « Supprimer ce concert », « Supprimer mon compte » sont des boutons texte discrets, suivis d'une fenêtre qui nomme ce qui sera perdu. | Pas de variante de bouton « danger » ; une fenêtre de confirmation (C32) à créer. |
| L'appréciation se donne par puces, plus par menu déroulant (charte, leçon 2 des wireframes). | Pas de liste déroulante pour l'appréciation. |
| La part vue « 0 » devient « Pas vu » (plateforme de marque). | Libellé du segment C10. |
| Les lignes du carnet sans compte sont des liens, comme partout ailleurs (oubli des wireframes). | Une seule ligne de concert (C19). |

## Atomes

| ID | Composant | Écrans | Variantes | États | Charte |
|----|-----------|--------|-----------|-------|--------|
| C01 | Bouton | E1 vide, E1 sans compte, E1 rappel, E3, E5, E7 | principal, secondaire, texte | repos, appui, focus, désactivé, chargement | dessiné |
| C02 | Bouton icône | E1 (menu), E4 (fermer), E3 (retirer un artiste), filtre (retirer) | 44 × 44, icône seule, `aria-label` obligatoire | repos, appui, focus | dessiné (menu, ×) |
| C03 | Bouton + flottant | E1 | — | repos, appui, focus | dessiné |
| C04 | Lien de retour | E2 (‹ Carnet), E5, E7, E8 (‹ Menu) | — | repos, appui, focus | wireframe |
| C05 | Champ texte | E3 (lieu, avec, nom, artiste) | avec ou sans aide (« · facultatif ») | vide, rempli, focus, erreur, désactivé | dessiné (repos, focus) |
| C06 | Zone de texte | E3 (note) | — | vide, rempli, focus | wireframe |
| C07 | Case à cocher | E3 (festival sur plusieurs jours) | — | cochée, non cochée, focus | dessiné, sans style propre |
| C08 | Puce de choix | E3 (raccourcis de date) | choix unique | choisie, non choisie, focus | dessiné |
| C09 | Puce d'appréciation | E3 | Claque, Énorme, Bon, Bof, Raté | choisie, non choisie, focus | dessiné |
| C10 | Segment de part vue | E3 | Entier, ¾, ½, ¼, Pas vu | choisi, non choisi, focus | dessiné |
| C11 | Badge | E1 (à venir, nombre de jours), E2 (appréciation) | passe (jaune), neutre | — | dessiné |
| C12 | Icône | partout | recherche, menu, fermer, chevron bas, chevron droite, retour, plus, appareil, nuage | — | dessiné (5 sur 9) |
| C13 | Logo | E1 (en-tête), page d'accueil | symbole, icône, favicon | — | dessiné ([logo](logo.md)) |
| C14 | Titre de section | E1, E2, E4, E5, E8 | liste (« 2026 »), bloc (« Sets », « Avec ») | — | dessiné (style `titre-3`) |

## Molécules

| ID | Composant | Écrans | Variantes | États | Charte |
|----|-----------|--------|-----------|-------|--------|
| C15 | Champ de recherche | E1 | déclencheur (en haut du carnet), actif (avec « Annuler ») | repos, focus, en saisie | dessiné (déclencheur) |
| C16 | Champ avec suggestions | E3 (lieu, artiste) | suggestion existante (« Aéronef · Lille — 3 concerts »), création (« + Nouveau lieu ») | fermé, ouvert, suggestion active | wireframe |
| C17 | Raccourcis de date | E3 | Hier, Aujourd'hui, Autre date… | un choisi | dessiné |
| C18 | Filtre actif | E1 filtré | « Artiste : Gojira », lieu, ville | — | wireframe |
| C19 | Ligne de concert | E1, E1 recherche, E1 filtré | passé, à venir (date jaune), année seule, festival (« 4 jours ») | repos, appui, focus | dessiné |
| C20 | Ligne de résultat | E1 recherche | artiste, lieu, ville ; partie tapée en gras ; nombre de concerts | repos, appui, focus | wireframe |
| C21 | Ligne de set | E2 | artiste (lien), part vue, badge d'appréciation | — | wireframe |
| C22 | Ligne de menu | E4 | titre, sous-titre, chevron | repos, appui, focus | wireframe |
| C23 | Compteur | E1 filtré, E5, E8 | chiffre en Big Shoulders + libellé | — | wireframe |
| C24 | Ligne d'import | E5 | ligne ignorée (n° + motif), concert reconnu (titre + nombre de sets) | — | wireframe |
| C25 | Ligne de classement | E8 (Should) | nom, nombre, barre proportionnelle | repos, appui | wireframe |
| C26 | Bandeau d'information | E1 sans compte (« Sur ce téléphone uniquement ») | — | — | wireframe |

## Organismes

| ID | Composant | Écrans | Variantes | Charte |
|----|-----------|--------|-----------|--------|
| C27 | Bloc set | E3 | nom et numéro, retirer, puces d'appréciation, part vue | dessiné |
| C28 | En-tête d'écran | tous | principal (logo, titre, menu) ; formulaire (Annuler, titre, Enregistrer) ; détail (retour, Modifier) ; menu (titre, fermer) | dessiné (principal, formulaire) |
| C29 | Liste de concerts | E1 | groupée par section : À venir, puis années ; marge basse sous le bouton + (leçon 6) | dessiné |
| C30 | Carte de rappel | E1 | « Alors, c'était comment ? », Noter, Plus tard | dessiné |
| C31 | Carte de proposition de compte | E1 sans compte | titre, texte, Sauvegarder, Plus tard | wireframe |
| C32 | Fenêtre de confirmation | E2 (supprimer un concert), E7 (supprimer le compte) | titre, ce qui sera perdu, Annuler, action | absent |
| C33 | Rangée de compteurs | E1 filtré, E5, E8 | 3 compteurs | wireframe |
| C34 | État vide | E1 vide | illustration, titre, texte, 2 actions, mention | wireframe |
| C35 | Section « Plus » | E3 | repliée, dépliée (avec qui, note, nom) | dessiné (repliée) |
| C36 | Graphique par année | E8 (Should) | barres verticales | wireframe |

## Les trous : ce qu'aucun écran ne montre

Relevés en confrontant les écrans aux parcours et aux états de l'architecture de l'information.

| ID | Manque | Parcours ou état qui le demande | À faire |
|----|--------|----------------------------------|---------|
| C37 | Message bref (*toast*) : « Concert enregistré », « Import terminé » | P2, P5 | phase 4 |
| C38 | Message d'erreur de champ : « Ajoute au moins un artiste » | P2 | phase 4 (état erreur de C05) |
| C39 | Aucun résultat de recherche, avec « Ajouter ce concert » | E1, état *Aucun résultat* | phase 4 |
| C40 | Sélecteur de date : jour, année seule, plage pour un festival | P2, « Autre date… » | phase 4 |
| C41 | Indicateur de chargement | P5 (import), sauvegarde | phase 4 |
| C42 | Liste déroulante (association des colonnes) et boutons radio (format d'export) | P5 étape 2, E6 | phase 4 |
| — | Écrans de connexion et de création de compte | P6 | phase 6, selon la méthode |
| — | Photos et vidéos | Should | après le MVP |

## Bilan

- **42 composants** : 14 atomes, 12 molécules, 10 organismes et 6 trous.
- **20 sont dessinés** dans la charte, avec leurs couleurs ; 15 n'existent qu'en wireframe ; 7 n'existent nulle part.
- Les trous comptent : un écran d'ajout sans erreur ni confirmation n'est pas fini. Ils entrent dans le critère de
  sortie au même titre que les autres.

## Suite

- **Jetons** (#38) : les composants n'utilisent que des jetons ; l'inventaire confirme qu'aucun n'a besoin d'une
  couleur hors charte.
- **Composants de base** (#39) : C01 à C14, puis C37, C38, C40, C41, C42.
- **Composants composés** (#40) : C15 à C36, plus C39.
- Le critère de sortie se vérifie sur ce tableau : chaque ligne devra avoir un composant documenté (#41).
