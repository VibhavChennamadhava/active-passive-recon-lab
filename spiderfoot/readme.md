# SpiderFoot – Automated OSINT Collection

## 📌 Overview
SpiderFoot is an automated OSINT tool that collects intelligence from multiple sources, including DNS records, WHOIS data, social media, and exposed network services.

---

## 🎯 Purpose of Using SpiderFoot
- Automate large-scale reconnaissance
- Discover subdomains, IPs, ports, and services
- Correlate OSINT from multiple data sources
- Identify exposed external assets

---

## 🧪 Commands Used

```bash
spiderfoot -s lbrec.ac.in -m sfp_portscan_tcp
```
![Passive scan](screenshots/spider_2.png)

This module performs TCP port scanning as part of reconnaissance.


* What I Learned

Automation reduces manual recon effort

Modular design allows targeted intelligence gathering

Helps identify attack surface exposure