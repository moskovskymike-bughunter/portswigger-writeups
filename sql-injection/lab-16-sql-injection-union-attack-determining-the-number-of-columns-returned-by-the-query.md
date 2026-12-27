# Lab: SQL injection UNION attack, determining the number of columns returned by the query

**Difficulty:** Practitioner  
**Topic:** SQL Injection / UNION Attack  
**Status:** ✅ Solved  
**Lab:** `https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns`

## Goal
The product category filter is vulnerable to SQL injection, and the query results are returned in the response. Determine the number of columns returned by the original query by injecting a `UNION SELECT` with `NULL` values.

## Vulnerability
The `category` parameter is concatenated directly into the SQL query:

```sql
SELECT name, price, ... FROM products WHERE category = '<input>'
```

Because the input is not parameterized, an attacker can append a `UNION SELECT`. But `UNION` requires both `SELECT` statements to return the **same number of columns** — otherwise the database throws an error. This error/no-error difference is the oracle used to count columns.

## Exploit

1. Intercept the category filter request in Burp Suite.
2. Inject a single `NULL`:

   ```
   ' UNION SELECT NULL--
   ```

   The response returns an error: the number of columns does not match.

3. Add `NULL`s one by one until the error disappears:

   ```
   ' UNION SELECT NULL, NULL--
   ```

   Still an error.

4. Add a third `NULL`:

   ```
   ' UNION SELECT NULL, NULL, NULL--
   ```

   No error. The query executes, and an extra row containing `NULL` values is added to the result set. The lab is solved.

## Why it worked
- `UNION` requires both `SELECT` statements to have the same column count.
- `NULL` is compatible with any data type, so it can fill any column without type errors.
- The count at which the error disappears reveals the number of columns in the original query.

## Fix
Use parameterized queries (prepared statements) so user input is never concatenated into SQL:

```python
cursor.execute(
    "SELECT name, price, description FROM products WHERE category = ?",
    (category,)
)
```

Also validate/whitelist the `category` parameter.

## Takeaway
`UNION SELECT NULL, ...` is a column-count oracle. Start with one `NULL` and add more until the error disappears — the last successful count is the width of the original query. This is the first step of every UNION-based SQL injection.
