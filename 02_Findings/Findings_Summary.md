# HMS VAPT – Findings Summary

## 1. SQL Injection

**Description:** User-controlled parameters were found to influence database queries in selected application functions.

**Potential Impact:** Authentication bypass, unauthorised data access or unauthorised modification of records, depending on the affected function.

**Recommended Remediation:**
- Use parameterised SQL queries.
- Avoid dynamic query construction using untrusted input.
- Apply server-side validation.
- Review database permissions.

## 2. Broken Access Control and IDOR

**Description:** Testing identified access-control weaknesses involving protected pages and records associated with other user accounts.

**Potential Impact:** Unauthorised access to sensitive application records or functions.

**Recommended Remediation:**
- Enforce server-side role-based access control.
- Verify object ownership on every relevant request.
- Deny unauthorised operations by default.

## 3. Cross-Site Scripting (XSS)

**Description:** Reflected and stored XSS behaviours were identified in selected input and output locations.

**Potential Impact:** Untrusted JavaScript execution in a user's browser.

**Recommended Remediation:**
- Apply context-aware output encoding.
- Validate input appropriately.
- Use safe rendering methods.
- Configure appropriate Content Security Policy controls.

## 4. Cross-Site Request Forgery (CSRF)

**Description:** Selected administrative operations accepted requests without adequate CSRF protection.

**Potential Impact:** Unwanted state-changing actions through an authenticated user's browser.

**Recommended Remediation:**
- Implement server-validated CSRF tokens.
- Configure secure cookie attributes.
- Validate request origin where appropriate.

## 5. Session Management

**Description:** Testing identified weaknesses in session invalidation and access to protected pages.

**Recommended Remediation:**
- Invalidate sessions server-side during logout.
- Regenerate session identifiers after authentication.
- Apply appropriate cookie security attributes.

## 6. Security Misconfiguration and Information Disclosure

**Description:** Testing covered directory listing, HTTP TRACE, server information and diagnostic page exposure.

**Recommended Remediation:**
- Disable unnecessary HTTP methods.
- Restrict diagnostic endpoints.
- Disable directory indexing where unnecessary.
- Suppress detailed errors from users.
