# Architecture de l'information

- Statut : accepté à la fusion de la PR
- Date : 2026-12-17
- Source : [user stories](../produit/user-stories.md), [parcours](parcours.md)
- Méthode : glossaire (langage commun), modèle de contenu, plan des écrans, inventaire des écrans,
  matrice stories × écrans.

L'architecture de l'information répond à trois questions : **de quoi parle l'app** (les objets et leurs mots),
**où se trouve chaque chose** (les écrans et la navigation), et **comment on passe de l'un à l'autre**.
Elle ne dit rien de l'apparence : c'est le rôle des wireframes (#18) puis de l'identité (phase 3).

## Décisions prises

| Question | Décision (Louis, 17/12/2026) |
|----------|------------------------------|
| Un festival de plusieurs jours | **Une seule entrée**, avec une date de début et une date de fin. Chaque set peut indiquer son jour, sans obligation. Un festival compte pour 1 concert dans les statistiques. |
| Navigation sur téléphone | **Le carnet comme écran unique**, la recherche en haut, un bouton « + » flottant pour ajouter, un menu discret pour le reste. Pas de barre d'onglets. |

## Glossaire

Les mots de l'app, utilisés partout : interface, documentation et code. Un seul mot par notion.

| Mot | Définition | À ne pas dire |
|-----|------------|---------------|
| **Carnet** | L'ensemble des concerts d'un utilisateur. C'est l'écran principal. | Liste, historique, base |
| **Concert** | Une sortie à un endroit : concert en salle, soirée en club ou festival. Il a une date, ou une période pour un festival. | Événement, show, date |
| **Set** | Le passage d'un artiste pendant un concert. | Performance, prestation |
| **Artiste** | Un groupe, un musicien, un DJ, ou plusieurs ensemble (un « B2B »). | Groupe (trop restrictif) |
| **Lieu** | L'endroit du concert : salle, club, site de festival. Il a une ville. | Salle, venue |
| **Appréciation** | Le jugement porté sur un set, parmi une liste courte. Les libellés seront revus en phase 3. | Note (réservé au texte libre) |
| **Part vue** | La part du set réellement vue : entière, trois quarts, moitié, quart, pas comptée. | Points |
| **Note** | Le texte libre attaché à un concert. | Commentaire |
| **Personne** | Quelqu'un avec qui on était. Un simple nom, pas un compte. | Ami, contact |
| **À venir** | Un concert dont la date n'est pas encore passée. | Prévu, futur |

## Modèle de contenu

Les objets que l'utilisateur manipule et leurs informations. Ce n'est pas encore le schéma de base de données,
qui sera conçu en phase 6.

```mermaid
erDiagram
    CARNET ||--o{ CONCERT : contient
    CONCERT ||--|{ SET : comprend
    CONCERT }o--|| LIEU : "a lieu à"
    SET }o--|| ARTISTE : "est joué par"
    CONCERT }o--o{ PERSONNE : "avec"
    CONCERT {
        texte nom "facultatif : Hellfest, nom d'une tournée"
        date debut "ou seulement une année"
        date fin "facultative, pour un festival"
        texte note "facultative"
    }
    SET {
        texte appreciation "facultative"
        nombre part_vue "1 par défaut"
        date jour "facultatif, pour un festival"
    }
    LIEU {
        texte nom
        texte ville
    }
    ARTISTE {
        texte nom
    }
    PERSONNE {
        texte nom
    }
```

**Règles**
- Un concert a au moins un set. Son lieu et sa date (ou au moins son année) sont obligatoires.
- Un concert est **à venir** si sa date de fin (ou de début) n'est pas encore passée.
- Artistes, lieux et personnes sont propres à chaque utilisateur. Ce sont eux qui alimentent les propositions de saisie.
  Il n'y a pas de base partagée dans le MVP.

**Titre affiché d'un concert**
- S'il a un nom : le nom et l'année. « Hellfest 2023 ».
- Sinon : le premier artiste et le lieu. « Gojira à l'Aéronef ». S'il y a plusieurs artistes : « Gojira + 2 à l'Aéronef ».

## Plan des écrans

```mermaid
flowchart TD
    C[E1 Carnet<br/>recherche en haut] -->|toucher un concert| F[E2 Fiche concert]
    C -->|bouton +| A[E3 Ajouter un concert]
    F -->|Modifier| A
    C -->|toucher un artiste dans la recherche| CF[E1 Carnet filtré<br/>sur cet artiste]
    CF --> F
    C -->|menu| M[E4 Menu]
    M --> S[E8 Statistiques — Should]
    M --> I[E5 Importer]
    M --> X[E6 Exporter]
    M --> K[E7 Compte]
    M --> P[E9 Confidentialité]
    K --> KC[Créer un compte / Se connecter]
    K --> KS[Supprimer mon compte]
```

**Principes de navigation**
- Le **carnet** est l'écran d'ouverture, toujours. Tout part de lui, et on y revient.
- Le **bouton « + »** est visible sur le carnet et sur la fiche d'un concert.
- La **recherche** n'est pas un écran à part : elle filtre le carnet en place.
- Le **menu** regroupe tout ce qui sert rarement. Il ne contient aucune action quotidienne.
- Jamais plus de **deux niveaux** de profondeur depuis le carnet.

## Inventaire des écrans

### E1 — Carnet
L'écran principal, qui fait aussi office d'accueil et de résultats de recherche.
- **Contenu** : champ de recherche ; section « À venir » (du plus proche au plus lointain) ;
  concerts passés regroupés par année (du plus récent au plus ancien). Chaque ligne : date, titre, lieu, ville.
- **Actions** : rechercher, ouvrir un concert, ajouter (« + »), ouvrir le menu.
- **États**
  - *Vide* : la promesse en une phrase, « Ajouter un concert » et « Importer un tableur ».
  - *Recherche* : résultats pendant la frappe. En tête, les artistes, lieux et villes qui correspondent,
    avec leur nombre de concerts (« Gojira — 4 concerts ») ; puis les concerts.
  - *Filtré* : après avoir touché un artiste, un lieu ou une ville, le carnet ne montre que ses concerts.
    Le filtre est affiché et se retire en un geste.
  - *Aucun résultat* : proposer d'ajouter le concert.
  - *Sans compte* : rappel discret que le carnet n'est que sur cet appareil ; après 3 concerts, proposition de compte.
  - *Rappel* : un concert à venir vient de passer, « Alors, c'était comment ? ».

### E2 — Fiche concert
Pensée pour être montrée à quelqu'un.
- **Contenu** : titre, date ou période, lieu et ville ; les sets avec appréciation et part vue
  (regroupés par jour pour un festival) ; personnes présentes ; note ; photos (Should).
- **Actions** : modifier, supprimer (avec annulation), toucher un artiste ou un lieu pour filtrer le carnet.

### E3 — Ajouter ou modifier un concert
- **Contenu** : date (raccourcis « hier », « aujourd'hui », calendrier, ou année seule) ;
  « festival sur plusieurs jours » pour ouvrir une date de fin ; lieu (propositions) ; ville (remplie si le lieu est connu) ;
  artistes, un par un (propositions) ; nom du concert (facultatif).
- **Détails repliés** : par set, appréciation, part vue et jour ; personnes ; note ; photos (Should).
- **Actions** : enregistrer, annuler. Le brouillon est conservé en cas d'abandon.
- **Cas** : doublon détecté (même date, même lieu), proposition d'ajouter les sets au concert existant.

### E4 — Menu
Statistiques (Should), Importer, Exporter, Compte, Confidentialité, À propos.

### E5 — Importer
Trois étapes : explication et modèle à télécharger, choix du fichier et association des colonnes, aperçu et confirmation.
Puis un résumé et le retour au carnet.

### E6 — Exporter
Choix du format (CSV ou JSON), téléchargement. Disponible avec ou sans compte.

### E7 — Compte
- *Sans compte* : créer un compte ou se connecter.
- *Connecté* : adresse du compte, se déconnecter, supprimer son compte (proposition d'exporter, puis confirmation).

### E8 — Statistiques (Should)
Artistes les plus vus (nombre de concerts, somme des parts vues), lieux les plus fréquentés, concerts par année.
Toucher un élément filtre le carnet.

### E9 — Confidentialité
Quelles données sont conservées, où, pourquoi ; comment les exporter et les supprimer. Obligation du RGPD.

## Matrice stories × écrans

Chaque story du MVP a au moins un écran : la moitié du critère de sortie de la phase 2 est remplie.
L'autre moitié (un parcours par story) l'est par les [parcours](parcours.md).

| Story | Écran(s) | Parcours |
|-------|----------|----------|
| US-01 Créer un compte | E7, E1 (proposition) | P1, P6 |
| US-02 Autre appareil | E7 | P6 |
| US-03 Supprimer son compte | E7 | P7 |
| US-04 Ajouter un concert passé | E3 | P2 |
| US-05 Propositions de saisie | E3 | P2 |
| US-06 Concert à venir | E3, E1 | P4 |
| US-07 Noter chaque set | E3, E2 | P2, P4 |
| US-08 Note et personnes | E3, E2 | P2 |
| US-09 Modifier, supprimer | E3, E2 | — (action simple) |
| US-10 Recherche instantanée | E1 | P3 |
| US-11 Fiche lisible | E2 | P3 |
| US-12 Parcourir | E1 | P1 |
| US-13 Importer | E5 | P5 |
| US-14 Exporter | E6 | P7 |
| US-15 Photos (Should) | E3, E2 | — |
| US-16 Statistiques (Should) | E8 | — |
| US-17 Écran d'accueil (Should) | Hors écran (réglage du navigateur) | — |

## Ce qui change dans les documents précédents

- **US-04** : la question des festivals est tranchée (une entrée, date de fin facultative, jour facultatif par set).
- **Écran E9 Confidentialité** : nouveau. Il n'était dans aucune story, mais le RGPD l'impose.
- **Le carnet filtré par artiste** répond au besoin de Thomas, « combien de fois j'ai vu Gojira », sans écran de plus.
