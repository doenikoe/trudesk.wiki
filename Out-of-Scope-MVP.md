# Out of Scope (MVP)

To keep the initial release focused, lightweight, and delivered on schedule for the client, the following capabilities from legacy Trudesk are **intentionally excluded from the MVP**. They may be evaluated for future phases (v1.1+ / v2.0) based on user demand.

---

## Deferred Capabilities

| Feature / Area | Reason for Deferral | Alternative / Future Consideration |
| :--- | :--- | :--- |
| **Native Mobile Apps (`mobile/`)** | Increases maintenance cost and release complexity across iOS/Android app stores. | The new web interface (`templ` + Tailwind CSS) is mobile-responsive for on-the-go ticket triage. |
| **Plugin / Extension Marketplace** | Legacy dynamic plugin loading adds runtime overhead and security risks. | Core features are built natively; client-specific customizations can be added via clean Go interfaces or webhooks in future phases. |
| **Real-Time Live Chat Widget** | Separate from core asynchronous ticketing; requires additional session state and moderation workflows. | Customer communication is handled via ticket replies and real-time ticket updates (SSE) during MVP. |
| **Elasticsearch Cluster** | High RAM/CPU footprint (1–2 GB+) conflicts with the lightweight deployment goal. | Replaced permanently by **PostgreSQL Full-Text Search (FTS)** and `pg_trgm` GIN indexes. |
| **Automated Backup Scheduler UI** | Adds operational complexity inside the app layer. | Handled at the infrastructure level via standard PostgreSQL `pg_dump` / automated VPS/cloud snapshots. |
| **Multi-Language (i18n) Switcher** | Translating every label and email template doubles initial UI testing scope. | MVP launches in the primary agreed language; localization strings can be centralized later if needed. |
| **Advanced SLA Escalation Rules Engine** | Complex conditional automation is not required to validate core ticketing workflows. | Basic priority levels, due dates, and supervisor dashboards cover initial tracking needs. |

---

## Change Control Note