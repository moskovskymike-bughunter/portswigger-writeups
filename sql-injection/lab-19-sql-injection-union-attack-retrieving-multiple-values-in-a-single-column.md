# Lab: SQL injection UNION attack, retrieving multiple values in a single column

**Difficulty:** Practitioner  
**Topic:** SQL Injection / UNION Attack  
**Status:** ✅ Solved  
**Lab:** `https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column`

## Goal
The product category filter is vulnerable to SQL injection, and query results are returned in the response. Use a `UNION` attack to retrieve all usernames and passwords from the `users` table, then log in as the `administrator` user.

## Vulnerability
The `category` parameter is concatenated directly into the SQL query without parameterization:

```sql
SELECT name, price, description FROM products WHERE category = '<input>'
```

An attacker can append a `UNION SELECT` to pull data from other tables. `UNION` requires the same number of columns on both sides and compatible data types. In this lab, the query returns **two columns**, but only **one of them accepts string data** — so both `username` and `password` must be concatenated into that single string column.

## Exploit

1. **Confirm the number of columns.**
   Inject:

   ```
   ' UNION SELECT NULL, NULL--
   ```

   The query returns **2 columns**.

2. **Identify which column accepts strings.**
   Test each column with a string literal:

   ```
   ' UNION SELECT NULL, 'abc'--
   ```

   The first column rejects the string (numeric). The second column accepts it — that is the string-compatible column.

3. **Concatenate username and password into the single string column.**
   In SQLite, string concatenation uses `||`:

   ```
   ' UNION SELECT NULL, username || '~' || password FROM users--
   ```

   The response now contains rows like `administrator~<password>`.

4. **Log in as `administrator`.**
   Use the extracted password to log in via the login form.

## Why it worked
- `UNION` merges the original result set with rows from `users`.
- Column count (2) and string compatibility of the second column were confirmed beforehand.
- `||` concatenates `username` and `password` into one string, fitting the single string-compatible column.
- The application renders that column in the response, exposing the credentials.
- `--` comments out the trailing part of the original query.

## Fix
Use parameterized queries (prepared statements) so user input never becomes part of the SQL code:

```python
cursor.execute(
    "SELECT name, price, description FROM products WHERE category = ?",
    (category,)
)
```

Also validate/whitelist the `category` parameter.

## Takeaway
When only one column accepts strings, concatenate multiple values into it with `||` (SQLite/PostgreSQL) or `CONCAT()` (MySQL). Once the column count and string column are known, `UNION SELECT NULL, username || '~' || password FROM users--` dumps credentials into a single visible column.
