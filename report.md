## Objective and Scope
Here, credentials were given both as a low-level user (User) and high-level user (Admin) to access the web app and test its functionalities. This is just the ROE.

<img width="1021" height="641" alt="image" src="https://github.com/user-attachments/assets/6f3becf0-58d8-4bf9-8f14-05bc68b6c18c" />



Pinged the IP to check for connectivity, and the host is successfully up. I then added the domain name to my **/etc/host** file so that it resolves whenever i type it.

<img width="583" height="183" alt="image" src="https://github.com/user-attachments/assets/79a8036c-ca4b-4403-8a6c-ddf87c8bf3b6" />



## Reconnaissance / Footprinting
Performed port scanning using rustscan on the IP and discovered only ports 22 and 80 are open. I also noticed that the HttpOnly flag was not set on the application's cookies. This is a security misconfiguration that could allow client-side scripts to access sensitive cookie information, potentially increasing the impact of a Cross-Site Scripting (XSS) attack.

<img width="914" height="712" alt="image" src="https://github.com/user-attachments/assets/0248fa95-472f-493b-969f-ef4091a34a48" />




I used curl to fingerprint the application and discovered that it exposes its underlying server version. This is a Server Version Disclosure vulnerability.

<img width="548" height="198" alt="image" src="https://github.com/user-attachments/assets/2de2ee8b-842c-4958-bc82-c6b911422a1e" />



I also used Wappalyzer as an alternative tool to fingerprint the application. The scan revealed the server name and version, the underlying operating system (Debian-based), and the programming language used to build the application (PHP).

<img width="1911" height="843" alt="image" src="https://github.com/user-attachments/assets/5d7a04f4-3da3-412b-94f6-f7bae2b00601" />



Performed directory brute forcing to uncover hidden directories and found some using dirsearch.

<img width="876" height="722" alt="image" src="https://github.com/user-attachments/assets/0465057f-9601-4220-95a3-b58077cb8c9f" />



Visiting the /test directory, i found this:

<img width="953" height="378" alt="image" src="https://github.com/user-attachments/assets/40581584-9bef-4230-b30b-2492fbb86793" />


## 1.Information disclosure (Exposed CI/CD Build log)
Clicking the build_log.txt directory, i discovered a Github actions build log which is publicly accessible under a /test directory on the production server. The log discloses internal deployment details, including commit metadata, author identity server file paths and the existence of additional, previously unknown domain.


## Steps to Reproduce
1. Navigate to http://hacksmarter.hsm/test/build_log.txt

2. Observe the full build log contents


## Supporting Evidence

<img width="729" height="507" alt="image" src="https://github.com/user-attachments/assets/f1b52771-7254-49fe-99f7-dfb1e5a01da1" />


## Business Impact
1. Reveals internal server file structure (/var/www/hacksmarter.hsm)

2. Leaks a developer username (dev-team), useful for credential or phishing attacks

3. Discloses an undocumented subdomain (dev.hacksmarker.hsm), thus expanding the attack surface and potentially exposing a less-hardened development environment.


## Remediation
1. Remove the **/test** directory and all build artifacts from the production web root.

2. Ensure CI/CD logs are never copied into deployed directories.

3. Restrict or VPN-gate access to any development subdomains.



## 2.Information disclosure (Exposed .gitignore file)
The **.gitignore** file is publicly accessible at **/.gitignore**, revealing internal directory structure and file handling logic that should not be exposed to unathenticated users.





## Vulnerability Reports
 
 Vulnerability Title

[Enter vulnerability name]


## Description


[Briefly describe the vulnerability discovered.]


## Steps to Reproduce
Navigate to [URL].
Log in or perform the necessary action.
Click on [specific page or feature].
Perform [specific action].
Observe the vulnerability.


## Supporting Evidence
Screenshot 1: Initial Observation

Screenshot 2: Vulnerability Demonstration

!Screenshot 2


## Business Impact
Confidentiality: [Explain potential data exposure.]
Integrity: [Explain potential unauthorized modification.]
Availability: [Explain potential service disruption.]
Business Risk: [Explain financial, operational, or reputational consequences.]


## Remediation
[Recommended security fix.]
[Additional security control.]
[Testing required to confirm the fix.]
