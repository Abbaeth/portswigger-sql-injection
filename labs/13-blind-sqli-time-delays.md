# Lab 13: Blind SQL Injection with Time Delays

## Lab Information

| Field | Details |
|---|---|
| Platform | PortSwigger Web Security Academy |
| Vulnerability | Blind SQL Injection |
| Difficulty | Practitioner |
| Attack Technique | Time-Based Blind SQL Injection |
| Database | PostgreSQL |
| Injection Point | `TrackingId` Cookie |
| Tool | Burp Suite Community Edition |
| Testing Tool | Burp Repeater |
| Status | Solved |

**Official Lab:** https://portswigger.net/web-security/sql-injection/blind/lab-time-delays

---

## 1. Objective

Exploit a blind SQL injection vulnerability to cause a deliberate database delay and use the application's response time to confirm successful SQL injection.

The objective was to make the database pause for approximately 10 seconds without relying on visible database output or error messages.

## 2. Vulnerability Overview

Blind SQL injection occurs when an application is vulnerable to SQL injection but does not directly expose the results of injected queries.

In time-based blind SQL injection, an attacker injects a database-specific command that causes the database to delay execution.

The response time becomes the indicator used to determine whether the injected SQL statement was executed.

For this lab, PostgreSQL's `pg_sleep()` function was used to introduce a 10-second delay.

## 3. Initial Observation

The application accepted a request containing a `TrackingId` cookie.

The original request was captured through Burp Suite Proxy and transferred to Burp Repeater for testing.

Original cookie:

```http
TrackingId=gH1UYuj8K1DvjSxz
```

**Observation:** The original request returned an immediate response.

This established the baseline response behaviour before introducing the SQL injection payload.

## 4. Testing Methodology

### Step 1: Establish a baseline

The original request was sent through Burp Repeater.

**Result:** Immediate response.

### Step 2: Inject the time-delay payload

The `TrackingId` cookie was modified using the following payload:

```sql
gH1UYuj8K1DvjSxz'||pg_sleep(10)--
```

Modified cookie structure:

```http
TrackingId=<original-value>'||pg_sleep(10)--
```

### Step 3: Analyse the payload

| Payload Component | Explanation |
|---|---|
| `'` | Closes the original SQL string. |
| `||` | PostgreSQL string concatenation operator. |
| `pg_sleep(10)` | Pauses PostgreSQL execution for 10 seconds. |
| `--` | Comments out the remaining SQL statement. |

### Step 4: Send the modified request

The modified request was sent using Burp Repeater.

**Observed result:** Approximately 10 seconds of response delay.

The server returned:

```http
HTTP/2 200 OK
```

This demonstrated that the request completed successfully despite the deliberate delay.

## 5. Evidence and Results

| Test | Observation |
|---|---|
| Original request | Immediate response |
| Modified request | Approximately 10-second delay |
| HTTP response status | HTTP/2 200 OK |
| Injected function | `pg_sleep(10)` |
| Injection point | `TrackingId` cookie |

The difference between the original and modified response times provided evidence that the injected sleep expression was being executed.

## 6. Lab Completion Verification

PortSwigger displayed the following confirmation:

**Congratulations, you solved the lab!**

The lab was successfully completed.

## 7. Technical Findings

The exercise demonstrated that:

1. SQL injection can exist even when an application does not display database query results.
2. Database execution time can be used as an information channel.
3. PostgreSQL provides the `pg_sleep()` function for introducing execution delays.
4. An HTTP 200 response does not mean that a request is free from SQL injection.
5. Comparing normal and modified response times helps identify time-based SQL injection.

## 8. Security Impact

If exploited in a real application, time-based SQL injection could allow an attacker to:

- Infer information from database responses through timing differences.
- Extract sensitive database information through repeated conditional timing tests.
- Consume database resources through repeated delay-inducing queries.
- Degrade application availability through excessive database execution delays.

## 9. Defensive Recommendations

Developers should:

- Use parameterized queries and prepared statements.
- Avoid dynamically constructing SQL queries using untrusted input.
- Apply strict input handling and validation.
- Restrict database account permissions.
- Monitor unusual database execution times.
- Apply appropriate query execution timeouts.
- Avoid relying on error suppression as a SQL injection defence.

## 10. Lessons Learned

This lab introduced time-based blind SQL injection.

Unlike conditional-response and conditional-error techniques, this method relies on measurable execution delays rather than visible application content or database errors.

The most important lesson was understanding how a database delay can expose a vulnerability even when the application returns a normal HTTP response.

## 11. References

- [PortSwigger: Blind SQL Injection](https://portswigger.net/web-security/sql-injection/blind)
- [PortSwigger: Blind SQL Injection with Time Delays](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays)
- [PostgreSQL: pg_sleep Function](https://www.postgresql.org/docs/current/functions-datetime.html)
