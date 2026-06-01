# Gestion des sujets ARTE Regards

> **Note de lecture**
> Cette page est une **spécification fonctionnelle**. Elle décrit ce qui doit être vrai du produit fini : règles métier, modèle de données, parcours, permissions, cas particuliers. Le découpage en tickets de livraison vit dans le [backlog Jira SMASH](https://artetv.atlassian.net/jira/software/c/projects/SMASH/boards/1741/backlog). La liste des stories Jira associées figure en fin de page.

---

## Objectif

Permettre à toute rédaction contributrice d'ARTE Regards (NDR, SWR, etc.) de proposer un sujet éditorial dans un référentiel unique, de l'enrichir tout au long de son cycle de vie, et de le mettre à disposition de la Kopfredaktion pour planification et diffusion.

---

## Modèle de données d'un sujet

Le formulaire de saisie d'un sujet contient les champs suivants. Tous sont stockés dans la langue de saisie de l'utilisateur (FR ou DE) ; la traduction du contenu est hors périmètre MVP.

| Label FR | Label DE | Type | Obligatoire | Notes |
|---|---|---|---|---|
| Titre | Titel | Texte court | Oui | Sert également de titre programme une fois la liaison EM effectuée. |
| Auteur / Société de production | Autor / Produktionsfirma | Texte court | Non | Champ libre. Référencement formel des producteurs hors MVP. |
| Date de livraison prévue | Lieferdatum | Date | Non | Saisie manuelle ou via calendrier. Déclenche le passage automatique au statut *In production*. |
| Rédaction (origine) | Redaktion | Dropdown | Oui | Issu d'une table des origines. Pré-rempli avec la rédaction de l'utilisateur, modifiable par Editor-in-chief uniquement. |
| Rédacteur | Redakteur | Référence utilisateur | Oui | Pré-rempli avec l'utilisateur connecté, modifiable. |
| Quelle histoire est racontée ? | Welche Geschichte wird erzählt? | Texte long | Non |  |
| Quel est le personnage dont on raconte l'histoire ? | Wessen Geschichte wird erzählt? | Texte long | Non |  |
| Objectif / défi des protagonistes | Ziel / Herausforderung der Protagonisten | Texte long | Non |  |
| Actions filmables pertinentes | Relevante filmbare Aktionen | Texte long | Non |  |
| Pertinence européenne | Europäische Relevanz | Texte long | Non |  |
| Lieux de tournage | Drehorte | Texte court | Non | Champ libre dans le MVP. |
| État de la recherche / engagements | Stand der Recherche / Zusagen | Texte long | Non |  |
| Statut | Status | Énum | Oui | Géré par le système (voir cycle de vie). |
| Numéro EM | EM-Nummer | Référence programme | Non | Posé par l'acte de liaison (voir plus bas). |

Les champs sont configurables par un Admin via les Settings (ajout / suppression / réordonnancement / masquage), à l'exception des champs **Titre**, **Date de livraison**, **Rédaction**, **Rédacteur**, **Statut** et **Numéro EM** qui sont structurants et ne peuvent qu'être masqués.

---

## Cycle de vie d'un sujet

Le sujet circule entre quatre statuts. Les transitions sont automatiques sauf mention contraire.

| Statut | FR | DE | Condition d'entrée |
|---|---|---|---|
| Accepted | Accepté | Angenommen | Création d'un sujet par un Editor. |
| In production | En production | In Produktion | Saisie d'une date de livraison sur un sujet *Accepted*. |
| Scheduled | Planifié | Sendegeplant | Drag & drop du sujet dans le calendrier par l'Editor-in-chief. |
| Broadcast | Diffusé | Gesendet | Date de diffusion (issue du calendrier) passée. |

Pas d'étape de soumission ni de validation manuelle dans le MVP : un sujet est accepté dès sa création. Le contrôle qualité par la Kopfredaktion s'exerce à l'acte de planification.

La liaison à un numéro EM ne modifie pas le statut : elle peut se faire dès *In production* et persiste sur *Scheduled* et *Broadcast*.

---

## Parcours utilisateur

### Créer un sujet

1. L'utilisateur clique sur "Nouveau sujet" depuis la liste.
2. Le formulaire s'ouvre vide, pré-rempli sur les champs **Rédaction** et **Rédacteur** d'après le profil de l'utilisateur.
3. À la sauvegarde, le sujet est créé en statut *Accepted*, automatiquement associé au magazine ARTE Regards.
4. L'utilisateur est redirigé vers la liste des sujets, où le nouveau sujet apparaît.
5. Si une date de livraison a été saisie dès la création, le sujet bascule immédiatement en *In production*.

### Modifier un sujet

1. L'utilisateur clique sur l'icône d'édition d'un sujet visible dans la liste.
2. Le formulaire s'ouvre pré-rempli ; tous les champs sont modifiables sous réserve des règles de permission ci-dessous.
3. La modification est persistée à la sauvegarde explicite. L'utilisateur est redirigé vers la liste.

### Supprimer un sujet

1. L'utilisateur clique sur "Supprimer" depuis le sujet ou la liste.
2. Une confirmation est demandée ("Êtes-vous sûr de vouloir supprimer ce sujet ?" — *Confirmer* / *Annuler*).
3. À confirmation, le sujet est supprimé définitivement.

Les règles de suppression diffèrent selon le rôle (voir Permissions et Cas particuliers).

### Lier un sujet à un programme (numéro EM)

1. Depuis le formulaire d'un sujet en statut *In production*, un Editor-in-chief clique sur "Link to program".
2. La liste des numéros EM disponibles s'affiche, filtrée sur la rédaction d'origine du sujet.
3. L'Editor-in-chief sélectionne un numéro EM et valide.
4. La liaison est persistée. Le statut reste *In production*. Le titre du sujet écrase le titre du programme dans APIOS.

---

## Vue liste des sujets

Affichée par défaut au login.

**Colonnes** : Numéro EM · Titre · Rédaction d'origine · Lieux de tournage · Date de livraison · Date de diffusion · Statut.

**Tri** : par rédaction d'origine, date de livraison, date de diffusion ou statut.

**Filtres** : un ou plusieurs statuts ; une ou plusieurs rédactions d'origine.

**Recherche textuelle** : sur numéro EM et titre.

**Visibilité** :
- un Editor ne voit que les sujets de sa rédaction d'origine,
- les Editor-in-chief, Admin et utilisateurs APIOS en lecture voient tous les sujets quel que soit le statut.

---

## Permissions

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Voir la liste et les fiches | Oui | Oui (sa rédaction d'origine uniquement) | Oui | Oui |
| Créer un sujet | Non | Oui | Oui | Oui |
| Modifier un sujet | Non | Oui (sa rédaction d'origine uniquement) | Oui (tous) | Oui (tous) |
| Supprimer un sujet | Non | Oui (sa rédaction, et tant que non lié à un programme) | Oui (tous, hors cas particuliers ci-dessous) | Oui |
| Modifier le champ Rédaction | Non | Non | Oui | Oui |
| Lier un sujet à un numéro EM | Non | Non | Oui | Oui |

Le détail consolidé des rôles vit dans la page **Gestion des rôles et des utilisateurs**.

---

## Cas particuliers

**Suppression d'un sujet déjà lié à un programme.** Bloquée pour un Editor. Pour un Editor-in-chief ou Admin : autorisée tant que le programme n'est pas *Broadcast* et qu'aucun matériel audio/vidéo n'a été livré. Une confirmation renforcée est demandée et la liaison EM est libérée (titre du programme réinitialisé).

**Modification d'un sujet en statut *Scheduled* ou *Broadcast*.** Les champs métier restent éditables, mais le passage à un statut antérieur n'est pas possible (sauf via le retrait du calendrier qui ramène à *In production*). Les conditions de verrouillage par statut feront l'objet d'une page dédiée (Paramétrage du modèle métier).

**Doublon de titre.** Aucun contrôle d'unicité dans le MVP. Plusieurs sujets peuvent porter le même titre.

**Sujet sans rédacteur ou rédaction.** La création est bloquée si l'un de ces deux champs structurants est vide.

---

## Hors périmètre MVP

- Distinction visuelle titre de travail / titre définitif (déplacée dans les futures versions).
- Suppression de la liaison sujet ↔ programme (Unlink) — déplacée dans les futures versions.
- Référencement structuré des producteurs (table dédiée).
- Pré-formatage / normalisation des lieux de tournage.
- Traduction automatique du contenu d'un sujet.
- Contrôle d'unicité des titres.
- Gestion des quotas / contingents par rédaction.

---

## Stories Jira associées

- [SMASH-1](https://artetv.atlassian.net/browse/SMASH-1) — Créer un sujet
- [SMASH-2](https://artetv.atlassian.net/browse/SMASH-2) — Modifier un sujet
- [SMASH-3](https://artetv.atlassian.net/browse/SMASH-3) — Supprimer un sujet
- [SMASH-4](https://artetv.atlassian.net/browse/SMASH-4) — Voir la liste des sujets
- [SMASH-5](https://artetv.atlassian.net/browse/SMASH-5) — Lier un sujet à un programme
- [SMASH-17](https://artetv.atlassian.net/browse/SMASH-17) — Configurer le formulaire ARTE Regards
- [SMASH-29](https://artetv.atlassian.net/browse/SMASH-29) — Gérer les statuts de sujets
- [SMASH-30](https://artetv.atlassian.net/browse/SMASH-30) — Renseigner l'origine d'un utilisateur
- [SMASH-31](https://artetv.atlassian.net/browse/SMASH-31) — Renseigner le rédacteur
- [SMASH-32](https://artetv.atlassian.net/browse/SMASH-32) — Filtrer la liste des sujets
- [SMASH-33](https://artetv.atlassian.net/browse/SMASH-33) — Consulter un sujet depuis la liste
