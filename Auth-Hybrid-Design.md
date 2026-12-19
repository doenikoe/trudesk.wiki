# Hybrid Authentication & RBAC Design

## 1. Design Principles

1. **Zero Vendor Lock-in:** Authentication is never hardcoded to a specific external provider.
2. **Self-Contained Default:** User can operate immediately on day one using local email/password credentials stored in PostgreSQL.
3. **Decoupled Authorization (RBAC):** Identity providers only verify *who* the user is. Roles, groups, teams, and ticket permissions live strictly inside the application's own PostgreSQL database.

---

## 2. Supported Authentication Modes

### A. Local Auth (Enabled by Default)
* **Libraries:** `golang.org/x/crypto/bcrypt` (or `argon2id`) for password hashing + secure HTTP-only cookie sessions (or `golang-jwt/jwt/v5` if API tokens are needed).
* **Capabilities:**
  * Standard email/password sign-in and sign-out.
  * Admin-managed user provisioning and account deactivation.
  * Self-service password reset via SMTP email tokens (time-limited & single-use).

### B. Generic OIDC / SSO (Optional)
* **Libraries:** `coreos/go-oidc/v3` + `golang.org/x/oauth2`.
* **Compatibility:** Works with any standard OpenID Connect provider—including **Casdoor** (self-hosted or managed), **Keycloak**, **Google Workspace**, **Microsoft Entra ID (Azure AD)**, and **Okta**.
* **Account Linking:** Matches the authenticated user's verified `email` or `sub` (`external_subject_id`) to the local `users` table to resolve their RBAC role.

### C. LDAP / Active Directory (Optional)
* **Library:** `go-ldap/ldap/v3`.
* **Use Case:** Enterprise user requiring direct bind authentication against an internal corporate directory.

---

## 3. Environment Variable Configuration

All authentication modes are toggled cleanly at deployment time via `.env` without changing application code:

```env
# Local Authentication (Default: true)
AUTH_LOCAL_ENABLED=true
SESSION_SECRET=change-this-to-a-strong-random-string
SESSION_COOKIE_SECURE=true

# Optional Generic OIDC / SSO (Casdoor, Keycloak, Google, Entra ID, etc.)
AUTH_OIDC_ENABLED=false
OIDC_PROVIDER_NAME="Company SSO"
OIDC_ISSUER_URL=
OIDC_CLIENT_ID=
OIDC_CLIENT_SECRET=
OIDC_REDIRECT_URL=

# Optional LDAP / Active Directory
AUTH_LDAP_ENABLED