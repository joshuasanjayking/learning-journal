# SQL Injection

## What it is
SQL injection happens when user input is glued into a database query, so an attacker can change what the query does. Impact ranges from reading data they shouldn't see to logging in as another user, or modifying and deleting data.

## How to spot it
Try each input field (search boxes, filters, login forms, URL parameters) with:
- a single quote `'` and watch for errors or odd behaviour
- boolean conditions (`OR 1=1` vs `OR 1=2`) and compare the responses
- payloads that cause a **time delay**
- **out-of-band** payloads that make the database contact a server you control

It isn't only the `WHERE` clause. It can appear in `UPDATE`, `INSERT`, table or column names, and `ORDER BY`.

## Core ideas I've practised

### 1. Retrieving hidden data
A shop filters products with `WHERE category = 'Gifts' AND released = 1`. Injecting into the category changes the logic:
- `'` closes the string
- `OR 1=1` is always true, so every row matches
- `--` comments out the rest, including `AND released = 1`

**Careful:** `OR 1=1` can reach `UPDATE` or `DELETE` queries too, so on real systems it can destroy data. Only test with permission.

### 2. Subverting login logic
`SELECT * FROM users WHERE username = 'x' AND password = 'y'`
Entering `administrator'--` as the username comments out the password check.

### 3. UNION attacks
`UNION SELECT` adds a second query whose results appear in the page, which can pull data from other tables. (Next to practise.)

### 4. Blind SQL injection
No data or errors come back, so you infer answers from how the app behaves: a response difference, a time delay, or an out-of-band request.

### 5. Second-order SQL injection
The input is stored safely first (e.g. a username like `admin'--`), then a **different** feature reads it back and puts it into a query unsafely. The mistake is trusting data because it came from your own database. Scanners often miss it because nothing happens when you submit.

### 6. Examining the database
Databases differ in string concatenation, comments, version queries and error messages. Finding the version (e.g. `SELECT * FROM v$version` on Oracle) tells you which techniques will work. `information_schema.tables` lists tables on most databases.

## Defence
Use **parameterised queries** (placeholders) everywhere, on reads as well as writes. Treat anything user-controlled as data, never as code.

## Labs solved
**Lab 1: SQL injection in the WHERE clause, retrieving hidden data.** I added `' OR 1=1--` to the category filter and the unreleased products appeared.

![Lab 1 solved](../assets/portswigger-sqli-hidden-data-1.png)
![Lab 1 payload in the category filter](../assets/portswigger-sqli-hidden-data-2.png)

**Lab 2: SQL injection allowing login bypass.** I entered `administrator'--` as the username, which removed the password check.

![Lab 2 solved](../assets/portswigger-sqli-login-bypass.png)

