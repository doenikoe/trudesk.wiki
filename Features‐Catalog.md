# Features Catalog

This document defines the core business features required in the **Trudesk Lightweight Port**. Every feature is described from a business value perspective.

---

## A. Core Ticketing Management
* **Business Value:** Enables customers and staff to report issues or service requests in a centralized place while giving support teams full visibility from submission to resolution.
* **Primary Users:** Customer, Support Agent, Supervisor
* **Key Capabilities:**
  * Create, view, edit, and close tickets.
  * Categorize tickets by **type**, **priority**, **status**, and **tags**.
  * Assign tickets to individual agents, **teams**, or **departments/groups**.
  * Maintain an immutable **ticket history (audit log)** showing who changed what and when.

## B. Communication & Internal Notes
* **Business Value:** Keeps customer-facing conversations clear and professional while giving support teams a private space to collaborate on troubleshooting.
* **Primary Users:** Customer, Support Agent
* **Key Capabilities:**
  * Two-way **public replies** visible to both the customer and the support team.
  * Private **internal notes** strictly visible to internal staff (never exposed to customers).

## C. Attachments & Ticket Templates
* **Business Value:** Speeds up issue resolution by allowing visual evidence/documents and reducing repetitive typing for common requests.
* **Primary Users:** Customer, Support Agent
* **Key Capabilities:**
  * Upload and download file attachments (screenshots, PDFs, logs) on tickets and comments.
  * Pre-configured **ticket templates** for standardized intake of recurring request types.

## D. Organization & Access Control (RBAC)
* **Business Value:** Ensures data privacy, clear ownership, and proper operational hierarchy across teams.
* **Primary Users:** Admin, Supervisor
* **Key Capabilities:**
  * Manage **users**, **roles** (Admin, Supervisor, Support Agent, Customer), **groups/departments**, and **teams**.
  * Enforce strict role-based permissions so users only view and act on authorized tickets and settings.

## E. Flexible Authentication (Local + Optional SSO)
* **Business Value:** Allows clients to deploy and operate the system independently on day one, without locking them into a specific external identity provider.
* **Primary Users:** All Users
* **Key Capabilities:**
  * **Local Auth (Default):** Standard email/password login, session management, and password reset via email.
  * **Optional Generic OIDC / SSO:** Connect to client-owned identity providers (e.g., Casdoor, Keycloak, Google Workspace, Microsoft Entra ID) via configuration.
  * **Optional LDAP / Active Directory:** Available for enterprise clients requiring directory sync.

## F. Fast Search & Filtering
* **Business Value:** Helps agents quickly locate historical tickets, past resolutions, or urgent queues without relying on heavy external search engines.
* **Primary Users:** Support Agent, Supervisor
* **Key Capabilities:**
  * Full-text keyword search across ticket subjects, descriptions, and replies.
  * Multi-criteria filtering by status, priority, assignee, department/group, tags, and date range.

## G. Notifications & Real-Time Updates
* **Business Value:** Reduces response times by ensuring stakeholders are immediately informed of new tickets, replies, or status transitions.
* **Primary Users:** Customer, Support Agent
* **Key Capabilities:**
  * In-app real-time status updates and notifications.
  * Automated **email notifications (SMTP)** for ticket creation, assignment, new replies, and status changes.

## H. Reporting & Performance Summary
* **Business Value:** Provides managers with actionable metrics to monitor workload, SLA trends, and team responsiveness.
* **Primary Users:** Supervisor, Management
* **Key Capabilities:**
  * Summary dashboard showing open, pending, resolved, and closed ticket counts.
  * Breakdown by agent, team, priority, and time period.
  * Lightweight **PDF report export** for periodic review and record-keeping.

## I. Internal Announcements (Notices)
* **Business Value:** Broadcasts urgent operational updates (such as scheduled maintenance or known outages) directly inside the application.
* **Primary Users:** Admin, All Users
* **Key Capabilities:**
  * Create, schedule, activate, and deactivate system-wide notices visible on user screens.

---

## Navigation
* Back to [[01-Home]]
* Next: [[Out-of-Scope-MVP]] | [[Roles-and-Permissions]] | [[Definition-of-Done]]