🔹Sn1per – Automated Reconnaissance & Vulnerability Assessment
# Sn1per – Automated Reconnaissance

## 📌 Overview
Sn1per is an automated reconnaissance and vulnerability assessment tool designed to collect intelligence about a target’s external attack surface. It combines multiple open-source and commercial techniques to perform domain enumeration, network mapping, and exposure analysis.

---

## 🎯 Purpose of Using Sn1per
- Perform automated reconnaissance on target domains
- Discover subdomains and DNS information
- Identify exposed services and common vulnerabilities
- Check for subdomain hijacking risks
- Assist in early-stage penetration testing and investigation

---

## 🧪 Commands Used

### 🔹 Standard Scan
```bash
sniper -t quillbot.com
```
![Passive scan](screenshots/sniper_2.png)
![Passive scan](screenshots/sniper_3.png)

This scan performs domain enumeration, subdomain discovery, and basic vulnerability checks.

🔹 Stealth Mode Scan
```bash
sudo sniper -t quillbot.com -m stealth -o -re
```
![Passive scan](screenshots/sniper_4.png)
![Passive scan](screenshots/sniper_5.png)
![Passive scan](screenshots/sniper_6.png)

Stealth mode reduces scan noise and avoids aggressive probing while still collecting useful intelligence.

* What I Learned

Automated recon tools can significantly speed up intelligence gathering

Stealth scanning reduces the likelihood of detection

Sn1per is effective for identifying low-hanging security issues