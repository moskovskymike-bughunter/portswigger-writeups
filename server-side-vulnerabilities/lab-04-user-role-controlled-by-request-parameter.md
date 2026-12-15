# User Role Controlled by Request Parameter

**Difficulty:** Apprentice  
**Lab:** [User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)

## Goal
Access the admin panel at `/admin` and delete the user `carlos`. The lab hints that the admin role is identified by a forgeable cookie.

## Vulnerability
The application uses a client-side cookie (`Admin=false`) to determine whether the user has administrator privileges. Because this cookie is not cryptographically signed or tied to the server-side session, an attacker can simply modify its value to escalate privileges.

## Exploit

1.  **Log in** with the provided credentials: `wiener:peter`.
2.  In Burp Suite, turn on **Intercept** and enable **Response Interception** (Proxy > Options > Intercept responses based on the following rules).
3.  Submit the login form. In Burp, forward the request and inspect the response.
4.  Observe the `Set-Cookie` header:
    ```http
    Set-Cookie: Admin=false; ...
    ```
5. **Modify the response** before forwarding it to the browser. Change the `Set-Cookie` header from `Admin=false` to `Admin=true`:
   ```http
   Set-Cookie: Admin=true; ...
   ```
6. Forward the modified response. The browser stores the forged cookie.
7. Browse to `/admin`. The admin panel loads successfully.
8. Delete the user `carlos`. The lab is solved.

**Why it worked:** The server trusted the client's cookie to make an authorization decision. There was no server-side verification that `wiener` actually had admin rights.

## Fix
Never use client-controlled data (cookies, headers, hidden fields) for authorization decisions. Store the user's role server-side (session or database) and verify it on every request.

```python
# Vulnerable: trusting a client cookie
if request.cookies.get("Admin") == "true":
    allow_admin_panel()

# Secure: checking server-side session
if session.get("role") == "admin":
    allow_admin_panel()
   
