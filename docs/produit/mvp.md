# Périmètre du MVP et indicateurs de succès

- Statut : accepté (fusion de la PR, 17/12/2026)
- Date : 2026-12-17
- Méthodes : *user story mapping* (Jeff Patton) pour voir le parcours complet,
  MoSCoW (Must / Should / Could / Won't) pour trancher.

## À quoi sert le MVP

Le MVP (*Minimum Viable Product*) n'est pas une version au rabais de l'app idéale.
C'est **la plus petite version qui permet de vérifier notre hypothèse principale** auprès de vrais utilisateurs.

Notre hypothèse, issue du positionnement (B + D) :

> Si noter un concert prend moins de 30 secondes, des fans de concerts tiendront leur carnet à jour,
> et ils l'ouvriront pour retrouver un souvenir pendant qu'ils en parlent.

Tout ce qui n'aide pas à vérifier cette phrase attend la version suivante.

## La carte du parcours

Les grandes étapes de l'utilisateur, de gauche à droite. Sous chacune, ce qui entre dans le MVP.

| Commencer | Ajouter un concert | Retrouver un concert | Revoir son parcours | Préparer la suite |
|-----------|--------------------|----------------------|---------------------|-------------------|
| Créer un compte | Saisir date, lieu, artistes | Rechercher par artiste, lieu, ville, année | Liste chronologique | Concerts à venir |
| Importer son tableur | Appréciation et part vue de chaque set | Ouvrir la fiche d'un concert | Groupes et salles les plus vus | |
| | Note personnelle, personnes présentes | | | |
| | Photos *(Should)* | Voir ses photos *(Should)* | | |

## MoSCoW

### Must — sans ça, le MVP ne vérifie rien

| Fonction | Pourquoi |
|----------|----------|
| Compte utilisateur (connexion simple) | Données personnelles, accessibles depuis le téléphone et l'ordinateur |
| Ajouter, modifier, supprimer un concert : date, lieu, ville, artistes | Le cœur du carnet |
| Auto-complétion des artistes et lieux **déjà saisis** par l'utilisateur | Condition des 30 secondes, sans dépendre d'une base externe |
| Par set : appréciation et part vue | Reprend le prototype v0, attendu par Thomas |
| Note personnelle et personnes présentes, facultatives | Le souvenir, sans alourdir la saisie |
| **Recherche instantanée** (artiste, lieu, ville, année) | **C'est la promesse B** |
| Fiche concert lisible sur téléphone | Montrer un souvenir pendant une conversation |
| Liste chronologique, passés et à venir | Le parcours, et « ne pas oublier les prochains » |
| Import d'un tableur (CSV) | Faire venir Thomas avec son historique |
| Export de toutes ses données | Principe D : rien n'est bloqué, on peut partir |
| Web *responsive*, pensé d'abord pour le téléphone | Ouvert à tous, sans dépendre d'une boutique d'apps |

### Should — important, mais le MVP tient sans

| Fonction | Pourquoi pas en Must |
|----------|----------------------|
| Photos rattachées à un concert | Central pour Hugo, mais la solution technique (stockage) est à trancher en phase 6. Si elle est simple, elle passe en Must |
| Statistiques simples : groupes, salles, années | Attendu par Thomas, mais ne vérifie pas l'hypothèse |
| App installable sur l'écran d'accueil (PWA) | Confort, peu coûteux |

### Could — si on a le temps

- Récupérer la setlist depuis Setlist.fm
- Base de festivals ou de lieux pré-remplie
- Récapitulatif annuel partageable
- Style visuel selon les genres vus

### Won't — pas dans le MVP, décidé

- Réseau social, fil d'amis, partage (principe n°3)
- Découverte de concerts et recommandations
- Alertes sur les concerts à venir des artistes suivis
- Billetterie et revente
- Suivi des dépenses
- Apps natives iOS et Android

## Indicateurs de succès

Pour savoir si l'hypothèse tient. Ils seront mesurés pendant la bêta (phase 7), d'abord avec Louis et 5 à 10 amis.

| Indicateur | Cible | Comment le mesurer |
|------------|-------|--------------------|
| **Temps pour retrouver un concert** | Moins de 5 secondes | Test utilisateur chronométré |
| **Temps pour ajouter un concert** | Moins de 30 secondes | Test utilisateur chronométré |
| Activation | 5 concerts saisis ou importés la première semaine | Données de l'app |
| Usage du souvenir | Au moins une recherche ou une fiche ouverte par mois et par utilisateur actif | Données de l'app |
| Adoption | 5 amis actifs 3 mois après la bêta | Données de l'app |

**L'indicateur phare (*North Star*)** : le nombre de concerts retrouvés par utilisateur actif et par mois.
Il mesure directement la promesse B : l'app sert à se souvenir, pas seulement à archiver.

Mesurer suppose de collecter des données d'usage. Elles seront anonymes et minimales,
conformément au RGPD. À cadrer en phase 6.

## Questions ouvertes

- Faut-il un compte dès le premier usage, ou pouvoir essayer sans compte ?
- L'import Setlist.fm (Could) n'aiderait-il pas davantage Thomas que l'import CSV ?
- Les photos passent-elles en Must si le stockage est simple ?
