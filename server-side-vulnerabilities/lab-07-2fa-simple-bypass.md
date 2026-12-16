# Lab: 2FA simple bypass

**Difficulty:** Apprentice  
**Topic:** Authentication / 2FA Bypass  
**Status:** ✅ Solved  
**Lab:** `https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass`

## Goal
The lab's two-factor authentication can be bypassed. You have a valid username and password for the victim (`carlos:montoya`) but no access to the 2FA code. Access Carlos's account page.

Your credentials: `wiener:peter`  
Victim's credentials: `carlos:montoya`

## Vulnerability
After the first login step (username + password), the application sets a session as **partially authenticated** and asks for the 2FA code. The 2FA check is enforced only on the verification page — it is **not enforced on the protected account page itself**.

As a result, you can skip the verification step by navigating directly to `/my-account`.

## Exploit

1. **Log in as `wiener:peter`.**  
   The app sends a 2FA code to your email. Open the **Email client** and note the code.

2. **Complete your own login** and go to your account page.  
   Note the URL:

   ```
   GET /my-account
   ```

3. **Log out.**

4. **Log in as `carlos:montoya`.**  
   When prompted for the 2FA verification code, do **not** enter a code. Instead, change the URL in the browser to:

   ```
   GET /my-account
   ```

5. The account page loads as `carlos` — the lab is solved.

## Why it worked
- The session after the password step is already sufficient to access protected pages.
- The server only checks the 2FA code on the verification endpoint, not on `/my-account`.
- Skipping the verification step by directly requesting the account page bypasses the second factor entirely.

## Fix
Enforce the 2FA state on **every** protected route, not just on the verification page:

```python
if not session.get("fully_authenticated"):
    return redirect("/login/2fa")
```

Do not treat "password verified" as "authenticated". Use a separate flag that is set only after the 2FA code is successfully validated.

## Takeaway
2FA is only as strong as its enforcement. If the second factor is checked on one page but not on the pages it protects, the whole flow is bypassable by simply navigating past it.
