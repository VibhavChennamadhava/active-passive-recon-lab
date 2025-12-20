
---

# 🔹 **theHarvester – OSINT Email & Subdomain Collection**

```md
# theHarvester – OSINT Information Gathering

## 📌 Overview
theHarvester is an OSINT tool used to collect publicly available information such as email addresses, subdomains, hostnames, and IP addresses from search engines, APIs, and public sources.

---

## 🎯 Purpose of Using theHarvester
- Identify email addresses associated with a domain
- Discover subdomains using public data sources
- Collect OSINT without directly interacting with the target
- Support phishing analysis and reconnaissance stages

---

## 🧪 Commands Used

```bash
theHarvester -d youtube.com -b all
```
![Passive scan](screenshots/Harvester_3.png)

```bash
theHarvester -d quillbot.com -l 200 -b all -f test
where flags -d is domain -l is limit -b is source -f is for saving
```
![Passive scan](screenshots/Harvester_4.png)
![Passive scan](screenshots/Harvester_5.png)
![Passive scan](screenshots/Harvester_6.png) 

###What I Learned
Public sources expose valuable intelligence such as emails and subdomains.

Passive OSINT reduces detection risk during reconnaissance.

Email harvesting supports phishing and social engineering analysis.

OSINT is a critical first step before active security testing.