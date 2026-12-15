# Lab: User ID controlled by request parameter with password disclosure

**Difficulty:** Apprentice  
**Topic:** Access Control / IDOR  
**Status:** ✅ Solved  
**Lab:** `https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure`

## Goal
The account page pre-fills the current user's password in a masked input. Retrieve the administrator's password and use it to delete the user `carlos`.

## Vulnerability
The account page reads the `id` parameter from the request and returns that user's data — including their password — without checking that the requested user belongs to the logged-in session:

```
GET /my-account?id=<user_id>
```

This is another **IDOR** (Insecure Direct Object Reference). The password is pre-filled in the HTML response, so anyone who can change `id` can read it.

## Exploit

1. **Log in as `wiener:peter`** and open the account page:

   ```
   GET /my-account?id=<wiener-id>
   ```

2. **Change the `id` parameter** to `administrator`:

   ```
   GET /my-account?id=administrator
   ```

3. **View the response in Burp.** The masked password input contains the administrator's password in plain text in the HTML:

   ```html
   <input type="password" name="password" value="<admin-password>">
   ```

4. **Log in as `administrator`** with that password.

5. **Delete the user `carlos`** from the admin panel.

## Why it worked
- The server trusts the `id` parameter and does not verify ownership.
- The account page returns the password in the response body, so it leaks to anyone who can request another user's account.
- `administrator` is a predictable ID, so no GUID leak is needed — just change the parameter.

## Fix
Do not expose passwords in account pages at all. Enforce server-side ownership checks:

```python
user = db.get_user(request.args["id"])
if user.id != current_user.id and not current_user.is_admin:
    abort(403)
```

Better: derive the user identity from the session, not from a request parameter, and never render stored passwords back to the client.

## Takeaway
If an endpoint returns sensitive data (like passwords) and takes the object ID from the client, that data is one parameter change away. Unpredictable IDs don't help if the ID is guessable — and `administrator` is guessable.
