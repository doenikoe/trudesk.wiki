# Roles & Permissions Matrix

This document defines the business-level access control rules for the **Trudesk Lightweight Port**. Authorization (RBAC) is managed internally within PostgreSQL so that roles and data visibility remain consistent regardless of whether the user uses Local Auth, OIDC/SSO, or LDAP.

---

## 1. Role Definitions

| Role | Description | Typical User |
| :--- | :--- | :--- |
| **Admin** | Full system access, including organization setup, authentication configuration, notices, and user management. | IT Manager, System Owner |
| **Supervisor** | Manages team workloads, assigns/reassigns tickets, monitors performance reports, and oversees department queues. | Support Team Lead, Service Desk Manager |
| **Support Agent** | Handles assigned and team tickets, communicates with customers, adds internal notes, and updates ticket statuses. | Help Desk Staff, Technical Support |
| **Customer** | Submits new tickets, tracks their own ticket progress, uploads attachments, and replies to public comments. | End User, Client Staff |

---

## 2. Permissions Matrix

| Capability | Admin | Supervisor | Support Agent | Customer |
| :--- | :---: | :---: | :---: | :---: |
| **Create New Ticket** | Yes | Yes | Yes | Yes |
| **View Own Tickets** | Yes | Yes | Yes | Yes |
| **View All Team / Group Tickets** | Yes | Yes | Yes | No |
| **View All Organization Tickets** | Yes | Yes | Configurable | No |
| **Assign / Reassign Tickets** | Yes | Yes | Self / Team | No |
| **Update Ticket Status & Priority** | Yes | Yes | Yes | Close Own Only |
| **Post Public Replies** | Yes | Yes | Yes | Own Tickets Only |
| **View & Post Internal Notes** | Yes | Yes | Yes | **No** |
| **Manage Ticket Templates & Tags** | Yes | Yes | No | No |
| **Search All Accessible Tickets** | Yes | Yes | Yes | Own Tickets Only |
| **View Performance Reports & Export PDF** | Yes | Yes | No | No |
| **Manage Users, Roles, Groups & Teams** | Yes | Limited | No | No |
| **Manage System Notices (Announcements)** | Yes | No | No | No |
| **Configure Auth (OIDC/LDAP) & SMTP** | Yes | No | No | No |

---

## 3. Data Isolation Principles

1. **Strict Customer Isolation:** Customers can never view, search, or access tickets, attachments, or histories belonging to other customers.
2. **Internal Note Confidentiality:** Internal notes are strictly segregated