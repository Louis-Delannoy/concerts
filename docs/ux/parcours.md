# Parcours utilisateurs

- Statut : accepté à la fusion de la PR
- Date : 2026-12-17
- Source : [user stories](../produit/user-stories.md), [personas](../produit/personas.md)
- Méthode : *user flows* (parcours écran par écran) des moments clés, avec un budget de temps
  pour ceux qui portent une promesse chiffrée.

Un parcours décrit ce que fait l'utilisateur, étape par étape, pour atteindre un but.
Il ne dessine pas encore les écrans : il dit **quelles étapes existent et dans quel ordre**.
Les écrans viendront avec l'architecture de l'information (#17) et les wireframes (#18).

## Décisions prises pour ces parcours

| Question | Décision (Louis, 17/12/2026) | Conséquence |
|----------|------------------------------|-------------|
| Compte dès le premier usage ? | **Non : essai sans compte.** Les premiers concerts sont stockés sur l'appareil, le compte est proposé ensuite. | Moins de friction. Plus complexe à développer : il faudra rattacher les données locales au compte (phase 6). |
| Format de l'import CSV ? | **Une ligne par set** : date, lieu, ville, artiste, appréciation, part vue. Un modèle est téléchargeable. | Un tableur organisé par artiste, comme celui de Louis, devra être réorganisé une fois. Un outil de conversion sera fourni à part. |
| Import Setlist.fm ? | **Reste en Could**, après le MVP. | Pas de dépendance à une API externe dans le MVP. |

## Les parcours

| # | Parcours | Persona | Stories | Budget |
|---|----------|---------|---------|--------|
| P1 | Première utilisation | Tous | US-01, US-04, US-12 | — |
| P2 | Ajouter un concert passé | Thomas | US-04, US-05, US-07, US-08 | **30 s** |
| P3 | Retrouver un concert en conversation | Hugo | US-10, US-11 | **5 s** |
| P4 | Un concert à venir, avant et après | Thomas | US-06, US-07 | — |
| P5 | Importer son tableur | Thomas | US-13, US-05 | — |
| P6 | Sauvegarder son carnet avec un compte | Tous | US-01, US-02 | — |
| P7 | Exporter ses données, supprimer son compte | Tous | US-14, US-03 | — |

---

## P1 — Première utilisation

**But** : comprendre l'app et ajouter son premier concert sans rien créer d'autre.
**Déclencheur** : un ami a parlé de l'app, ou un lien partagé.

```mermaid
flowchart TD
    A[Arrivée sur l'app] --> B[Accueil vide :<br/>la promesse en une phrase]
    B --> C{Que faire ?}
    C -->|Ajouter un concert| D[P2 : ajout d'un concert]
    C -->|J'ai déjà un tableur| E[P5 : import]
    D --> F[Le concert apparaît dans le carnet]
    E --> F
    F --> G{3 concerts ou plus ?}
    G -->|Non| H[Continuer sans compte]
    G -->|Oui| I[Proposition discrète :<br/>sauvegarder avec un compte]
    I -->|Plus tard| H
    I -->|Oui| J[P6 : créer un compte]
```

**Points d'attention**
- L'accueil vide n'est pas une page de présentation : c'est le carnet, vide, avec deux actions claires.
- Tant qu'il n'y a pas de compte, un rappel discret signale que les données ne sont que sur cet appareil.
- La proposition de compte arrive quand l'utilisateur a quelque chose à perdre (3 concerts), pas avant.
  Le seuil est une hypothèse, à ajuster pendant la bêta.

---

## P2 — Ajouter un concert passé

**But** : noter un concert en moins de 30 secondes. **Persona** : Thomas, le lendemain d'un concert.

```mermaid
flowchart TD
    A[N'importe quel écran] -->|1 geste| B[Formulaire d'ajout]
    B --> C[Date : raccourcis<br/>« hier », « aujourd'hui », ou calendrier]
    C --> D[Lieu : propositions<br/>parmi ses lieux déjà saisis]
    D -->|Lieu connu| E[Ville remplie automatiquement]
    D -->|Lieu nouveau| F[Saisir la ville]
    E --> G[Artistes : un par un,<br/>propositions parmi ses artistes]
    F --> G
    G --> H{Ajouter des détails ?}
    H -->|Non| I[Enregistrer]
    H -->|Oui| J[Par set : appréciation, part vue<br/>Note, personnes présentes]
    J --> I
    I --> K[Retour au carnet,<br/>le concert est en haut]
```

**Budget de temps** (utilisateur habitué, concert de 3 artistes déjà connus) :

| Étape | Temps |
|-------|-------|
| Ouvrir le formulaire | 1 s |
| Date (« hier ») | 2 s |
| Lieu (3 lettres + choix) | 4 s |
| 3 artistes (3 lettres + choix, chacun) | 12 s |
| Enregistrer | 1 s |
| **Total sans détails** | **20 s** |
| Appréciations (1 geste par artiste) | 6 s |
| **Total avec appréciations** | **26 s** |

**Cas limites**
- Soirée après minuit : la date est celle du début de soirée. Le raccourci « hier » le facilite.
- Année connue mais pas la date exacte (vieux concert) : on peut ne saisir que l'année.
- Abandon en cours de saisie : le brouillon est conservé jusqu'à la prochaine ouverture du formulaire.
- Doublon (même date, même lieu) : l'app propose d'ajouter les artistes au concert existant.

---

## P3 — Retrouver un concert en conversation

**But** : montrer un concert en moins de 5 secondes. **Persona** : Hugo, au bar, avec des amis.
C'est le parcours qui porte la promesse du produit.

```mermaid
flowchart TD
    A[Ouvrir l'app] --> B[Le carnet s'ouvre,<br/>la recherche est en haut]
    B -->|1 geste| C[Taper quelques lettres<br/>« goj »]
    C --> D[Les résultats apparaissent<br/>pendant la frappe]
    D --> E{Trouvé ?}
    E -->|Oui| F[Toucher le résultat]
    F --> G[Fiche du concert,<br/>lisible en tendant le téléphone]
    E -->|Non| H[Aucun résultat :<br/>proposer d'ajouter ce concert]
```

**Budget de temps**

| Étape | Temps |
|-------|-------|
| Ouvrir l'app (déjà installée) | 1 s |
| Toucher la recherche | 0,5 s |
| Taper 3 lettres | 1,5 s |
| Lire les résultats et toucher le bon | 1,5 s |
| **Total** | **4,5 s** |

**Points d'attention**
- La recherche est le premier élément du carnet, pas cachée derrière une icône.
- Les résultats couvrent artistes, lieux, villes et années, et indiquent ce qui correspond
  (« Gojira — Hellfest 2022 »).
- La fiche est pensée pour être montrée : grands caractères, l'essentiel sans défiler.

---

## P4 — Un concert à venir, avant et après

**But** : ne pas oublier un concert, puis le noter facilement une fois passé.

```mermaid
flowchart TD
    A[Billet acheté] --> B[Ajouter le concert<br/>avec une date future]
    B --> C[Il apparaît en tête,<br/>dans « À venir »]
    C --> D[La date passe]
    D --> E[Il rejoint les concerts passés]
    E --> F[À la prochaine ouverture :<br/>« Alors, c'était comment ? »]
    F -->|Noter| G[Appréciations, note, personnes]
    F -->|Plus tard| H[Le rappel disparaît]
```

**Points d'attention**
- Le rappel « c'était comment ? » est dans l'app, pas une notification : les notifications ne sont pas dans le MVP.
- C'est le moment où la saisie des détails est la plus naturelle : à chaud, en une étape.

---

## P5 — Importer son tableur

**But** : reprendre son historique sans rien ressaisir. **Persona** : Thomas, au premier jour.

```mermaid
flowchart TD
    A[Accueil vide ou réglages] --> B[Importer un tableur]
    B --> C[Explication du format<br/>+ modèle CSV à télécharger]
    C --> D[Choisir son fichier]
    D --> E{Colonnes reconnues ?}
    E -->|Oui, c'est le modèle| G[Aperçu]
    E -->|Non| F[Associer chaque colonne :<br/>date, lieu, ville, artiste…]
    F --> G
    G --> H[« 32 concerts, 305 sets,<br/>3 lignes à vérifier »]
    H -->|Confirmer| I[Import]
    H -->|Corriger le fichier| D
    I --> J[Résumé, puis le carnet rempli]
```

**Points d'attention**
- Les lignes d'un même concert (même date et même lieu) sont regroupées en un seul concert.
- Une ligne en erreur (date illisible, artiste vide) est listée mais ne bloque pas le reste.
- L'import ne crée pas de doublons si on l'exécute deux fois.
- Pour un tableur organisé par artiste, comme celui de Louis, un outil de conversion sera fourni à part.
  Il n'est pas dans le parcours de l'app.

---

## P6 — Sauvegarder son carnet avec un compte

**But** : ne pas perdre ses concerts et les retrouver sur un autre appareil.

```mermaid
flowchart TD
    A[Proposition après 3 concerts,<br/>ou depuis les réglages] --> B[Créer un compte :<br/>le strict minimum]
    B --> C[Les concerts de l'appareil<br/>sont rattachés au compte]
    C --> D[Carnet sauvegardé]
    D --> E[Sur un autre appareil :<br/>se connecter]
    E --> F[Le même carnet]
```

**Point d'attention** : si l'utilisateur se connecte à un compte existant depuis un appareil qui a déjà
des concerts locaux, on lui propose de les ajouter à son compte. Rien n'est perdu sans qu'il l'ait choisi.

---

## P7 — Exporter ses données, supprimer son compte

**But** : partir quand on veut, avec ses données (principe D et RGPD).

- **Exporter** : réglages, « Exporter mes données », choix CSV ou JSON, téléchargement. Disponible avec ou sans compte.
- **Supprimer son compte** : réglages, « Supprimer mon compte », proposition d'exporter d'abord,
  confirmation explicite, suppression de toutes les données, retour à l'accueil.

---

## Ce que les parcours apprennent

1. **Le formulaire d'ajout doit être accessible de partout**, en un geste.
2. **La recherche est en haut du carnet**, et le carnet est le premier écran.
3. **La ville se déduit du lieu** une fois le lieu connu : un champ de moins.
4. **Les détails (appréciations, note, personnes) sont facultatifs et repliés**, pour tenir les 30 secondes.
5. **Le rappel « c'était comment ? »** transforme un concert à venir en concert noté, sans notification.
6. **L'app fonctionne sans compte**, ce qui suppose un stockage local et une synchronisation. Gros sujet pour la phase 6.

Les budgets de temps sont des estimations. Ils seront vérifiés en test sur les maquettes (phase 5), puis pendant la bêta.
