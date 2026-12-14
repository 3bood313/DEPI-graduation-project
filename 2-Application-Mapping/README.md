# 2. Application Mapping and Test Planning

## 2.1 Application Map

Burp Suite's Spider and manual Site Map construction (browsing the entire application with the proxy enabled) were used to build a complete map of the application's routes and API endpoints. Key discovered paths include:

•	/#/login , /#/register , /#/forgot-password — authentication pages.

•	/rest/user/login — the login endpoint (POST).

•	/api/Users/ — user management via the REST API.

•	/rest/products/search?q= — the product search function.

•	/#/basket and /rest/basket/{id} — the shopping basket.

•	/rest/user/whoami — current session information.

•	/#/complain and /file-upload — complaint submission and file uploads.

•	/ftp/ and /encryptionkeys/ — exposed file paths.

•	/main.js — the main front-end JavaScript bundle (contains hidden routes).

## 2.2 Request and Response Analysis

All traffic was routed through the Burp Proxy (port 8080) to capture and analyze every request and response between the browser and the server. It was observed that the application relies on JSON for most of its REST API communication, and that most sensitive requests (login, search, basket) carry no explicit CSRF token protection, while security headers such as Content-Security-Policy and X-Frame-Options are not adequately enforced.

## 2.3 Authentication and Session Flow

Juice Shop relies on JSON Web Tokens (JWT) to manage user sessions, rather than traditional session cookies. On a successful login via /rest/user/login, the server returns a token that is stored in LocalStorage and subsequently sent with every follow-up request in the Authorization: Bearer <token> header.
•	There is no periodic token rotation.
•	The token's validity period is relatively long, with no effective revocation mechanism upon logout.
•	The signature itself was found to be tamperable, as detailed in Section 4.1.

## 2.4 Test Plan

Based on the application map, a test plan was built around the OWASP Top 10 (2021) categories.

| Category | Targeted Entry Points | Tooling |
| :--- | :--- | :--- |
| Injection (SQLi / XSS) | Login, Search, Registration, Reviews | Burp Repeater, sqlmap |
| Broken Authentication | Login, JWT, Password Reset | Burp Repeater, jwt_tool |
| Broken Access Control | Basket API, Admin endpoints | Burp Repeater, Autorize |
| Security Misconfiguration | main.js, HTTP Headers, /ftp | Burp Scanner, DevTools |
| Insecure Design / Business Logic | Checkout, Coupons, File Upload | Manual Testing |

Priority was given to testing the authentication mechanism and input validation first, given their direct influence on the rest of the application, before moving on to access control and business logic testing.
