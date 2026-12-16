# Lab: Username enumeration via different responses

**Difficulty:** Apprentice  
**Topic:** Authentication / Username Enumeration  
**Status:** ✅ Solved  
**Lab:** `https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses`

## Goal
The lab is vulnerable to username enumeration and password brute-force. One account has a predictable username and password from the provided wordlists. Enumerate a valid username, brute-force its password, and access the account page.

## Vulnerability
The login form returns **different error messages** depending on whether the username exists:

- Invalid username → `Invalid username`
- Valid username, wrong password → `Incorrect password`

This difference lets an attacker enumerate valid usernames, and then brute-force the password for the confirmed user.

## Exploit

1. **Capture the login request.** Submit an invalid username and password, then find the `POST /login` request in Burp (Proxy > HTTP history).

2. **Enumerate usernames with Intruder (Sniper).**
   - Send the request to Intruder.
   - The `username` parameter is already a payload position: `username=§invalid-username§`.
   - Keep the password static.
   - Load the candidate usernames wordlist.
   - Start the attack and sort by **Length**.
   - One response is longer than the others. Compare it: other responses say `Invalid username`, this one says `Incorrect password`. Note the username.

3. **Brute-force the password.**
   - Clear the payload positions.
   - Set the identified username as static: `username=<identified-user>`.
   - Add a payload position to the password: `password=§invalid-password§`.
   - Load the candidate passwords wordlist.
   - Start the attack and look at the **Status** column.
   - All responses are `200`, except one which is `302`. The `302` means a successful login (redirect to the account page). Note the password.

4. **Log in** with the found username and password, then access the account page to solve the lab.

## Why it worked
- The server leaks whether a username exists by returning different error messages.
- Once a valid username is confirmed, the password can be brute-forced.
- A successful login returns `302` (redirect), while failed attempts return `200` (form re-rendered with an error).

## Fix
- Return a **generic error message** for both cases: `Invalid username or password`.
- Add **rate limiting** and **account lockout** after repeated failed attempts.
- Use **CAPTCHA** or other anti-automation controls on the login form.

## Takeaway
Different error messages are an enumeration oracle. Once a valid username is known, brute-force becomes much cheaper — and a single `302` among `200`s is the tell.
