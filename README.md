# Cybersecurity-Projects
---

## [Major Project: Advanced Web Application Security Audit](Major-Project/Major%20Project.pdf)

### Overview
A deep-dive security audit of the **OWASP Juice Shop** platform. The audit focuses on identifying authentication/authorization flaws, mapping API-centric architectures, and testing complex business logic vulnerabilities.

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
* **Tools:** Burp Suite, Kali Linux
* **Methodology:** Grey-Box Penetration Testing
* **Focus:** REST API Security, JWT manipulation, and Business Flow bypasses.

---

## [Minor Project: Vulnerability Assessment & Infrastructure Scanning](Minor-Project/Minor%20project.pdf)

### Overview
Automated vulnerability scanning and assessment of network infrastructure using professional-grade security scanners.

### Key Components
* **Infrastructure Scanning:** Utilization of **Greenbone Vulnerability Management (GVM/OpenVAS)** to identify system-level weaknesses.
* **Vulnerability Enumeration:** Comprehensive CSV-based tracking of identified CVEs.
* **Risk Assessment:** Categorization of findings based on technical impact and remediation urgency.

---

## Technical Skills Demonstrated
* **Web Security Testing:** XSS, SQLi, IDOR, and SSRF exploitation.
* **Automated Scanning:** Configuration and deployment of OpenVAS/GVM.
* **Business Logic Analysis:** Identifying flaws in e-commerce workflows and transaction processing.
* **Remediation Planning:** Providing detailed mitigation strategies including Parameterized Queries, CSP implementation, and Rate Limiting.

## Disclaimer
All projects were conducted in controlled, local environments for educational and ethical hacking purposes.
"""

# Save the main README.md
with open("README.md", "w") as f:
    f.write(main_readme_content)

print("Main repository README.md created successfully.")