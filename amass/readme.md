# Amass – Active & Passive Reconnaissance

## 📌 Overview
Amass is an industry-standard OSINT and external asset discovery tool used to enumerate subdomains, DNS records, IPs, and external network relationships. It supports both **passive** and **active** reconnaissance.

---

## 🎯 Purpose of Using Amass
- Identify subdomains associated with a target
- Enumerate DNS records (A, NS, MX, TXT, SOA, etc.)
- Perform active brute-force + permutation scans
- Map publicly exposed infrastructure
- Support external attack surface mapping

---
![Passive scan](screenshots/amass_3.png)
## 🧪 Commands Used

### 🔹 Passive Enumeration (`owasp.org`)
```bash
amass enum -passive -d owasp.org

!(screenshots/amass_2.png)

amass enum -active -d wix.com

![Passive scan](screenshots/amass_3.png)
