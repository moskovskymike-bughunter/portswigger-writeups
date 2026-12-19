# Lab: OS command injection, simple case

**Difficulty:** Apprentice  
**Topic:** OS Command Injection  
**Status:** ✅ Solved  
**Lab:** `https://portswigger.net/web-security/os-command-injection/lab-simple`

## Goal
The product stock checker executes a shell command containing user-supplied product and store IDs, and returns the raw output. Execute the `whoami` command to determine the current user.

## Vulnerability
The application passes user input directly into a system shell command without sanitization:

```
stockreport.pl 381 29
```

The `storeID` parameter is concatenated into the command string. Shell metacharacters like `|`, `;`, `&`, and `$()` are interpreted by the shell, allowing an attacker to append arbitrary commands.

## Exploit

1. **Intercept the stock check request** in Burp Suite.
2. **Modify the `storeID` parameter** to inject the `whoami` command:

   ```
   storeID=1|whoami
   ```

   The pipe (`|`) character chains the output of the original command into `whoami`, and the result is returned in the response.

3. **Observe the response** — it contains the name of the current user (e.g., `peter` or `www-data`).

## Why it worked
- The application calls a shell command with user-controlled arguments.
- The `|` separator is interpreted by the shell, not by the application.
- The command output is returned directly in the HTTP response (in-band injection).
- No input validation or escaping is performed on the `storeID` parameter.

## Fix
- Avoid passing user input to shell commands. Use language-native APIs instead (e.g., `subprocess.run()` with a list of arguments, `shell=False`).
- If shell execution is unavoidable, validate input against a strict allowlist (e.g., numeric IDs only).
- Escape shell metacharacters using `shlex.quote()` in Python or equivalent functions.
- Run the web server with least privilege so injected commands have limited impact.

## Takeaway
When user input reaches a shell command without escaping, shell metacharacters become command separators. A simple `|whoami` is enough to prove arbitrary command execution — and the output comes straight back in the response.

That's **in-band** command injection: the result is visible in the HTTP response. When output isn't reflected, it becomes **blind** command injection — you have to confirm execution via time delays (`sleep 5`), out-of-band channels (DNS/HTTP callbacks), or by redirecting output to a file you can read.
