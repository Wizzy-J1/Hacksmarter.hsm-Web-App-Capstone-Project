## Executive Summary
A web application penetration test was conducted on **hacksmarter.hsm** for **HackSmarter Organization** between **14th December, 2026** and **21st December, 2026**. Testing was performed by **Abhulimen Wisdom**.
The assessment covered authentication, authorization, input validation, session management, business logic, API security, and client-side controls. Testing followed the OWASP Testing Guide (WSTG) and OWASP Top 10 frameworks.


The assessment focuses on identifying, validating, documenting, and providing remediation recommendations for common web application security vulnerabilities through manual security testing and supported automated tools.

A total of **24 security observations** were documented during the assessment across several application security  areas.


## Objectives
Identify potential web application security vulnerabilities.
Assess authentication and authorization mechanisms.
Evaluate input validation and session management.
Identify security misconfigurations.
Document findings with supporting evidence.
Provide practical remediation recommendations.


## Assessment Scope
Target domain: **http://hacksmarter.hsm**


## Testing Methodology
The assessment followed an OWASP-based methodology, incorporating manual testing, HTTP request and response analysis, application behavior inspection, and selected automated testing techniques.

The following activities were performed:

1.**Reconnaissance**: Port scanning, identifying open application endpoints, technologies, and exposed resources.

2.**Authentication Testing**: Assessing login, registration, password policies, and account management functionality.

3.**Session Management Testing**: Evaluating session identifiers, cookie attributes, and session handling.

4.**Authorization Testing**: Assessing access restrictions, forced browsing, and object-level authorization.

5.**Input Validation Testing**: Evaluating SQL injection, XSS, and HTML injection.

6.**File Upload Testing**: Reviewing file validation and server-side file handling.

7.**Configuration Testing**: Identifying information disclosure and security misconfigurations.

8.**Business Logic Testing**: Assessing application workflows, product availability, and account modification controls.

9.**Evidence Collection**: Documenting findings using screenshots, HTTP requests, responses, and testing observations.


## Risk Ratings
**Critical (9.0-10.0)**: Authentication bypass, Admin API Key, SQL Injection, Stored XSS, File upload leading to RCE.

**High (7.0-8.9)**: Exposed development/Staging environment, Path traversal.

**Medium (4.0-6.9)**: Exposed CI/CD build log, IDOR with sensitive data, Reflected XSS, Open redirect, Lack of rate limiting, Session fixation.

**Low/Informational (0.1-3.9**): Missing HttpOnly flag, Server disclosure, Information disclosure, Display of generic error, Weak password policy, Session expiration, Email update functionality, Password update functionality, UI bypass, HTML injection


## Tools Used
1.Burp Suite

2.Caido

3.Nmap 

4.Browser Developer Tools


## Disclaimer
This assessment was conducted within an authorized educational capstone environment for cybersecurity learning and portfolio demonstration. 
Sensitive credentials, session tokens, API keys, and confidential information have been removed from published materials.
All testing activities were performed within the designated assessment environment.
