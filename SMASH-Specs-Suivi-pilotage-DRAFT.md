# Suivi & pilotage des contenus ARTE Regards

> **Note de lecture**
> Cette page est une **spécification fonctionnelle**. Elle décrit ce qui doit être vrai du produit fini : règles métier, modèle de données, parcours, permissions, cas particuliers. Le découpage en tickets de livraison vit dans le [backlog Jira SMASH](https://artetv.atlassian.net/jira/software/c/projects/SMASH/boards/1741/backlog). La liste des stories Jira associées figure en fin de page.

> **Périmètre MVP**
> Dans le MVP, le suivi & pilotage se limite au **partage de vues connectées** (liens profonds vers un sujet ou vers le calendrier filtré). Les fonctions de pilotage actif — indicateurs, tableaux de bord, alertes, suivi des contingents — sont déplacées en futures versions.

---

## Objectif

Permettre à toute personne du groupe ARTE de communiquer en interne une vue à jour de l'état éditorial : un sujet précis ou le calendrier de programmation filtré selon le besoin du destinataire. Le partage se fait via un lien profond qui restitue exactement la vue de l'émetteur lorsqu'il l'a copié.

---

## Principe du partage en version connectée

Tous les partages reposent sur le même principe :

- le **lien partagé est connecté** : il pointe vers SMASH (et non vers une exportation statique). Le destinataire doit s'authentifier via SSO pour y accéder.
- le lien restitue l'**état exact** de la vue au moment du copier (sélection de sujet, filtres actifs, période affichée).
- les **données restituées sont temps réel** : le destinataire voit la version courante du sujet ou du calendrier, qui peut différer de celle vue par l'émetteur.
- le destinataire ne voit que ce que son rôle lui permet de voir. Le partage n'élève jamais les droits.

---

## Partage d'un sujet

### Parcours

1. Depuis la fiche d'un sujet (ouverte en lecture ou édition), l'utilisateur clique sur le bouton **Partager**.
2. Un lien profond pointant vers ce sujet est généré et copié dans le presse-papier.
3. Une confirmation visuelle ("Lien copié") s'affiche brièvement.
4. L'utilisateur colle le lien dans le canal de communication de son choix (mail, Slack, etc.).

### Composition du lien

- Identifiant du sujet,
- état d'ouverture (lecture seule par défaut côté destinataire si son rôle ne permet pas l'édition).

---

## Partage du calendrier

### Parcours

1. Depuis la vue calendrier, l'utilisateur applique éventuellement des filtres (recherche textuelle, restriction de date).
2. Il clique sur le bouton **Partager**.
3. Un lien profond pointant vers le calendrier dans la configuration filtrée est généré et copié dans le presse-papier.
4. Une confirmation visuelle s'affiche brièvement.

### Composition du lien

- Vue cible : calendrier,
- état des filtres : recherche textuelle, fenêtre de dates,
- semaine de positionnement (par défaut la semaine en cours, sauf si l'utilisateur avait scrollé).

---

## Permissions

| Action | Lecture (APIOS) | Editor | Editor-in-chief | Admin |
|---|---|---|---|---|
| Partager un sujet | Oui | Oui | Oui | Oui |
| Partager le calendrier | Oui | Oui | Oui | Oui |

Le partage est ouvert à tout utilisateur ayant accès à SMASH, puisqu'il ne crée pas de droits supplémentaires : le destinataire reste soumis à son propre rôle.

---

## Cas particuliers

**Destinataire non authentifié à APIOS.** Le lien le redirige vers le SSO, puis vers la vue partagée à la connexion réussie.

**Destinataire sans accès à APIOS.** Le lien échoue avec un message explicite invitant à demander un accès.

**Sujet supprimé entre temps.** Le lien affiche un message "Sujet introuvable" sans révéler que le sujet a existé.

**Filtres devenus invalides.** Si un filtre encodé dans le lien fait référence à une valeur qui n'existe plus (ex : un statut renommé, une rédaction supprimée), le filtre est silencieusement ignoré et la vue s'ouvre sans ce filtre.

**Permissions plus restrictives chez le destinataire.** Si le destinataire n'a pas accès au sujet ou aux éléments filtrés, il voit une vue partielle ou un message d'absence de résultats, selon les règles habituelles de sa visibilité.

---

## Hors périmètre MVP

- **Tableaux de bord et indicateurs de pilotage** (taux de programmation, charge par rédaction, retards de livraison, etc.).
- **Suivi de l'allocation des contingents** par rédaction.
- **Indicateurs de changement post-verrouillage** (dépend du verrouillage hebdomadaire, lui-même hors MVP).
- **Alertes et notifications** sur conflits de planification, retards, changements de dernière minute.
- **Export statique** du calendrier ou d'un sujet (PDF, Excel).
- **Lien partageable hors authentification** (lien public, lien à expiration).
- **Statistiques d'usage** de l'outil.

---

## Stories Jira associées

- [SMASH-15](https://artetv.atlassian.net/browse/SMASH-15) — Partager un sujet en version connectée
- [SMASH-16](https://artetv.atlassian.net/browse/SMASH-16) — Partager le calendrier en version connectée
