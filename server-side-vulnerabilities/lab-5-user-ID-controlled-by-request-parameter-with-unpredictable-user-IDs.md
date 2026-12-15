# Lab: User ID controlled by request parameter, with unpredictable user IDs

**Difficulty:** Apprentice  
**Topic:** Access Control / IDOR  
**Lab:** `https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids`

## Goal
Exploit a horizontal privilege escalation on the account page. The app identifies users by GUIDs, so we need to find `carlos`'s GUID, then retrieve his API key and submit it.

## Vulnerability
The account page takes a user identifier from a request parameter and returns that user's data without checking that the logged-in user is allowed to access it: GET /my-account?id=<user_id>

The ID is a GUID, which makes it less guessable than a sequential number, but it is **exposed elsewhere** — in this case in the URL of `carlos`'s public blog posts. Once the GUID is known, it can be swapped into `?id=`.

This is a classic **IDOR** (Insecure Direct Object Reference): the app trusts the client-supplied object ID and does not verify ownership.

## Exploit

1. **Find carlos's GUID.**  
   Browse the blog and open a post authored by `carlos`. The author link points to: /my-account?id=<carlos-guid>

Note the GUID.

2. **Log in as `wiener:peter`** and open your own account page: GET /my-account?id=<wiener-guid>

3. **Swap the ID.**  
Change the `id` parameter to `carlos`'s GUID: GET /my-account?id=<carlos-guid>


4. **Read the API key** from the response and submit it.

## Why it worked
- The GUID is exposed in a public location (blog author URL), so unpredictability does not provide security.
- The server does not check that the requested account belongs to the authenticated user.
- Changing the parameter is enough to get horizontal privilege escalation.

## Fix
Do not trust object identifiers from the client. Enforce authorization on the server side:

```python
# Do not do this:
user = db.get_user(request.args["id"])

# Do this instead:
user = db.get_user(request.args["id"])
if user.id != current_user.id and not current_user.is_admin:
    abort(403)
```

Or derive the user identity from the session instead of a request parameter.

## Takeaway
Unpredictable IDs (GUIDs) are not access control. If the ID is leaked anywhere — URLs, posts, referrers, APIs — the object is still reachable. Always check ownership on the server.



