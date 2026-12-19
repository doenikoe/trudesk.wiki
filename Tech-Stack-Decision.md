# Technical Stack Decision

This document summarizes the target architecture and technology choices for the **Trudesk Lightweight Port**. Every decision prioritizes low resource consumption, simple single-binary/container deployment, and long-term maintainability.

---

## 1. Architecture Comparison

| Layer | Legacy Trudesk | Target Port Stack | Primary Benefit |
| :--- | :--- | :--- | :--- |
| **Backend & HTTP** | Node.js + Express.js | **Go (`chi` or `Fiber`)** | ~15–40 MB idle RAM, fast startup, high concurrency |
| **Real-Time Updates** | Socket.IO | **SSE (Server-Sent Events)** / Native WebSocket | Built into Go standard tooling; minimal overhead |
| **Frontend UI** | React/Redux + Handlebars + jQuery | **Go `templ` + HTMX + Alpine.js + Tailwind CSS** | No heavy SPA bundle; compiled HTML templates embedded in one binary |
| **Primary Database** | MongoDB + Mongoose | **PostgreSQL (`pgx` + `sqlc`)** | Strong relational integrity for tickets, roles, and reporting; zero ORM bloat |
| **Full-Text Search** | Elasticsearch | **PostgreSQL FTS (`tsvector` + `pg_trgm` GIN)** | Eliminates 1–2 GB RAM requirement and an extra container |
| **Authentication** | Passport.js + LDAP | **Hybrid: Local Auth (default) + Optional OIDC/LDAP** | Zero lock-in to any external identity provider |
| **PDF Export** | `pdfkit` / headless HTML-to-PDF | **Go `maroto` or `gofpdf`** | Fast, lightweight report generation without headless Chromium |
| **Deployment** | 3 containers (App, Mongo, ES) | **1 App container + PostgreSQL** | Lower VPS cost and simpler client handover |

---

## 2. Key Architectural Decisions

### A. Single-Binary Web Application (`templ` + HTMX)
* All UI templates are compiled to type-safe Go code via `templ` and served as partial HTML responses over HTMX.
* Static assets (compiled Tailwind CSS, HTMX, Alpine.js) are embedded directly into the Go binary using `embed.FS`.
* Client-side interactivity (modals, dropdowns, toggles) is handled lightly with Alpine.js instead of maintaining a separate Node.js frontend build and state store.

### B. Relational Data & Built-in Search (`sqlc` + PostgreSQL)
* Using `sqlc` with `pgx` generates type-safe Go queries directly from SQL without runtime reflection overhead.
* PostgreSQL Full-Text Search replaces Elasticsearch entirely for ticket subjects, descriptions, and comments, keeping infrastructure minimal for small-to-medium support teams.

### C. Environment-Driven Auth Flexibility
* **Local Auth** (`bcrypt`/`argon2id` + secure HTTP-only session cookies) is enabled by default so clients can run independently from day one.
* **Generic OIDC** (`coreos/go-oidc/v3` + `golang.org/x/oauth2`) and **LDAP** (`go-ldap/ldap/v3`) are loaded only when configured via environment variables.

---

## 3. Packaging & Delivery
* **Build:** Multi-stage `Dockerfile` producing a minimal image (`alpine` or `scratch`, ~20–30 MB for the app binary).
* **Configuration:** Entirely controlled via `.env` variables (database URL, SMTP credentials, optional OIDC/LDAP settings).

---

## Navigation
* Back to [[01-Home]]
* Previous: [[UAT-Test-Scenarios]]
* Next: [[Auth-Hybrid-Design]] | [[Database-Migration-Map]]