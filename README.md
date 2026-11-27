# KhofiSec — Application Security & Systems Engineering Lab

A structured, living knowledge base documenting hands-on offensive security labs, networking fundamentals, Linux and privilege escalation mechanics, web application security, custom tooling, and security projects.

---

## 📂 Repository Architecture

```text
KhofiSec/
├── 00-README/                  # Meta-documentation and repository guidelines
├── 01-Networking/              # TCP/IP, DNS, routing, packet analysis, and network protocols
│   ├── labs/                   # Hands-on networking lab exercises
│   ├── notes/                  # Core networking theory and reference notes
│   └── scripts/                # Networking automation and diagnostic scripts
├── 02-Linux/                   # Shell internals, file permissions, CLI workflows, and wargame notes
├── 03-Security-Fundamentals/   # Cryptography basics, threat modeling, and trust boundaries
├── 04-Recon/                   # Attack surface enumeration, service fingerprinting, and HTTP inspection
├── 05-Web-Security/
│   ├── API-Security/           # BOLA/IDOR, JWT flaws, rate limiting, and API auth hardening
│   ├── Access-Control/         # Horizontal & vertical privilege escalation and RBAC defenses
│   ├── Authentication/         # Session management, credential hardening, and auth bypass analysis
│   ├── PortSwigger/            # Web Security Academy lab methodologies and root-cause breakdowns
│   ├── SQLi/                   # Injection mechanics, parameterized queries, and ORM edge cases
│   └── XSS/                    # Reflected, Stored, and DOM XSS vectors, encoding, and CSP
├── 06-Exploitation/            # Vulnerability exploitation techniques and proof-of-concept notes
├── 07-Privilege-Escalation/    # SUID/SGID, cron jobs, capabilities, sudo misconfigurations, and escalation paths
├── 08-Active-Directory/        # Directory services, Kerberos/auth flows, domain trust, and AD security
├── 09-CTFs/                    # Capture-the-flag challenges and problem-solving breakdowns
├── 10-Tools/                   # Security tooling usage notes, configurations, and workflows
├── 11-Scripts/                 # Custom Python/Bash security automation and helper scripts
├── 12-Writeups/                # Detailed vulnerability analyses and lab write-ups
└── 13-Projects/                # Practical security and defensive engineering projects
```
## 🎯 Engineering Methodology

Every lab note and write-up in this repository follows a 
**Break $\rightarrow$ Understand $\rightarrow$ Harden** workflow:

1. **Root Cause Analysis:** Identify the underlying flaw (trust boundary violation, improper input handling, misconfigured permissions, or weak auth).
2. **Mechanics & Lab Notes:** Document how the behavior or vulnerability works under controlled lab conditions—respecting responsible disclosure and platform rules (no raw CTF spoilers/passwords).
3. **Defensive Remediation:** Map findings back to secure engineering patterns (Django/DRF authorization, parameterized queries, least-privilege permissions, and hardened configurations).

## 📈 Current Focus

* [x] Full numbered repository layout (`00-README` through `13-Projects`)
* [ ] **In Progress:** Migrating Linux & privilege escalation notes from OverTheWire Bandit (Levels 0–24) into `02-Linux/` and `07-Privilege-Escalation/`
* [ ] **Planned:** Networking notes/labs/scripts (`01-Networking/`) and PortSwigger Web Security Academy write-ups (`05-Web-Security/`)
* [ ] **Planned:** Python/Bash automation scripts (`11-Scripts/`) and security projects (`13-Projects/`)
