# Lab 11: Blind SQL Injection with Conditional Responses

## Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Vulnerability | Blind SQL Injection |
| Difficulty | Practitioner |
| Attack Technique | Boolean-based Blind SQL Injection |
| Tool | Burp Suite Community Edition |
| Testing Tool | Burp Repeater and Intruder |
| Injection Point | `TrackingId` Cookie |
| Target Table | `users` |
| Target Account | `administrator` |
| Password Length | 20 characters |
| Lab Status | Solved |
| Lab URL | [Blind SQL injection with conditional responses](https://portswigger.net/web-security/sql-injection/blind/lab-conditional-responses) |

---

## 1. Objective

The objective was to exploit a blind SQL injection vulnerability in the `TrackingId` cookie to retrieve the administrator's password.

Unlike UNION-based SQL injection, this lab did not directly display database query results.

Instead, the application returned different responses depending on whether an injected SQL condition evaluated to TRUE or FALSE.

The goal was to use these conditional responses to determine the administrator's password character by character and authenticate as the administrator.

## 2. Vulnerability Concept

Blind SQL injection occurs when an application is vulnerable to SQL injection but does not directly display the results of the injected query.

An attacker can still extract information by observing differences in application behaviour.

In Boolean-based blind SQL injection, the attacker injects conditions that evaluate to either TRUE or FALSE.

The application may respond differently depending on the result.

For example:

- TRUE condition: `Welcome back!` appears.
- FALSE condition: `Welcome back!` disappears.

By repeatedly testing conditions, an attacker can infer sensitive information from the database without seeing the query results directly.

## 3. Initial Observation

The vulnerable input was the `TrackingId` cookie.

The application normally processed requests such as:

```http
GET /filter?category=Pets HTTP/2
```

The initial tests were performed by modifying the `TrackingId` cookie in Burp Suite.

The objective was to determine whether SQL injection was possible and whether the application's response could be used as a Boolean indicator.

## 4. Methodology and Testing

### Step 1: Confirm the Boolean-Based SQL Injection

I first tested a condition that should evaluate to TRUE.

**Payload:**

```sql
xyz123' AND '1'='1
```

**Observation:**

The application displayed:

```text
Welcome back!
```

Next, I tested a condition that should evaluate to FALSE.

**Payload:**

```sql
xyz123' AND '1'='2
```

**Observation:**

The `Welcome back!` message disappeared.

**Conclusion:**

The difference between the two responses confirmed that the `TrackingId` cookie was vulnerable to Boolean-based SQL injection.

The presence or absence of the welcome message could be used as a Boolean indicator.

### Step 2: Determine the Administrator Password Length

After confirming the vulnerability, I tested the length of the administrator's password.

**Payload:**

```sql
' AND (SELECT 'a' FROM users WHERE username='administrator' AND LENGTH(password)=20)='a'--
```

**HTTP Response:**

```http
HTTP/2 200 OK
```

**Response Evidence:**

```html
<div>Welcome back!</div>
```

**Explanation:**

The payload contains a subquery that checks whether the administrator's password has exactly 20 characters.

Breaking down the query:

| SQL Component | Purpose |
|---|---|
| `SELECT 'a'` | Returns a test string if the condition matches |
| `FROM users` | Specifies the database table |
| `WHERE username='administrator'` | Targets the administrator account |
| `LENGTH(password)=20` | Checks whether the password contains 20 characters |
| `='a'` | Compares the returned value with the expected string |
| `--` | Comments out the remaining SQL statement |

Because the application displayed `Welcome back!`, the condition evaluated to TRUE.

**Conclusion:** The administrator's password contains 20 characters.

### Step 3: Test Individual Password Characters

After determining the password length, I moved to character-by-character extraction.

The following payload tested whether the first character of the administrator's password was `a`.

**Payload:**

```sql
' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='a'--
```

**Explanation:**

| SQL Component | Purpose |
|---|---|
| `SUBSTRING(password,1,1)` | Extracts one character starting at position 1 |
| `FROM users` | Retrieves the value from the users table |
| `WHERE username='administrator'` | Targets the administrator account |
| `='a'` | Checks whether the extracted character equals `a` |

If the character matched, the application displayed `Welcome back!`.

If it did not match, the message disappeared.

This same technique was repeated for subsequent character positions.

### Step 4: Automate Password Extraction with Burp Intruder

Manually testing every possible character at every password position would be time-consuming.

I therefore used Burp Intruder to automate the process.

**Configuration:**

| Setting | Configuration |
|---|---|
| Tool | Burp Intruder |
| Attack Type | Sniper |
| Payload Position | Character comparison value |
| Payload Markers | `$a$` |
| Character Set | `a-z` and `0-9` |
| Number of Candidate Characters | 36 |
| Grep-Match | `Welcome back!` |
| Password Length | 20 characters |

**Payload template:**

```sql
' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='$a$'--
```

I highlighted the character being tested and configured Intruder to use the payload marker.

The payload list contained:

- Lowercase letters: `a-z`
- Digits: `0-9`

This produced 36 possible characters for each position.

**Extraction Process:**

1. Configure the first character position.
2. Start the Intruder attack.
3. Examine the Grep-Match results.
4. Identify the request containing `Welcome back!`.
5. Record the matching character.
6. Change the substring position from 1 to 2.
7. Repeat the process until all 20 characters have been identified.

The `Welcome back!` response acted as the indicator that the tested character was correct.

This allowed the password to be extracted one character at a time.

### Step 5: Administrator Authentication

After recovering the administrator's password, I navigated to the application's login page and authenticated using the extracted credentials.

The browser displayed the lab completion message:

```text
Congratulations, you solved the lab!
```

**Final Status: SOLVED**

---

## 5. Evidence Collected

The following evidence was collected during the exercise:

| Test | Observation |
|---|---|
| TRUE Boolean condition | `Welcome back!` appeared |
| FALSE Boolean condition | `Welcome back!` disappeared |
| Password length test | Confirmed 20 characters |
| Character extraction | Successfully identified characters individually |
| Intruder automation | Used 36 candidate characters per position |
| Administrator login | Successful |
| Lab verification | Congratulations message displayed |

All sensitive authentication information has been excluded from this report.

## 6. Lessons Learned

This lab reinforced the following concepts:

### A. Blind SQL Injection Does Not Require Direct Database Output

An attacker does not necessarily need to see database query results to extract sensitive information.

Differences in application responses can reveal information.

### B. Boolean Conditions Can Reveal Database Information

TRUE and FALSE conditions can be used to test assumptions about database contents.

### C. Subqueries Allow Targeted Database Checks

A subquery can retrieve or test information from another table within an injected condition.

### D. Character-by-Character Extraction

The `SUBSTRING()` function allows an attacker to test individual characters of a sensitive value.

### E. Automation Improves Efficiency

Burp Intruder can automate repetitive character testing and identify successful conditions using Grep-Match.

### F. Information Disclosure Can Lead to Account Compromise

A seemingly minor difference in application responses can expose sensitive credentials and potentially lead to administrator account compromise.

## 7. Security Impact

If this vulnerability existed in a production application, an attacker could potentially:

- Extract sensitive database information.
- Recover usernames and passwords.
- Compromise privileged accounts.
- Gain unauthorised access to application functionality.
- Access information belonging to other users.

The absence of direct database output does not make a SQL injection vulnerability harmless.

## 8. Recommended Remediation

### A. Use Parameterised Queries

Applications should use prepared statements and parameterised queries rather than directly incorporating user-controlled input into SQL statements.

### B. Avoid Trusting Client-Controlled Cookies

Cookies such as `TrackingId` must be treated as untrusted input and handled safely.

### C. Apply Least-Privilege Database Permissions

The application's database account should only have the permissions required for its legitimate operations.

### D. Protect Password Storage

Passwords should be stored using secure password-hashing algorithms with unique salts.

### E. Avoid Observable Database-Dependent Responses

Applications should avoid exposing unnecessary differences in responses that reveal sensitive database conditions.

### F. Implement Secure Error Handling

Database errors and diagnostic details should not be exposed to users.

## 9. References

- [PortSwigger — SQL Injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger — Blind SQL Injection](https://portswigger.net/web-security/sql-injection/blind)
- [PortSwigger — Blind SQL Injection with Conditional Responses](https://portswigger.net/web-security/sql-injection/blind/lab-conditional-responses)
- [PortSwigger — Burp Intruder](https://portswigger.net/burp/documentation/desktop/tools/intruder)

---

## 10. Final Takeaway

The most important lesson from this lab is that database information can be extracted even when the application does not directly display query results.

By using Boolean conditions, SQL subqueries, character extraction, and Burp Intruder automation, I successfully recovered the administrator's password and authenticated as the administrator.

**Primary Technique:** Boolean-based Blind SQL Injection.

**Extraction Method:** Character-by-character password extraction.

**Automation Tool:** Burp Intruder.

**Lab Result:** Successfully completed.
