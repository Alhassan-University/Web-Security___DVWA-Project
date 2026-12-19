# Web Application Vulnerabilities on DVWA

Final project for **Web and Mobile Application Security (CYS 3 101)**, Cybersecurity Programme, German University of Technology in Oman (GUtech), Winter Semester 2025.

This project exploits three common web vulnerabilities in the Damn Vulnerable Web Application (DVWA), fixes each one in the application's source code, and then repeats the attack to confirm the fix works.

> **Educational use only.** DVWA is deliberately vulnerable. Run it only in an isolated lab (a local Docker container), never on a public or production system.

## Overview

| Task | Vulnerability | Attack | Countermeasure | Result |
|---|---|---|---|---|
| 1 | DOM-Based XSS | Injected a script through the `default` URL parameter to display the session cookie | Content Security Policy (CSP) header to block inline scripts | The alert no longer appears |
| 2 | CSRF | A malicious HTML page silently changed the logged-in user's password | Anti-CSRF token (session-bound, in a hidden form field, checked on the server) | The forged request is blocked; a normal password change still works |
| 3 | SQL Injection | Union-based injection to list tables and columns and dump usernames and password hashes, then crack one hash and log in as that user | Prepared statements (`prepare()`, `bind_param()`, `execute()`) | Both injection payloads return nothing |

All tasks were done at DVWA's **Low** security level.

## Environment

| Item | Details |
|---|---|
| Host machine | Windows 11 |
| Virtual machine | SEED Ubuntu Linux (attack machine) |
| Containers | Docker (DVWA web app and MariaDB database) |
| Browser | Firefox |
| Target | DVWA at `http://localhost:8080` |

### Setup summary

```bash
# Build and run DVWA
docker build -t dvwa-project .
docker run -d -p 8080:80 dvwa-project

# List running containers and open a root shell in the web container
dockps
docker exec -it <container id> bash

# Restart Apache after changing files in the container
service apache2 restart
```

Then:

1. Open `http://localhost:8080` and log in with DVWA's default credentials.
2. Click **Create/Reset Database** on the setup page, then log in again.
3. Go to **DVWA Security** and set the level to **Low**.

## What was done

### Task 1: DOM-Based XSS

- **Attack:** the page reads the `default` URL parameter without sanitising it. Adding `<script>alert(document.cookie)</script>` after it ran the script and showed the session cookie.
- **Fix:** added a CSP header to `vulnerabilities/xss_d/source/low.php` so inline scripts are blocked.
- **Validation:** the same payload no longer produces an alert, even after refreshing or editing it.

### Task 2: CSRF

- **Attack:** the password-change form had no token, so a crafted `csrf_attack.html` that submits the form could change the password (to `newpass123`) without the user's input. The change was confirmed by logging in with the new password and by checking that the password hash in the `users` table changed.
- **Fix:** generated a token per session in `index.php` (hidden `csrf_token` field) and verified it in `low.php` before accepting the change.
- **Validation:** the forged request is rejected, and a password change made from the DVWA page itself still succeeds.

### Task 3: SQL Injection

- **Attack:**
  1. `1` shows how the query behaves.
  2. `' or 1=1#` returns every user.
  3. `' union select table_name,null from information_schema.tables#` lists tables.
  4. `' union select column_name,null from information_schema.columns where table_name='users'#` lists the columns.
  5. `' union select user,password from users#` returns usernames and password hashes.
  
  One hash was then cracked with an online hash cracker and used to log in as that user. The result was cross-checked directly in the MariaDB container.
- **Fix:** replaced the string-built query in `vulnerabilities/sqli/source/low.php` with a prepared statement using `?` placeholders and bound parameters.
- **Validation:** the all-users and table-information payloads now return nothing.

## Repository contents

```
.
├── README.md
└── Web_and_Mobile_Application_Security_Final_Project_-_DVWA_Report.pdf   # full report with screenshots (27 pages)
```

The report documents every step with 46 numbered figures.

## Notes and limitations

- Everything was tested at the **Low** security level only. Medium and High were not covered.
- The code changes were made inside the running container. If the container is rebuilt from the original image, the fixes need to be applied again.
- DOM XSS was chosen from DVWA's three XSS types (reflected, stored, DOM-based).
- A CSP header reduces the impact of XSS but does not remove the underlying flaw. Output encoding and input validation are the more complete fix in production code.

## References

- [DVWA](https://github.com/digininja/DVWA)
- OWASP: [XSS](https://owasp.org/www-community/attacks/xss/), [CSRF](https://owasp.org/www-community/attacks/csrf), [SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- OWASP Cheat Sheets: [XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html), [Query Parameterization](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html)
- MDN: [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- PHP Manual: [Prepared statements (mysqli)](https://www.php.net/manual/en/mysqli.quickstart.prepared-statements.php)

## Author

Alhassan Al Muharbi, Cybersecurity undergraduate, GUtech.
[LinkedIn](https://www.linkedin.com/in/alhassan-almuharbi) · [GitHub](https://www.github.com/AlhassanIX)
