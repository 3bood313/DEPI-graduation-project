# 2. Application Mapping and Test Planning

## 2.1 Application Map

OWASP Juice Shop is a Single Page Application (SPA) powered by Angular on the frontend, communicating asynchronously with a Node.js/Express REST API backend and an SQLite database.

**Public / unauthenticated surface**

- Product catalog and search interface
- User authentication and account registration
- Security-question-based account recovery
- Public information, customer feedback and photo wall
- Exposed static file directory with legal documents, quarantine files and `.bak` backup archives

**Authenticated customer surface**

- Shopping cart management
- Multi-step checkout workflow
- Order history and live order tracking
- Profile management, avatar upload and username update
- Complaint submission with file upload, plus an interactive chatbot
- Paid subscription upgrade endpoint

**Administrative and hidden surface** (discovered via `main.js` and directory enumeration)

- Admin dashboard for users and customer feedback
- Financial and order accounting overview
- Challenge tracking interface
- Hidden Web3 experimental route
- System telemetry and application configuration endpoints

## 2.2 Request and Response Analysis

Traffic interception through Burp Suite showed three architectural behaviours:

- **JSON over REST:** almost every state-changing operation and data query relies on JSON payloads.
- **Client-side trust reliance:** the Angular frontend enforces UI-level restrictions (hiding admin routes, disabling negative quantities, validating file extensions), while the backend frequently fails to re-validate them server-side.
- **Verbose error handling:** malformed input such as a single quote in login or search returns raw SQLite error messages and stack traces, exposing query structure and internal file paths.

## 2.3 Authentication and Session Flow

1. The client submits email and password via `POST /rest/user/login`.
2. On success (or SQL injection bypass) the server returns a JWT with the user's basket ID and email.
3. The frontend stores the JWT in browser storage and sets a matching cookie.
4. Protected endpoints authorise requests from the `Authorization` header.
5. Weaknesses found in the flow:
   - Signature verification does not reject algorithm downgrade (`none`) and uses weak signing secrets.
   - Tokens stay valid server-side after logout, with no server-side revocation or blacklisting.
   - Sensitive attributes can be injected during registration or profile updates through improper JSON parameter handling.

## 2.4 Test Plan

Testing was organised into six functional verification modules.

| # | Module | Target endpoints | Key attack vectors |
|---|---|---|---|
| 1 | Reconnaissance & Info Disclosure | `main.js`, `/ftp`, `/api`, `/rest` | Hidden SPA routes, JavaScript bundle analysis, directory traversal and Null Byte (`%2500`) bypass on `/ftp` |
| 2 | Authentication & Session Management | `/rest/user/login`, `/api/Users`, `/rest/2fa` | SQLi auth bypass, credential brute-forcing, password reset via OSINT and security questions, JWT tampering, 2FA bypass |
| 3 | Authorization & Access Control | `/rest/basket/:id`, `/api/Users/:id`, `/#/administration` | Horizontal and vertical IDOR, forced browsing to admin routes, privilege escalation via duplicate JSON keys |
| 4 | Input Validation & Injection | `/rest/products/search`, `/api/Feedbacks`, `/profile` | UNION-based and blind SQLi, DOM/Stored/Reflected XSS, SSTI, HTTP parameter pollution |
| 5 | File Handling & Server-Side Flaws | `/file-upload`, `/profile/image/url`, `/rest/track-order` | Unrestricted file upload (extension/MIME bypass), XXE via XML upload, SSRF via profile avatar URL |
| 6 | Business Logic & Client Controls | `/api/BasketItems`, `/rest/deluxemembership`, `/rest/captcha` | Negative item quantities, coupon forging and reuse, Deluxe membership payment bypass, CSRF on profile and password endpoints |
