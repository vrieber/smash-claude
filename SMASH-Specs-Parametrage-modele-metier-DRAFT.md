# Paramétrage du modèle métier

> **Note de lecture**
> Cette page est une **spécification fonctionnelle**. Elle décrit ce qui doit être vrai du produit fini : règles métier, modèle de données, parcours, permissions, cas particuliers. Le découpage en tickets de livraison vit dans le [backlog Jira SMASH](https://artetv.atlassian.net/jira/software/c/projects/SMASH/boards/1741/backlog). La liste des stories Jira associées figure en fin de page.

---

## Objectif

Décrire les éléments **transverses** que l'Admin peut paramétrer pour cadrer le fonctionnement éditorial d'un magazine : magazines pris en charge, statuts de sujet, table des origines (rédactions). Cette page complète :

- **Paramétrage d'ARTE Regards** — qui couvre la configuration du formulaire de sujet,
- **Moteur de modèle de données paramétrable** — qui décrit la machinerie technique générique sous-jacente (attributs typés, transitions, actions).

---

## Magazines

### Principe MVP

Le MVP couvre **un seul magazine : ARTE Regards**, défini en dur dans la configuration du système. L'architecture sous-jacente est conçue pour accueillir d'autres magazines, mais l'interface de création / configuration d'un nouveau magazine n'est pas exposée dans le MVP.

### Modèle de données d'un magazine

| Attribut | Description | Modifiable dans le MVP |
|---|---|---|
| Code | Identifiant technique (`arte-regards` dans le MVP) | Non |
| Nom FR / Nom DE | Libellé d'affichage | Oui (par Admin) |
| Statuts disponibles | Liste ordonnée des statuts (cf. ci-dessous) | Libellés et couleurs uniquement |
| Formulaire de sujet | Champs et configuration | Voir page **Paramétrage d'ARTE Regards** |
| Groupes utilisateurs rattachés | Rédactions contributrices via la table des origines | Voir Table des origines |

Dans les futures versions, chaque magazine pourra être configuré séparément : son propre formulaire, son propre calendrier, ses propres rôles.

---

## Statuts de sujet

### Liste figée dans le MVP

Les quatre statuts du cycle de vie d'un sujet sont **prédéfinis par le système** pour ARTE Regards. Les libellés et les couleurs sont paramétrables par un Admin ; la logique de transition ne l'est pas.

| Code technique | Libellé FR par défaut | Libellé DE par défaut | Couleur par défaut |
|---|---|---|---|
| `accepted` | Accepté | Angenommen | Gris neutre |
| `in_production` | En production | In Produktion | Jaune |
| `scheduled` | Planifié | Sendegeplant | Bleu |
| `broadcast` | Diffusé | Gesendet | Vert |

### Paramétrage admin

L'Admin peut, depuis Settings → ARTE Regards → Statuts :

- modifier les **libellés FR et DE** d'un statut,
- modifier la **couleur d'affichage**,
- modifier la **description** (texte d'aide affiché au survol dans l'UI).

L'Admin **ne peut pas** dans le MVP :

- ajouter ou supprimer un statut,
- modifier le code technique,
- modifier les conditions d'entrée d'un statut (qui sont régies par la logique métier, voir ci-dessous).

### Logique de transition

Les transitions entre statuts sont **automatiques** et **non paramétrables** dans le MVP. Elles sont gouvernées par les actions métier définies dans la page **Gestion des sujets ARTE Regards** :

| Transition | Déclencheur |
|---|---|
| → Accepted | Création d'un sujet |
| Accepted → In production | Saisie d'une date de livraison |
| In production → Scheduled | Drag & drop du sujet dans le calendrier |
| Scheduled → In production | Retrait du sujet du calendrier |
| Scheduled → Broadcast | Date de diffusion passée |

Les retours en arrière au-delà de Scheduled → In production ne sont pas autorisés (un sujet *Broadcast* ne redescend pas).

---

## Table des origines (rédactions)

### Rôle

La table des origines centralise les rédactions contributrices d'ARTE Regards : NDR, SWR, etc. Elle est référencée à plusieurs endroits :

- attribut **Rédaction d'origine** d'un sujet,
- attribut **Rédaction d'origine** d'un utilisateur (cf. **Gestion des rôles et des utilisateurs**),
- filtres de la liste des sujets et du calendrier,
- restriction de visibilité/édition d'un Editor.

### Modèle de données

| Attribut | Obligatoire | Notes |
|---|---|---|
| Code technique | Oui | Identifiant stable (ex. `ndr`, `swr`) |
| Libellé FR | Oui |  |
| Libellé DE | Oui |  |
| Magazine(s) rattaché(s) | Oui | ARTE Regards dans le MVP ; multi-magazines en futures versions |
| Active / inactive | Oui (par défaut active) | Une origine désactivée n'est plus proposée à la saisie mais reste affichée sur les sujets existants |

### Parcours admin

Depuis Settings → ARTE Regards → Origines, l'Admin peut :

- ajouter une nouvelle rédaction d'origine,
- modifier les libellés FR / DE,
- désactiver une origine devenue obsolète (les sujets et utilisateurs qui la portaient restent valides en lecture, mais elle n'est plus proposée à la saisie).

La **suppression définitive** d'une origine n'est pas possible si elle est référencée par au moins un sujet ou un utilisateur ; la désactivation est le mécanisme prévu.

---

## Permissions

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Voir la configuration des statuts | Non | Non | Non | Oui |
| Modifier les libellés et couleurs des statuts | Non | Non | Non | Oui |
| Gérer la table des origines (ajout, modification, désactivation) | Non | Non | Non | Oui |

Le détail des rôles vit dans la page **Gestion des rôles et des utilisateurs**.

---

## Cas particuliers

**Modification du libellé d'un statut.** Visible immédiatement dans tous les écrans. Les codes techniques restent inchangés (impact nul sur l'API et les rétrocompatibilités).

**Désactivation d'une origine référencée par des sujets.** L'origine reste affichée en lecture sur les sujets existants. Elle n'apparaît plus dans le dropdown de saisie pour les nouveaux sujets et n'est plus proposée comme rédaction d'origine pour de nouveaux utilisateurs.

**Réactivation d'une origine désactivée.** Possible à tout moment. L'origine redevient disponible à la saisie.

**Modification de la couleur d'un statut.** Appliquée immédiatement dans toutes les vues (liste des sujets, calendrier, fiche sujet).

**Tentative de modifier un statut système.** Bloquée avec un message explicite. Seuls les libellés, descriptions et couleurs sont éditables.

---

## Hors périmètre MVP

- **Ajout / suppression de statuts** sur un magazine — la liste des 4 statuts est figée dans le MVP.
- **Personnalisation de la logique de transition** entre statuts — gouvernée par la logique métier, non éditable.
- **Verrouillage des champs d'un sujet en fonction de son statut** — sujet identifié dans la doc initiale, mais sans story Jira ni cas d'usage validé pour le MVP. À reprendre dans les futures versions, en lien avec le **Moteur de modèle de données paramétrable** (§ "Verrouiller des champs selon le statut").
- **Création / configuration de nouveaux magazines** depuis l'UI — l'architecture est prévue, l'exposition utilisateur viendra avec l'extension multi-magazines.
- **Rôles spécifiques par magazine** — les rôles sont aujourd'hui transverses.
- **Audit fin** des modifications de paramétrage métier.
- **Versionnement** du paramétrage métier (preview, brouillon, rollback) — couvert par le **Moteur de modèle de données paramétrable** dans les futures versions.

---

## Stories Jira associées

- [SMASH-22](https://artetv.atlassian.net/browse/SMASH-22) — Prévoir un modèle extensible à d'autres magazines
- [SMASH-29](https://artetv.atlassian.net/browse/SMASH-29) — Gérer les statuts de sujets (Waiting Specs — cette page lève le flou : statuts prédéfinis, libellés/couleurs paramétrables, transitions non éditables)
