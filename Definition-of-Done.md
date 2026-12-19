# Definition of Done (DoD)

## 1. Core Workflow Parity
- [ ] All primary daily help desk workflows (**Submit Ticket → Assign to Agent/Team → Public Reply & Internal Note → Resolve/Close**) operate end-to-end without manual workarounds.
- [ ] Ticket metadata (type, priority, status, tags, attachments, and templates) works consistently across all screens.
- [ ] Every status update, assignment change, and key edit is recorded in an immutable **ticket history (audit log)**.

## 2. Security & Data Isolation
- [ ] Customers can **only** view, search, and interact with their own tickets.
- [ ] Internal notes are **strictly hidden** from customer-facing views, search results, and outgoing customer email notifications.
- [ ] Role-based access control (Admin, Supervisor, Support Agent, Customer) is enforced on every screen and action according to [[Roles-and-Permissions]].

## 3. Flexible & Independent Access
- [ ] Clients can deploy and operate the system from day one using **Local Auth (email/password)**, including password reset via email.
- [ ] Optional **Generic OIDC/SSO** integration is configurable via environment variables without modifying application code.
- [ ] No hardcoded dependency exists on a single external identity provider.

## 4. Performance & User Experience
- [ ] Ticket lists, filters, pagination, and full-text search respond smoothly without noticeable lag during normal daily queue operations.
- [ ] The application runs within the lightweight target footprint (single binary/container + PostgreSQL, no Elasticsearch required).
- [ ] Key agent and customer screens are usable on both desktop and mobile web browsers.

## 5. Notifications & Reporting Accuracy
- [ ] In-app real-time updates and SMTP email notifications trigger reliably for ticket creation, assignment, public replies, and status changes.
- [ ] Management dashboard figures (open, pending, resolved, closed) match actual ticket counts in the database.
- [ ] Exported **PDF reports** reflect accurate data for the selected period and filter criteria.

## 6. E2E
- [ ] **100% of high-priority scenarios** in [[UAT-Test-Scenarios]] pass.
- [ ] Zero unresolved critical (*blocker* or *severity-1*) defects remain open.
- [ ] [[Deployment-Guide]] and [[User-Manual-Quickstart]] are complete and verified on a clean environment.

---

## Navigation
* Back to [[01-Home]]
* Previous: [[Roles-and-Permissions]]
* Next: [[UAT-Test-Scenarios]]