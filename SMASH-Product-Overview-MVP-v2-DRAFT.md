# SMASH — Product Overview MVP (v2)

> **Note de lecture**
> Cette version réaligne le Product Overview sur la réalité du backlog Jira (33 stories au 26/05/2026) et intègre les arbitrages validés par le PM le 27/05/2026. Les changements majeurs par rapport à la v1 sont récapitulés en fin de document. Une action Jira reste à mener (mise à jour de SMASH-21, voir dernière section).

---

## ✨ Executive summary

SMASH est l'outil de planification éditoriale centralisé d'ARTE, intégré à APIOS. Il structure et sécurise le workflow de programmation des magazines.

SMASH signifie **S**chedule **MA**gazine **SH**ows.

Le MVP cible un seul magazine — **ARTE Regards** — et remplace APAX Regards ainsi que les outils dispersés (documents, mails, fichiers partagés) par une source unique de vérité.

L'ambition du MVP n'est pas de construire un système éditorial complet dès le premier jour, mais de :

- clarifier les responsabilités via des rôles explicites,
- structurer le cycle de vie d'un sujet,
- offrir une visibilité immédiate sur la planification,
- poser les fondations techniques d'une extension multi-magazines.

Ce périmètre resserré facilite l'implémentation au niveau groupe et la collaboration entre ARTE GEIE, ARTE France et ARTE Deutschland.

---

## 🛟 Problem statement

La planification éditoriale repose aujourd'hui sur :

- des outils dispersés (documents, mails, fichiers partagés),
- une traçabilité limitée des modifications,
- une visibilité partielle sur l'état de la programmation,
- un outil de référence (APAX Regards) accessible aux seuls collaborateurs internes d'ARTE Deutschland et disponible en allemand uniquement.

Conséquences :

- transparence éditoriale réduite,
- friction accrue dans la coordination,
- risque d'incohérences de programmation,
- absence de gouvernance structurée.

SMASH adresse ces écarts structurels.

---

## 🎯 Product vision

SMASH a vocation à devenir la **tour de contrôle éditoriale centrale des magazines ARTE**, pleinement intégrée à APIOS.

Pour le MVP, l'ambition est volontairement focalisée :

- un magazine : **ARTE Regards**,
- un workflow structuré et lisible,
- des rôles utilisateurs clairs,
- un environnement de planification maîtrisé,
- une architecture pensée pour l'extension multi-magazines (modèle de données paramétrable).

La vision long terme inclut la gestion multi-magazines, des analyses éditoriales avancées et des fonctionnalités d'intelligence éditoriale.

---

## 👥 Target users (MVP)

Trois rôles utilisateurs explicites, tracés dans Jira (SMASH-18, SMASH-19, SMASH-20). La consultation en lecture seule est ouverte par défaut à tout utilisateur APIOS, sans rôle dédié.

### Lecture par défaut (tout utilisateur APIOS)

- Consulte la liste des sujets et le calendrier.
- Utilise les filtres et la recherche.
- Aucune action d'édition possible.

### Editor

- Crée et modifie les sujets de **sa rédaction d'origine** (NDR, SWR, etc.).
- Consulte le calendrier sans pouvoir le modifier.

### Editor-in-chief (Kopfredaktion)

- Voit tous les sujets, quel que soit leur statut et leur rédaction d'origine.
- Édite et supprime n'importe quel sujet.
- Lie un sujet à un numéro EM (programme).
- Planifie les sujets dans le calendrier (drag & drop), gère rediffusions et événements.

### Admin

- Dispose de tous les droits Editor-in-chief.
- Gère les comptes utilisateurs et l'attribution des rôles.
- Configure les champs du formulaire de sujet (SMASH-17).
- Configure les attributs et statuts du modèle de données (SMASH-27, SMASH-28).

---

## 🏃 Core workflow (MVP)

Le cycle de vie d'un sujet est structuré en quatre statuts métier.

1. **Accepted** — créé à la saisie du sujet par un Editor. Pas d'étape de soumission/validation manuelle dans le MVP.
2. **In production** — passage automatique dès qu'une date de livraison est renseignée. À ce stade, l'Editor-in-chief peut lier le sujet à un numéro EM (programme APIOS).
3. **Scheduled** — sujet planifié dans le calendrier par drag & drop.
4. **Broadcast** (FR : **Diffusé**, DE : **Gesendet**) — sujet dont la date de diffusion est passée.

Pas d'étape "Submitted" ni de validation Kopfredaktion explicite dans le MVP. Le contrôle qualité Kopfredaktion s'exerce via le drag & drop dans le calendrier : l'acte de programmation tient lieu d'acte de validation.

---

## 💪 Key MVP capabilities

### Gestion des sujets

- Création, modification, suppression, consultation (SMASH-1 à SMASH-4, SMASH-33).
- Filtrage et recherche dans la liste des sujets (SMASH-32).
- Liaison d'un sujet à un numéro EM (SMASH-5).

### Calendrier de planification

- Accès au calendrier sur 12 semaines glissantes, lundi-vendredi (SMASH-6).
- Drag & drop des sujets acceptés depuis la liste "Unscheduled topics" (SMASH-7).
- Planification de rediffusions et d'événements (SMASH-8, SMASH-10).
- Distinction visuelle 1ère diffusion / rediffusion (SMASH-9).
- Modification ou retrait d'un élément planifié (SMASH-11).
- Accès au formulaire depuis le calendrier (SMASH-12).
- Visualisation et filtrage en lecture ouverts à tout utilisateur APIOS (SMASH-13, SMASH-14).

### Gouvernance et configuration

- Trois rôles avec permissions strictes — Editor, Editor-in-chief, Admin (SMASH-18, SMASH-19, SMASH-20).
- Authentification SSO Keycloak, navigation bilingue FR/DE, déconnexion (SMASH-24, SMASH-25, SMASH-26).
- Renseignement de l'origine et du rédacteur sur les utilisateurs (SMASH-30, SMASH-31).
- Configuration des champs du formulaire de sujet (SMASH-17, en cadrage).
- Attributs typés et statuts d'entité paramétrables — socle de l'extensibilité multi-magazines (SMASH-22, SMASH-27, SMASH-28, SMASH-29).

### Partage en lecture

- Partage d'un sujet ou du calendrier via un lien filtré (SMASH-15, SMASH-16).

---

## 📌 Strategic scope

### Inclus dans le MVP

- Magazine unique : ARTE Regards.
- Cycle de vie d'un sujet en quatre statuts.
- Calendrier drag & drop avec rediffusions et événements.
- Gestion des rôles et permissions.
- Configuration paramétrable du formulaire et des statuts.
- Récupération des données existantes d'APAX Regards (SMASH-23, en cadrage).
- Partage de liens de consultation.

### Hors périmètre du MVP (futures versions)

- **Verrouillage hebdomadaire du calendrier (lock weekly schedules)** — initialement envisagé en MVP, retiré faute de spec finalisée et de ticket Jira.
- **Indicateurs visuels de changement post-verrouillage** — dépend du verrouillage hebdomadaire.
- **Gestion des contingents et quotas par rédaction** — confirmé hors MVP (cohérent avec la doc recueil de besoins ARTE Re:).
- **Suivi / pilotage avec indicateurs et alertes** — seule la fonction de partage de lien est dans le MVP.
- **Workflow de soumission/validation formelle** par la Kopfredaktion.
- **Distinction titre de travail / titre définitif** dans la liste et le calendrier (présente en doc, absente du backlog Jira).
- **Suppression d'une liaison sujet ↔ programme** (Unlink) — listée dans "Spécs en vrac pour les futures versions".
- **Intégration profonde avec la programmation réelle** (M04).
- **Extension multi-magazines** (Reportage, Dessous des cartes, Info, Dessous des images).
- **Recherche assistée par IA et traduction IA des sujets.**
- **Système de notifications et d'alerting.**

---

## 🔗 Dépendances critiques

- **Intégration APIOS** : la liaison sujet → numéro EM (SMASH-5) repose sur une API APIOS dont la spec technique n'est pas encore documentée. Bloquant pour le go-live, à cadrer avec l'équipe technique APIOS.
- **Migration APAX Regards** : SMASH-23 en Waiting Specs. Format des données, périmètre de l'import et stratégie de bascule à définir.
- **Liste des rediffusions disponibles** : la source de données (APIOS ?) et les règles de filtrage temporel ne sont pas spécifiées.
- **Liste des numéros EM disponibles** : provenance, rafraîchissement, règles de filtrage à préciser.

---

## 🔑 Success metrics

Le MVP sera considéré comme un succès si :

- la planification éditoriale d'ARTE Regards est intégralement gérée dans SMASH,
- la traçabilité des changements améliore la confiance éditoriale,
- le taux d'adoption au sein de l'équipe ARTE Regards dépasse 80 %,
- la bascule depuis APAX Regards est réalisée sans perte de données.

---

## 🏆 Strategic outlook

Le MVP pose les fondations :

- un modèle de gouvernance structuré,
- une architecture de données extensible (modèle paramétrable),
- une base de planification stable.

Une fois validé sur ARTE Regards, SMASH peut progressivement évoluer vers une plateforme éditoriale multi-magazines avec des couches d'analyse et d'intelligence.

---

## 📋 Récapitulatif des changements vs v1

| Section | Changement |
|---|---|
| Core workflow | Suppression de l'ambiguïté "soumission à la Kopfredaktion" — Accepted est explicitement le statut à la création, sans étape de validation manuelle. Le statut Broadcast est traduit en "Diffusé" / "Gesendet". |
| Rôles | Passage de 4 à 3 rôles. Suppression du rôle Viewer — la consultation en lecture est ouverte par défaut à tout utilisateur APIOS. Périmètre Editor explicité : édition restreinte à la rédaction d'origine. |
| Capabilities | Retrait de "Lockable weeks", "Change indicators post-lock", "Contingent tracking". |
| Strategic scope — Inclus | Ajout explicite de la récupération APAX, du partage de lien, des attributs typés. |
| Strategic scope — Out of scope | Ajout du verrouillage hebdo, des contingents (déplacés depuis "Inclus" où ils étaient présents simultanément dans la v1 — contradiction levée), du suivi/pilotage actif, de la soumission formelle, de la distinction titre travail/définitif, de l'Unlink. |
| Dépendances critiques | Nouvelle section : intégration APIOS, migration APAX, sources des listes EM et rediffusions. |
| Success metrics | Retrait du critère "weekly locking reduces last-minute friction" (incohérent avec le nouveau périmètre). |

---

## ✅ Décisions validées (27/05/2026)

1. **Workflow** — pas d'étape de soumission. Le workflow démarre directement à Accepted.
2. **Rôle Viewer — supprimé du MVP.** La consultation en lecture seule est ouverte par défaut à tout utilisateur APIOS.
3. **Périmètre Editor** — édition restreinte à la rédaction d'origine.
4. **Verrouillage hebdomadaire** — hors MVP.
5. **Statut Broadcast en français** — "Diffusé".

---

## 🛠️ Action Jira à mener

- **SMASH-21 "Créer un rôle Viewer"** — à mettre à jour ou clôturer (rôle abandonné au profit d'une lecture ouverte par défaut à tout utilisateur APIOS). Les stories SMASH-13 et SMASH-14 (visualisation/filtrage du calendrier) doivent également préciser qu'elles ne dépendent plus d'un rôle Viewer mais d'une lecture ouverte.
