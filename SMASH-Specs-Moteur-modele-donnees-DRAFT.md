# Moteur de modèle de données paramétrable

> **Note de lecture**
> Cette page est une **spécification fonctionnelle**. Elle décrit ce qui doit être vrai du produit fini : règles métier, modèle de données, parcours, permissions, cas particuliers. Le découpage en tickets de livraison vit dans le [backlog Jira SMASH](https://artetv.atlassian.net/jira/software/c/projects/SMASH/boards/1741/backlog). La liste des stories Jira associées figure en fin de page.

> **Périmètre MVP**
> Cette page décrit la **couche technique** qui sous-tend le paramétrage de SMASH. Le MVP du moteur se limite à deux primitives : **attributs typés** sur les entités, et **statuts d'entité** avec un cycle de vie figé. Toutes les briques plus ambitieuses (versions de modèle, transitions paramétrables, actions, conditions, preview, import/export) sont **hors MVP**.

---

## Objectif

Poser les fondations techniques d'un modèle de données extensible, capable d'accueillir progressivement les autres magazines ARTE (Reportage, Dessous des cartes, Info, Dessous des images) sans réécriture du cœur applicatif. Le MVP réalise ces fondations pour ARTE Regards uniquement.

Cette page complète :

- **Paramétrage d'ARTE Regards** — usage admin pour le formulaire de sujet,
- **Paramétrage du modèle métier** — usage admin pour les statuts, origines et magazines.

---

## Concepts clés du moteur

| Concept | Définition |
|---|---|
| **Entité** | Objet métier manipulé par le système (Sujet, Utilisateur, Magazine, Origine, Événement). Chaque entité possède une structure d'attributs et, le cas échéant, un cycle de vie. |
| **Attribut** | Champ porté par une entité. Toujours associé à un **type** qui détermine son format, sa validation et son composant d'interface. |
| **Statut** | État métier d'une instance d'entité, élément du cycle de vie. Une entité statutée porte toujours exactement un statut courant. |

---

## Entités gérées dans le MVP

| Entité | Statutée | Source de la structure |
|---|---|---|
| Sujet | Oui (4 statuts) | Système + champs personnalisés ajoutés par Admin |
| Magazine | Non | Système (ARTE Regards en dur dans le MVP) |
| Origine (rédaction) | Non | Système + libellés et table éditables par Admin |
| Utilisateur | Non | Système (synchronisé depuis APIOS) |
| Événement | Non | Système (titre uniquement) |

---

## Attributs typés

### Catalogue de types supportés dans le MVP

| Type technique | Usage typique | Composant UI |
|---|---|---|
| `text` | Titre, intitulé court | Champ une ligne |
| `textarea` | Description, contenu éditorial | Zone multi-lignes |
| `date` | Date de livraison, date de diffusion | Sélecteur de date + saisie manuelle |
| `enum` | Statut, rédaction, valeur paramétrable | Dropdown à choix unique |

Aucun autre type n'est implémenté dans le moteur MVP. Les types avancés (booléen, nombre, multi-select, référence utilisateur, fichier/média, datetime, champ calculé) sont identifiés mais reportés (cf. Hors MVP).

### Structure d'un attribut

| Propriété | Description |
|---|---|
| Code technique | Identifiant stable de l'attribut au sein de l'entité |
| Type | Choisi dans le catalogue ci-dessus |
| Libellé FR, libellé DE | Affichage utilisateur |
| Obligatoire | Booléen, par défaut faux |
| Visible | Booléen, par défaut vrai (= masquage si faux) |
| Position | Ordre d'affichage dans le formulaire |
| Configuration de type | Spécifique au type (pour `enum` : liste de valeurs avec libellés FR/DE) |

Les attributs **structurants** (Titre, Numéro EM, Date de livraison, Rédaction, Rédacteur, Statut sur l'entité Sujet) sont définis par le système et marqués comme non supprimables. Le détail figure dans **Paramétrage d'ARTE Regards**.

---

## Statuts d'entité

Le moteur supporte un système de statuts simple, utilisé dans le MVP par l'entité **Sujet** uniquement.

### Structure d'un statut

| Propriété | Description |
|---|---|
| Code technique | Identifiant stable du statut (`accepted`, `in_production`, etc.) |
| Libellé FR, libellé DE | Affichage utilisateur |
| Description FR, description DE | Texte d'aide affiché au survol |
| Couleur | Pastille d'identification visuelle |
| Ordre | Position dans les listes et écrans |
| Statut initial | Booléen — appliqué par défaut à la création d'une instance |
| Statut final | Booléen — indique un état terminal (par exemple *Broadcast*) |
| Statut système | Booléen — interdit la suppression ; impose la persistance |

### Règles du moteur

- Une entité statutée possède toujours exactement un statut courant.
- Une entité ne peut avoir qu'**un seul statut initial** actif à un instant donné.
- Les statuts définis dans le MVP sont **tous des statuts système** (non supprimables, créés par initialisation du modèle).
- La modification du statut d'une instance est **déclenchée par le code métier** (création, saisie d'une date, drag & drop, etc.) et non par une transition paramétrable.

Le mapping concret des 4 statuts MVP pour le Sujet (`accepted`, `in_production`, `scheduled`, `broadcast`) et leurs déclencheurs est documenté dans **Paramétrage du modèle métier**.

---

## Permissions

Le moteur n'expose pas d'interface admin propre dans le MVP : il est consommé par les pages **Paramétrage d'ARTE Regards** et **Paramétrage du modèle métier**. Les droits d'accès suivent donc ceux de ces pages.

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Configurer des attributs sur l'entité Sujet (via Settings ARTE Regards) | Non | Non | Non | Oui |
| Configurer les libellés et couleurs des statuts (via Settings modèle métier) | Non | Non | Non | Oui |

---

## Cas particuliers

**Initialisation du modèle.** À l'installation, le moteur charge la définition du magazine ARTE Regards : entités Sujet et Événement, attributs structurants, statuts système. Cette initialisation n'est pas exposée en UI.

**Cohérence attribut / statut.** Le verrouillage des attributs en fonction du statut (champ non éditable au statut *Scheduled*, par exemple) est documenté dans le moteur mais **non implémenté dans le MVP** — voir Hors MVP.

**Suppression d'un attribut structurant.** Bloquée par le moteur, indépendamment de l'interface admin.

**Évolution du modèle.** Toute évolution structurelle (ajout d'un attribut structurant, modification du cycle de vie) passe par une livraison applicative dans le MVP. Les versions de modèle paramétrables sont hors MVP.

---

## Hors périmètre MVP

Le moteur est conçu pour s'étendre, mais le MVP n'expose pas les briques suivantes :

- **Types d'attributs avancés** : booléen, nombre, multi-select, référence utilisateur, fichier / média, datetime, champ calculé.
- **Versions de modèle** : possibilité de créer plusieurs versions d'un modèle (`draft`, `published`), de basculer entre elles, de revenir en arrière.
- **Création d'entités custom** par un Admin : seules les entités pivot du système existent dans le MVP.
- **Transitions de statuts paramétrables** : workflow builder, conditions, restrictions par rôle.
- **Verrouillage de champs en fonction du statut** : règles de lecture seule conditionnelles.
- **Actions paramétrables** : modifier un attribut, changer un statut, assigner un utilisateur, créer une entité liée, déclencher un webhook.
- **Conditions d'exécution** : condition trees combinant valeurs d'attributs, statut, rôle.
- **Prévisualisation** du rendu d'un modèle avant publication.
- **Mode test / sandbox** isolé de la production.
- **Import / export** du modèle au format JSON.
- **Audit / journalisation** des modifications structurelles.

L'ensemble de ces briques fait partie de la roadmap *NEXT* du moteur. Elles seront ouvertes progressivement à mesure que SMASH s'étendra aux autres magazines ARTE.

---

## Stories Jira associées

- [SMASH-27](https://artetv.atlassian.net/browse/SMASH-27) — Créer des attributs typés
- [SMASH-28](https://artetv.atlassian.net/browse/SMASH-28) — Gérer les statuts d'une entité
