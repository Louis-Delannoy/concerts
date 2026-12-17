# Personas

- Statut : accepté comme **proto-personas**, à valider par des entretiens (#10)
- Date : 2026-12-17
- Méthode : proto-personas (Lean UX, Jeff Gothelf). Ils sont construits à partir de ce que Louis sait
  de personnes réelles de son entourage. Ce sont des hypothèses, pas des faits établis.
  Les prénoms et détails sont fictifs.

## Vue d'ensemble

| | Thomas, le collectionneur | Hugo, le chasseur de vidéos | Inès, la noctambule |
|---|---|---|---|
| Rôle | **Persona principal** | Persona secondaire | Persona secondaire |
| Âge | 30-35 ans | 20-25 ans | 25-30 ans |
| Style | Metal, hardcore | Metal | Electro |
| Rythme | ~10 concerts en salle + 1-2 festivals par an | 5-15 concerts par an | 4-5 soirées en salle ou en club + 1-2 festivals par an |
| Garde une trace ? | Oui, dans un tableur | Non, seulement la galerie du téléphone | Non |
| Ce qu'il cherche | Ses comptes et son historique | Une photo ou une vidéo à montrer | Le souvenir d'une soirée |

**Pourquoi Thomas est le persona principal.** C'est lui qui remplira l'app avec régularité :
il le fait déjà, avec un tableur pénible. Si l'app ne convainc pas Thomas, elle sera vide,
et Hugo et Inès n'y trouveront rien. On conçoit d'abord pour lui, en vérifiant à chaque étape que
Hugo et Inès ne sont pas pénalisés.

---

## Thomas, le collectionneur — persona principal

> « Je veux savoir combien de fois j'ai vu Gojira, et dans quelles salles. »

**Contexte.** Une dizaine de concerts par an en salle, un ou deux festivals. Y va avec des amis,
parfois avec sa compagne, et n'hésite pas à y aller seul. Suit l'actualité des groupes sur Instagram
et Facebook, achète ses billets sur le site du groupe ou de la salle.

**Comportement.** Prend quelques photos et de courtes vidéos, mais peu : ça remplit le téléphone
et il préfère vivre le moment. Tient un tableur de ses concerts depuis des années.

**Besoins.**
- Garder un historique complet et fiable : groupes, salles, dates, festivals.
- Voir ses comptes : groupes les plus vus, salles les plus fréquentées, concerts par an.
- Noter son appréciation de chaque set.
- Garder sous la main les concerts à venir.

**Frustrations.**
- Le tableur est long à maintenir, pas fluide, pas visuel.
- Bandsintown : trop d'informations, saisie pénible, recommandations sans rapport avec ses goûts.

**Ce qui le ferait adopter l'app.** Une saisie plus rapide que son tableur, et la reprise de son historique existant.

---

## Hugo, le chasseur de vidéos — persona secondaire

> « Attends, j'ai une vidéo de ce pogo, je la retrouve… »

**Contexte.** Entre 5 et 15 concerts de metal par an, toujours avec sa bande d'amis.

**Comportement.** Ne tient aucun registre. Filme et photographie beaucoup.
Quand on parle d'un concert, il fouille la galerie de son téléphone pour retrouver une photo ou une vidéo à montrer.

**Besoins.**
- Retrouver en quelques secondes la photo ou la vidéo d'un concert précis.
- Se souvenir de la date, du lieu, des groupes de la soirée.

**Frustrations.**
- Faire défiler la galerie prend du temps, il ne retrouve pas toujours, se trompe d'année.

**Ce qui le ferait adopter l'app.** Aucun effort de saisie : s'il doit tout remplir, il ne le fera pas.
Il voudrait que ses photos et vidéos soient rangées par concert, sans manipulation.

---

## Inès, la noctambule — persona secondaire

> « C'était quand, ce set de 3 h du matin ? Vendredi ou samedi ? »

**Contexte.** Electro. 4 ou 5 soirées par an en salle ou en club, un ou deux festivals. Toujours entre amis.
Les billets sont souvent plus chers que pour du metal, et les sets ont lieu tard dans la nuit.

**Comportement.** Ne tient aucun registre. Les lieux ne sont pas seulement des salles de concert :
il y a aussi des clubs et des boîtes de nuit.

**Besoins.**
- Se souvenir de ses soirées : quels artistes, quel lieu, avec qui.
- Pouvoir noter des sets d'artistes électro (DJ sets, sets à plusieurs).

**Frustrations.**
- Les soirées qui finissent après minuit brouillent les dates.
- Les applis de concerts sont pensées pour le rock et les salles classiques.

**Ce qui la ferait adopter l'app.** Une app qui ne soit pas « une app de metalleux » :
neutre sur le style, et qui accepte les clubs et les soirées de nuit.

---

## Anti-personas

Les personnes pour qui on **ne** conçoit **pas**. Ça aide à dire non.

- **Le professionnel** (organisateur, tourneur, revendeur de billets) : il veut gérer des événements, pas des souvenirs.
- **Le chercheur de sorties** : il veut qu'on lui propose quoi faire ce week-end. C'est la découverte, hors de la v1.

## Ce que les personas apprennent au produit

1. **Les photos sont centrales pour Hugo, secondaires pour Thomas.** Elles doivent être faciles à ajouter, mais jamais obligatoires.
2. **Le stockage compte.** Thomas limite ses photos faute de place. L'app ne doit pas dupliquer les médias du téléphone
   sans y réfléchir. À trancher en phase 6 (architecture).
3. **Un « concert » n'est pas toujours un concert en salle.** Festivals, clubs, soirées : le modèle doit tout accepter.
4. **Un artiste n'est pas toujours un groupe.** DJ, sets à plusieurs, artistes solo.
5. **Une soirée peut passer minuit.** La date retenue est celle du début de soirée.
6. **Reprendre un historique est décisif pour Thomas.** L'import d'un tableur gagne en priorité.

## Hypothèses à vérifier en entretien (#10)

- Thomas : la saisie doit être plus rapide que son tableur pour qu'il change d'outil.
- Hugo : il acceptera de rattacher ses photos à un concert si c'est presque automatique.
- Inès : le besoin de mémoire existe aussi hors metal, avec la même intensité.
- Pour tous : on cherche ses souvenirs plus souvent qu'on les ajoute.
