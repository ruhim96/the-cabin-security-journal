### 🔍 Case File 05: The Lodge Security Bot
**Focus:** Workflow Automation & Bash Scripting  
**Risk Level:** 🟡 Moderate (Manual Fatigue & Missed Vectors)  

**Objective:**  
Eliminate manual, repetitive system enumeration by building a custom automation tool to accelerate vulnerability discovery and ensure consistent auditing.

**Methodology:**  
- Developed a lightweight Bash script to chain critical Linux enumeration commands.  
- Suppressed standard permission errors (`2>/dev/null`) to deliver a clean, actionable summary in seconds.  
- Automated checks for SUID binaries, sudo privileges, and writable configuration files.  

<details>
<summary><strong>👉 Click to reveal the Technical Implementation</strong></summary>
<br>
The script chains the following core commands for rapid triage:
<br><br>
• Find SUID binaries: <code>find / -perm -4000 -type f 2>/dev/null</code>
<br>
• Check sudo privileges: <code>sudo -l 2>/dev/null</code>
<br>
• Identify world-writable files: <code>find /etc /var /tmp -writable -type f 2>/dev/null</code>
</details>

<details>
<summary><strong>🛡️ Click to reveal the Business Impact & Efficiency Gain</strong></summary>
<br>
- **Time Saved:** Reduced initial system reconnaissance from 45 minutes of manual CLI work to under 10 seconds.
- **Error Reduction:** Eliminated human error and fatigue associated with repetitive manual checks.
- **Standardization:** Created a repeatable, standardized baseline for all future internal security audits.
</details>

---
*📂 [Return to Main Journal](../README.md)*
