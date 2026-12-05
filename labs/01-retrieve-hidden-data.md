# Lab 01: SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data

## Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Vulnerability | SQL Injection |
| Lab difficulty | Apprentice |
| Status | Solved |
| Testing tool | Burp Suite Community Edition |
| HTTP method | GET |
| Injection point | `category` parameter |

**Official Lab:** https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data

## 1. Objective

The objective was to exploit a SQL injection vulnerability in the product category filter to retrieve products that should not normally be displayed.

The application restricted product visibility using a category condition and a release-status condition.

## 2. Initial Observation

The application provided a product filtering feature.

An intercepted request showed:

```http
GET /filter?category=Tech+gifts HTTP/2
```

The application returned HTTP 200 OK and displayed three products belonging to the selected category.

The `category` parameter was identified as the potential injection point.

## 3. Understanding the Vulnerability

The underlying SQL query was conceptually represented as:

```sql
SELECT * FROM products
WHERE category = 'Tech gifts'
AND released = 1
```

The `released = 1` condition ensured that only released products were displayed.

The vulnerability occurred because user-controlled input was incorporated into the SQL query without safe parameterisation.

## 4. Exploitation Methodology

### Test 1: Removing the release restriction

Payload:

```sql
Tech gifts'--
```

The single quote attempted to terminate the original SQL string, while the double hyphen introduced an SQL comment.

This caused the remaining release-status condition to be ignored.

**Observation:** The response contained four products instead of the original three. An additional product, Eye Projectors, appeared.

HTTP response: `200 OK`.

### Test 2: Bypassing category and release restrictions

Payload:

```sql
' OR 1=1--
```

URL-encoded payload:

```text
%27%20OR%201%3D1--
```

The payload manipulated the SQL WHERE clause.

Conceptually, the resulting query became:

```sql
SELECT * FROM products
WHERE category = '' OR 1=1--'
AND released = 1
```

Because `1=1` always evaluates to TRUE, the database returned products without enforcing the original category and release restrictions.

**Observation:** Products from multiple categories appeared in the response.

## 5. Evidence and Verification

The final HTTP response confirmed:

- HTTP status: 200 OK.
- Products from multiple categories were returned.
- The lab status changed to SOLVED.
- PortSwigger displayed the notification: "Congratulations, you solved the lab!"

## 6. Key Technical Lessons

1. SQL injection can manipulate the logical conditions of a WHERE clause.
2. A single quote can terminate a string literal in a vulnerable SQL query.
3. SQL comment syntax can neutralise the remaining part of a query.
4. An always-true condition such as `1=1` can bypass restrictive conditions.
5. A successful HTTP 200 response does not necessarily indicate that the application behaved securely.

## 7. Security Impact

An attacker exploiting this vulnerability could retrieve products that should remain hidden.

Depending on the affected application and database permissions, similar SQL injection vulnerabilities could expose sensitive records or enable more serious database manipulation.

## 8. Recommended Remediation

Developers should:

- Use parameterised queries or prepared statements.
- Avoid dynamically concatenating untrusted input into SQL statements.
- Apply least-privilege permissions to database accounts.
- Validate input according to business requirements.
- Perform security testing on database-backed application features.

## 9. Conclusion

This lab demonstrated how SQL injection can manipulate a vulnerable WHERE clause to bypass application restrictions.

Two approaches were tested:

- Removing the release restriction using SQL comment syntax.
- Bypassing both category and release restrictions using an always-true condition.

The second technique successfully completed the lab.

**Result: Successfully solved.**
