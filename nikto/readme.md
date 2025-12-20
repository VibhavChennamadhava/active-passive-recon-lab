
# Nikto – Web Server Security Scanning

## 📌 Overview
Nikto is an open-source web server scanner used to identify misconfigurations, outdated software, insecure headers, and exposed files.

---

## 🎯 Purpose of Using Nikto
- Identify outdated server components
- Detect insecure HTTP headers
- Discover exposed directories and files
- Perform baseline web security assessments

---

## 🧪 Commands Used

```bash
nikto -h http://owasp.org
```
![nikto scan](screenshots/nikto_2.png)
```bash
nikto -h lbrec.ac.in
```
![nikto scan](screenshots/nikto_3.png)

### What I Learned

Nikto is effective for identifying low-hanging vulnerabilities

Results must be validated manually

Best used alongside deeper security testing