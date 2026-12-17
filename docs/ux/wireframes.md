# Wireframes basse fidélité

- Statut : accepté à la fusion de la PR
- Date : 2026-12-17
- Source : [parcours](parcours.md), [architecture de l'information](architecture-information.md)
- Outil : Claude Design ([ADR 0002](../tech/adr/0002-outil-de-design.md))
- Canevas : [Concerts — Wireframes MVP](https://claude.ai/artifact/1itxcX6CzVxhXjUh3kFxgR) (privé, compte de Louis)

Un wireframe basse fidélité montre **ce qu'il y a sur un écran et où**, sans couleur, typographie ni identité.
On le fait volontairement moche : la discussion porte sur l'organisation et le contenu, pas sur le goût.
Changer un wireframe coûte quelques minutes ; changer une maquette finie, des heures ; changer du code, des jours.

## Conventions

- Format téléphone (390 × 844 px), puisque l'app est pensée téléphone d'abord.
- Noir, gris, blanc. Un trait pointillé signale un élément facultatif, à venir (Should) ou à préciser.
- Les données sont des exemples inventés, pas de vraies listes d'utilisateurs.
- Les écrans sont reliés : le mode *Play* du canevas permet de cliquer d'un écran à l'autre.

## Les écrans

| Rangée | Wireframe | Écran (IA) | Parcours |
|--------|-----------|------------|----------|
| 1 · Retrouver | Carnet, avec le rappel « c'était comment ? » | E1 | P3, P4 |
| | Carnet en recherche (« goj ») | E1 | P3 |
| | Carnet filtré sur un artiste | E1 | P3 |
| | Fiche concert | E2 | P3 |
| 2 · Commencer et ajouter | Carnet vide | E1 | P1 |
| | Ajouter un concert | E3 | P2 |
| | Ajouter, détails dépliés | E3 | P2, P4 |
| | Carnet sans compte, proposition de sauvegarde | E1 | P1, P6 |
| 3 · Données et compte | Menu | E4 | — |
| | Importer, aperçu | E5 | P5 |
| | Mon compte | E7 | P6, P7 |
| | Statistiques (Should) | E8 | — |

**Pas dessinés, volontairement :**
- E6 Exporter et E9 Confidentialité : un choix de format et une page de texte, sans enjeu d'organisation.
- La création de compte et la connexion : l'écran dépend de la méthode choisie en phase 6.
- Les étapes 1 et 2 de l'import (choix du fichier, association des colonnes) : l'aperçu est l'étape qui porte les décisions.

## Ce que le dessin a appris

Dessiner oblige à trancher ce que le texte laissait flou. Six points à reprendre en maquettes (phase 5) :

1. **Les raccourcis de date passent sur deux lignes.** Quatre boutons (« Hier », « Aujourd'hui », « Autre date », « Année seule ») ne tiennent pas sur une largeur de téléphone. Piste : trois boutons, « Année seule » dans « Autre date ».
2. **L'appréciation coûte deux gestes, pas un.** Un menu déroulant par set (ouvrir, choisir) dépasse le budget de P2, qui comptait un geste par artiste. Piste : une rangée de puces directement sur la ligne du set, si les libellés sont courts. Ça dépend des libellés, revus en phase 3.
3. **Les compteurs du carnet filtré ont besoin de mots.** « Parts de set vues » est juste mais obscur. À reformuler avec le ton de l'app (phase 3).
4. **La recherche montre d'abord les artistes et lieux, puis les concerts.** Toucher « Gojira — 3 concerts » filtre le carnet : c'est le chemin le plus court pour « combien de fois j'ai vu… ».
5. **La fiche concert tient sur un écran** pour un concert de 3 artistes avec note et personnes. Un festival de 40 sets demandera de défiler : les sets y seront regroupés par jour.
6. **Le bouton « + » recouvre le bas de la liste.** Classique et accepté, mais il faudra une marge en bas de liste pour que la dernière ligne reste lisible.

## Critère de sortie de la phase 2

> Chaque story du MVP a un parcours et un écran.

Vérifié par la matrice de l'[architecture de l'information](architecture-information.md) : toutes les stories Must ont
un écran, et ces écrans sont dessinés ici, sauf la création de compte (US-01), dont l'écran dépend de la phase 6.
Le critère est donc rempli, avec cette réserve écrite.

## Et après

- **Test rapide** (facultatif, recommandé) : montrer le canevas en mode *Play* à 2 ou 3 amis, leur demander de
  retrouver un concert, puis d'en ajouter un, et noter où ils hésitent. C'est un premier test utilisateur, qui peut
  se faire pendant les entretiens (#10).
- **Phase 3, identité** : nom, ton, couleurs et typographie s'appliqueront sur ces écrans.
