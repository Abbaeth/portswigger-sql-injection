# Lab 02 — SQL Injection Vulnerability Allowing Login Bypass

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Category | SQL Injection |
| Difficulty | Apprentice |
| Status | Solved |
| Vulnerability | Authentication Bypass |
| Lab URL | https://portswigger.net/web-security/sql-injection/lab-login-bypass |

## 1. Objective

Exploit an SQL injection vulnerability in the login functionality to authenticate as the `administrator` user without knowing the administrator's password.

## 2. Vulnerability Concept

SQL injection occurs when an application incorporates user-controlled input into an SQL query without properly handling or validating that input.

In this lab, the username field was vulnerable to SQL injection.

The vulnerability allowed us to manipulate the authentication query by injecting SQL syntax into the username parameter.

## 3. Initial Observation

I intercepted the login request using Burp Suite.

The original login request contained the following parameters:

```http
POST /login HTTP/2

csrf=[REDACTED]&username=wiener&password=peter
```

The application returned an invalid username or password message when normal credentials were submitted.

This established the baseline behaviour.

## 4. Exploitation Methodology

### Step 1: Intercept the Login Request

I used Burp Suite Proxy to intercept the login request submitted through the browser.

### Step 2: Modify the Username Parameter

I replaced the original username with:

```text
administrator'--
```

The password field was populated with an arbitrary value.

The URL-encoded username payload was:

```text
administrator%27--
```

### Step 3: Forward the Modified Request

I forwarded the modified request to the application.

The application processed the injected SQL syntax and redirected the request to the administrator account.

## 5. Payload Analysis

**Payload:**

```sql
administrator'--
```

**Explanation:**

- `administrator`: Specifies the target username.
- `'`: Terminates the SQL string containing the username.
- `--`: Begins an SQL comment, causing the remaining part of the query to be ignored in the relevant SQL dialect.

A conceptual representation of the vulnerable authentication query is:

```sql
SELECT * FROM users
WHERE username = 'administrator'--'
AND password = 'anything';
```

After the SQL comment is interpreted, the password condition is effectively excluded.

The application can therefore authenticate the administrator account without validating the supplied password.

*Note: This is a conceptual representation of the query, not a verified copy of the application's actual SQL statement.*

## 6. Evidence and Results

The modified request produced the following response:

```http
HTTP/2 302 Found
Location: /my-account?id=administrator
Set-Cookie: session=[REDACTED]
```

**Interpretation:**

- `302 Found`: The application redirected the request.
- `Location: /my-account?id=administrator`: The destination was the administrator's account page.
- `Set-Cookie`: The application issued a session cookie.

The initial Repeater test required additional session handling before the browser reflected the authenticated state.

I subsequently repeated the attack through Burp Proxy interception, forwarded the modified request, and successfully accessed the administrator account.

**Final verification: PortSwigger displayed the lab as Solved.**

## 7. Lessons Learned

1. SQL injection can compromise authentication mechanisms.
2. An attacker does not necessarily need to know a user's password when the authentication query is vulnerable.
3. SQL comment syntax can be abused to remove parts of a database query.
4. Burp Suite Proxy interception allows modification of application requests before they reach the server.
5. A successful authentication response must be distinguished from merely receiving an HTTP response.
6. Session cookies and CSRF tokens must be handled correctly when reproducing authenticated requests.

## 8. Security Impact

A successful authentication bypass can allow an unauthorised attacker to access another user's account.

Depending on the privileges of the compromised account, the consequences may include:

- Unauthorised access to sensitive information.
- Account takeover.
- Privilege escalation.
- Unauthorised modification of application data.
- Administrative access to application functionality.

## 9. Recommended Remediation

Developers should:

1. Use parameterised SQL queries and prepared statements.
2. Avoid constructing SQL queries through string concatenation.
3. Apply appropriate input validation.
4. Implement secure authentication and session management.
5. Avoid exposing sensitive database errors to users.
6. Apply least-privilege principles to database accounts.

Example of a safer parameterised query:

```sql
SELECT * FROM users
WHERE username = ?
AND password = ?;
```

The values should be supplied separately through the database driver's parameter-binding mechanism.

## 10. Conclusion

This lab demonstrated how SQL injection in a login form can bypass authentication by manipulating the structure of an SQL query.

By submitting `administrator'--` as the username, I was able to bypass the password condition and access the administrator account.

The lab reinforced the importance of parameterised queries and secure handling of user-controlled input.
