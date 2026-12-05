# PortSwigger Web Security Academy — SQL Injection

## Overview

This repository documents my practical learning and research into SQL Injection vulnerabilities through the PortSwigger Web Security Academy.

The objective is to understand how SQL Injection vulnerabilities occur, how they can be identified and exploited in authorised lab environments, and how developers can prevent them.

Rather than simply collecting payloads, I document the methodology, technical reasoning, observations, results, and security lessons from each completed lab.

## Learning Objectives

- Understand SQL Injection fundamentals.
- Identify SQL Injection vulnerabilities in application inputs.
- Perform UNION-based SQL Injection.
- Explore database enumeration techniques.
- Understand error-based SQL Injection.
- Practise blind SQL Injection techniques.
- Understand out-of-band SQL Injection.
- Analyse filtering and encoding bypass techniques.
- Understand defensive measures and secure coding practices.

## Lab Progress

| No. | Lab | Difficulty | Status |
|---|---|---|---|
| 01 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | Apprentice | Completed |
| 02 | SQL injection vulnerability allowing login bypass | Apprentice | Completed |
| 03–18 | Additional SQL Injection labs | Practitioner | In progress / Deferred |

## Repository Structure

```text
portswigger-sql-injection/
│
├── README.md
├── labs/
├── notes/
├── evidence/
└── resources.md
```

## Documentation Approach

Each lab write-up includes:

1. Lab objective
2. Vulnerability explanation
3. Initial observations
4. Testing methodology
5. Payload analysis
6. Evidence and results
7. Lessons learned
8. Security impact
9. Remediation

## Disclaimer

All practical testing documented in this repository was conducted within authorised PortSwigger Web Security Academy lab environments.

This repository is intended for educational and defensive security research purposes.

## Resources

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [SQL Injection Learning Path](https://portswigger.net/web-security/sql-injection)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

---

**Author:** Abbaeth  
**Focus:** Web Application Security | Bug Bounty | Smart Contract Security
