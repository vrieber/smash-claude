# Planification éditoriale

> **Note de lecture**
> Cette page est une **spécification fonctionnelle**. Elle décrit ce qui doit être vrai du produit fini : règles métier, modèle de données, parcours, permissions, cas particuliers. Le découpage en tickets de livraison vit dans le [backlog Jira SMASH](https://artetv.atlassian.net/jira/software/c/projects/SMASH/boards/1741/backlog). La liste des stories Jira associées figure en fin de page.

---

## Objectif

Permettre à la Kopfredaktion d'ARTE Regards de planifier la programmation hebdomadaire du magazine — sujets, rediffusions et événements éditoriaux — dans une vue calendaire unique, sur un horizon glissant de 12 semaines.

---

## Structure de la vue calendrier

La vue de planification se compose de deux zones.

**Grille calendrier (zone principale).** Affichée par défaut à l'ouverture de la page. La semaine en cours est positionnée en premier. Les jours affichés vont du lundi au vendredi, avec le numéro de semaine indiqué. Les semaines suivantes s'enchaînent chronologiquement jusqu'à 12 semaines à l'avance.

**Panneau latéral (à droite).** Réservé aux utilisateurs habilités à modifier le calendrier (Editor-in-chief, Admin). Il regroupe trois listes :

- **Unscheduled topics** — sujets *In production* liés à un programme mais non encore planifiés,
- **Rediffusions disponibles** — programmes déjà diffusés au moins une fois,
- **Événements** — créés à la volée par la Kopfredaktion.

---

## Éléments planifiables

Trois natures d'éléments peuvent être posées dans une cellule du calendrier. Plusieurs éléments peuvent cohabiter sur une même journée.

| Type | Provenance | Effet sur le statut du sujet | Distinction visuelle |
|---|---|---|---|
| Sujet (1ère diffusion) | Liste *Unscheduled topics* | Passe à *Scheduled* | Mention "1ère diffusion" |
| Rediffusion | Liste *Rediffusions disponibles* | Aucun (le programme reste *Broadcast*) | Mention "Rediffusion" |
| Événement | Liste *Événements* | Sans objet | Présentation distincte, seul le titre est affiché |

---

## Liste Unscheduled topics

Affiche tous les sujets éligibles à la planification : statut *In production* et liaison à un numéro EM effective.

**Mise à jour** : automatique à chaque création, modification de statut ou liaison de sujet.

**Tri** : chronologique par date de livraison prévue (la plus proche en premier).

**Champs affichés par item** : titre · rédaction d'origine · date de livraison prévue.

---

## Liste Rediffusions disponibles

Affiche les programmes ARTE Regards déjà diffusés au moins une fois et candidats à une rediffusion.

**Tri** : par date de dernière diffusion (la plus ancienne en premier), afin de remonter en priorité les programmes anciens.

**Champs affichés par item** : titre · rédaction d'origine · date de la dernière diffusion · nombre total de diffusions passées.

**Source des données** : APIOS (à spécifier par l'équipe technique APIOS — fait partie des dépendances critiques du MVP).

---

## Liste Événements

Permet de matérialiser dans le calendrier des éléments contextuels qui ne sont ni des sujets ni des programmes : anniversaires, dates clés, journées thématiques, etc.

**Création** : à la volée par l'Editor-in-chief, par simple saisie d'un titre. Aucun autre champ n'est requis.

**Placement** : un événement peut être glissé sur une ou plusieurs dates du calendrier.

---

## Parcours utilisateur

### Planifier un sujet (drag & drop)

1. Depuis la liste *Unscheduled topics*, l'Editor-in-chief saisit un sujet et le dépose dans une cellule du calendrier.
2. Le sujet apparaît dans la cellule. Son statut bascule à *Scheduled*.
3. L'Editor-in-chief clique sur le bouton de sauvegarde pour persister la modification.

### Planifier une rediffusion

1. Depuis la liste *Rediffusions disponibles*, l'Editor-in-chief saisit un programme et le dépose dans une cellule.
2. Le programme apparaît avec la mention "Rediffusion". Son statut métier reste inchangé.
3. Persistance via le bouton de sauvegarde.

### Planifier un événement

1. L'Editor-in-chief crée un événement à la volée dans la liste *Événements* en saisissant un titre.
2. Il glisse l'événement sur une ou plusieurs cellules.
3. Persistance via le bouton de sauvegarde.

### Modifier ou retirer un élément planifié

1. Un élément déjà posé peut être déplacé d'une cellule à une autre par drag & drop.
2. Il peut également être retiré du calendrier (sortie vers la liste correspondante du panneau latéral).
3. Le retrait d'un sujet du calendrier le ramène automatiquement à *In production*.
4. Persistance via le bouton de sauvegarde.

### Consulter le détail d'un élément

1. Un clic sur un sujet planifié ouvre son formulaire complet (en lecture ou édition selon le rôle).
2. Un clic sur une rediffusion ouvre la fiche programme dans APIOS (lecture seule depuis SMASH).
3. Les événements ne sont pas cliquables (pas de fiche associée dans le MVP).

---

## Filtrage et recherche

Disponibles en permanence en haut de la vue calendrier.

**Recherche textuelle.** Filtre simultanément la grille et les listes du panneau latéral (lorsqu'il est visible).

**Filtre par date.** Permet de restreindre la fenêtre affichée à un sous-ensemble des 12 semaines.

**Réinitialisation.** Un bouton ramène la vue à l'état par défaut (semaine en cours, toutes les semaines visibles, recherche vide).

---

## Permissions

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Consulter la grille calendrier | Oui | Oui | Oui | Oui |
| Consulter le panneau latéral | Non | Non | Oui | Oui |
| Drag & drop d'un sujet | Non | Non | Oui | Oui |
| Drag & drop d'une rediffusion | Non | Non | Oui | Oui |
| Créer / planifier un événement | Non | Non | Oui | Oui |
| Déplacer ou retirer un élément planifié | Non | Non | Oui | Oui |
| Ouvrir le formulaire d'un sujet planifié | Lecture seule | Lecture seule | Édition | Édition |
| Utiliser les filtres et la recherche | Oui | Oui | Oui | Oui |

Note importante : sur la grille calendrier, **tous les profils voient l'intégralité de la programmation** (pas de restriction à la rédaction d'origine). Cette ouverture est volontaire : la vue calendrier sert la coordination globale d'ARTE Regards.

---

## Cas particuliers

**Retrait d'un sujet du calendrier.** Le sujet revient en statut *In production* et réapparaît dans la liste *Unscheduled topics*. Si le sujet avait une date de diffusion calculée, celle-ci est effacée.

**Date de diffusion passée.** Un sujet planifié dont la date est dépassée bascule automatiquement à *Diffusé* (Broadcast). Il n'est plus déplaçable depuis le calendrier.

**Plusieurs éléments le même jour.** Aucune limite dans le MVP ; à la Kopfredaktion d'arbitrer la pertinence éditoriale.

**Source de données rediffusions indisponible.** Si APIOS ne répond pas, la liste *Rediffusions disponibles* est vide et un message d'erreur explicite est affiché. La planification de sujets et d'événements reste possible.

---

## Hors périmètre MVP

- **Verrouillage hebdomadaire** du calendrier (lock weekly schedules) — déplacé en futures versions.
- **Indicateurs visuels de changement** après verrouillage — dépend du verrouillage hebdomadaire.
- **Distinction visuelle titre de travail / titre définitif** dans le calendrier — déplacée en futures versions.
- **Gestion fine de la multidiffusion** (mention 2e diffusion, 3e diffusion, etc.). Le MVP affiche uniformément "Rediffusion" pour toute diffusion ultérieure.
- **Cliquabilité des événements** vers une fiche dédiée.
- **Vue d'ensemble multi-magazines** (intégration avec les autres magazines à venir).
- **Notifications** sur conflits de planification ou changements de dernière minute.

---

## Stories Jira associées

- [SMASH-6](https://artetv.atlassian.net/browse/SMASH-6) — Accéder au calendrier
- [SMASH-7](https://artetv.atlassian.net/browse/SMASH-7) — Planifier les sujets acceptés
- [SMASH-8](https://artetv.atlassian.net/browse/SMASH-8) — Planifier des programmes déjà diffusés
- [SMASH-9](https://artetv.atlassian.net/browse/SMASH-9) — Distinguer visuellement 1ères diffusions des rediffusions
- [SMASH-10](https://artetv.atlassian.net/browse/SMASH-10) — Ajouter des évènements
- [SMASH-11](https://artetv.atlassian.net/browse/SMASH-11) — Modifier ou retirer un élément planifié
- [SMASH-12](https://artetv.atlassian.net/browse/SMASH-12) — Accéder au formulaire du sujet depuis le calendrier
- [SMASH-13](https://artetv.atlassian.net/browse/SMASH-13) — Visualiser les éléments du calendrier
- [SMASH-14](https://artetv.atlassian.net/browse/SMASH-14) — Filtrer les éléments du calendrier
