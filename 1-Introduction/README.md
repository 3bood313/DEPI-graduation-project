# 1. Introduction

## 1.1 About the Application

OWASP Juice Shop is a practice online store built with Node.js, Express, and Angular. It was created by the OWASP project on purpose to include common security flaws from the OWASP Top 10, giving learners a safe and legal place to practice penetration testing.
The site works just like a real e-commerce store. It includes login and sign-up pages, product lists, a shopping basket, a search bar, customer reviews, an admin panel, and file uploads for profile photos and complaints. This makes it a great target for practicing real-world attacks.


## 1.2 Description

This test was done as a grey-box web application penetration test on OWASP Juice Shop. Testing started first as a regular visitor without an account, and then continued as a logged-in user. The main goal was to find and document security flaws that could let an attacker bypass login, view other users' data, run harmful code in the browser, or abuse the site's features.
The main tool used during the test was Burp Suite to intercept, inspect, and modify HTTP requests and responses.


## 1.3 Assessment Overview

| Item | Detail |
| :--- | :--- |
| Application Name | OWASP Juice Shop |
| Assessment Type | Web Application Penetration Test (Grey-Box) |
| Testing Start Date | 10-10-2026 |
| Testing End Date | 10-11-2026 |
| Primary Tooling | Burp Suite + sqlmap |
| Number of Findings | 11 |
| Highest Severity Identified | Critical |

## 1.4 Executive Overview

During this test, 11 security issues of different risk levels were found in OWASP Juice Shop. These range from critical flaws that allow a full login bypass and access to private data, to high-risk issues that let attackers run harmful JavaScript in other users' browsers (XSS), as well as medium and low-risk issues related to data leaks and business logic.

The most important findings include bypassing the login page using SQL Injection without a password, pulling the entire user database (including password hashes) using UNION-based SQL Injection, finding both Reflected and Stored XSS, and exploiting weak JWT tokens (using the "none" algorithm) to act as an Admin.
We strongly recommend fixing all Critical and High issues right away before going live, because they directly put customer data and system safety at risk.


## 1.5 Severity Classification

| Rating | Description | Approximate CVSS v3.1 Range |
| :--- | :--- | :--- |
| Critical | Allows full system/data compromise or a complete authentication bypass | 9.0 – 10.0 |
| High | Significant impact on confidentiality/integrity, but may require minor additional conditions | 7.0 – 8.9 |
| Medium | Limited impact, or requires user interaction or pre-existing privileges | 4.0 – 6.9 |
| Low | Minor impact on overall application security | 0.1 – 3.9 |
| Info | Observation that is not a direct risk but relates to best practice | 0.0 |


## 1.6 Vulnerability Overview

| # | Finding | Category (OWASP Top 10) | Severity | Page |
| :--- | :--- | :--- | :--- | :--- |
| 3.1 | SQL Injection – Auth Bypass | A03:2021 – Injection | Critical | 16 |
| 3.2 | SQL Injection – UNION-based | A03:2021 – Injection | Critical | 18 |
| 3.3 | Reflected XSS | A03:2021 – Injection | High | 23 |
| 3.4 | Stored XSS via Registration | A03:2021 – Injection | High | 25 |
| 3.5 | CSRF | A01:2021 – Broken Access Control | Medium | 27 |
| 3.6 | Unrestricted File Upload | A04:2021 – Insecure Design | High | 31 |
| 4.1 | Unsigned/Weak JWT | A02:2021 – Cryptographic Failures | Critical | 44 |
| 4.2 | IDOR – View Basket | A01:2021 – Broken Access Control | High | 46 |
| 4.3 | Info Disclosure – main.js | A05:2021 – Security Misconfiguration | Low | 48 |
| 4.4 | Credential Disclosure | A02:2021 – Cryptographic Failures | Medium | 52 |
| 4.6 | Broken Business Logic | A04:2021 – Insecure Design | Medium | 60 |

## 1.7 Scope

- **Target:** OWASP Juice Shop (local deployment)
- **URL:** https://preview.owasp-juice.shop
- **Testing type:** Black-box / Manual
- **Allowed techniques:** Web vulnerability scanning, manual exploitation, injection attacks, enumeration
- **Tools:** Burp Suite Community, Dirsearch, Browser Developer Tools

## 1.8 Methodology

The test followed a clear step-by-step process based on the Penetration Testing Execution Standard (PTES) and the OWASP Testing Guide v4:

1. Reconnaissance: Learning how the application works and what technologies it uses.
2. Application Mapping: Finding all pages, features, and API endpoints using Burp Suite.
3. Attack Surface Analysis: Spotting input fields and parameters that can be tested and modified.
4. Manual & Automated Testing: Trying different attack scenarios based on the OWASP Top 10.
5. Exploitation & Validation: Confirming each flaw actually works by creating a clear Proof of Concept (PoC).
6. Reporting: Writing down each finding with reproduction steps, screenshots, impact, and how to fix it.

