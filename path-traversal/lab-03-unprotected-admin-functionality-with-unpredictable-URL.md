# Write-up: Unprotected Admin Functionality with Unpredictable URL

**Platform:** PortSwigger Web Security Academy  
**Level:** Apprentice  
**Category:** Access Control Vulnerabilities (Broken Access Control)  
**Vulnerability:** Unprotected Admin Functionality (URL Disclosure via Client-Side Code)

---

## 📝 Description
The application has an administrative panel that lacks proper server-side access control (authentication/authorization). While the developers attempted to hide the panel by using an unpredictable URL, the path to this panel is inadvertently disclosed within the client-side JavaScript code on the home page. 

## 🎯 Objective
Find the hidden admin panel URL, access it without authorization, and delete the user `carlos`.

## 🛠️ Steps to Reproduce

1. **Reconnaissance:**
   I opened the lab's home page and inspected the page source (using browser developer tools or Burp Suite).

2. **Data Leak Analysis:**
   While reviewing the source code, I noticed a JavaScript block containing a reference to an admin panel path. The URL looked something like this:
   ```javascript
   var isAdmin = false;
   if (isAdmin) {
       var adminPanelTag = document.createElement('a');
       adminPanelTag.setAttribute('href', '/admin-xyz123'); // Disclosed path
       adminPanelTag.innerText = 'Admin panel';
       // ... appending the tag to the DOM
   }

3. **Exploitation:** 
   Even though `isAdmin` was set to `false`, the URL `/admin-xyz123` was hardcoded in the script. I copied this path and navigated directly to it in the browser's address bar.

4. **Execution:** 
   The admin panel loaded successfully without prompting for any credentials. I located the user `carlos` in the user management list and clicked the "Delete" button.

5. **Result:** 
   The user was successfully deleted, and the lab was marked as `Solved`.

## 💡 Impact & Remediation

### ⚠️ Impact
This is a critical `Broken Access Control` vulnerability. Relying on unpredictable URLs to hide sensitive functionality is a form of "security through obscurity" and provides no real protection. An attacker can easily find the URL by reviewing client-side code, allowing them to access the admin panel and perform unauthorized actions (such as deleting users, changing configurations, or accessing sensitive data).

### 🛡️ Remediation

1. **Implement strict server-side access control.**
   The server must verify the user's session and role (e.g., `role == 'admin'`) on every request to sensitive endpoints. Never rely on the client to enforce access control.

2. **Avoid hardcoding sensitive information in client-side code.**
   Never expose administrative URLs, API keys, or hidden logic in JavaScript files. The client side should only contain what is strictly necessary for the public interface.

3. **Use robust authentication mechanisms.**
   Protect the admin panel with proper authentication (e.g., strong passwords, Multi-Factor Authentication) and authorization checks, regardless of the URL used to access it.

---
**Author:** Mike Mosolov / moskovskymike-bughunter  
**Date:** 12.11.2026
