# Gestion des rôles et des utilisateurs

> **Note de lecture**
> Cette page est une **spécification fonctionnelle**. Elle décrit ce qui doit être vrai du produit fini : règles métier, modèle de données, parcours, permissions, cas particuliers. Le découpage en tickets de livraison vit dans le [backlog Jira SMASH](https://artetv.atlassian.net/jira/software/c/projects/SMASH/boards/1741/backlog). La liste des stories Jira associées figure en fin de page.

---

## Objectif

Garantir que chaque utilisateur de SMASH dispose des droits adaptés à son rôle éditorial, en s'appuyant sur le SSO APIOS pour le provisionnement et sur un mécanisme d'attribution simple côté SMASH pour les rôles métier. Cette page est la **référence unique** des rôles : les autres pages s'y rapportent pour le détail des permissions.

---

## Modèle de rôles

SMASH distingue quatre niveaux d'accès, dont un implicite et trois explicites.

| Niveau | Attribution | Description |
|---|---|---|
| Lecture par défaut | Implicite — tout utilisateur APIOS connecté | Consultation des sujets et du calendrier, recherche, filtres et partage de liens. Aucune action d'écriture. |
| Editor | Explicite — attribué par un Admin | Crée et modifie les sujets de sa rédaction d'origine. |
| Editor-in-chief | Explicite — attribué par un Admin | Édite tous les sujets, planifie dans le calendrier, lie un sujet à un numéro EM. |
| Admin | Explicite — attribué par un Admin | Tous les droits Editor-in-chief, plus la configuration de l'outil et la gestion des utilisateurs. |

Un utilisateur ne porte qu'**un seul rôle éditorial** à la fois. Le niveau Lecture par défaut est un fallback : il s'applique automatiquement à toute personne sans rôle éditorial assigné.

---

## Matrice consolidée des permissions

Cette matrice est la **source de vérité** des droits dans SMASH. Les autres pages reprennent par extrait les lignes qui les concernent.

### Sujets

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Voir la liste et les fiches | Oui (tous) | Oui (sa rédaction d'origine) | Oui (tous) | Oui (tous) |
| Créer un sujet | Non | Oui | Oui | Oui |
| Modifier un sujet | Non | Oui (sa rédaction) | Oui (tous) | Oui (tous) |
| Supprimer un sujet | Non | Oui (sa rédaction, non lié à un programme) | Oui (cf. cas particuliers) | Oui |
| Modifier le champ Rédaction d'un sujet | Non | Non | Oui | Oui |
| Lier un sujet à un numéro EM | Non | Non | Oui | Oui |

### Calendrier

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Consulter la grille calendrier | Oui (tous sujets) | Oui (tous sujets) | Oui | Oui |
| Consulter le panneau latéral | Non | Non | Oui | Oui |
| Drag & drop d'un sujet | Non | Non | Oui | Oui |
| Drag & drop d'une rediffusion | Non | Non | Oui | Oui |
| Créer / planifier un événement | Non | Non | Oui | Oui |
| Déplacer ou retirer un élément planifié | Non | Non | Oui | Oui |

### Partage

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Partager un sujet | Oui | Oui | Oui | Oui |
| Partager le calendrier | Oui | Oui | Oui | Oui |

### Configuration & administration

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Accéder à l'onglet Settings | Non | Non | Non | Oui |
| Configurer les champs du formulaire | Non | Non | Non | Oui |
| Configurer les attributs et statuts du modèle | Non | Non | Non | Oui |
| Lister les utilisateurs | Non | Non | Non | Oui |
| Attribuer ou modifier un rôle | Non | Non | Non | Oui |
| Renseigner la rédaction d'origine d'un utilisateur | Non | Non | Non | Oui |
| Simuler un utilisateur | Non | Non | Non | Oui |

---

## Modèle de données d'un compte SMASH

Chaque utilisateur dispose d'un compte SMASH avec les attributs suivants.

| Champ | Source | Modifiable par |
|---|---|---|
| Identifiant | APIOS (SSO) | — (immuable) |
| Nom, prénom, email | APIOS (SSO) | — (synchronisé depuis APIOS) |
| Rédaction d'origine | APIOS (si renseignée) ou Admin SMASH | Admin |
| Rôle éditorial | Admin SMASH | Admin |
| Langue préférée | Profil APIOS, modifiable par l'utilisateur lui-même | Utilisateur |
| Statut du compte | Système | Admin (désactivation, hors MVP) |

---

## Parcours d'administration

### Lister les utilisateurs

Depuis l'onglet Settings, l'Admin accède à la liste de tous les comptes SMASH connus. Pour chaque utilisateur sont affichés : nom, email, rédaction d'origine, rôle éditorial, date de dernière connexion. La liste est filtrable par rôle et par rédaction.

### Attribuer ou modifier un rôle

1. L'Admin ouvre la fiche d'un utilisateur depuis la liste.
2. Il choisit un rôle parmi Editor, Editor-in-chief, Admin (ou le retire pour revenir à Lecture par défaut).
3. La modification est persistée et appliquée immédiatement à la session de l'utilisateur cible (à sa prochaine action serveur).

### Renseigner la rédaction d'origine

1. Depuis la fiche utilisateur, l'Admin choisit la rédaction d'origine dans une liste (table des origines).
2. La modification est persistée.
3. Si le rôle de l'utilisateur est Editor, la rédaction d'origine est obligatoire — un Admin ne peut pas valider un rôle Editor sur un compte sans rédaction d'origine.

### Simuler un utilisateur

1. L'Admin clique sur "Simuler" depuis la fiche d'un utilisateur cible.
2. L'interface bascule dans le contexte de cet utilisateur : son rôle, sa rédaction d'origine, sa langue d'interface.
3. Un bandeau persistant en haut de page indique le mode simulation ("Simulation en cours : *prénom nom*") avec un bouton "Quitter la simulation".
4. Toute action effectuée pendant la simulation est exécutée **au nom de l'utilisateur simulé** (audit traçable côté admin).
5. À la sortie de simulation, l'Admin retrouve son propre contexte.

---

## Cas particuliers

**Utilisateur sans rédaction d'origine.** Reste en Lecture par défaut, même si un rôle Editor lui a été pré-attribué. La validation du rôle Editor est bloquée tant que la rédaction d'origine est vide.

**Changement de rédaction d'origine.** Un Editor qui change de rédaction d'origine voit son périmètre de visibilité/édition basculer immédiatement vers la nouvelle rédaction. Les sujets qu'il a créés dans son ancienne rédaction restent en place et lui restent inaccessibles en édition (mais visibles via la lecture par défaut sur le calendrier).

**Désactivation d'un utilisateur côté APIOS.** Le SSO refuse la reconnexion ; le compte SMASH conserve son historique mais n'est plus utilisable.

**Conflit de rôle.** Un compte ne peut porter qu'un seul rôle éditorial. La sélection d'un nouveau rôle remplace le précédent.

**Admin qui retire son propre rôle.** Bloqué tant qu'il est le seul Admin de l'outil. Au moins un Admin doit toujours rester actif.

---

## Hors périmètre MVP

- **Rôle Viewer dédié** — remplacé par la Lecture par défaut ouverte à tout utilisateur APIOS.
- **Création manuelle de compte** hors SSO — non requise puisque le provisionnement est automatique.
- **Désactivation manuelle d'un compte** depuis SMASH (la désactivation se fait côté APIOS).
- **Multi-rôles** sur un même utilisateur (un compte = un rôle).
- **Rôles spécifiques à un magazine** (le MVP ne couvre qu'ARTE Regards).
- **Délégation temporaire** de rôle.
- **Historique fin des actions d'administration** au-delà de l'audit minimal.

---

## Stories Jira associées

- [SMASH-18](https://artetv.atlassian.net/browse/SMASH-18) — Créer un rôle Editor pour ARTE Regards
- [SMASH-19](https://artetv.atlassian.net/browse/SMASH-19) — Créer un rôle Editor-in-chief pour ARTE Regards
- [SMASH-20](https://artetv.atlassian.net/browse/SMASH-20) — Créer un rôle Admin
- [SMASH-30](https://artetv.atlassian.net/browse/SMASH-30) — Renseigner l'origine d'un utilisateur
- [SMASH-31](https://artetv.atlassian.net/browse/SMASH-31) — Renseigner le rédacteur

Story à clôturer ou requalifier : [SMASH-21](https://artetv.atlassian.net/browse/SMASH-21) — Créer un rôle Viewer (rôle abandonné au profit de la Lecture par défaut).
