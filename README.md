# Omar Ghunem — Red Team Portfolio

> Offensive Security | Web Penetration Testing | Red Team Operations | OSINT

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Omar%20Ghunem-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/omar-ghunem-202a40398/)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-omar2ghunem-red?style=flat&logo=tryhackme)](https://tryhackme.com/p/omar2ghunem)
[![Email](https://img.shields.io/badge/Email-omar2ghunem@gmail.com-green?style=flat&logo=gmail)](mailto:omar2ghunem@gmail.com)

---

## 👋 About Me

I'm an offensive security-minded cybersecurity graduate with hands-on experience in **web application penetration testing**, **network exploitation**, **OSINT investigations**, and **red team simulations**. I focus on simulating full attack lifecycles — from reconnaissance to post-exploitation — and translating technical findings into clear, risk-based remediation.

This repository is my **living portfolio**: real lab reports, custom tools, OSINT investigations, and red team exercises that demonstrate how I think, work, and document.

---

## 📁 Portfolio Structure

| Folder | Description | Status |
|--------|-------------|--------|
| [`01-web-application-pentest/`](./01-web-application-pentest/) | Full black-box pentest of a B2B digital wallet platform (8 vulnerabilities) | ✅ Complete |
| [`02-red-team-simulation/`](./02-red-team-simulation/) | Phishing simulation & client-side attack scenario (Red Team exercise) | ✅ Complete |
| [`03-osint-investigations/`](./03-osint-investigations/) | OSINT investigations: geolocation, video verification, AI detection | ✅ Complete |
| [`04-tools/`](./04-tools/) | RedRecon v3.2 — custom OSINT & passive reconnaissance framework (22 modules) | ✅ Complete |
| [`05-training-labs/`](./05-training-labs/) | Foundational training labs: Tomcat exploitation, DHCP starvation | ✅ Complete |
| [`06-thm-writeups/`](./06-thm-writeups/) | TryHackMe & Hack The Box writeups | 🔄 In Progress |
| [`07-network-pentest/`](./07-network-pentest/) | Full network penetration test (Metasploitable 2 + Windows 10): SMB relay/NTLM attacks, EternalBlue, post-exploitation, firewall/IDS evasion | ✅ Complete |
---

## 🎯 Featured Reports

### 1. NexaPay — Web Application Penetration Test
**Target:** B2B Digital Wallet Platform (Lab Environment)  
**Type:** Black-Box Web Application Pentest  
**Result:** 8 vulnerabilities identified across authentication, authorization, business logic, and JWT security.

**Key Findings:**
- Weak OTP + No Rate Limiting (Brute-forceable 4-digit code)
- Email Change Bypass (Unauthorized access to internal finance account)
- IDOR (Sensitive data exposure in API responses)
- JWT Algorithm Confusion (RS256 → HS256)
- Business Logic Flaws (Promo code reuse, negative amount transfer, payout bypass)

📄 **[Read Full Report →](./01-web-application-pentest/NexaPay-Penetration-Testing-Report.md)**

---

### 2. OSINT Investigation Report
**Type:** Multi-source OSINT Investigation  
**Techniques:** Audio analysis (Audacity), satellite imagery (Planet.com), reverse image search (Yandex), AI content detection (SynthID), geolocation (Google Earth Pro).

**Investigations:**
- Explosion distance estimation via sound delay analysis
- Migrant boat video verification & geolocation
- Houthi strike geolocation & date verification
- Company-criminal link via reverse image & registry lookup
- Person identification via reverse image search
- AI-generated video detection using SynthID

📄 **[Read Full Report →](./03-osint-investigations/osint-report-omar-ghunem/OSINT-Report-Omar-Ghunem.md)**

---

### 3. RedRecon v3.2 — Custom OSINT & Reconnaissance Tool
**Type:** Custom Tool Development (Python, 22 modules)  
**Purpose:** Consolidates fragmented OSINT workflow into a single CLI with interactive HTML reporting.

**Key Features:**
- 22 reconnaissance modules (DNS, subdomains, tech fingerprinting, WAF, CVE mapping, GitHub OSINT, etc.)
- Concurrent execution with asyncio
- Interactive HTML reports (Jinja2 + Chart.js)
- Diff mode against previous scans
- MITRE ATT&CK mapping
- Cloudflare bypass (curl_cffi)

📄 **[Read Full Report →](./04-tools/RedRecon/README.md)**

---

### 4. Phishing Simulation — Red Team Exercise
**Type:** Client-Side Attack / Social Engineering Simulation  
**Scenario:** Phishing campaign targeting a game producer during pre-launch phase.

**Key Elements:**
- Target selection & justification (role analysis)
- Pretext development (security alert scenario)
- Execution (GoPhish + Metasploit)
- Results & lessons learned

📄 **[Read Full Report →](./02-red-team-simulation/nexavolt-client-side-attack-report)**

---
### 5. Network Penetration Testing — Metasploitable 2 & Windows 10
**Type:** End-to-End Network Penetration Test (Isolated Lab Environment)  
**Scope:** Metasploitable 2 (Linux) + Windows 10 Enterprise — PTES-aligned methodology (recon → scanning → enumeration → exploitation → post-exploitation → cleanup)

**Key Findings:**
- Critical RCE vectors on Metasploitable 2 (vsFTPd backdoor, distccd command execution)
- Windows 10 compromised via unpatched MS17-010 (EternalBlue) with SMB signing disabled
- NTLMv2 hash capture via LLMNR/NBT-NS poisoning (Responder) + offline cracking (John the Ripper)
- Post-exploitation via Evil-WinRM; privilege-escalation path identified (SeImpersonatePrivilege)
- Nmap firewall/IDS evasion techniques: fragmentation, decoys, spoofed source port, timing control

📄 **[Read Full Report →](./07-network-pentest/NetPentest-Omar-Ghunem-md/NetPentest-Omar-Ghunem.md)**

---

## 🛠️ Skills & Tools

**Penetration Testing:** Burp Suite · Nmap · Metasploit · Wireshark · ffuf · curl · Scapy  
**Red Team:** Active Directory Attacks · BloodHound · Kerberoasting · Pass-the-Hash · Lateral Movement · Privilege Escalation  
**Web Security:** OWASP Top 10 · SQLi · XSS · IDOR · Access Control · Business Logic · File Upload · Race Conditions · WebSockets · CSRF · Open Redirect  
**Client-Side Attacks:** GoPhish · Social Engineering · Metasploit  
**OSINT:** Maltego · SpiderFoot · Recon-ng · Yandex Images · Google Earth Pro · Planet.com · SynthID · Audacity  
**Programming:** Python · Bash · C++  
**Networking:** TCP/IP · OSI Model · Packet Tracer · EVE-NG · DHCP  
**OS:** Windows · Linux  

---

## 📜 Certifications & Training

- **Cybersecurity Bootcamp** — Cyberpedia (ID: CP-G833-487M)
- **Red Team Bootcamp** — Cyberpedia *(In Progress)*
- **TryHackMe** — 15+ labs completed (AD, pivoting, privesc)
- **PortSwigger Web Security Academy** — 60+ labs completed

---

## 📫 Connect With Me

- **LinkedIn:** [linkedin.com/in/omar-ghunem-202a40398](https://www.linkedin.com/in/omar-ghunem-202a40398/)
- **TryHackMe:** [tryhackme.com/p/omar2ghunem](https://tryhackme.com/p/omar2ghunem)
- **Email:** omar2ghunem@gmail.com

---

> ⚠️ **Disclaimer:** All reports and writeups in this repository are for **educational and training purposes only**. All testing was conducted in isolated lab environments or authorized platforms. No unauthorized access to real systems was performed.
