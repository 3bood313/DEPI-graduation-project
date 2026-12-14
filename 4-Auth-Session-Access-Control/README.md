# 4. Auth, Session, Access Control & API

This section covers findings related to authentication and session management mechanisms, access control, and the application's API.

### 4.1 Vulnerable Component (Unsigned JWT)
| Attribute | Value |
| :--- | :--- |
| Severity | Critical |
| CVSS v3.1  | 9.4 |
| CWE | CWE-347: Improper Verification of Cryptographic Signature |
| Status | Open — pending remediation |

**URL:** https://preview.owasp-juice.shop/rest/user/whoami

**Impact:** An attacker can forge JWTs and impersonate any user, including administrative or non-existing accounts.

**Fix:** Disable support for the none algorithm and strictly enforce strong signing algorithms such as RS256 or HS256. Always verify the JWT signature on the server side before trusting any claims.

### 4.2 IDOR - View Basket
| Attribute | Value |
| :--- | :--- |
| Severity | High |
| CVSS v3.1  | 7.5 |
| CWE | CWE-639: Authorization Bypass Through User-Controlled Key |
| Status | Open — pending remediation |

**URL:** https://preview.owasp-juice.shop/#/basket

**Impact:** Disclosure of another customer's basket contents, quantities, and internal identifiers. Exposure of user-linked information that may support further account enumeration or targeted attacks.

**Fix:** Derive the active basket identifier from the authenticated session or JWT instead of accepting it from the client. Enforce object-level authorization on every read operation: verify that basket.

### 4.3 Information Disclosure — Hidden Routes in main.js
| Attribute | Value |
| :--- | :--- |
| Severity | Low |
| CVSS v3.1 | 5.3 |
| CWE | CWE-200: Exposure of Sensitive Information |
| Status | Open — pending remediation |

**URL:** https://preview.owasp-juice.shop/#/

**Impact:** Unauthorized Access: Attackers can use the exposed credentials to log into the application and access the account’s data. Privilege Escalation: If the account is privileged, this could lead to broader system compromise.

**Fix:** Remove all hardcoded credentials and secrets from client-side code (JavaScript, HTML, etc.). Perform authentication and credential verification exclusively on the server side.

### 4.4 Credential Disclosure (Login MC SafeSearch Account)
| Attribute | Value |
| :--- | :--- |
| Severity | Medium |
| CWE | CWE-200 / CWE-522: Insufficiently Protected Credentials |
| Status | Open — pending remediation |

**URL:** https://preview.owaspjuice.shop/#/search?q=OWASP%20Juice%20Shop%20Temporary%20Tatt

**Impact:** Full account takeover – unauthorized access to the victim’s account using legitimate credentials Identity impersonation – the attacker can act as the user within the application Exposure of sensitive account data – order history,…

**Fix:** Enforce strong password policies that reject predictable patterns (dictionary words, common letter-to-number substitutions). Implement Multi-Factor Authentication (MFA) on all user accounts.

### 4.6 Broken Business Logic
| Attribute | Value |
| :--- | :--- |
| Severity | Medium |
| CVSS v3.1 | 6.5 |
| CWE | CWE-840: Business Logic Errors |
| Status | Open — pending remediation |

**URL:** https://preview.owasp-juice.shop/#/basket

**Impact:** An attacker can manipulate the basket to produce a negative total price, potentially resulting in free products or an unintended refund/credit if this value reaches payment processing.

**Fix:** Enforce strict server-side validation on the quantity field for any basket or order update: it must be a positive integer within a sensible minimum and maximum (e.g., 1–100 per item).
