# Paramétrage d'ARTE Regards

> **Note de lecture**
> Cette page est une **spécification fonctionnelle**. Elle décrit ce qui doit être vrai du produit fini : règles métier, modèle de données, parcours, permissions, cas particuliers. Le découpage en tickets de livraison vit dans le [backlog Jira SMASH](https://artetv.atlassian.net/jira/software/c/projects/SMASH/boards/1741/backlog). La liste des stories Jira associées figure en fin de page.

---

## Objectif

Permettre à un Admin d'adapter le formulaire de sujet ARTE Regards aux besoins éditoriaux sans intervention technique. Cette page décrit le paramétrage **fonctionnel** du magazine ARTE Regards. Le moteur sous-jacent (attributs typés, statuts, modèle extensible) est documenté dans les pages **Moteur de modèle de données paramétrable** et **Paramétrage du modèle métier**.

---

## Périmètre du paramétrage MVP

Dans le MVP, le paramétrage couvre :

- l'**ajout** de champs personnalisés au formulaire de sujet,
- la **modification** des libellés et de la configuration d'un champ personnalisé,
- le **réordonnancement** des champs dans le formulaire,
- le **masquage** d'un champ (sans suppression des données existantes),
- la **suppression** d'un champ personnalisé (avec perte des données associées).

Toute modification est appliquée **à la prochaine ouverture** du formulaire par les utilisateurs.

---

## Types de champs disponibles

Quatre types simples sont supportés dans le MVP.

| Type | Description | Configuration supplémentaire |
|---|---|---|
| Text input | Saisie texte une seule ligne | Aucune |
| Text area | Saisie texte multi-lignes | Aucune |
| Date | Sélection de date (calendrier + saisie manuelle) | Aucune |
| Dropdown | Liste déroulante à choix unique | Liste de valeurs (avec libellé FR et DE par valeur) |

Les types plus avancés (booléen, nombre, multi-select, référence utilisateur, fichier/média) sont décrits dans la page **Moteur de modèle de données paramétrable** mais sortent du MVP du paramétrage de formulaire.

---

## Configuration d'un champ

Tout champ — qu'il soit structurant ou personnalisé — porte les attributs suivants.

| Attribut | Obligatoire | Modifiable |
|---|---|---|
| Identifiant technique | Oui | Non (généré à la création) |
| Libellé FR | Oui | Oui |
| Libellé DE | Oui | Oui |
| Type | Oui | Non (immuable après création — voir cas particuliers) |
| Position dans le formulaire | Oui (auto par défaut) | Oui |
| Obligatoire à la saisie | Non (par défaut non) | Oui |
| Visible dans le formulaire | Oui (par défaut oui) | Oui (= masquage) |
| Aide / placeholder FR et DE | Non | Oui |
| Liste de valeurs (Dropdown uniquement) | Oui pour Dropdown | Oui (ajout / désactivation de valeurs) |

---

## Champs structurants protégés

Certains champs sont structurants : ils portent des règles métier critiques (cycle de vie, liaison APIOS, restrictions de visibilité). Ils restent visibles dans l'interface de paramétrage mais leurs propriétés sont restreintes.

| Champ structurant | Modifiable | Supprimable | Masquable |
|---|---|---|---|
| Titre | Libellés, position, obligatoire | Non | Non |
| Numéro EM | Libellés, position | Non | Non |
| Date de livraison | Libellés, position | Non | Oui |
| Rédaction (origine) | Libellés, position | Non | Non |
| Rédacteur | Libellés, position | Non | Non |
| Statut | Libellés, position | Non | Non |

Le détail des règles portées par ces champs est documenté dans la page **Gestion des sujets ARTE Regards**.

---

## Parcours d'administration

### Accéder à la configuration du formulaire

Settings → ARTE Regards → Formulaire de sujet. La page affiche la liste ordonnée des champs du formulaire, structurants et personnalisés confondus, avec leur type et leurs propriétés.

### Ajouter un champ personnalisé

1. L'Admin clique sur **Ajouter un champ**.
2. Il renseigne les attributs obligatoires : libellé FR, libellé DE, type. Si le type est Dropdown, il définit la liste de valeurs avec libellés FR et DE.
3. Il choisit la position du champ dans le formulaire (par défaut, en fin de liste).
4. Il valide la création. Le champ apparaît immédiatement dans la liste de configuration et sera proposé aux utilisateurs à la prochaine ouverture d'un formulaire de sujet.

### Modifier un champ

L'Admin peut modifier :

- les libellés (FR, DE) et l'aide associée,
- le caractère obligatoire,
- la visibilité (masquage),
- la position dans le formulaire,
- pour un Dropdown : ajouter ou désactiver des valeurs.

Le **type** d'un champ ne peut pas être modifié après création.

### Réordonner les champs

Le réordonnancement se fait par drag & drop dans la liste de configuration. L'ordre est appliqué tel quel au formulaire utilisateur.

### Masquer un champ

Le masquage retire le champ du formulaire utilisateur sans supprimer les données existantes. La valeur reste consultable via l'API (audit, export) mais n'est plus saisissable. Le masquage est réversible — l'Admin peut le réactiver à tout moment.

### Supprimer un champ personnalisé

1. L'Admin clique sur **Supprimer** pour un champ personnalisé.
2. Une confirmation renforcée est demandée : "La suppression effacera définitivement les valeurs déjà saisies pour ce champ sur l'ensemble des sujets. Confirmer ?"
3. À validation, le champ est retiré du formulaire et les valeurs associées sont effacées.

Les champs structurants ne peuvent pas être supprimés.

---

## Effets sur les données existantes

| Action | Effet sur les sujets existants |
|---|---|
| Ajout d'un champ | Le champ apparaît dans le formulaire avec une valeur vide. Pas d'obligation rétroactive même si le champ est marqué obligatoire à la création (la contrainte ne s'applique qu'aux nouvelles saisies ou aux éditions du sujet). |
| Modification d'un libellé | Visible immédiatement à la prochaine ouverture. Les données ne sont pas affectées. |
| Modification de la liste de valeurs Dropdown | Les valeurs supprimées de la liste mais déjà attribuées à des sujets restent affichées en lecture seule, marquées "valeur obsolète". |
| Masquage d'un champ | Le champ disparaît du formulaire. Les données sont conservées. |
| Réordonnancement | Aucun effet sur les données, seulement sur la présentation. |
| Suppression d'un champ personnalisé | Effacement définitif des données associées. Irréversible. |

---

## Permissions

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Voir la configuration du formulaire | Non | Non | Non | Oui |
| Ajouter / modifier / supprimer un champ | Non | Non | Non | Oui |
| Modifier la visibilité ou l'ordre des champs | Non | Non | Non | Oui |

Le détail des rôles vit dans la page **Gestion des rôles et des utilisateurs**.

---

## Cas particuliers

**Changement de type d'un champ.** Non autorisé. Pour migrer un champ d'un type à un autre, l'Admin doit créer un nouveau champ et supprimer l'ancien — avec perte des données.

**Marquer un champ obligatoire après création.** Possible. La contrainte s'applique aux nouvelles saisies et aux modifications ; les sujets existants ne sont pas migrés automatiquement.

**Désactivation d'une valeur Dropdown utilisée.** La valeur reste affichée sur les sujets qui la portaient (libellé suivi de "valeur obsolète"). Elle n'est plus proposée à la saisie.

**Concurrence d'édition de la configuration.** Si deux Admins modifient simultanément la configuration, la dernière sauvegarde gagne. Un avertissement est affiché si l'Admin tente de valider sur une version dépassée.

**Cohérence avec la page Gestion des sujets ARTE Regards.** Les modifications de configuration peuvent désynchroniser le contenu de la page **Gestion des sujets ARTE Regards** qui décrit le formulaire à un instant donné. L'Admin est responsable de maintenir cette page de spec à jour si la structure du formulaire évolue significativement.

---

## Hors périmètre MVP

- **Types avancés** : booléen, nombre, multi-select, référence utilisateur, fichier/média.
- **Champs calculés** ou dépendants d'autres champs.
- **Versions de configuration** (preview, brouillon, publication par étapes) — couvertes par le **Moteur de modèle de données paramétrable** dans les futures versions.
- **Validation conditionnelle** (un champ obligatoire seulement si tel autre champ a telle valeur).
- **Configuration par rôle** (un Editor voit certains champs, un Editor-in-chief en voit d'autres).
- **Import / export** de la configuration du formulaire au format JSON.
- **Historique** des modifications de configuration.

---

## Stories Jira associées

- [SMASH-17](https://artetv.atlassian.net/browse/SMASH-17) — Configurer le formulaire ARTE Regards
