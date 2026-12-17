# User stories du MVP

- Statut : accepté (fusion de la PR #21)
- Date : 2026-12-17
- Source : [périmètre du MVP](mvp.md) (Must et Should), [personas](personas.md)
- Méthode : format Connextra (« En tant que… je veux… afin de… »), critères d'acceptation
  au format *Given / When / Then* (« Étant donné… quand… alors… »), grille INVEST.

## Ce qu'est une bonne user story

Une user story décrit un **besoin**, pas une solution technique. Elle se vérifie avec la grille **INVEST** :
**I**ndépendante, **N**égociable, porteuse de **V**aleur, **E**stimable, **S**uffisamment petite, **T**estable.

Les critères d'acceptation disent comment on saura qu'elle est livrée. Ils servent au dev, aux tests,
et à Louis pour valider. Les estimations (complexité) viendront en phase 7, avec la technique choisie.

## Vue d'ensemble

| ID | Story | Persona | Priorité |
|----|-------|---------|----------|
| | **Commencer** | | |
| US-01 | Créer un compte | Tous | Must |
| US-02 | Retrouver ses données sur un autre appareil | Thomas | Must |
| US-03 | Supprimer son compte et ses données | Tous | Must |
| | **Ajouter un concert** | | |
| US-04 | Ajouter un concert passé | Thomas | Must |
| US-05 | Retrouver ses artistes et lieux pendant la saisie | Thomas | Must |
| US-06 | Ajouter un concert à venir | Thomas | Must |
| US-07 | Noter chaque set | Thomas | Must |
| US-08 | Ajouter une note et les personnes présentes | Hugo, Inès | Must |
| US-09 | Modifier ou supprimer un concert | Tous | Must |
| | **Retrouver un concert** | | |
| US-10 | Rechercher un concert instantanément | Hugo | Must |
| US-11 | Montrer la fiche d'un concert sur son téléphone | Hugo | Must |
| US-12 | Parcourir ses concerts passés et à venir | Thomas | Must |
| | **Ses données** | | |
| US-13 | Importer son tableur | Thomas | Must |
| US-14 | Exporter toutes ses données | Tous | Must |
| | **Should** | | |
| US-15 | Rattacher des photos à un concert | Hugo | Should |
| US-16 | Voir ses statistiques | Thomas | Should |
| US-17 | Installer l'app sur son écran d'accueil | Tous | Should |

## Commencer

### US-01 — Créer un compte
**En tant que** visiteur, **je veux** créer un compte en quelques secondes, **afin de** commencer mon carnet.
- Étant donné un visiteur sur l'accueil, quand il crée un compte, alors il n'a à saisir que le strict minimum.
- Étant donné un compte créé, quand l'utilisateur arrive dans l'app, alors il voit tout de suite comment ajouter son premier concert ou importer son tableur.

*La méthode de connexion (mot de passe, lien par email, compte Google…) sera choisie en phase 6.
Décision des parcours : on peut essayer l'app sans compte, le compte est proposé ensuite (voir `docs/ux/parcours.md`, P1 et P6).*

### US-02 — Retrouver ses données sur un autre appareil
**En tant que** Thomas, **je veux** retrouver mon carnet sur mon téléphone et mon ordinateur,
**afin de** saisir où je veux et chercher où je suis.
- Étant donné un concert ajouté sur le téléphone, quand je me connecte sur l'ordinateur, alors je le vois.

### US-03 — Supprimer son compte et ses données
**En tant qu'**utilisateur, **je veux** supprimer mon compte, **afin que** mes données ne soient plus conservées.
- Étant donné un utilisateur connecté, quand il supprime son compte et confirme, alors toutes ses données sont effacées.
- Avant de confirmer, on lui propose d'exporter ses données (US-14).

*Obligation du RGPD (droit à l'effacement).*

## Ajouter un concert

### US-04 — Ajouter un concert passé
**En tant que** Thomas, **je veux** ajouter un concert en moins de 30 secondes, **afin que** tenir mon carnet ne soit jamais une corvée.
- Étant donné l'écran d'ajout, quand je saisis une date, un lieu, une ville et au moins un artiste, alors le concert est enregistré.
- Seuls la date (ou l'année), le lieu et un artiste sont obligatoires. Tout le reste est facultatif.
- Étant donné une soirée qui finit après minuit, quand je l'ajoute, alors je saisis la date du début de soirée.
- Un utilisateur qui connaît l'app ajoute un concert de 3 artistes en moins de 30 secondes (mesuré en test).

*Décision de l'architecture de l'information : un festival est une seule entrée, avec une date de fin facultative et un jour facultatif par set (voir `docs/ux/architecture-information.md`).*

### US-05 — Retrouver ses artistes et lieux pendant la saisie
**En tant que** Thomas, **je veux** que l'app me propose les artistes et lieux que j'ai déjà saisis,
**afin de** ne pas les retaper et de ne pas créer de doublons (« Gojira », « gojira »).
- Étant donné un artiste déjà saisi, quand je tape ses premières lettres, alors il m'est proposé.
- Les propositions ignorent les majuscules et les accents.
- Je peux toujours saisir un nom nouveau.

### US-06 — Ajouter un concert à venir
**En tant que** Thomas, **je veux** noter un concert pour lequel j'ai un billet, **afin de** ne pas l'oublier.
- Étant donné un concert avec une date future, quand je l'enregistre, alors il apparaît dans « À venir ».
- Étant donné un concert à venir, quand sa date est passée, alors il rejoint les concerts passés sans action de ma part.

### US-07 — Noter chaque set
**En tant que** Thomas, **je veux** indiquer pour chaque artiste mon appréciation et la part du set que j'ai vue,
**afin de** me souvenir de ce que valait chaque prestation.
- Pour chaque artiste d'un concert, je peux choisir une appréciation parmi une liste courte, ou aucune.
- Je peux indiquer la part vue : entière (par défaut), trois quarts, moitié, quart, pas comptée.
- Ces deux informations sont facultatives et ne ralentissent pas la saisie.

*Les libellés des appréciations du prototype (« Son dégueu », « Nul / 20 ») seront revus en phase 3 (ton de l'app).*

### US-08 — Ajouter une note et les personnes présentes
**En tant que** Hugo, **je veux** écrire quelques mots et noter avec qui j'y étais, **afin de** retrouver l'ambiance de la soirée.
- Une note libre et une liste de personnes, toutes deux facultatives.
- Les personnes déjà saisies sont proposées, comme les artistes (US-05).
- Les personnes sont de simples noms, pas des comptes : il n'y a pas de réseau social.

### US-09 — Modifier ou supprimer un concert
**En tant qu'**utilisateur, **je veux** corriger ou supprimer un concert, **afin que** mon carnet reste juste.
- Toutes les informations d'un concert sont modifiables.
- Étant donné une suppression, quand elle est faite, alors je peux l'annuler pendant quelques secondes.

## Retrouver un concert

### US-10 — Rechercher un concert instantanément
**En tant que** Hugo, **je veux** retrouver un concert en tapant quelques lettres, **afin de** le montrer pendant qu'on en parle.
- La recherche est accessible en un geste depuis n'importe quel écran.
- Les résultats s'affichent pendant la frappe, sans valider.
- On peut chercher par artiste, lieu, ville ou année, en ignorant majuscules et accents.
- Un utilisateur retrouve un concert de 3 ans en moins de 5 secondes, depuis l'ouverture de l'app (mesuré en test).

*C'est la story qui porte la promesse du produit.*

### US-11 — Montrer la fiche d'un concert sur son téléphone
**En tant que** Hugo, **je veux** une fiche de concert claire, **afin de** la montrer à quelqu'un sans explication.
- La fiche affiche la date, le lieu, la ville, les artistes avec leur appréciation, la note et les personnes présentes.
- Elle se lit sur un téléphone, sans zoomer ni faire défiler sur le côté.

### US-12 — Parcourir ses concerts passés et à venir
**En tant que** Thomas, **je veux** voir mes concerts dans l'ordre, **afin de** revoir mon parcours et préparer la suite.
- Les concerts à venir apparaissent en premier, du plus proche au plus lointain.
- Les concerts passés suivent, du plus récent au plus ancien, regroupés par année.
- Chaque ligne montre la date, le lieu et les artistes.
- Étant donné un carnet vide, alors l'écran explique comment ajouter un concert ou importer un tableur.

## Ses données

### US-13 — Importer son tableur
**En tant que** Thomas, **je veux** importer mes concerts depuis un fichier CSV, **afin de** ne pas tout ressaisir.
- Je peux importer un fichier CSV et indiquer quelle colonne correspond à quoi (date, lieu, artiste…).
- Avant de valider, je vois un aperçu de ce qui sera importé.
- Les lignes qui posent problème sont signalées, sans bloquer les autres.
- Les artistes et lieux importés alimentent les propositions de saisie (US-05).

*Décision des parcours : le format attendu est une ligne par set (date, lieu, ville, artiste, appréciation, part vue), avec un modèle téléchargeable. Un tableur organisé par artiste devra être converti une fois (voir `docs/ux/parcours.md`, P5).*

### US-14 — Exporter toutes ses données
**En tant qu'**utilisateur, **je veux** télécharger toutes mes données, **afin de** pouvoir partir quand je veux.
- L'export contient tous les concerts et toutes leurs informations.
- Il est dans un format ouvert, lisible par un tableur (CSV) et par une machine (JSON).
- Il est gratuit et sans limite.

*Principe D : rien n'est jamais bloqué sur ses propres souvenirs. C'est aussi un droit RGPD (portabilité).*

## Should

### US-15 — Rattacher des photos à un concert
**En tant que** Hugo, **je veux** retrouver mes photos et vidéos depuis la fiche d'un concert, **afin de** les montrer sans fouiller ma galerie.
- Je peux rattacher des photos et vidéos à un concert.
- Elles s'affichent sur la fiche du concert.
- Aucune limite de nombre (principe D).

*La solution (copie des médias ou simple lien vers la galerie) sera choisie en phase 6. Si elle est simple, cette story passe en Must.*

### US-16 — Voir ses statistiques
**En tant que** Thomas, **je veux** voir mes artistes et salles les plus fréquentés, **afin de** mesurer mon parcours.
- Les artistes les plus vus, avec leur nombre de concerts et la somme des parts vues.
- Les lieux les plus fréquentés et le nombre de concerts par année.

### US-17 — Installer l'app sur son écran d'accueil
**En tant qu'**utilisateur, **je veux** ouvrir l'app depuis l'écran d'accueil de mon téléphone, **afin d'**y accéder aussi vite qu'à une app native.
- L'app peut être ajoutée à l'écran d'accueil et s'ouvre en plein écran.

## Exigences transverses

Ce ne sont pas des stories mais des contraintes valables partout (on parle d'exigences non fonctionnelles) :

- **Téléphone d'abord** : chaque écran est conçu pour un téléphone, puis élargi pour l'ordinateur.
- **Accessibilité** : niveau AA des règles WCAG (contrastes, navigation au clavier, lecteurs d'écran).
- **Rapidité** : les résultats de recherche apparaissent sans délai perceptible.
- **Données personnelles** : RGPD respecté, données minimales, aucune revente.
- **Langue** : interface en français pour le MVP.

## Ordre de réalisation proposé

Pour la phase 7. On construit d'abord un parcours complet et simple (un *walking skeleton*), puis on l'enrichit :

1. US-01, US-04, US-12 : créer un compte, ajouter un concert, le voir dans la liste.
2. US-10, US-11 : rechercher et afficher un concert (la promesse).
3. US-05, US-06, US-07, US-08, US-09 : une saisie rapide et complète.
4. US-13, US-14 : importer et exporter.
5. US-02, US-03 : multi-appareil et suppression du compte.
6. Should : US-16, US-17, puis US-15 selon la décision d'architecture.
