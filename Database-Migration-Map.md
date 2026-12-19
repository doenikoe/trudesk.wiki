# Database Migration Map (MongoDB to PostgreSQL)

This document maps the legacy **Trudesk** MongoDB collections (`src/models/`) to the new relational **PostgreSQL** schema. The goal is to eliminate deeply nested documents, enforce referential integrity, and replace Elasticsearch with native PostgreSQL Full-Text Search (`tsvector` + `pg_trgm`).

---

## 1. Collection-to-Table Mapping

| Legacy MongoDB Model (`src/models/`) | Target PostgreSQL Table(s) | Key Design Change |
| :--- | :--- | :--- |
| `ticket.js` | `tickets`, `ticket_subscribers`, `ticket_tags` | Normalized nested arrays (subscribers, tags, comments, notes, history) into separate relational tables. |
| `ticketStatus.js` | `ticket_statuses` | Lookup table (`id`, `name`, `slug`, `is_resolved`, `sort_order`). |
| `ticketpriority.js` | `ticket_priorities` | Lookup table (`id`, `name`, `level`, `color`, `overdue_in_minutes`). |
| `tickettype.js` | `ticket_types` | Lookup table (`id`, `name`, `description`). |
| `comment.js` | `ticket_comments` | Linked via `ticket_id` and `author_id`; strictly public replies. |
| `note.js` | `ticket_notes` | Separate table from `ticket_comments` to enforce **hard isolation** of internal staff notes. |
| `attachment.js` | `ticket_attachments` | Stores metadata (`filename`, `mime_type`, `size_bytes`, `storage_key`); binary files saved to local disk or S3-compatible storage. |
| `history.js` | `ticket_history` | Append-only audit log (`ticket_id`, `actor_id`, `action`, `old_value`, `new_value`, `created_at`). |
| `tag.js` | `tags` | Shared tag definitions joined via `ticket_tags`. |
| `template.js` | `ticket_templates` | Pre-configured subject/body templates for recurring tickets. |
| `user.js` | `users` | Includes `password_hash` (nullable for OIDC-only users), `auth_provider`, `external_subject_id`, and `is_active`. |
| `role.js` & `roleorder.js` | `roles`, `role_permissions` | Explicit RBAC mapping managed inside PostgreSQL. |
| `group.js` | `groups`, `group_members` | Customer/organization groupings for ticket visibility. |
| `team.js` | `teams`, `team_members` | Support agent teams