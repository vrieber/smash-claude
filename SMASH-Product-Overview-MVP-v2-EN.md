# SMASH — Product Overview MVP (v2)

> **Reading note**
> This version realigns the Product Overview with the actual Jira backlog (33 stories as of 26/05/2026) and incorporates the product decisions validated by the PM on 27/05/2026. Major changes from v1 are summarized at the end of the document.

---

## ✨ Executive summary

SMASH is ARTE's centralized editorial planning tool, integrated into APIOS. It structures and secures the programming workflow of ARTE magazines.

SMASH stands for **S**chedule **MA**gazine **SH**ows.

The MVP targets a single magazine — **ARTE Regards** — and replaces APAX Regards as well as the scattered tools (documents, emails, shared files) with a single source of truth.

The MVP ambition is not to build a complete editorial system from day one, but to:

- clarify responsibilities through explicit roles,
- structure the editorial lifecycle of a subject,
- provide immediate visibility on programming,
- lay the technical foundations for a multi-magazine extension.

This focused scope makes group-level implementation easier and enables collaboration between ARTE GEIE, ARTE France and ARTE Deutschland.

---

## 🛟 Problem statement

Today, editorial planning relies on:

- dispersed tools (documents, emails, shared files),
- limited traceability of changes,
- partial visibility on programming status,
- a reference tool (APAX Regards) accessible only to internal users at ARTE Deutschland and available in German only.

This creates:

- reduced editorial transparency,
- increased coordination friction,
- risk of programming inconsistencies,
- lack of structured governance.

SMASH addresses these structural gaps.

---

## 🎯 Product vision

SMASH aims to become **the central editorial control tower for ARTE magazines**, fully integrated in APIOS.

For the MVP phase, the ambition is focused and pragmatic:

- one magazine: **ARTE Regards**,
- one structured and readable workflow,
- clear user roles,
- a controlled planning environment,
- an architecture designed for multi-magazine extension (configurable data model).

The long-term vision includes multi-magazine management, advanced editorial analytics and editorial intelligence features.

---

## 👥 Target users (MVP)

Three explicit user roles, tracked in Jira (SMASH-18, SMASH-19, SMASH-20). Read-only consultation is open by default to any APIOS user, with no dedicated role.

### Default read access (any APIOS user)

- Consults the list of subjects and the calendar.
- Uses filters and search.
- No editing action possible.

### Editor

- Creates and edits subjects within **their own editorial unit (origin)** (NDR, SWR, etc.).
- Consults the calendar without being able to modify it.

### Editor-in-chief (Kopfredaktion)

- Sees all subjects, regardless of status or editorial unit.
- Edits and deletes any subject.
- Links a subject to an EM number (program).
- Schedules subjects in the calendar (drag & drop), manages reruns and events.

### Admin

- Has all Editor-in-chief rights.
- Manages user accounts and role assignment.
- Configures the subject form fields (SMASH-17).
- Configures the data model attributes and statuses (SMASH-27, SMASH-28).

---

## 🏃 Core workflow (MVP)

The lifecycle of a subject is structured into four business statuses.

1. **Accepted** — created when an Editor saves a new subject. No manual submission or validation step in the MVP.
2. **In production** — automatic transition as soon as a delivery date is filled in. At this stage, the Editor-in-chief can link the subject to an EM number (APIOS program).
3. **Scheduled** — subject planned in the calendar via drag & drop.
4. **Broadcast** (FR: **Diffusé**, DE: **Gesendet**) — subject whose broadcast date has passed.

No "Submitted" status nor explicit Kopfredaktion validation in the MVP. Editorial quality control by the Kopfredaktion is exercised through drag & drop in the calendar: the act of scheduling is the act of validation.

---

## 💪 Key MVP capabilities

### Subject management

- Create, edit, delete, consult subjects (SMASH-1 to SMASH-4, SMASH-33).
- Filter and search the list of subjects (SMASH-32).
- Link a subject to an EM number (SMASH-5).

### Planning calendar

- 12-week rolling calendar, Monday to Friday (SMASH-6).
- Drag & drop of accepted subjects from the "Unscheduled topics" list (SMASH-7).
- Scheduling of reruns and events (SMASH-8, SMASH-10).
- Visual distinction between first broadcast and rerun (SMASH-9).
- Edit or remove a scheduled item (SMASH-11).
- Access to the subject form from the calendar (SMASH-12).
- Visualization and filtering in read mode, open to any APIOS user (SMASH-13, SMASH-14).

### Governance and configuration

- Three roles with strict permissions — Editor, Editor-in-chief, Admin (SMASH-18, SMASH-19, SMASH-20).
- Keycloak SSO authentication, bilingual FR/DE navigation, logout (SMASH-24, SMASH-25, SMASH-26).
- User origin and editor (rédacteur) attributes (SMASH-30, SMASH-31).
- Configurable subject form fields (SMASH-17, under specification).
- Configurable typed attributes and entity statuses — foundation of multi-magazine extensibility (SMASH-22, SMASH-27, SMASH-28, SMASH-29).

### Read-only sharing

- Share a subject or the calendar via a filtered link (SMASH-15, SMASH-16).

---

## 📌 Strategic scope

### Included in MVP

- Single magazine: ARTE Regards.
- Subject lifecycle in four statuses.
- Drag & drop calendar with reruns and events.
- Role and permission management.
- Configurable subject form and statuses.
- Recovery of existing APAX Regards data (SMASH-23, under specification).
- Read-only link sharing.

### Out of scope (future phases)

- **Weekly calendar locking** — initially considered for MVP, removed due to missing specifications and no Jira ticket.
- **Visual change indicators after locking** — depends on weekly locking.
- **Quotas and contingent management per editorial unit** — confirmed out of MVP (consistent with the ARTE Re: requirements document).
- **Monitoring / dashboards with indicators and alerts** — only link sharing is in MVP.
- **Formal submission/validation workflow** by the Kopfredaktion.
- **Working title vs final title distinction** in list and calendar (present in documentation, absent from Jira backlog).
- **Unlinking a subject from a program** (Unlink) — listed in "Future versions backlog".
- **Deep integration with actual programming** (M04).
- **Multi-magazine extension** (Reportage, Dessous des cartes, Info, Dessous des images).
- **AI-assisted search and AI-powered translation of subjects.**
- **Notification and alerting system.**

---

## 🔗 Critical dependencies

- **APIOS integration**: the subject → EM number linkage (SMASH-5) relies on an APIOS API whose technical specification is not yet documented. Blocking for go-live, to be scoped with the APIOS technical team.
- **APAX Regards migration**: SMASH-23 in Waiting Specs. Data format, import scope and cutover strategy to be defined.
- **List of available reruns**: data source (APIOS?) and temporal filtering rules are not specified.
- **List of available EM numbers**: source, refresh and filtering rules to be specified.

---

## 🔑 Success metrics

The MVP will be considered successful if:

- editorial planning for ARTE Regards is fully managed inside SMASH,
- change traceability improves editorial confidence,
- user adoption rate among the ARTE Regards team exceeds 80%,
- the migration from APAX Regards is completed without data loss.

---

## 🏆 Strategic outlook

The MVP establishes:

- a structured governance model,
- an extensible data architecture (configurable model),
- a stable planning backbone.

Once validated for ARTE Regards, SMASH can progressively evolve into a multi-magazine editorial platform with analytical and intelligence layers.

---

## 📋 Summary of changes vs v1

| Section | Change |
|---|---|
| Core workflow | Removal of the "submission to Kopfredaktion" ambiguity — Accepted is now explicitly the status at creation, with no manual validation step. The Broadcast status is translated as "Diffusé" / "Gesendet". |
| Roles | From 4 roles to 3. Viewer role removed — read-only consultation is open by default to any APIOS user. Editor scope clarified: editing restricted to the user's editorial unit. |
| Capabilities | Removal of "Lockable weeks", "Change indicators post-lock", "Contingent tracking". |
| Strategic scope — Included | Explicit addition of APAX recovery, link sharing and typed attributes. |
| Strategic scope — Out of scope | Added weekly locking, contingents (moved out from "Included" where they appeared in both columns in v1 — contradiction resolved), active monitoring/dashboards, formal submission, working/final title distinction, and Unlink. |
| Critical dependencies | New section: APIOS integration, APAX migration, sources of EM and rerun lists. |
| Success metrics | Removal of the "weekly locking reduces last-minute friction" criterion (inconsistent with the new scope). |
