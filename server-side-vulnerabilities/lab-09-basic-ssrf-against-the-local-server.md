# Lab: Basic SSRF against the local server

**Difficulty:** Apprentice  
**Topic:** SSRF (Server-Side Request Forgery)  
**Status:** ⚪ Not solved  
**Lab:** `https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost`

## Goal
The stock check feature fetches data from an internal system. Change the stock check URL to access the admin interface at `http://localhost/admin` and delete the user `carlos`.

## Vulnerability
The application takes a URL from the `stockApi` parameter and makes a server-side request to it, without validating where the URL points:

```
POST /product/stock
stockApi=http://stock.weliketoshop.net:8080/product/stock/check?productId=6
```

Because the request is made **by the server itself**, it can reach internal interfaces that are not accessible from the outside — such as `http://localhost/admin`.

## Exploit

1. **Confirm `/admin` is blocked externally.** Browse to `/admin` — you get an access denied page.

2. **Capture the stock check request.** Visit a product, click "Check stock", intercept the request in Burp Suite, and send it to **Repeater**.

3. **Point `stockApi` to the local admin interface.** Change the value to:

   ```
   stockApi=http://localhost/admin
   ```

   The response now contains the admin interface HTML.

4. **Find the delete URL.** In the HTML, identify the link to delete `carlos`:

   ```
   http://localhost/admin/delete?username=carlos
   ```

5. **Trigger the deletion via SSRF.** Submit this URL in `stockApi`:

   ```
   stockApi=http://localhost/admin/delete?username=carlos
   ```

   The lab is solved.

## Why it worked
- The server fetches whatever URL is in `stockApi` — no validation.
- Requests to `localhost` come from the server itself, so internal access controls are bypassed.
- The admin interface trusts requests from the local machine and does not require authentication.

## Fix
- Validate the `stockApi` URL against a **whitelist** of allowed hosts/paths.
- Block requests to private and loopback ranges (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`).
- Do not trust requests based on source IP; enforce authentication on internal endpoints.

## Takeaway
If the server makes requests to a user-controlled URL, the attacker can use the server as a proxy to reach internal services. Loopback is not a security boundary — it is a trust assumption that SSRF breaks.
