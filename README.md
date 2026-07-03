# 🛡️ VAPT Lab Project — Ethical Hacking & Penetration Testing

> **Disclaimer:** This project was conducted entirely in an isolated, self-hosted virtual lab environment using a deliberately vulnerable application designed for security training. No real systems or third-party networks were targeted. All activities comply with ethical hacking principles.

---

## 📌 Project Overview

A complete, end-to-end **Vulnerability Assessment and Penetration Testing (VAPT)** simulation conducted over 4 days inside an isolated VirtualBox lab. The objective was to perform a realistic black-box penetration test — from initial reconnaissance to full server compromise — documenting every phase, tool, and finding the way a professional pentester would.

This project covers **Phase 1 through Phase 4** of a real penetration testing engagement:

`Reconnaissance → Authentication Bypass → Web Exploitation → OS-Level Compromise`

---

## 🧪 Lab Environment

| Role | Machine | Details |
|---|---|---|
| 🥷 Attacker | Kali Linux 2026 | Fully updated, isolated on Host-Only network |
| 🎯 Target | Lab26 (bWAPP) | Deliberately vulnerable web application VM on Port 80 |

**Network Architecture:** Both machines communicate over a **VirtualBox Host-Only Adapter** — completely isolated from the internet and the host machine's real network.

```
┌─────────────────────────────────────────────┐
│         Host-Only Network (192.168.56.0/24) │
│                                             │
│  ┌──────────────┐     ┌──────────────────┐  │
│  │  Kali Linux  │────▶│  Lab26 (bWAPP)   │  │
│  │  (Attacker)  │     │  Port 80 / HTTP  │  │
│  └──────────────┘     └──────────────────┘  │
└─────────────────────────────────────────────┘
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| `netdiscover` | Network host discovery — identify live machines on the subnet |
| `nmap` | Port scanning and service/version detection |
| `gobuster` / `dirb` | Directory and path enumeration on the web server |
| `nikto` | Web server vulnerability scanning |
| `curl` | HTTP header inspection and recon |
| Browser (Manual) | Manual payload injection for HTML Injection, XSS, and OS Command Injection |

---

## 📅 Project Timeline & Phases

### 🔭 Phase 1 — Reconnaissance (Day 1–2)

**Objective:** Map the network and identify the attack surface before touching anything.

**Steps Performed:**
- Used `netdiscover` to identify live hosts on the lab subnet and locate the target IP
- Used `nmap --top-ports` to perform a port scan and service fingerprint against Lab26
- Used `nikto` to scan the web server for known vulnerabilities and misconfigurations
- Used `curl` to inspect HTTP response headers for information disclosure
- Confirmed **Port 80 (HTTP)** open and running an Apache web server hosting bWAPP

**Key Finding:**
```
Port 80 → Apache httpd (Hosting bWAPP vulnerable web application)
```

📸 *Screenshots: `nmap --top-ports...` · `nikto.jpg` · `gobuster.jpg` · `curl evil.png` · `evil content.jpg` · `heartbleed.jpg`*

---

### 🪤 Phase 2 — Authentication Bypass (Day 2–3)

**Objective:** Gain initial access to the web application.

**Steps Performed:**

1. **Automated SQLi Attempted:** Ran `sqlmap` against the login page to test for SQL Injection vulnerabilities automatically.

2. **Manual SQLi Attempted:** Followed up with manual SQL Injection payloads directly in the browser login form.

3. **Honeypot Encountered:** Both attempts triggered a deliberate honeypot — the application redirected to a local image loop, crashing the browser. Recognized the trap and pivoted strategy entirely.

4. **Directory Enumeration:** Used `gobuster` to brute-force hidden paths on the web server:
   ```bash
   gobuster dir -u http://192.168.56.Y -w /usr/share/wordlists/dirb/common.txt
   ```
   Discovered the real application at `/bWAPP/login.php`.

5. **Security Misconfiguration Exploit:** Logged in using factory-default credentials (`bee` / `bug`) — a textbook **OWASP A05: Security Misconfiguration** finding.

**Vulnerability Classified:** `OWASP A05:2021 — Security Misconfiguration`

📸 *Screenshots: `Day3_1_SQLmap_Automated_Failure.jpg` · `Day3_2_Manual_SQLi_Payload.jpg` · `Day3_3_SQLi_Redirect_Crash.jpg` · `Day3_4_Successful_Portal_Login.jpg`*

---

### 💥 Phase 3 — Web Application Exploitation (Day 3)

**Objective:** Demonstrate client-side attack vectors across the OWASP Top 10.

#### 3a. HTML Injection

Injected an unsanitized `<marquee>` tag into an input field that rendered directly in the application UI — visually defacing the page without any JavaScript.

```html
<!-- Payload used -->
<marquee>⚠️ This site has been compromised — fix your input sanitization!</marquee>
```

**Impact:** Content injection, phishing setup, UI defacement.  
**Root Cause:** No server-side HTML encoding on output.

📸 *Screenshot: `Day3_5_HTML_Injection_Success.jpg`*

---

#### 3b. Cross-Site Scripting (XSS — Reflected)

Bypassed input sanitization filters to execute arbitrary JavaScript in the victim's browser context.

```html
<!-- Payload used -->
<script>alert('XSS-PoC')</script>
```

**Impact:** Session hijacking, credential theft, malicious redirects — executed in the victim's browser with their full session context.  
**Root Cause:** Insufficient output encoding and missing Content Security Policy (CSP) headers.

**Vulnerability Classified:** `OWASP A03:2021 — Injection`

📸 *Screenshot: `Day3_6_XSS_Execution.jpg`*

---

### 🖥️ Phase 4 — OS Command Injection / Server Takeover (Day 4)

**Objective:** Break out of the web application layer and compromise the underlying server.

**Steps Performed:**

1. Located a **DNS Lookup** utility inside bWAPP that accepted user input and passed it directly to a backend shell command with zero sanitization.

2. Chained a second OS command using `;` to inject beyond the intended input:

```bash
# Payload injected into the DNS Lookup input field
127.0.0.1; cat /etc/passwd
```

3. The server executed both commands — the DNS lookup **and** `cat /etc/passwd` — printing the full Linux user database directly onto the web page.

**Result:** Complete breach of the server boundary. An attacker could chain this further with reverse shells, privilege escalation, or full data exfiltration.

**Vulnerability Classified:** `OWASP A03:2021 — Injection (OS Command Injection)`  
**CVSS Score:** `9.8 Critical`

📸 *Screenshot: `Day4_1_OS_Command_Injection.jpg`*

---

## 📊 Vulnerability Summary

| # | Vulnerability | OWASP Category | Severity |
|---|---|---|---|
| 1 | Default Credentials (bee/bug) | A05 — Security Misconfiguration | 🟠 High |
| 2 | HTML Injection | A03 — Injection | 🟡 Medium |
| 3 | Reflected XSS | A03 — Injection | 🟠 High |
| 4 | OS Command Injection | A03 — Injection | 🔴 Critical |

---

## 📁 Repository Structure

```
VAPT-Lab-Project/
│
├── README.md                                    ← Project documentation (You are here)
│
└── screenshots/                                 ← VAPT Evidence Files
    ├── gobuster.jpg                             ← Phase 1: Directory enumeration
    ├── nikto.jpg                                ← Phase 1: Web vulnerability scan
    ├── nmap --top-ports...                      ← Phase 1: Port scanning
    ├── curl evil.png                            ← Recon: Inspecting HTTP headers
    ├── evil content.jpg                         ← Recon: Hidden directory contents
    ├── heartbleed.jpg                           ← Recon: Vulnerability discovery
    ├── Day3_1_SQLmap_Automated_Failure.jpg      ← Phase 2: Failed automated SQLi
    ├── Day3_2_Manual_SQLi_Payload.jpg           ← Phase 2: Manual SQLi attempt
    ├── Day3_3_SQLi_Redirect_Crash.jpg           ← Phase 2: Honeypot trap execution
    ├── Day3_4_Successful_Portal_Login.jpg       ← Phase 2: Auth bypass (Default Creds)
    ├── Day3_5_HTML_Injection_Success.jpg        ← Phase 3: HTML Injection payload
    ├── Day3_6_XSS_Execution.jpg                 ← Phase 3: Reflected XSS execution
    └── Day4_1_OS_Command_Injection.jpg          ← Phase 4: Server takeover (/etc/passwd)
```

---

## 🔐 Remediation Recommendations

| Vulnerability | Fix |
|---|---|
| Default credentials | Force password change on first login; remove all factory defaults before deployment |
| HTML Injection | Encode all user-supplied output using `htmlspecialchars()` or framework equivalent |
| Reflected XSS | Implement strict Content Security Policy (CSP) headers and enforce output encoding |
| OS Command Injection | **Never** pass user input to shell functions. Use safe APIs — e.g., Python's `subprocess` with an argument list, never `shell=True` |

---

## 🧠 Key Takeaways

- **One unsanitized input field** is the difference between a secure app and a fully compromised server.
- **Defense in depth matters** — the honeypot was a smart first layer, but directory enumeration bypassed it entirely. Real security requires multiple independent layers.
- **Default credentials are a critical risk** — changing them must be a mandatory step on every deployment checklist, never optional.
- Thinking like an attacker permanently changes how you write code. Every form field, every query parameter, and every API input is now a potential attack vector.

---

## 👤 Author

**Preetham Kumar**  
CS Engineering Undergraduate | Python · MySQL · Full-Stack Development | Aspiring Security-Conscious Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://linkedin.com/in/preetham-kumar-podati-4923b2393/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/Preetham869)

---

## ⚖️ Legal & Ethical Notice

All testing was performed exclusively on a **self-hosted, deliberately vulnerable virtual machine** in a **completely isolated lab environment**. No third-party systems, public networks, or real applications were targeted at any point. This project exists purely for educational purposes and skill demonstration.

**Unauthorized penetration testing is illegal. Always obtain written permission before testing any system you do not own.**
