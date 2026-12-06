# Lab 08: SQL Injection UNION Attack — Finding a Column Containing Text

## Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Vulnerability | SQL Injection |
| Difficulty | Practitioner |
| Attack Technique | UNION-based SQL Injection |
| Tool | Burp Suite Community Edition |
| Lab Status | Solved |
| Lab URL | https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text |

---

## 1. Objective

The objective of this lab was to identify which column in the original SQL query accepts string data.

PortSwigger provided a specific string:

```text
8hNZdt
```

I needed to construct a UNION-based SQL injection payload that would make the database retrieve this exact string through a compatible column.

## 2. Vulnerability Concept

UNION-based SQL injection allows an attacker to combine the results of an injected SELECT statement with the results of the application's original SQL query.

However, successful UNION injection requires:

1. Both SELECT statements to return the same number of columns.
2. Corresponding columns to have compatible data types.

Knowing the number of columns is not sufficient. I also needed to determine which column could accept and display string values.

## 3. Methodology and Exploitation

### Step 1: Confirm the Number of Columns

Before identifying the text-compatible column, I established that the original SQL query returned three columns.

This was necessary because the injected UNION SELECT statement had to contain exactly three values.

The column positions were represented as:

| Column | Position |
|---|---|
| Column 1 | First |
| Column 2 | Second |
| Column 3 | Third |

### Step 2: Intercept the HTTP Request

I navigated to the Gifts category and intercepted the request using Burp Suite Community Edition.

Original request:

```http
GET /filter?category=Gifts HTTP/2
```

I sent the intercepted request to Repeater and used it to examine the behaviour of the SQL injection payload.

### Step 3: Test the Second Column

I initially placed the required string in the second column.

Payload:

```sql
' UNION SELECT NULL,'8hNZdt',NULL--
```

Modified request:

```http
GET /filter?category=Gifts' UNION SELECT NULL,'8hNZdt',NULL-- HTTP/2
```

**HTTP response:**

```http
HTTP/2 200 OK
```

The response contained:

```html
<th>8hNZdt</th>
```

**Observation:**

The injected string appeared in the application's response, confirming that the second column could display string data.

However, the lab status still displayed:

```html
<p>Not solved</p>
```

This demonstrated that seeing the string in the response did not, by itself, satisfy the lab's completion condition.

### Step 4: Test the First Column

I moved the string from the second column to the first column while keeping the other two positions as NULL.

Payload:

```sql
' UNION SELECT '8hNZdt',NULL,NULL--
```

This was the payload that successfully completed the lab.

**Observation:**

The browser displayed:

```text
Congratulations, you solved the lab!
```

**Final Result: SOLVED**

The first column was the position that satisfied the lab's completion condition.

---

## 4. Payload Analysis

The successful payload was:

```sql
' UNION SELECT '8hNZdt',NULL,NULL--
```

| Component | Explanation |
|---|---|
| `'` | Closes the original string value. |
| `UNION` | Combines the results of the original query with the injected query. |
| `SELECT` | Begins the injected SQL query. |
| `'8hNZdt'` | Supplies the required string in the first column. |
| First `NULL` | Supplies a placeholder for the second column. |
| Second `NULL` | Supplies a placeholder for the third column. |
| `--` | Comments out the remaining part of the original SQL statement. |

### Why NULL Was Used

I used NULL in the remaining column positions because I only needed to test one column at a time.

This allowed me to isolate the position accepting the required string without introducing unnecessary data.

### Important Observation

The second-column test returned the required string in the HTTP response, but the lab remained unsolved.

The first-column test satisfied the lab's actual completion condition.

This highlights an important distinction between observing an injected value and meeting the specific exploitation objective.

---

## 5. Burp Suite Workflow

The following workflow was used:

1. Opened the PortSwigger lab.
2. Navigated to the Gifts category.
3. Intercepted the HTTP request using Burp Proxy.
4. Sent the request to Repeater.
5. Tested the string in the second column.
6. Inspected the HTTP response.
7. Observed that the string appeared but the lab remained unsolved.
8. Moved the string to the first column.
9. Sent the modified request.
10. Verified successful completion through the browser's congratulations message.

---

## 6. Security Impact

If an application is vulnerable to UNION-based SQL injection, an attacker may be able to:

- Retrieve information from other database tables.
- Expose sensitive application data.
- Extract usernames and passwords.
- Access information that should not be publicly available.
- Potentially compromise user accounts.

The actual impact depends on the database privileges and the application's implementation.

## 7. Root Cause

The underlying vulnerability is unsafe incorporation of user-controlled input into SQL queries.

When an application directly concatenates input into an SQL statement, an attacker may be able to modify the intended query structure and introduce additional SQL operations.

## 8. Remediation

Developers should implement the following protections:

1. **Parameterized queries:** Use prepared statements to separate SQL instructions from user-supplied values.
2. **Input validation:** Validate input according to expected application requirements.
3. **Least privilege:** Restrict database accounts to the minimum permissions necessary.
4. **Secure error handling:** Avoid exposing internal database errors.
5. **Security testing:** Include SQL injection testing during development and security assessments.

---

## 9. Lessons Learned

Through this lab, I learned how to:

- Confirm the number of columns in a UNION-based SQL injection.
- Test individual column positions for string compatibility.
- Use NULL as a placeholder during column testing.
- Understand why matching column count and compatible data types are necessary.
- Interpret HTTP responses during SQL injection testing.
- Distinguish between a successful injection response and actual lab completion.
- Use Burp Proxy and Repeater to modify and test HTTP requests.

### Key Takeaway

Identifying the number of columns is only one part of UNION-based SQL injection.

The next important step is determining which columns accept the data types required for retrieving information.

In this lab, the first column satisfied the required string retrieval condition.

---

## 10. References

- [PortSwigger: SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger: UNION Attacks](https://portswigger.net/web-security/sql-injection/union-attacks)
- [PortSwigger: SQL Injection Cheat Sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)

---

**Final Status: SOLVED**
