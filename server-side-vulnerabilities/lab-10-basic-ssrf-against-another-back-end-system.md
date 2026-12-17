# Lab: Basic SSRF against another back-end system

**Difficulty:** Apprentice  
**Topic:** SSRF (Server-Side Request Forgery)  
**Status:** ✅ Solved  
**Lab:** `https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system`

## Goal
The stock check feature fetches data from an internal system. Use it to scan the internal `192.168.0.X` range for an admin interface on port `8080`, then use it to delete the user `carlos`.

## Vulnerability
The `stockApi` parameter accepts a URL and the server makes a request to it without validation. Unlike the localhost case, the target here is **another machine** in the private `192.168.0.0/24` network — unreachable from the outside, but reachable from the application server.

Because internal systems are protected by network topology, they often have weaker security and may expose admin functionality without authentication.

## Exploit

1. **Capture the stock check request.** Visit a product, click "Check stock", intercept the request in Burp Suite, and send it to **Intruder**.

2. **Set up the SSRF payload.**
   Change `stockApi` to:

   ```
   http://192.168.0.1:8080/admin
   ```

   Highlight the final octet (`1`) and add a payload position:

   ```
   http://192.168.0.§1§:8080/admin
   ```

3. **Configure the payload.**
   In the Payloads panel, choose **Numbers** and set:
   - From: `1`
   - To: `255`
   - Step: `1`

   This scans the entire `/24` range (every possible value of the last octet).

4. **Start the attack.** Sort by the **Status** column. One request returns `200` — that's the internal admin interface. In my case, the host was `192.168.0.63`.

5. **Use the admin interface.** Send that request to **Repeater** and change the path to:

   ```
   /admin/delete?username=carlos
   ```

   The lab is solved.

## Why it worked
- The server fetches any URL in `stockApi` — no validation of the host or network range.
- The private `192.168.0.0/24` range is not routable from the internet, but the application server can reach it.
- The internal admin interface trusts requests from inside the network and does not require authentication.
- A `/24` scan is only 255 requests — small enough to brute-force quickly in Intruder.

## Fix
- Validate `stockApi` against a **whitelist** of allowed hosts/paths.
- Block requests to private and loopback ranges (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`).
- Enforce authentication on internal endpoints instead of trusting the network location.
- Use a dedicated egress proxy that only allows known destinations.

## Takeaway
SSRF doesn't stop at `localhost`. If the server can reach an internal network, the attacker can use it as a port scanner and pivot into back-end systems that were never meant to be exposed.
