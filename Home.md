# Trudesk Lightweight Port — Project Home

Welcome to the **Trudesk Porting Project** documentation. This page serves as the **Single Source of Truth** to track business objectives, feature scope, success criteria (*Definition of Done*), and overall project progress.

---

## 1. Background & Business Objectives

The legacy **Trudesk** application relies on a Node.js, MongoDB, and Elasticsearch architecture, which requires substantial server resources. This porting project aims to preserve all core business value and help desk workflows of Trudesk in a solution that is:

* **Lightweight & cost-effective:** Runs efficiently as a single binary/container with PostgreSQL, eliminating the need for Elasticsearch.
* **Self-contained & flexible for clients:** Ready to use out of the box with standard email/password login, while supporting optional integration with client-owned Single Sign-On (SSO/OIDC) providers.
* **Fast & responsive:** Delivers a smooth experience for support agents and customers handling daily ticket queues.

---

## 2. Documentation Navigation

Use the links below to explore project details:

### Product Scope
* [[Features-Catalog]] — Core business features (Core Ticketing, Communication, Organization, Auth, Search, Notifications, Reporting, and Notices).
* [[Out-of-Scope-MVP]] — Features intentionally deferred from the initial MVP release to keep delivery focused.
* [[Roles-and-Permissions]] — Access control matrix for Admin, Supervisor, Support Agent, and Customer roles.

### Acceptance Criteria & Testing
* [[Definition-of-Done]] — Business acceptance criteria required before client handover.
* [[UAT-Test-Scenarios]] — User Acceptance Testing scenarios (`UAT-01` through `UAT-10`).

### Technical Blueprint
* [[Tech-Stack-Decision]] — Summary of target technology choices (**Go + `templ` + HTMX + Alpine.js + Tailwind CSS + PostgreSQL**).
* [[Auth-Hybrid-Design]] — Hybrid authentication design (Local Auth by default + optional Generic OIDC & LDAP).
* [[Database-Migration-Map]] — Data model mapping from legacy Trudesk MongoDB to relational PostgreSQL schemas.

### Handover & Operations
* [[Deployment-Guide]] — VPS/Docker installation and `.env` configuration guide for clients.
* [[User-Manual-Quickstart]] — Quick operational guide for Admins and Support Agents.

---

## 3. Target Scope Summary

| Aspect | Summary |
| :--- | :--- |
| **Reference Source** | [doenikoe/trudesk](https://github.com/doenikoe/trudesk) |
| **Target Users** | Clients (Admin, Supervisor, Support Agent, Customer) |
| **Target Stack** | Go, `templ`, HTMX, Alpine.js, Tailwind CSS, PostgreSQL |
| **Authentication** | Hybrid — Local Auth (default) + Optional OIDC / LDAP |
| **Success Metric** | 100% of high-priority UAT scenarios passed & all Definition of Done criteria met |

---

## 4. Last Updated
* **Project Status:** Planning & Product Scope Definition (Discovery)
* **Updated:** December 2026