# Write-up: Unprotected Admin Functionality (Broken Access Control)

**Platform:** PortSwigger Web Security Academy  
**Level:** Apprentice  
**Category:** Access Control Vulnerabilities (Broken Access Control)  
**Vulnerability:** Unprotected Admin Functionality (Exposed via `robots.txt`)

---

## 📝 Description
The application lacks access control on the admin panel, and the panel itself does not require authentication. Furthermore, the path to the hidden admin panel is leaked via the `robots.txt` file, which is intended for search engine crawlers but in this case compromised the hidden endpoint.

## 🎯 Objective
Gain access to the admin panel and delete the user `carlos`.

## 🛠️ Steps to Reproduce

1. **Reconnaissance:**
   First, I checked standard files that might contain hidden information. I navigated to `/robots.txt`.

2. **Data Leak Analysis:**
   The `robots.txt` file contained the following directive:
   ```text
   User-agent: *
   Disallow: /administrator-panel

3. **Exploitation:**
   I changed the URL in the browser's address bar, replacing `/robots.txt` with the discovered path `/administrator-panel`.

4. **Execution:**
   The admin panel loaded without prompting for any credentials. The panel displayed a list of users. I located the user `carlos` and clicked the "Delete" button.

5. **Result:**
   The user was successfully deleted, and the lab was marked as `Solved`.

## 💡 Impact & Remediation

### ⚠️ Impact
This is a critical `Broken Access Control` vulnerability. An attacker can gain full control over the application, delete users, modify data, or inject malicious code without needing authorization.

### 🛡️ Remediation

1. **Never rely on "hidden" URLs.**
   Security through obscurity does not work. Even if the path is not listed in `robots.txt`, brute-force tools or scanners will find it.

2. **Implement server-side access control.**
   The server must verify the user's session and role (e.g., `role == 'admin'`) on every request to the `/administrator-panel` endpoint. Client-side checks (like hiding buttons with JavaScript) are insufficient.

3. **Remove sensitive paths from `robots.txt`.**
   The `robots.txt` file is public. If a panel is meant to be hidden, do not list it in public configuration files. Instead, protect it with proper authentication mechanisms.

---

**Author:** [Mike Mosolov/moskovskymike-bughunter]  
**Date:** [12.11.2026]
