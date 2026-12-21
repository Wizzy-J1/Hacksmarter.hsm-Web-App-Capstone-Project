## Executive Summary
A web application penetration test was conducted on **hacksmarter.hsm** for **HackSmarter Organization** between **14th December, 2026** and **21st December, 2026**. Testing was performed by **Abhulimen Wisdom**.
The assessment covered authentication, authorization, input validation, session management, business logic, API security, and client-side controls. Testing followed the OWASP Testing Guide (WSTG) and OWASP Top 10 frameworks.


The assessment focuses on identifying, validating, documenting, and providing remediation recommendations for common web application security vulnerabilities through manual security testing and supported automated tools.

A total of **21 security observations** were documented during the assessment.


## Objectives
Identify potential web application security vulnerabilities.
Assess authentication and authorization mechanisms.
Evaluate input validation and session management.
Identify security misconfigurations.
Document findings with supporting evidence.
Provide practical remediation recommendations.


## Risk Ratings
**Critical (9.0-10.0)**: Authentication bypass, Admin API Key, SQL Injection, Stored XSS, File upload leading to RCE.

**High (7.0-8.9)**: Path traversal

**Medium (4.0-6.9)**: IDOR with sensitive data, Reflected XSS, Open redirect, Lack of rate limiting, Session fixation.

**Low/Informational (0.1-3.9**): Missing HttpOnly flag, Server disclosure, Information disclosure, Display of generic error, Weak password policy, Session expiration, Email update functionality, Password update functionality, UI bypass, HTML injection

## Assessment 
Target domain: **http://hacksmarter.hsm**


## Tools Used
1.Burp Suite

2.Caido

3.Nmap 

4.Browser Developer Tools
