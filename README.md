# Brute Force Simulation — MediCare Clinic

**UTIVA Cybersecurity Internship 2026 | Task 3**

---

## Overview

Conducted a live brute force attack simulation against the FTP service on a Metasploitable2 virtual machine using Hydra v9.6, demonstrating the real-world danger of default and weak credentials in a healthcare environment.

> ⚠️ This simulation was conducted in a controlled lab environment on a deliberately vulnerable virtual machine (Metasploitable2). No real systems were accessed without authorization.

---

## Attack Details

| Parameter | Details |
|-----------|---------|
| Tool | Hydra v9.6 on Kali Linux |
| Target | 192.168.56.103 (Metasploitable2) |
| Service | FTP — port 21 (vsFTPd 2.3.4) |
| Attack Type | Dictionary-based brute force |
| Wordlist | rockyou.txt (14,344,399 passwords) |
| Result | ✅ SUCCESS |
| Time | Under 60 seconds |

---

## Command Used

```bash
hydra -l msfadmin -P small_list.txt 192.168.56.103 ftp -t 4 -V -f
```

**Flags explained:**
- `-l msfadmin` — target username
- `-P small_list.txt` — password wordlist
- `-t 4` — 4 parallel threads
- `-V` — verbose (show each attempt)
- `-f` — stop immediately when password found

---

## Result

```
[21][ftp] host: 192.168.56.103   login: msfadmin   password: msfadmin
```

Credentials cracked in under 60 seconds. The default username and password `msfadmin:msfadmin` was found immediately — a critical security failure common in real healthcare environments.

---

## Why This Matters for Healthcare

The vsFTPd service running on port 21 also contained a known backdoor (CVE-2011-2523). Combined with default credentials, an attacker would have:

1. Brute forced the FTP login
2. Gained access to the file transfer service
3. Potentially triggered the backdoor for full root shell access
4. Had unrestricted access to patient records

---

## Recommendations

- **Never use default credentials** on any service or device
- **Implement account lockout** after 5 failed login attempts
- **Replace FTP with SFTP** (Secure File Transfer Protocol)
- **Deploy MFA** on all remote access services
- **Install an IDS** to detect and alert on brute force attempts
- **Conduct regular password audits** across all systems

---

## Tools Used

- Hydra v9.6
- Kali Linux
- Metasploitable2 (target)
- rockyou.txt wordlist

---

## Files in this Repository

- `hydra_results.txt` — Full Hydra attack output
- `brute_force_screenshot.png` — Evidence of successful attack
- `recommendations.md` — Detailed remediation steps
