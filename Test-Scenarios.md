# Test Scenarios

This document provides the business-level test scenarios required to validate the **Trudesk Lightweight Port**. All **High-priority** scenarios must pass to satisfy the [[Definition-of-Done]].

---

## Test Execution Summary

| Metric | Target | Actual |
| :--- | :--- | :--- |
| **Total Scenarios** | 12 | 0 Executed |
| **High Priority Pass Rate** | 100% | Pending |
| **Unresolved Blocker Defects** | 0 | Pending |

---

## Detailed Test Scenarios

| ID | Feature Area | Priority | Role | Scenario Description | Expected Result (Pass Criteria) | Status |
| :--- | :--- | :---: | :--- | :--- | :--- | :---: |
| **E2E-01** | Core Ticketing | High | Customer | Submit a new ticket with a subject, description, type, priority, and file attachment. | Ticket is created with a unique ID, initial status is visible, and the attachment can be downloaded cleanly. | Pending |
| **E2E-02** | Ticket Assignment | High | Supervisor | Open a newly submitted ticket and assign it to Support Agent A under the IT Department/Group. | Ticket moves to Agent A's queue, and the ticket history logs the assignee and timestamp. | Pending |
| **E2E-03** | Communication & Privacy | High | Support Agent | Post a **public reply** to the customer, then add a private **internal note** for teammates. | Customer sees the public reply and receives an email, but **cannot see** the internal note anywhere. | Pending |
| **E2E-04** | Data Isolation (RBAC) | High | Customer | Log in as Customer B and attempt to view, search, or open Customer A's ticket URL directly. | Access is denied; Customer B cannot discover or open Customer A's ticket or attachments. | Pending |
| **E2E-05** | Ticket Lifecycle | High | Support Agent | Transition a ticket through *Open* → *Pending* → *Resolved/Closed*. | Status updates immediately on screen, history logs every transition, and the customer is notified. | Pending |
| **E2E-06** | Search & Filtering | High | Support Agent | Enter a keyword from an older ticket's description and filter by Priority = *High*. | Relevant matching tickets appear quickly and accurately without requiring an external search engine. | Pending |
| **E2E-07** | Local Auth (Default) | High | Any User | Attempt login with an invalid password, log in with valid credentials, and complete a password reset via email. | Invalid login shows a clear error; valid login succeeds; reset email arrives and updates the password. | Pending |
| **E2E-08** | Email Notifications | High | Customer | Reply to an existing ticket assigned to Support Agent A. | Agent A receives both an in-app notification and an SMTP email alert for the new reply. | Pending |
| **E2E-09** | Reporting & PDF Export | Medium | Supervisor | Open the performance dashboard for the current month and export the summary as a PDF. | Dashboard totals and exported PDF counts match the actual number of tickets in the database. | Pending |
| **E2E-10** | Internal Notices | Medium | Admin | Create an active scheduled maintenance announcement, verify visibility, then deactivate it. | Notice displays to target users while active and disappears once deactivated. | Pending |
| **E2E-11** | Ticket Templates | Medium | Support Agent | Create a ticket or reply using a pre-configured template. | Subject/body fields populate correctly, saving time and maintaining consistent formatting. | Pending |
| **E2E-** | Optional OIDC / SSO | Low (If Enabled) | Admin / User | Enable OIDC via environment variables and sign in using a test identity provider (e.g., Casdoor / Keycloak). | User authenticates successfully and maps to the correct local PostgreSQL role without code changes. | Pending |

---

## Defect Severity Guide

* **Blocker (Severity 1):** Prevents core workflows, leaks private/internal notes, or breaks data isolation. Must be fixed before sign-off.
* **Major (Severity 2):** Key feature behaves incorrectly with a temporary workaround available. Should be resolved before go-live.
* **Minor (Severity 3):** Cosmetic/UI alignment issue or minor text typo that does not impact business operations.

---

## Navigation
* Back to [[01-Home]]
* Previous: [[Definition-of-Done]]
* Next: [[Tech-Stack-Decision]] | [[Auth-Hybrid-Design]]