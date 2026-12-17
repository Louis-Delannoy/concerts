# Benchmark

- Statut : accepté (positionnement), test en main à faire
- Date : 2026-12-17
- Méthode : recherche documentaire (fiches App Store, sites des éditeurs, presse), grille de critères
  tirée des personas et des principes produit. À compléter par un test en main (voir en bas).

## Le constat principal

**Le marché des carnets de concerts est encombré.** Au moins dix apps existent, dont plusieurs lancées
ou refondues en 2025-2026. Elles font déjà, souvent mieux que notre prototype, ce que la fiche vision décrit :
historique, photos, setlists, statistiques, concerts à venir.

Ce n'est pas une raison d'arrêter (l'objectif n°1 du projet est d'apprendre), mais c'en est une
pour **trouver un angle précis**. Sans angle, l'objectif n°3 (des inconnus qui l'adoptent) est hors d'atteinte.

## Les familles d'apps

| Famille | Exemples | Ce qu'elles font | Proximité avec nous |
|---------|----------|------------------|---------------------|
| Découverte et alertes | Bandsintown, Songkick | Suivre des artistes, être prévenu des concerts, acheter des billets | Faible : c'est la découverte, hors v1 |
| Bases de données communautaires | Setlist.fm, Concert Archives | Setlists, base de concerts partagée, « j'y étais », statistiques | Moyenne : forte sur les comptes, faible sur le souvenir |
| Carnets de concerts | Gigvault, Concerts Remembered, Gigs, Encore, Gigography, HearHear | Journal perso, photos, notes, stats, « Wrapped » annuel | **Forte : ce sont nos vrais concurrents** |
| Le bricolage | Tableur, galerie photo, billets gardés | Ce que font Thomas et Hugo aujourd'hui | C'est ce qu'on remplace |

## Grille des carnets de concerts

Légende : ● oui · ◐ partiel ou payant · ○ non · ? non précisé

| | Gigvault | Concerts Remembered | Gigs | Encore | Gigography | HearHear | Concert Archives |
|---|---|---|---|---|---|---|---|
| iOS / Android / web | ● ● ● | ● ● ○ | ● ○ ○ | ● ○ ○ | ● ○ ○ | ● ○ ○ | ● ● ● |
| En français | ● | ? | ? | ? | ? | ? | ? |
| Saisie rapide (pré-remplissage) | ● base de concerts et festivals | ◐ manuelle | ● billets et captures lus par IA | ○ manuelle | ◐ manuelle ou scan | ● via Setlist.fm | ● base partagée |
| Import d'historique | ● | ● tableur, Bandsintown | ◐ payant | ○ | ○ | ● | ● Setlist.fm, Songkick |
| Photos et vidéos | ◐ 2 photos gratuites | ● | ◐ illimité payant | ● restent sur le téléphone | ● | ● | ● |
| Appréciation par set | ● | ? | ● par concert | ● | ● par concert | ? | ? |
| Statistiques | ● + « Wrapped » | ● | ◐ avancées payantes | ● | ◐ payant | ● | ● |
| Concerts à venir | ● | ● + alertes | ● widgets, rappels | ○ | ● widgets | ● | ● |
| Couche sociale | ● amis, fil, messages | ● pages publiques | ? | ● fil d'amis | ○ | ●● réseau social | ● réseau social |
| Modèle | Freemium (≈ 3 $/mois) | Freemium | Freemium (3 $/mois, 20 $/an) | Freemium (10 $/an) | Achats intégrés | Gratuit | Pub + abonnement |

**Fiabilité des sources.** Beaucoup d'informations viennent de blogs écrits par les éditeurs eux-mêmes
(Gigvault, Encore, Concerts Remembered), qui se comparent à leurs concurrents. Les prix et fonctions
sont à vérifier sur les fiches officielles avant toute décision.

## Ce qui ressort

**Ce que tout le monde fait (le minimum attendu).** Historique, photos, statistiques, concerts à venir,
partage d'une image récapitulative. Une app qui n'a pas ça paraîtra incomplète.

**Les tendances.**
- **La saisie automatique gagne** : bases de concerts pré-remplies (Gigvault), lecture des billets par IA (Gigs, Gigography).
  C'est notre principe n°1, et d'autres l'ont déjà bien traité.
- **Presque tout le monde ajoute du social** : fils d'amis, « qui était là », messages.
  À contre-courant de notre principe n°3 (sobre plutôt que bavard).
- **Le freemium limite les souvenirs** : 2 photos gratuites chez Gigvault, stockage payant chez Gigs.
  À contre-courant de notre principe n°4.
- **L'iPhone domine** : 5 apps sur 7 sont réservées à iOS.

**Les angles encore ouverts.**
1. **Le souvenir retrouvé en conversation** (Hugo) : toutes misent sur la saisie et les stats,
   aucune ne met en avant la recherche instantanée d'un souvenir pendant qu'on en parle.
2. **Les photos sans les copier** (Thomas) : seul Encore laisse les photos sur le téléphone, mais il perd tout en changeant d'appareil.
3. **Tous les styles, y compris l'électro et les clubs** (Inès) : les bases s'appuient sur Setlist.fm,
   pensé pour le rock. Les DJ sets et soirées en club sont probablement mal couverts. À vérifier.
4. **Ouvert à tous, sans payer pour ses souvenirs** : web et mobile, pas de limite de photos ni de pub.

## Ce qui est payant

Presque toutes les apps ont un niveau gratuit, mais presque toutes font payer quelque chose (modèle *freemium*).

| App | Gratuit | Payant | Prix indiqué |
|-----|---------|--------|--------------|
| Gigvault | Concerts illimités, 2 photos par concert | Vidéos, plus de photos, stats avancées, carte | ≈ 3 $/mois |
| Concerts Remembered | L'essentiel | « Concert Mode », alertes au-delà de 5 artistes | ≈ 6 $/mois ou 30 $/an * |
| Gigs | Usage de base | Photos illimitées, import, export, stats avancées | 3 $/mois ou 20 $/an |
| Encore | 10 concerts seulement | Tout au-delà | 10 $/an ou 26 $ à vie |
| Gigography | — | L'app, puis chaque module de stats | 2 $, puis 3 $ par module |
| Concert Archives | Avec publicité | Offres sans pub, plus de fonctions | 4 à 9 $/mois * |
| HearHear | Tout, apparemment | Aucun achat mentionné | Gratuit |
| Setlist.fm, Bandsintown, Songkick | Tout | Rien côté utilisateur (billetterie, pub) | Gratuit |

\* Prix rapportés par des concurrents, non vérifiés sur la page officielle.

**Ce qu'on en retient.** On fait surtout payer le stockage des photos et vidéos, les statistiques avancées
et l'import. Stocker des médias coûte réellement de l'argent : promettre « sans limite » suppose probablement
de ne pas héberger les médias soi-même (les laisser sur le téléphone ou dans le cloud de l'utilisateur).
À trancher en phase 6. Et « gratuit » ne distingue pas, puisque tout le monde a un niveau gratuit.
Ce qui peut distinguer, c'est **rien de bloqué sur ses propres souvenirs**.

## Positionnement

Il faut choisir **un** angle principal. Les autres deviennent des qualités, pas la promesse.

| Option | Promesse | Pour qui | Risque |
|--------|----------|----------|--------|
| A | « Le carnet le plus rapide à remplir » | Thomas | Gigvault et Gigs sont déjà très forts là-dessus |
| B | « Retrouve n'importe quel concert en 5 secondes, pendant qu'on en parle » | Hugo, puis tous | Angle neuf, mais à valider en entretien |
| C | « Tous les styles, du metal au club » | Inès | Marché plus étroit, hypothèse non vérifiée |
| D | « Gratuit, sans pub, sans limite sur tes souvenirs » | Tous | Facile à copier, et coûte de l'argent à héberger |

**Recommandation de Claude : B comme promesse, D comme principe.** B découle directement de la vision
(« retrouver en quelques secondes ») et du besoin n°1, et c'est l'angle que les concurrents ne prennent pas.
Mais Thomas reste le persona principal : sans saisie rapide (A), il n'y aura rien à retrouver.
La saisie rapide est donc une condition, pas la promesse.

**Décision (Louis, 17/12/2026) : B comme promesse, D comme principe.**

> Retrouve n'importe quel concert en quelques secondes, pendant qu'on en parle.
> Et rien n'est jamais bloqué sur tes propres souvenirs.

## Ce qu'on reprend, ce qu'on évite

| On reprend | On évite |
|------------|----------|
| Pré-remplir artistes, lieux et festivals | Le fil social et les messages |
| Importer un historique (tableur, Setlist.fm) | Limiter les photos dans une offre gratuite |
| L'appréciation par set (Gigvault, notre v0) | Les badges et la gamification envahissante |
| Le récapitulatif annuel, en option | Être réservé à l'iPhone |

## À faire par Louis : le test en main

Un benchmark sur fiches ne remplace pas l'usage. Installer **Gigvault**, **Concerts Remembered** et **Concert Archives**,
y saisir 3 concerts réels, puis noter :
- le temps pour ajouter un concert ;
- le temps pour retrouver un concert d'il y a 3 ans ;
- ce qui agace, ce qui plaît.

Les notes vont dans ce document, section « Test en main ».

## Sources

- [Gigs, TechCrunch (avril 2026)](https://techcrunch.com/2026/04/17/gigs-turns-your-concert-history-into-a-personal-live-music-archive/)
- [Comparatif de Gigvault (éditeur)](https://gigvault.app/blog/best-apps-to-track-concerts)
- [Comparatif d'Encore (éditeur)](https://encorearchives.com/best-concert-apps)
- [Comparatif de Concerts Remembered (éditeur)](https://concertsremembered.com/blogs/news/best-concert-apps)
- [Gigography, App Store](https://apps.apple.com/us/app/gigography/id1380040536)
- [HearHear, App Store](https://apps.apple.com/us/app/hearhear-concert-diary/id6795585507)
- [Concert Archives, App Store](https://apps.apple.com/gb/app/concert-archives/id1531993239)
- [Statistiques de concerts, Setlist.fm](https://www.setlist.fm/concerts/setlistfm-user)
