# Revue de phase 2 — UX

- Statut : accepté à la fusion de la PR
- Date : 2026-12-17
- Participants : Louis (décideur), Claude
- Issue : #19

## Livrables

| Livrable | Document | PR |
|----------|----------|----|
| User stories (17 : 14 Must, 3 Should) | [`user-stories.md`](../produit/user-stories.md) | #21 |
| Parcours utilisateurs (7, avec budgets de temps) | [`parcours.md`](../ux/parcours.md) | #22 |
| Architecture de l'information (glossaire, 9 écrans) | [`architecture-information.md`](../ux/architecture-information.md) | #23 |
| Wireframes basse fidélité (12 écrans) | [`wireframes.md`](../ux/wireframes.md), [canevas Claude Design](https://claude.ai/artifact/1itxcX6CzVxhXjUh3kFxgR) | #24 |
| Entretiens utilisateurs | #10 | Reportés, voir plus bas |

## Critère de sortie

> Chaque story du MVP a un parcours et un écran.

**Rempli, avec une réserve** : l'écran de création de compte (US-01) n'est pas dessiné, car il dépend de la
méthode de connexion choisie en phase 6. La matrice stories × écrans est dans l'architecture de l'information.

## Décisions prises

| Décision | Où elle est écrite |
|----------|--------------------|
| Suppression du compte ajoutée en Must (RGPD) | User stories, US-03 |
| On peut essayer l'app sans compte ; le compte est proposé après 3 concerts | Parcours, P1 et P6 |
| Import CSV au format « une ligne par set », avec un modèle à télécharger | Parcours, P5 |
| Import Setlist.fm reste en Could | Parcours |
| Un festival est une seule entrée, avec un jour facultatif par set | Architecture de l'information |
| Le carnet est l'écran unique, recherche en haut, bouton « + », pas de barre d'onglets | Architecture de l'information |
| La recherche filtre le carnet en place, sans écran à part | Architecture de l'information |
| Un glossaire commun : carnet, concert, set, lieu, appréciation, part vue… | Architecture de l'information |
| Un écran Confidentialité (RGPD) | Architecture de l'information |

## Ce qui reste ouvert

| Sujet | Phase |
|-------|-------|
| Libellés des appréciations et ton de l'app (« parts de set vues », « Son dégueu »…) | 3 — Identité |
| Appréciation en un geste (puces sur la ligne du set) et raccourcis de date sur une ligne | 5 — Maquettes |
| Entretiens utilisateurs et test des wireframes avec 2 ou 3 amis (#10) | 5 — Maquettes, avec le test du prototype |
| Méthode de connexion, stockage local et synchronisation (essai sans compte) | 6 — Architecture |
| Stockage des photos | 6 — Architecture |
| Test en main de 3 apps concurrentes, par Louis | Avant la phase 5 |

**Pourquoi reporter les entretiens.** Les proto-personas tiennent pour l'instant : aucune décision de la phase 2
n'a reposé sur une hypothèse fragile. Les entretiens seront plus utiles en phase 5, combinés au test d'un prototype
cliquable : on posera les questions sur les habitudes, puis on regardera la personne utiliser l'app.
Le risque, c'est de découvrir tard qu'un besoin est mal compris ; il est limité par le fait que Louis est lui-même
utilisateur cible.

## Rétrospective

**Ce qui a marché**
- Les questions posées avant chaque livrable (compte, import, festivals, navigation) : chaque document est arrivé
  avec ses décisions déjà prises, et la relecture n'a porté que sur le contenu.
- Les règles issues de la rétrospective de phase 1 ont tenu : une seule PR ouverte à la fois, issues fermées
  automatiquement par `Closes`.
- Chaque livrable a enrichi le précédent : les parcours ont tranché des questions des stories, l'architecture
  de l'information une question des parcours, et les wireframes ont révélé deux problèmes de budget de temps.

**Ce qui a coincé**
- La règle « passer le statut à accepté avant fusion » ne marchait pas : il aurait fallu que Louis modifie le fichier.
  Corrigée en cours de phase : un document en PR porte « accepté à la fusion de la PR ».
- Le rythme est rapide : quatre livrables dans la journée. Pour un projet d'apprentissage, il y a un risque
  de valider sans avoir pris le temps de s'approprier les méthodes.
- Les wireframes vivent hors du dépôt (canevas Claude Design). Le dépôt n'en garde que la description et le lien.

**Ce qu'on change**
- Pour chaque livrable de la phase 3, Louis fait une proposition avant Claude, au moins sur un point
  (un nom, une couleur, un mot du ton). C'est la phase la plus subjective, celle où son avis compte le plus.
- À la fin de la phase 5, exporter des captures des écrans validés dans `docs/design/`, pour que le dépôt reste
  la source de vérité même si le canevas disparaît.

## Ce que la phase 2 a fait pratiquer

- **PO** : user stories au format Connextra, critères d'acceptation *Given / When / Then*, grille INVEST,
  exigences non fonctionnelles, ordre de réalisation (*walking skeleton*).
- **UX** : *user flows* avec budgets de temps, glossaire (langage commun), modèle de contenu, inventaire des
  écrans et de leurs états, matrice de couverture, wireframes basse fidélité.

## Suite : phase 3 — Identité

Objectif : donner à l'app un nom, une personnalité et une charte. Critère de sortie : la charte est validée
et testée sur 2 wireframes.

1. Nom de l'app (#25).
2. Plateforme de marque : personnalité, ton, libellés clés, dont les appréciations (#26).
3. Moodboard : directions visuelles (#27).
4. Logo (#28).
5. Charte : couleurs, typographie, application sur 2 wireframes (#29).
6. Revue de phase 3 (#30).
