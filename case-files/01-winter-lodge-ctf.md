### 🔍 Case File 01: The Winter Lodge CTF
**Focus:** Linux Privilege Escalation & System Hardening  
**Risk Level:** 🔴 Critical (Root Access Compromised)  

**Objective:**  
Simulated offensive security assessment to identify and exploit local privilege escalation vectors on a hardened Linux environment.

**Methodology:**  
- Gained initial low-privileged access via SSH.  
- Enumerated the system for SUID binaries and `NOPASSWD` sudo rules.  
- Identified a misconfigured `find` binary with the SUID bit set.  

<details>
<summary><strong>👉 Click to reveal the Technical Exploit Path</strong></summary>
<br>
Executed the following command to escalate to root:
```bash
find . -exec /bin/sh -p \; -quit
</details>

<details>
<summary><strong>🛡️ Click to reveal the Remediation Applied</strong></summary>
<br>
- Removed unnecessary SUID bits: `chmod u-s /path/to/find`
- Enforced the principle of least privilege and updated system hardening documentation.
</details>

---
*📂 [Return to Main Journal](../README.md)*
