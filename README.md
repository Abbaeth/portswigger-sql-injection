# PortSwigger Web Security Academy — SQL Injection

## Overview

This repository documents my practical learning and security research into SQL Injection vulnerabilities through the PortSwigger Web Security Academy.

The objective is to develop a practical understanding of how SQL Injection vulnerabilities occur, how they can be identified and exploited in authorised environments, and how developers can prevent them.

Rather than simply collecting payloads, I document the methodology, technical reasoning, HTTP requests and responses, observations, exploitation techniques, results, and security lessons from each lab.

## Learning Objectives

- Understand SQL Injection fundamentals.
- Identify SQL Injection vulnerabilities in application inputs.
- Perform authentication bypass through SQL Injection.
- Understand database fingerprinting and enumeration.
- Perform UNION-based SQL Injection.
- Explore error-based SQL Injection.
- Practise blind SQL Injection techniques.
- Understand time-based and out-of-band SQL Injection.
- Investigate filtering and encoding bypass techniques.
- Understand security impact and defensive programming practices.

## Lab Progress

| No. | Lab | Difficulty | Status |
|---|---|---|---|
| 01 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | Apprentice | Completed |
| 02 | SQL injection vulnerability allowing login bypass | Apprentice | Completed |
| 03 | SQL injection attack, querying the database type and version on Oracle | Practitioner | Completed |
| 04 | SQL injection attack, querying the database type and version on MySQL and Microsoft | Practitioner | Completed |
| 05 | SQL injection attack, listing the database contents on non-Oracle databases | Practitioner | Completed |
| 06 | SQL injection attack, listing the database contents on Oracle | Practitioner | Completed |
| 07 | SQL injection UNION attack, determining the number of columns returned by the query | Practitioner | Completed |
| 08 | SQL injection UNION attack, finding a column containing text | Practitioner | Completed |
| 09 | SQL injection UNION attack, retrieving data from other tables | Practitioner | Completed |
| 10 | SQL injection UNION attack, retrieving multiple values in a single column | Practitioner | Completed |
| 11 | Blind SQL injection with conditional responses | Practitioner | Completed |
| 12 | Blind SQL injection with conditional errors | Practitioner | Completed |
| 13 | Blind SQL injection with time delays | Practitioner | Completed |
| 14 | Blind SQL injection with time delays and information retrieval | Practitioner | Completed |
| 15 | Blind SQL injection with out-of-band interaction | Practitioner | Deferred |
| 16 | Blind SQL injection with out-of-band data exfiltration | Practitioner | Deferred |
| 17 | SQL injection with filter bypass via XML encoding | Practitioner | Completed |

### Progress Summary

| Metric | Count |
|---|---:|
| Total documented labs | 17 |
| Completed | 15 |
| Deferred | 2 |
| Completion rate | 88.2% |

**Note:** Labs 15 and 16 are documented as deferred because the practical out-of-band testing has not yet been completed. They are not represented as solved.

## Repository Structure

```text
portswigger-sql-injection/
│
├── README.md
│
├── labs/
│   ├── 01-retrieve-hidden-data.md
│   ├── 02-login-bypass.md
│   ├── 03-querying-database-version-oracle.md
│   ├── 04-querying-database-version-mysql-microsoft.md
│   ├── 05-listing-database-contents-non-oracle.md
│   ├── 06-listing-database-contents-oracle.md
│   ├── 07-determine-number-of-columns.md
│   ├── 08-find-column-containing-text.md
│   ├── 09-retrieve-data-from-other-tables.md
│   ├── 10-retrieve-multiple-values-single-column.md
│   ├── 11-blind-sqli-conditional-responses.md
│   ├── 12-blind-sqli-conditional-errors.md
│   ├── 13-blind-sqli-time-delays.md
│   ├── 14-blind-sqli-time-delays-info-retrieval.md
│   ├── 15-blind-sqli-out-of-band.md
│   ├── 16-blind-sqli-out-of-band-data-exfiltration.md
│   └── 17-sqli-filter-bypass-via-xml-encoding.md
│
├── notes/
├── evidence/
└── resources.md
```

## Documentation Approach

Each completed lab is documented using a consistent structure:

1. Lab objective
2. Vulnerability explanation
3. Initial observations
4. Testing methodology
5. Payload analysis
6. Evidence and results
7. Technical findings
8. Lessons learned
9. Security impact
10. Defensive recommendations
11. References

Sensitive information, including passwords, session cookies, authentication tokens, and other credentials, is excluded or redacted from public documentation.

## Tools and Technologies

- Burp Suite Community Edition
- Burp Repeater
- Burp Intruder
- Hackvertor
- SQL
- PostgreSQL
- XML
- HTTP request and response analysis

## Current Learning Status

The SQL Injection learning phase has covered fundamental, UNION-based, error-based, blind, time-based, and XML encoding filter-bypass techniques.

The two out-of-band SQL Injection exercises remain deferred pending practical testing with the required OAST infrastructure.

The next learning phase is **Authentication**, following the broader PortSwigger Web Security Academy roadmap.

## Disclaimer

All practical testing documented in this repository was conducted within authorised PortSwigger Web Security Academy lab environments.

This repository is intended for educational purposes, defensive security research, and the development of practical web application security skills.

## Resources

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [PortSwigger SQL Injection Learning Path](https://portswigger.net/web-security/sql-injection)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

---

**Author:** Abbaeth

**Focus:** Web Application Security | Bug Bounty | Smart Contract Security
