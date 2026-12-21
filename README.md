## Executive Summary
A web application penetration test was conducted on **hacksmarter.hsm** for **HackSmarter Organization** between 14th December, 2026 and 21st December, 2026. Testing was performed by **Abhulimen Wisdom**.
The assessment covered authentication, authorization, input validation, session management, business logic, API security, and client-side controls. Testing followed the OWASP Testing Guide v4 and OWASP Top 10 frameworks.


The assessment focuses on identifying, validating, documenting, and providing remediation recommendations for common web application security vulnerabilities through manual approaches.


## Objectives
Identify potential web application security vulnerabilities.
Assess authentication and authorization mechanisms.
Evaluate input validation and session management.
Identify security misconfigurations.
Document findings with supporting evidence.
Provide practical remediation recommendations.


## ID	Vulnerability	OWASP Category	Severity
W-001	Missing HttpOnly Cookie Attribute	A05 - Security Misconfiguration	Informational
W-002	Apache Server Version Disclosure	A05 - Security Misconfiguration	Low
W-003	Development Environment Information Disclosure	A05 - Security Misconfiguration	Low
W-004	Session Fixation	A07 - Identification and Authentication Failures	Medium
W-005	User Enumeration	A07 - Identification and Authentication Failures	Informational
W-006	Weak Password Policy	A07 - Identification and Authentication Failures	Low
W-007	Mass Registration and Lack of Rate Limiting	A07 - Identification and Authentication Failures	Medium
W-008	Forced Browsing / Broken Access Control	A01 - Broken Access Control	Critical*
W-009	Session Management Weakness	A07 - Identification and Authentication Failures	Low
W-010	Email Change Without Current Email Verification	A07 - Identification and Authentication Failures	Low
W-011	Password Change Without Current Password Verification	A07 - Identification and Authentication Failures	Low
W-012	API Key Exposure Through URL Query String	A02 - Cryptographic Failures	Critical*
W-013	Open Redirect	A01 - Broken Access Control	Medium
W-014	Error-Based SQL Injection	A03 - Injection	Critical*
W-015	Client-Side Restriction Bypass	A01 - Broken Access Control	Low
W-016	Stored Cross-Site Scripting (XSS)	A03 - Injection	Critical*
W-017	Reflected Cross-Site Scripting (XSS)	A03 - Injection	Medium
W-018	Path Traversal	A01 - Broken Access Control	High
W-019	HTML Injection	A03 - Injection	Low
W-020	Insecure File Upload Leading to Remote Code Execution	A05 - Security Misconfiguration	Critical*
W-021	Insecure Direct Object Reference (IDOR)	A01 - Broken Access Control	Medium

## Risk Ratings
**Critical (9.0-10.0)**: Authentication bypass, Admin API Key, SQL Injection, Stored XSS, File upload leading to RCE.

**High (7.0-8.9)**: Path traversal

**Medium (4.0-6.9)**: IDOR with sensitive data, Reflected XSS, Open redirect, Lack of rate limiting, Session fixation.

**Low/Informational (0.1-3.9**): Missing HttpOnly flag, Server disclosure, Information disclosure, Display of generic error, Weak password policy, Session expiration, Email update functionality, Password update functionality, UI bypass, HTML injection

## Testing  Scope and Methodology
Target domain: **http://hacksmarter.hsm**


## Tools Used
1.Burp Suite

2.Caido

3.Nmap 

4.Browser Developer Tools
