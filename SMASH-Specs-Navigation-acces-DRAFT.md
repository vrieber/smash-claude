# Navigation & accès à l'outil

> **Note de lecture**
> Cette page est une **spécification fonctionnelle**. Elle décrit ce qui doit être vrai du produit fini : règles métier, modèle de données, parcours, permissions, cas particuliers. Le découpage en tickets de livraison vit dans le [backlog Jira SMASH](https://artetv.atlassian.net/jira/software/c/projects/SMASH/boards/1741/backlog). La liste des stories Jira associées figure en fin de page.

---

## Objectif

Permettre à toute personne du groupe ARTE habilitée à utiliser APIOS d'accéder à SMASH dans des conditions cohérentes avec son contexte de travail : authentification unique, langue d'interface adaptée, navigation fluide entre les modules de l'outil.

---

## Authentification

### Principe

SMASH est intégré à l'environnement APIOS et repose sur le SSO Keycloak d'ARTE. Aucun compte spécifique à SMASH n'est créé manuellement : tout utilisateur APIOS peut se connecter.

### Parcours de connexion

1. L'utilisateur accède à l'URL SMASH.
2. S'il n'est pas authentifié, il est redirigé vers le SSO Keycloak.
3. Une fois authentifié, il est redirigé vers SMASH.
4. Son rôle SMASH est résolu automatiquement à partir de son profil (Editor, Editor-in-chief, Admin), ou il bénéficie de la **lecture par défaut** s'il n'a pas de rôle éditorial attribué.

### Premier accès

Le premier accès à SMASH d'un utilisateur APIOS crée automatiquement son compte SMASH avec :

- les attributs hérités d'APIOS (nom, prénom, email),
- la **rédaction d'origine** déduite du profil APIOS quand elle est disponible (sinon vide, à renseigner par un Admin),
- aucun rôle éditorial par défaut — l'utilisateur a donc un accès en lecture seule jusqu'à attribution d'un rôle.

L'attribution des rôles éditoriaux relève de l'Admin (voir page **Gestion des rôles et des utilisateurs**).

### Déconnexion

1. L'utilisateur clique sur **Se déconnecter** depuis le menu utilisateur (en-tête de l'application).
2. Sa session SMASH est fermée et il est redirigé vers la page de connexion APIOS.
3. Aucune confirmation préalable n'est demandée.

---

## Langue d'interface

### Principe

SMASH est disponible en **français** et en **allemand**. La langue d'interface est une préférence utilisateur, persistée entre les sessions.

### Détermination de la langue

1. Si l'utilisateur a explicitement choisi une langue dans son profil APIOS, c'est celle-ci qui s'applique.
2. Sinon, la langue du navigateur sert de défaut, avec **français** comme fallback ultime si la langue du navigateur n'est ni FR ni DE.

### Périmètre de traduction

Tous les éléments d'interface sont traduits : labels, menus, messages d'erreur, notifications, libellés de statuts, formats de date et de nombre.

Le **contenu** saisi dans les champs (titres, descriptions, etc.) reste dans la langue d'origine de l'auteur. Sa traduction est hors périmètre MVP.

### Modification de la langue

L'utilisateur peut modifier sa langue préférée via le menu utilisateur. Le changement s'applique au prochain rafraîchissement de la page.

---

## Structure de navigation

SMASH s'intègre dans l'enveloppe applicative APIOS : la barre de navigation principale d'APIOS reste visible et permet de revenir aux autres modules.

À l'intérieur de SMASH, trois zones principales sont accessibles via un menu interne :

| Zone | Contenu | Page d'accueil par défaut |
|---|---|---|
| Sujets | Liste des sujets, fiche d'un sujet | Liste des sujets |
| Calendrier | Vue de planification | Semaine en cours |
| Settings (Admin uniquement) | Configuration des champs, rôles, modèle de données | Liste des magazines |

L'utilisateur arrive par défaut sur la **liste des sujets** au login. Les sections inaccessibles à son rôle ne sont pas affichées dans le menu.

---

## Permissions

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Se connecter via SSO | Oui | Oui | Oui | Oui |
| Naviguer entre Sujets et Calendrier | Oui | Oui | Oui | Oui |
| Accéder à l'onglet Settings | Non | Non | Non | Oui |
| Modifier sa propre langue d'interface | Oui | Oui | Oui | Oui |
| Se déconnecter | Oui | Oui | Oui | Oui |

---

## Cas particuliers

**Compte APIOS sans rédaction d'origine renseignée.** L'utilisateur accède à SMASH en lecture seule. S'il devait disposer d'un rôle Editor, un Admin doit lui renseigner la rédaction d'origine avant attribution du rôle (la création/édition de sujets nécessite ce rattachement).

**Échec d'authentification SSO.** L'utilisateur reste sur la page Keycloak avec le message d'erreur natif du fournisseur. Aucun comportement spécifique SMASH n'est requis.

**Session expirée pendant l'utilisation.** L'utilisateur est redirigé vers le SSO à la prochaine action serveur. Après reconnexion, il est ramené sur la page sur laquelle il se trouvait. Les modifications non sauvegardées sont perdues — un avertissement est affiché si l'utilisateur tente de quitter une fiche sujet avec des changements non persistés.

**Navigateur ou langue système non FR/DE.** L'interface s'affiche en **français** par défaut.

**Utilisateur déconnecté d'APIOS depuis un autre onglet.** Le SSO étant partagé, la session SMASH est invalidée à la prochaine requête. L'utilisateur est redirigé vers la connexion.

---

## Hors périmètre MVP

- **Switch de langue instantané** sans rechargement de la page.
- **Notifications push** dans l'interface ou par email.
- **Mode hors ligne** ou cache local pour usage en mobilité.
- **Application mobile native** dédiée.
- **Personnalisation de la page d'accueil** par utilisateur (favoris, raccourcis).
- **Provisionnement manuel** de comptes hors SSO.
- **Multi-facteur** spécifique à SMASH (la couche MFA est gérée au niveau Keycloak).

---

## Stories Jira associées

- [SMASH-24](https://artetv.atlassian.net/browse/SMASH-24) — Naviguer dans l'application en français et en allemand
- [SMASH-25](https://artetv.atlassian.net/browse/SMASH-25) — Authentification SSO
- [SMASH-26](https://artetv.atlassian.net/browse/SMASH-26) — Déconnexion
