## Objective and Scope
Here, credentials were given both as a low-level user (User) and high-level user (Admin) to access the web app and test its functionalities. This is just the ROE.

<img width="1021" height="641" alt="image" src="https://github.com/user-attachments/assets/6f3becf0-58d8-4bf9-8f14-05bc68b6c18c" />



Pinged the IP to check for connectivity, and the host is successfully up. I then added the domain name to my **/etc/host** file so that it resolves whenever i type it.

<img width="583" height="183" alt="image" src="https://github.com/user-attachments/assets/79a8036c-ca4b-4403-8a6c-ddf87c8bf3b6" />



## 1.Reconnaissance / Footprinting
Performed port scanning using rustscan on the IP and discovered only ports 22 and 80 are open. I also noticed that the HttpOnly flag was not set on the application's cookies. This is a security misconfiguration that could allow client-side scripts to access sensitive cookie information, potentially increasing the impact of a Cross-Site Scripting (XSS) attack.

<img width="914" height="712" alt="image" src="https://github.com/user-attachments/assets/0248fa95-472f-493b-969f-ef4091a34a48" />


## 2. Server Version disclosire
I used curl to fingerprint the application and discovered that it exposes its underlying server version. This is a Server Version Disclosure vulnerability.

<img width="548" height="198" alt="image" src="https://github.com/user-attachments/assets/2de2ee8b-842c-4958-bc82-c6b911422a1e" />



I also used Wappalyzer as an alternative tool to fingerprint the application. The scan revealed the server name and version, the underlying operating system (Debian-based), and the programming language used to build the application (PHP).

<img width="1911" height="843" alt="image" src="https://github.com/user-attachments/assets/5d7a04f4-3da3-412b-94f6-f7bae2b00601" />



Performed directory brute forcing to uncover hidden directories and found some using dirsearch.

<img width="876" height="722" alt="image" src="https://github.com/user-attachments/assets/0465057f-9601-4220-95a3-b58077cb8c9f" />



Visiting the /test directory, i found this:

<img width="953" height="378" alt="image" src="https://github.com/user-attachments/assets/40581584-9bef-4230-b30b-2492fbb86793" />


## 3.Information disclosure (Exposed CI/CD Build log)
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



## 4.Information disclosure (Exposed .gitignore file)
The **.gitignore** file is publicly accessible at **/.gitignore**, revealing internal directory structure and file handling logic that should not be exposed to unathenticated users.


## Steps to Reproduce
1. Navigate to http://hacksmarter.hsm/.gitignore

2. Observe the file contents are returned directly by the server


## Supporting Evidence

<img width="862" height="353" alt="image" src="https://github.com/user-attachments/assets/a7c1a460-f8d7-4e11-ae24-47b2d4da8abd" />


## Business Impact
1. Attackers can map out application structure and potentially discover an exposed ./git directory, which could leak full source code and secrets if present.


## Remediation
1. Configure the web server to deny access to dotfiles (.git, .gitignore, .env, etc)

2. Confirm ./git itself is not publicly accessible.




## Used Vhost fuzzer tool to fuzz and discovered a consistent size in the result, so i will be filtering it out. Filtered out the size which generates much noise and discovered a possible subdomain which is dev, then i added it to my /etc/host for proper DNS resolving


<img width="1090" height="515" alt="image" src="https://github.com/user-attachments/assets/52c71bf5-bc5f-45f3-8dc0-71959f1ab367" />


<img width="434" height="38" alt="image" src="https://github.com/user-attachments/assets/4dc871c9-d893-4a73-b6b7-895a2cc94d59" />



## 4. Exposed Development/Staging environment
The subdomain dev.hacksmarter.hsm a publicly accessible development dashboard for the HackSmarter application.The environment explicitly warns against uploading real PII, confirming it is a non-production staging system, yet it is internet-facing with **Debug Mode** and **Display Errors** both enabled. These output the full **phpinfo()** page, exposing PHP version, server OS/kernel details, vuild configuration, internal file system path, etc.


## Steps to Reproduce
1. Add dev.hacksmarter.hsm to /etc/hosts file poitning to the target IP

2. Navigate to http://dev.hacksmarter.hsm

3. Observe the **Development dashboard** , debug banner and developer notes

4. Click the phpinfo() and observe the full PHP configuration table.


## Supporting Evidence
<img width="1279" height="718" alt="image" src="https://github.com/user-attachments/assets/52344c38-87de-451a-a212-427b71ad5c76" />

<img width="1912" height="841" alt="image" src="https://github.com/user-attachments/assets/f574d910-c67c-4107-b434-0fb5c15d98c8" />


## Business Impact
1. Debug errors can leak file paths and internal logic

2. The checkout "Region Locking" note hints at a client-side bypass, worth testing directly.

3. Confirm a SysAdmin account and internal naming, useful for phishing

4. phpinfo() pins down the exact PHP/kernel version, narrowing CVE search, and leaks config paths


## Remediation
1. Restrict the dev/staging subdomain to internal networks or VPN only

2. Disable **Debug Mode** and **Display Errors** outside local environment

3. Remove **info.php** and all other debug tooling from any public-facing build.



## 5.Session Fixation Vulnerability
A Session Fixation vulnerability was identified in the application. The application does not properly invalidate or regenerate session identifiers during authentication. This could allow an attacker to trick a victim into using a session identifier known to the attacker, potentially allowing the attacker to gain unauthorized access to the victim's authenticated session.


## Steps to Reproduce
1.Navigate to the application URL in your browser.

2.Inspect the application's session cookie before authentication via caido.

3.Authenticate using valid test credentials.

4.Inspect the session cookie after successful authentication.

5.Observe whether the session identifier remains unchanged after authentication


## Supporting Evidence
<img width="1912" height="876" alt="image" src="https://github.com/user-attachments/assets/251eb3e6-32db-4682-878e-915b8985d09d" />

<img width="1908" height="877" alt="image" src="https://github.com/user-attachments/assets/1e1ae140-e185-4748-99ca-5d62f5042fd7" />


## Business Impact
1.**Confidentiality**: Attackers could gain unauthorized access to victims' authenticated sessions and view sensitive information.

2.**Integrity**: Attackers could perform unauthorized actions on behalf of legitimate users, including modifying account information.

3.**Availability**: Compromised sessions could be used to disrupt users' access to their accounts.

4.**Business Risk**: Successful exploitation could lead to account compromise, data breaches, financial losses, and reputational damage.


## Remediation
1.Regenerate the session identifier immediately after successful authentication to prevent session fixation.

2.Invalidate the previous session identifier when a user logs in or changes their privilege level.

3.Implement secure session management practices, including appropriate session expiration and logout handling.

4.Configure session cookies with the Secure, HttpOnly, and appropriate SameSite attributes.

5.Test the authentication process to confirm that session identifiers change after login and that previously issued identifiers can no longer access the authenticated session.



## 6.Username Enumeration Vulnerability
During testing, I attempted to register using an existing username (wisdom). The application revealed that the username was already registered, allowing attackers to identify valid usernames through the registration process.




## Steps to Reproduce
1.Create an account with username "wisdom"

2.Navigate to the application's registration page.

3.Attempt to register a new user with a different email and password.

4.Fill in the remaining required registration details.

5.Submit the registration form.

6.Observe the response revealing that the username already exists.


## Supporting Evidence
<img width="1918" height="850" alt="image" src="https://github.com/user-attachments/assets/bc0c338d-a3fd-4b41-a01e-6fbf948966f1" />

<img width="954" height="835" alt="image" src="https://github.com/user-attachments/assets/6d595add-8ec7-4991-a9f3-f9e49470a274" />

<img width="947" height="841" alt="image" src="https://github.com/user-attachments/assets/df2cbc87-2b7c-40ec-bf8c-1fe5956686d1" />



## Business Impact
1.Exposes registered usernames, making it easier to identify existing accounts.

2.It could support targeted account attacks, potentially leading to unauthorized account access.

3.Compromised accounts could be misused or disrupted.

4.May increase the risk of account compromise, phishing attempts, and loss of user trust.

## Remediation
1.Use consistent, generic error messages during registration to avoid revealing whether a username exists.

2.Apply rate limiting to registration attempts to prevent automated username enumeration.

3.Monitor and flag repeated registration attempts involving different usernames.

4.Review other authentication and account recovery responses to ensure they do not disclose registered usernames.



## 7. Weak Password Policy Vulnerability
During testing, I found that the application accepted a single-character password and returned a successful response. It also accepted weak passwords such as password2, indicating that proper password strength requirements are not enforced


## Steps to Reproduce
1.Navigate to the registration page and attempt to create a new user account.

2.Intercept the registration request using Burp Suite.

3.Send the request to Repeater and modify the username and password.

4.Replace the password with a single character.

5.Forward the request and observe that the server returns a 200 OK response, accepting the weak password


## Supporting Evidence
<img width="953" height="812" alt="image" src="https://github.com/user-attachments/assets/407baaaf-1b73-4c38-ac25-412c0b8972c9" />

<img width="1264" height="755" alt="image" src="https://github.com/user-attachments/assets/b07a6675-b8f9-4190-bd60-dd3b0afdf734" />

<img width="1276" height="760" alt="image" src="https://github.com/user-attachments/assets/7afebc3d-e7a5-44db-a258-26e94cc9daa4" />


## Business Impact
1.Weak passwords make user accounts easier to compromise, potentially exposing sensitive information.

2.Attackers could gain access to accounts and make unauthorized changes.

3.Compromised accounts could be locked out or misused, disrupting legitimate users.

4.Increases the risk of account takeovers, data breaches, financial losses, and reputational damage.


## Remediation
1.Enforce a minimum password length of at least 12 characters.

2.Reject commonly used, weak, and easily guessable passwords.

3.Implement server-side password strength validation to prevent weak passwords from being accepted.

4.Encourage the use of unique passwords and support multi-factor authentication (MFA).



## 8. Mass registration/ Rate limitingvulnerability
During testing, I assessed the registration form for missing rate limiting by submitting multiple registration attempts using valid account details. The responses also revealed that the application could disclose existing usernames, making username enumeration possible.


## Steps to Reproduce
1.Submit a registration request using valid account details and observe the application's response.

2.Intercept the request and send it to Burp Suite Intruder to test for username enumeration and missing rate limiting.

3.Use a username wordlist (names1.txt) to test multiple registration attempts.

4.Observe that the application returns hundreds of 200 OK responses without enforcing rate limits. One response, associated with the username info, has a different response length of 4,452 bytes.

5.Investigate the response and confirm that info is a valid account on the application.

6.Attempt to authenticate using the discovered credentials and observe that login is successful, confirming access to the account.


## Supporting Evidence
<img width="936" height="846" alt="image" src="https://github.com/user-attachments/assets/c27e9f1d-f70b-4e30-a0bd-cf636dcaed3e" />

<img width="1913" height="874" alt="image" src="https://github.com/user-attachments/assets/ef076417-7ff4-4037-9583-ec1fd90156f2" />

<img width="1919" height="876" alt="image" src="https://github.com/user-attachments/assets/20c312f4-8bc8-4348-9ab7-ef1d0d9b3177" />

<img width="1913" height="878" alt="image" src="https://github.com/user-attachments/assets/93def023-c4a7-4567-a6e4-21eee0f8461b" />

<img width="1918" height="829" alt="image" src="https://github.com/user-attachments/assets/a1066c1f-057a-4001-a813-ad90fb0afb9c" />


## Business Impact
1.Exposes valid usernames and potentially allows unauthorized access to user accounts.

2.Attackers could register accounts in bulk or access existing accounts to make unauthorized changes.

3.Automated registration attempts could overwhelm the application and disrupt legitimate users.

4.Could lead to account compromise, fraudulent registrations, data exposure, and reputational damage.


## Remediation
1.Implement server-side rate limiting on registration and login endpoints.

2.Introduce CAPTCHA or other bot-detection measures to reduce automated registration attempts.

3.Use generic registration responses to prevent username enumeration.

4.Implement account monitoring and abuse detection to identify and block suspicious registration activity.



## 9. 2FA Bypass via Broken Access Control (Forced Browsing)
During testing, I identified a potential 2FA bypass through broken access control. After unsuccessful attempts to bypass the verification code, I modified the endpoint from /reset_confirm.php to /profile.php and was able to access the user's profile without completing the required authentication process.


## Steps to Reproduce
1.In the login page, click on "forgot password"

2.Input your registered email and click "Send Reset Code".

3.Input a random 4-digit code

4. Code failed as it's invalid

5.Now, log in using the test account (wisdom), intercept the request and navigate to the profile page, and observe the /profile.php endpoint.

6.Log out and initiate the Forgot Password process. Observe that the application creates a session before 2FA verification.

7.While on the verification page, modify the endpoint from /reset_confirm.php to /profile.php.

8.Observe that the application grants access to the user profile without verifying the 2FA code, indicating that the existing session is trusted without proper authentication checks.


## Supporting Evidence
<img width="939" height="810" alt="image" src="https://github.com/user-attachments/assets/c27b9626-17b3-47b3-a3f8-e862f88ae4d4" />

<img width="926" height="759" alt="image" src="https://github.com/user-attachments/assets/4e120c9f-3de1-4ae9-8698-de635c865337" />

<img width="940" height="773" alt="image" src="https://github.com/user-attachments/assets/3f3bdfc3-cde6-4f7b-beec-c04a4ed23f17" />

<img width="934" height="824" alt="image" src="https://github.com/user-attachments/assets/14abcbed-be6b-411e-b9b8-665e779c3bda" />


## Business Impact
1.Attackers could gain unauthorized access to user profiles and view sensitive account information.

2.Unauthorized users could potentially modify account details or perform actions on behalf of legitimate users.

3.Compromised accounts could be altered or misused, potentially preventing legitimate users from accessing their accounts.

4.Could lead to account compromise, data exposure, financial losses, and reputational damage.


## Remediation
1.Enforce server-side 2FA verification before granting access to protected pages or account functions.

2.Regenerate session identifiers after successful authentication and invalidate incomplete authentication sessions.

3.Implement proper access control checks on every protected endpoint, regardless of the URL accessed.

4.Ensure password reset and authentication workflows cannot grant authenticated access until all required verification steps are completed.



## 10. Missing Session Expiration on email change
I identified a session expiration issue while changing the email address associated with the wisdom account. After updating the email, I intercepted and repeatedly resent the request, and the application continued accepting it without properly expiring or invalidating the session.




## Steps to Reproduce
1.Update the email address associated with the wisdom account and observe that the application does not request the current password.

2.Intercept the email update request and send it to Burp Suite Repeater.

3.Repeatedly resend the request and observe that the server continues returning 200 OK responses.

4.Confirm that the session remains active after the email change, indicating that the application does not properly invalidate or expire the existing session.


## Supporting Evidence
<img width="936" height="759" alt="image" src="https://github.com/user-attachments/assets/0c5c657b-b6fa-41a2-98a2-3084bb6fab58" />

<img width="947" height="804" alt="image" src="https://github.com/user-attachments/assets/4bf47e6b-9b41-4b9a-a588-42fc2ce6a7b1" />

<img width="1912" height="857" alt="image" src="https://github.com/user-attachments/assets/c55c4c68-49c6-4447-ade4-52563b0312a0" />

<img width="1914" height="855" alt="image" src="https://github.com/user-attachments/assets/be6f850d-1c52-47a9-bc90-c19db8dc6c30" />


## Business Impact
1.Attackers with access to a stolen session ID could maintain unauthorized access to a victim's account.

2.Existing sessions may remain active after sensitive account changes, increasing the risk of account compromise.

3.Attackers could potentially modify account information or perform unauthorized actions using an active session.

4.Users may remain vulnerable even after changing their account details, potentially resulting in data exposure and loss of trust.


## Remediation
1.Implement session expiration and automatic invalidation after sensitive account changes, such as email or password updates.

2.Regenerate session IDs after successful authentication and sensitive account modifications.

3.Require users to re-authenticate with their current password before changing critical account details.

4.Implement idle and absolute session timeouts to limit how long authenticated sessions remain active.



## 11. Missing Current Password Verification for Email and Password Changes
During testing, I found that the application allowed users to change their registered email address and password without requesting their current password. This could allow anyone with access to an active account session to modify sensitive account credentials without additional verification.


## Steps to Reproduce
1. Click on profile of wisdom
2. In the UI, you will discover you are unable to input your current password whenever you want to create a new password for the user.


## Supporting Evidence
<img width="943" height="761" alt="image" src="https://github.com/user-attachments/assets/c3d4f495-6a6d-4990-a8a5-3d15bc191d5a" />


## Business Impact
1.Anyone with access to an active session could change the account's email address or password without knowing the current password.

2.Attackers could take over user accounts by changing login credentials.

3.Legitimate users could lose access to their accounts if an attacker modifies their email or password.

4.Unauthorized account changes could expose sensitive information and damage user trust.


## Remediation
1. **Require Current Password:** The user must enter their existing password to authorize the change.

2. **Require MFA:** Ideally, prompt for a Time-Based One-Time Password (TOTP) or send a confirmation link to the *old* email address before finalizing the change.

3.Notify users through their existing registered email address whenever their email or password is changed.

4.Invalidate existing sessions after password changes and other sensitive account modifications.



## 12. Exposure of Admin API Key in URL Query String
During testing, I intercepted a request in the profile section and discovered that an admin API key was exposed in the URL query string. Exposing sensitive API keys in URLs can lead to unauthorized access if they are captured in browser history, server logs, or other monitoring systems.

**Important**: Since the key has been exposed, it should be revoked and replaced immediately. Avoid including the full key in your GitHub report; redact it.


## Steps to Reproduce
1.Navigate to the admin's "profile" page.

2.Intercept the outgoing request using Burp Suite.

3.Forward the request and inspect the URL query string.

4.Observe that the admin API key is exposed in the key parameter


## Supporting Evidence
<img width="1918" height="873" alt="image" src="https://github.com/user-attachments/assets/8c4515d5-c12a-461e-9711-3728d7da4d81" />


## Business Impact
1.Exposed API keys could allow unauthorized parties to access services or resources associated with the admin account.

2.Attackers could abuse the key to perform unauthorized API requests.

3.Unauthorized API usage could result in financial costs, data exposure, or service disruption.

4.The exposure could compromise administrative resources and damage the organization's reputation.


## Remediation
1.Revoke the exposed API key immediately and generate a new one.

2.Avoid passing API keys in URL query strings; use secure request headers instead.

3.Store API keys securely on the server side and never expose privileged credentials in client-side requests.

4.Apply API key restrictions, access controls, usage limits, and regular key rotation.



## 13. Open redirect via login page
I discovered that the application used a predictable redirect URL after login, allowing an attacker to manipulate the next destination and append a malicious website. This could redirect users to a fake login page designed to capture their credentials, potentially exposing administrator accounts.



## Steps to Reproduce
1.Inspect the login URL and identify the next parameter, which determines the destination after successful authentication.

2.Modify the next parameter to an external URL, such as http://attacker.com.

3.Log in using authorized admin test credentials.

4.Observe that the application redirects to the external website instead of the intended store page, potentially exposing users to credential theft through a malicious login page.


## Supporting Evidence
<img width="1919" height="764" alt="image" src="https://github.com/user-attachments/assets/170370d9-e534-4ccd-8433-c0738e9b0dfe" />

<img width="1911" height="759" alt="image" src="https://github.com/user-attachments/assets/67295ee5-9dd9-4a7e-b706-bd2bf0546ebb" />

<img width="1917" height="751" alt="image" src="https://github.com/user-attachments/assets/bc2b0214-c1d0-424d-a97e-0f2db0bb47d9" />

<img width="1918" height="780" alt="image" src="https://github.com/user-attachments/assets/9b15da10-29cc-435e-bea2-bdb4d207a71a" />



## Business Impact
1.Attackers could redirect users to malicious websites designed to steal login credentials.

2.Administrator credentials could be exposed, potentially leading to unauthorized access to privileged accounts.

3.Users could be tricked into submitting sensitive information on fraudulent websites.

4.Successful exploitation could result in account compromise, data breaches, and reputational damage.


## Remediation
1.Validate redirect destinations against a strict allowlist of trusted application URLs.

2.Reject external URLs and untrusted domains supplied through the next parameter.

3.Use server-side redirect handling instead of directly trusting user-supplied redirect values.

4.Implement security monitoring to detect and log suspicious redirect attempts.



## 14. SQL Injection (Error Based)
During testing, I discovered that the search functionality was vulnerable to SQL injection due to improper input handling. By manipulating the search input, I was able to trigger database errors, identify the database version, and retrieve stored usernames and password hashes.



## Steps to Reproduce
1.I started by testing the search bar with SQL injection characters and noticed that the application returned a database error.

2.I modified my input and observed that changing the query affected how products were displayed, confirming that user input was influencing the underlying SQL query.

3.Through further testing, I identified that the query returned seven columns, as increasing the column count to eight resulted in an error.

4.I used UNION SELECT with NULL placeholders to identify which columns accepted input and discovered that the second and third columns displayed text values.

5.I used the available text column to retrieve the database version, which returned 5.7.44.

6.I continued investigating the database structure and attempted to identify available tables and columns.

7.Further testing revealed that I could retrieve registered usernames and their corresponding password hashes from the database.1.


## Supporting Evidence
<img width="956" height="553" alt="image" src="https://github.com/user-attachments/assets/81f7cc19-f307-47aa-8c70-0b02a1d39405" />

''' 'ORDER BY 1 -- '''

<img width="1912" height="844" alt="image" src="https://github.com/user-attachments/assets/75bcf4df-7512-458a-8c9f-fee4eaed9ab5" />

''' 'ORDER BY 1-- - '''

<img width="1913" height="850" alt="image" src="https://github.com/user-attachments/assets/412429cb-2149-4963-85a2-9797aa9c81a9" />

''' 'ORDER BY 2-- - '''

<img width="1919" height="736" alt="image" src="https://github.com/user-attachments/assets/b88fee54-cb12-4715-910c-8e497fce6325" />

''' 'ORDER BY 8-- - '''

<img width="1916" height="840" alt="image" src="https://github.com/user-attachments/assets/17489766-1328-4c13-b22a-f7457a42d483" />

''' ' UNION SELECT NULL, NULL, NULL, NULL, NULL, NULL, NULL -- - '''

<img width="1915" height="844" alt="image" src="https://github.com/user-attachments/assets/5b0144e0-364c-4b89-b7ea-5838e3695849" />

''' ' UNION SELECT 'TEST123', NULL, NULL, NULL, NULL, NULL, NULL -- - '''

<img width="1914" height="846" alt="image" src="https://github.com/user-attachments/assets/30225e2f-29fe-4d06-ac67-55911ee15ebe" />

''' ' UNION SELECT NULL, 'TEST123', NULL, NULL, NULL, NULL, NULL -- - '''


<img width="1910" height="842" alt="image" src="https://github.com/user-attachments/assets/b0bbfdbb-2929-4e13-89f4-3a1237dc5b98" />

''' ' UNION SELECT NULL, NULL, 'TEST123', NULL, NULL, NULL, NULL -- - '''

<img width="1919" height="843" alt="image" src="https://github.com/user-attachments/assets/d7fa1a82-7d07-45e3-8b44-ffe61cf02e87" />

''' ' UNION SELECT NULL, NULL, NULL, 'TEST123', NULL, NULL, NULL -- - '''

<img width="1913" height="833" alt="image" src="https://github.com/user-attachments/assets/ee2db251-3602-4d24-8256-74d1b842f7e6" />

''' ' UNION SELECT NULL, VERSION(), NULL, NULL, NULL, NULL, NULL -- - '''

<img width="1911" height="838" alt="image" src="https://github.com/user-attachments/assets/e65ee116-cc0c-4f1e-848a-86e22c3c6ac5" />

''' ' UNION SELECT NULL, NULL, NULL, NULL, NULL, NULL, table_name from information_schema.tables# '''

<img width="1909" height="846" alt="image" src="https://github.com/user-attachments/assets/1eec4b22-3737-4c9d-8cb6-9f104e7c6f1c" />

''' ' UNION SELECT NULL, NULL, NULL, NULL, NULL, NULL, column_name from information_schema.columns# '''

<img width="1919" height="842" alt="image" src="https://github.com/user-attachments/assets/55590a8b-b04b-412d-a8b0-bd455cd6b76b" />

<img width="1916" height="832" alt="image" src="https://github.com/user-attachments/assets/8920397c-7032-4a71-93e0-88082ad4289a" />

''' ' UNION SELECT NULL, username, password, NULL, NULL, NULL, NULL FROM users-- - '''


## Business Impact
1.Attackers could access sensitive database records, including registered usernames and password hashes.

2.Exposed password hashes could be subjected to offline cracking, potentially leading to account compromise.

3.Unauthorized database access could allow attackers to view or manipulate application data.

4.Successful exploitation could result in data breaches, account takeovers, financial losses, and reputational damage.


## Remediation
1.Use parameterized queries (prepared statements) to prevent user input from being interpreted as SQL commands.

2.Implement strict server-side input validation and avoid dynamically constructing SQL queries from user input.

3.Apply least-privilege database permissions so the application account can only access the data it requires.

4.Store passwords using a strong, salted password-hashing algorithm such as Argon2id or bcrypt, and review exposed credentials for potential compromise.



## 15. Client-Side Access Control UI Bypass (Restricted Product Availability) Vulnerability
I discovered that the restriction preventing Flipper Zero from being purchased was enforced on the client side. By removing the "Unavailable in your Area" message through the browser DevTools, I was able to make the product appear available for purchase. This indicates that the restriction is not properly enforced server-side, allowing users to bypass the intended availability control. Found this when i tried testing for SSRF vulnerability, after intercepting the request and viewing the response.


## Steps to Reproduce
1.While testing for SSRF, I discovered /assets/js/store.js in the response. I inspected the file and noticed that product availability restrictions appeared to be handled on the client side.

2.Navigated to the store, located Flipper Zero (Restricted), right-clicked the product, and opened DevTools using Inspect.

3.Under the Elements tab, searched for "Not Available in your Area" and removed the restriction message from the page.

4.I also removed the RESTRICTED label and observed that the product became visible in the UI, confirming that the client-side restriction could be bypassed.


## Supporting Evidence
<img width="928" height="643" alt="image" src="https://github.com/user-attachments/assets/82ee8b66-0b83-4fa9-97c2-0284749bc51f" />

<img width="1909" height="853" alt="image" src="https://github.com/user-attachments/assets/745babf8-68cc-4f69-85fa-2cc3c42ecd89" />

<img width="1914" height="846" alt="image" src="https://github.com/user-attachments/assets/3c4785e9-7891-4a49-9a3e-5fccf6c92cbd" />

<img width="1911" height="850" alt="image" src="https://github.com/user-attachments/assets/cffc4c62-7925-4fdc-89ee-e69b564c712e" />


## Business Impact
1.Users could bypass regional product restrictions by modifying client-side elements.

2.Restricted products could appear available to users in unsupported regions.

3.The application could face regulatory or policy compliance issues if restricted products are purchased from prohibited locations.

4.Bypassing these restrictions could result in unauthorized orders, operational issues, and financial losses.

## Remediation
1.Enforce product availability and regional restrictions on the server side rather than relying on browser-based checks.

2.Validate the user's location and product eligibility before processing any purchase request.

3.Ensure restricted products cannot be added to the cart or purchased through direct API requests.

4.Treat all client-side availability indicators as display elements only, and never rely on them for security or access control.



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



Vulnerability Reports
 
 Vulnerability Title

[Enter vulnerability name]


## 16. HTML Injection Vulnerability in Sticky Keys vs Accessibility Community Forum
While exploring the functionality of the web app,  I discovered an HTML Injection vulnerability in the Sticky Keys vs Accessibility community forum. The application failed to properly sanitize user input, allowing basic HTML elements to be injected and rendered in the forum content.




## Steps to Reproduce
1.Navigate to the Sticky Keys vs Accessibility community forum.

2.Enter the HTML payload <h1>hello</h1> in the user input field and submit it.

3.Observe that the application renders the input as large, bold text instead of displaying it as plain text, confirming HTML injection.


## Supporting Evidence
<img width="924" height="814" alt="image" src="https://github.com/user-attachments/assets/bc2e9c67-4bc0-4212-82b2-d66834382022" />

<img width="934" height="827" alt="image" src="https://github.com/user-attachments/assets/c922c3ef-65bf-4716-93c8-c83584b65763" />


## Business Impact
1.**Website Defacement**: Attackers could manipulate the forum's appearance by injecting unauthorized text, images, or HTML elements.

2.**Phishing**: Attackers could create fake login forms or misleading links to trick users into disclosing their credentials.

3.**Social Engineering**: Injected content could impersonate legitimate application messages and mislead users into taking unsafe actions.

4.**Reputational Damage**: Malicious content displayed on the forum could undermine user trust and the credibility of the application.


## Remediation
1.Implement proper HTML encoding of user input before displaying it.

2.Use a trusted HTML sanitization library to remove unapproved tags and attributes.

3.Apply an allowlist of permitted HTML elements where formatting is required.

4.Implement a Content Security Policy (CSP) as an additional layer of protection against malicious content execution.



## 17. Reflected XSS Vulnerability on Reply functionality
During testing, I discovered a Reflected XSS vulnerability in the reply functionality. The application failed to properly sanitize user input, allowing injected scripts to be reflected in the response and executed in the browser.


## Steps to Reproduce
1. Navigated to the community forum
2. Inputted <script>alert(1)</script> in the text bar
3. A pop up reflected in the browser


## Supporting Evidence
<img width="1915" height="777" alt="image" src="https://github.com/user-attachments/assets/ca23fa60-7b0a-41b0-800c-e2a8ddaa719f" />


## Business Impact
1.Attackers could execute malicious scripts in victims' browsers when they interact with a crafted reply.

2.Sensitive information accessible to the affected page could be exposed.

3.Attackers could manipulate page content or perform unauthorized actions within a victim's session.

4.Successful exploitation could lead to account compromise, data exposure, and loss of user trust


## Remediation
1.Implement context-aware output encoding to prevent user input from being interpreted as executable JavaScript.

2.Sanitize user-supplied input before displaying replies, using a trusted HTML sanitization library where necessary.

3.Implement a Content Security Policy (CSP) to reduce the impact of script injection.

4.Validate and safely handle user input on the server side before processing or displaying it.



## 18. Stored (XSS) in Reply Functionality
Since user input wasn't sanitized, i decided to test for stored XSS and i discovered a Stored XSS vulnerability in the reply functionality. The application failed to properly sanitize submitted input, allowing malicious scripts to be saved and executed whenever other users view the affected reply. Through this, i escalated my privilege from User to Admin.



## Steps to Reproduce
1.Navigated to the community forum

2.Inputted <script>alert(document.cookie)</script> in the text bar and it went successfully, with my intercept turned on

3.Took note of user's session ID

4.Logged in as admin and visited the community forum and took note of the session ID

5.Pop up with a session cookie.

6.Went to **Repeater** in burp and replaced **User's** session ID to **Admin's** session ID

7.Sent the request and searched for **Admin**. This way, i was able to escalate my privilege from a low level user to a high level user. 


## Supporting Evidence
<img width="1913" height="827" alt="image" src="https://github.com/user-attachments/assets/308e2e35-d221-4d44-8bd6-f60a549a692e" />

<img width="1919" height="755" alt="image" src="https://github.com/user-attachments/assets/661cf036-1a3c-4a2c-93b2-15d73ba8d79f" />

<img width="1919" height="747" alt="image" src="https://github.com/user-attachments/assets/bbd36f7a-6597-471e-a338-105cbe2874bb" />

<img width="958" height="878" alt="image" src="https://github.com/user-attachments/assets/b51a5ed9-d697-432b-af0e-391235bb6b35" />

<img width="956" height="885" alt="image" src="https://github.com/user-attachments/assets/dcf3c66a-da7c-4f90-a2b7-ae235e416a65" />



## Business Impact
1.Low-privileged users could gain unauthorized administrative access to the application.

2.Attackers could access sensitive administrative information and restricted functionality.

3.Unauthorized privilege escalation could allow attackers to modify user accounts, application settings, or business data.

4.The vulnerability could lead to full application compromise, data breaches, and financial or reputational damage.


## Remediation
1.Enforce server-side role-based access control (RBAC) on all administrative endpoints and functions.

2.Prevent users from modifying their roles or privileges through client-side requests or parameter manipulation.

3.Apply the principle of least privilege, ensuring users only have permissions required for their roles.

4.Implement proper authorization checks on every sensitive operation and regularly audit role assignments.



## 19. Path Traversal Vulnerability via Language parameter
During testing, I discovered a Path Traversal vulnerability in the application's language parameter. By fuzzing the parameter with traversal payloads, I identified that the application did not properly validate file path inputs, potentially allowing access to files outside the intended directory.


## Steps to Reproduce
1.Navigate to the application's language selection feature, select English, intercept the request, and send it to Caido Replay.

2.Modify the language parameter to **../../../../etc/passwd** and observe the response. Although the server returned 200 OK, no useful information was initially displayed.

3.Send the request to Automate and use the LFI-JHaddix payload list to test the parameter.

4.Compare response lengths to identify unusual responses. Further testing revealed successful file disclosure, exposing user information and internal IP addresses, providing insight into the application's internal network structure.


## Supporting Evidence
<img width="1916" height="888" alt="image" src="https://github.com/user-attachments/assets/bb9b1b4f-e0f6-4770-a10f-8b4f51838c07" />

<img width="1909" height="883" alt="image" src="https://github.com/user-attachments/assets/edb0a30e-a36c-4d44-b769-34d44f4d8bbf" />

<img width="1903" height="877" alt="image" src="https://github.com/user-attachments/assets/cf902e44-e053-4e13-891d-e7b6f1c2d74a" />

<img width="1917" height="887" alt="image" src="https://github.com/user-attachments/assets/5964b20e-351f-49f9-9220-d27dc5100fba" />

<img width="1914" height="891" alt="image" src="https://github.com/user-attachments/assets/1386ec0e-9c17-4f46-95ee-5d096472b029" />

<img width="1910" height="888" alt="image" src="https://github.com/user-attachments/assets/fc22e184-c405-4aae-8cbb-44bea5ae364d" />


## Business Impact
1.Attackers could access sensitive files and information outside the application's intended directory.

2.Exposure of internal IP addresses could reveal network infrastructure and assist further attacks.

3.Sensitive user information and system configuration details could be disclosed.

4.Successful exploitation could lead to further system compromise, data breaches, and operational disruption.

## Remediation
1.Avoid using user-supplied input directly in file paths; map language selections to predefined, trusted file paths.

2.Implement strict server-side input validation and reject directory traversal sequences.

3.Restrict file access to designated application directories using proper path canonicalization and access controls.

4.Ensure the application runs with least-privilege permissions and cannot access sensitive system files unnecessarily.



## 20. Unrestricted File Upload Leading to Remote Code Execution (RCE)
 I discovered an unrestricted file upload vulnerability in the admin profile functionality. The application failed to properly validate uploaded files, allowing me to manipulate a valid PNG file, modify its contents and extension, and upload it as a PHP file. This resulted in successful RCE on the server.



## Steps to Reproduce
1.Navigate to the admin panel and attempt to upload a .php file as the site logo. Observe that the application rejects it as an invalid image.

2.Upload a valid PNG image and intercept the upload request using Burp Suite.

3.Visit the uploaded image URL in the browser and observe the file storage path (/uploads/logos/sushi.png).

4.Further testing revealed that the upload validation could be bypassed, allowing me to delete most of the magic bytes, changing the extension of the file name from **.png** to **.php******  and append PHP payload (**<?php system($_GET['cmd']); ?>**).

5.Confirm that the uploaded file was accessible through the application, viewed the logo, changed the extension and appended **?cmd=whoami** and it was successfully executed.


## Supporting Evidence
<img width="948" height="681" alt="image" src="https://github.com/user-attachments/assets/b8a04c48-a0a0-4f06-b26d-c4715b12ace4" />

<img width="958" height="854" alt="image" src="https://github.com/user-attachments/assets/66c43132-228b-4900-ae78-b845b636a12a" />

<img width="950" height="800" alt="image" src="https://github.com/user-attachments/assets/1489e258-525e-4167-a40b-b0f8019f1ca6" />

<img width="953" height="882" alt="image" src="https://github.com/user-attachments/assets/33d5877f-90cf-49f4-9d49-8c4455dbe42f" />

<img width="957" height="635" alt="image" src="https://github.com/user-attachments/assets/42e52923-0097-40a8-be20-68f86aaf5855" />


## Business Impact
1.Attackers could execute arbitrary commands on the application server, potentially gaining control over the underlying system.

2.Sensitive information, including application files, credentials, and database records, could be exposed.

3.Attackers could modify or delete application files, disrupt services, or compromise other users.

4.Successful exploitation could result in full server compromise, data breaches, financial losses, and reputational damage

## Remediation
1.Restrict file uploads to explicitly approved file types and validate them using server-side content inspection, not just file extensions or MIME types.

2.Store uploaded files outside the web root and prevent uploaded files from being executed as server-side scripts.

3.Rename uploaded files using randomly generated filenames and enforce strict file size and content restrictions.

4.Configure the web server with least-privilege permissions and disable script execution within upload directories.



## 21.Insecure Direct Object Reference (IDOR) Vulnerability leading Access to Unpublished Products
During testing, I discovered an IDOR vulnerability in the product page. By modifying the predictable id parameter in **/product.php?id=5** to **id=6**, I was able to access an unpublished product as a low-privileged user. The application relied on frontend restrictions without properly enforcing authorization on the backend. I was also able to place an order for the unreleased product, confirming that the restriction could be bypassed beyond simply viewing the product.



## Steps to Reproduce
1.Navigate to the product page and modify the id parameter in /product.php?id= from 1 through 5, observing the products available on the client side.

2.Intercepted and sent to repeater. Changed the ID to 6 and observe that an unpublished product becomes accessible despite not being listed in the store.

3.Add the unpublished product to the cart and proceed to checkout.

4.Observe that the order is placed successfully, confirming that the backend does not enforce restrictions on unpublished products.

## Supporting Evidence
<img width="1919" height="715" alt="image" src="https://github.com/user-attachments/assets/0ceed43e-3133-4cdb-8543-f6f7c383ea9b" />

<img width="956" height="889" alt="image" src="https://github.com/user-attachments/assets/75597de1-c034-4863-aa79-37e4ce101652" />

<img width="1918" height="746" alt="image" src="https://github.com/user-attachments/assets/4a635534-1b89-472a-8923-ab5863605540" />

<img width="1919" height="653" alt="image" src="https://github.com/user-attachments/assets/30d96ef2-e420-45d7-9d1d-32d0ff392eae" />

<img width="1917" height="811" alt="image" src="https://github.com/user-attachments/assets/4d6969d5-4fe6-4542-81e3-360894c8e162" />



## Business Impact
1.Unauthorized users could access unpublished products that are not intended for public release.

2.Attackers could place orders for unreleased products, disrupting inventory and sales plans.

3.Premature exposure of unreleased products could affect launch schedules and business strategies.

4.The lack of backend authorization could lead to unauthorized transactions, financial losses, and reputational damage.


## Remediation
1.Implement server-side authorization checks to ensure users can only access products approved for public release.

2.Validate product publication status before allowing users to view, add products to carts, or complete purchases.

3.Avoid relying on predictable product IDs as a security control; enforce access permissions regardless of the ID supplied.

4.Ensure unpublished products are excluded from all public-facing API responses and backend transaction workflows.


