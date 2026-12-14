# 3. Input-Based Vulnerabilities

This section covers vulnerabilities arising from insufficient validation of user-supplied input, including SQL Injection, both types of Cross-Site Scripting, CSRF, and unrestricted file upload.

### 3.1 SQL Injection – In-Band SQLi (Authentication Bypass)
| Attribute | Value |
| :--- | :--- |
| Severity | Critical |
| CWE | CWE-89: SQL Injection |
| Status | Open — pending remediation |

**Impact:** Complete authentication bypass — attacker can log in as any user, including administrators, without valid credentials. Full disclosure of all user data accessible after authentication (PII, order history, admin panels).

**Fix:** Use parameterized queries or an ORM with built-in query parameterization for all database access involving user input. Never concatenate or interpolate raw user input into SQL statements.

### 3.2 SQL Injection – UNION-based
| Attribute | Value |
| :--- | :--- |
| Severity | Critical |
| CWE | CWE-89: SQL Injection |
| Status | Open — pending remediation |

**Impact:** Data Breach & Extraction: Full read access to the database, including tables never exposed through the application’s normal functionality.

**Fix:** Use parameterized queries (prepared statements) for all database access — never concatenate user input into SQL strings.

### 3.3 Reflected XSS in Search Functionality
| Attribute | Value |
| :--- | :--- |
| Severity | Medium |
| CVSS v3.1 | 6.1 |
| CWE | CWE-79: Cross-Site Scripting |
| Status | Open — pending remediation |

**URL:** https://preview.owasp-juice.shop/#/search?q=%3Ciframe%20src%3D%22javascript:alert('DEPI')%22%3E

**Impact:** Attacker can run malicious scripts in the victim’s browser just by sending them a link with the payload in the search parameter. Possible theft of session cookies or tokens, leading to account takeover.

**Fix:** Encode or sanitize all user input before displaying it on the page. Use the framework’s built-in safe binding (such as Angular’s default text interpolation) instead of methods that render raw HTML.

### 3.4 Stored XSS via User Registration

| Attribute | Value |
| :--- | :--- |
| Severity | High |
| CVSS v3.1 | 8.0 |
| CWE | CWE-79: Cross-Site Scripting |
| Status | Open — pending remediation |

**URL:** https://preview.owasp-juice.shop/#/register

**Impact:** Any user can inject code that executes automatically in another user’s or an admin’s browser, with no need to trick them into clicking a link.

**Fix:** Validate and sanitize all user input at the point of registration (reject or strip HTML/script tags from fields like email and name).

### 3.5 Cross-Site Request Forgery (CSRF)
| Attribute | Value |
| :--- | :--- |
| Severity | Medium |
| CVSS v3.1 | 6.5 |
| CWE | CWE-352: Cross-Site Request Forgery |
| Status | Open — pending remediation |

**URL:** https://preview.owasp-juice.shop/profile

**Impact:** An attacker can change profile data of any logged-in user, including privileged accounts such as admin, without their knowledge, beyond the victim visiting a malicious page or link.

**Fix:** Implement anti-CSRF tokens (synchronizer token pattern) on all state-changing requests: generated per session, unpredictable, and validated server-side on every POST/PUT/DELETE.

### 3.6 Unrestricted File Upload (Size & Type Bypass)
| Attribute | Value |
| :--- | :--- |
| Severity | High |
| CVSS v3.1 | 8.0 |
| CWE | CWE-434: Unrestricted Upload of File with Dangerous Type |
| Status | Open — pending remediation |

**URL:** https://preview.owasp-juice.shop/#/complain

**Impact:** Attackers can bypass the intended file type restriction and upload files of any extension, including potentially executable or malicious files.

**Fix:** Enforce file extension and content-type validation on the server side, not only in client-side JavaScript. Verify the actual file content (e.g.
