## Assessment Scope

The assessment was performed against a locally hosted Hospital Management System in a controlled testing environment.

### In-Scope Components
- Authentication and login functionality
- Patient, Doctor and Administrator dashboards
- Appointment booking, modification and cancellation
- Prescription management
- Doctor management functionality
- User-controlled input parameters
- Session management and access control
- HTTP methods and server response behaviour

### Testing Boundaries
- Testing was limited to the local HMS application and the identified test environment.
- No production hospital systems were assessed.
- Denial-of-service testing and social engineering were not performed.
- Testing of external third-party services was not included.

All testing was intended for educational purposes within the local lab environment.

## Testing Methodology

The assessment followed a structured manual web application security testing approach.

1. **Application Reconnaissance:** Reviewed application pages, available functionalities, and user roles.
2. **Authentication Testing:** Examined login functionality and authentication handling.
3. **Authorisation Testing:** Compared access permissions across Patient, Doctor, and Administrator accounts.
4. **Input Validation Testing:** Evaluated user-controlled parameters for SQL Injection and XSS.
5. **Session Management Testing:** Examined session handling and access to protected pages after logout.
6. **Business Logic Testing:** Tested appointment scheduling, doctor-specialisation relationships and administrative operations.
7. **Security Configuration Review:** Reviewed HTTP methods, response headers, directory exposure and diagnostic information.
8. **Reporting:** Documented observations, impact, severity, CWE mapping and remediation recommendations.

Used Burp Suite Proxy and Repeater to inspect and modify selected HTTP requests in the local testing environment.
## Key Security Findings

The assessment identified security weaknesses across several areas:

| Security Area | Testing Performed |
|---|---|
| SQL Injection | Authentication, search and record-related parameters |
| Broken Access Control | Unauthorised role and function access |
| IDOR | Access to other users' records and administrative objects |
| Cross-Site Scripting | Reflected and stored XSS testing |
| CSRF | Testing of administrative state-changing actions |
| Session Management | Session invalidation and protected-page access |
| Security Misconfiguration | Directory listing, HTTP methods and diagnostic exposure |
| Business Logic | Appointment and doctor-management validation |

Refer to the sanitised findings tracker and portfolio report for the detailed assessment results.
