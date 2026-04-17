# Cybersecurity-Projects
---

## [Minor Project: Vulnerability Assessment & Infrastructure Scanning](Minor-Project/Minor%20project.pdf)

### Overview
Automated vulnerability scanning and assessment of network infrastructure using professional-grade security scanners.

### Key Components
* **Infrastructure Scanning:** Utilization of **OpenVAS** to identify system-level weaknesses.
* **Vulnerability Enumeration:** Comprehensive CSV-based tracking of identified CVEs.
* **Risk Assessment:** Categorization of findings based on technical impact and remediation urgency.
* **Tools:** OpenVAS, Kali Linux, Metasploitab-2 Linux

---

## [Major Project: Advanced Web Application Security Audit](Major-Project/Major%20Project.pdf)

### Overview
A deep-dive security audit of the **OWASP Juice Shop** platform. The audit focuses on identifying authentication/authorization flaws, mapping application architecture, and testing business logic vulnerabilities.

### Key Vulnerabilities Identified
| ID | Vulnerability Name | OWASP Category | Severity |
| :--- | :--- | :--- | :--- |
| 01 | Insecure Direct Object Reference (IDOR) | Broken Access Control | **High** |
| 02 | SQL Injection (Auth Bypass) | Injection | **Critical** |
| 03 | Reflected XSS via Event Handlers | Cross-Site Scripting | **Medium** |
| 05 | Poison Null Byte Injection | Improper Input Validation | **High** |
| 06 | Broken Authentication (Brute Force) | Identification & Auth Failures | **High** |
| 09 | Zero-Star Feedback (Logic Bypass) | Insecure Design | **Low/Medium** |
| 10 | Negative Value Transaction | Insecure Design | **High/Critical** |

### Core Techniques & Tools
* **Tools:** Burp Suite, Kali Linux, OWASP Juice Shop
* **Methodology:** Grey-Box Penetration Testing
* **Focus:** REST API Security and Business Flow bypasses.


---

## Disclaimer
All projects were conducted in controlled, local environments for educational and ethical hacking purposes.
