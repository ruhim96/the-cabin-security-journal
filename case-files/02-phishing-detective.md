### 🔍 Case File 02: The Phishing Detective
**Focus:** OSINT, Email Header Analysis & Malware Triage  
**Risk Level:** 🟠 High (Credential Theft & Malware Delivery)  

**Objective:**  
Analyze suspicious email artifacts to identify phishing campaigns, trace the true origin of the sender, and document actionable defense mechanisms.

**Methodology:**  
- Extracted and analyzed raw email headers to bypass superficial "From" address spoofing.  
- Traced the routing path through multiple SMTP servers to identify the true originating IP.  
- Identified suspicious attachments and URLs, flagging them as potential malware delivery mechanisms.  

<details>
<summary><strong>👉 Click to reveal the Technical Triage Process</strong></summary>
<br>
1. Parsed the `Received:` headers in reverse chronological order to map the email's journey.
2. Cross-referenced the originating IP and suspicious domains using OSINT tools (VirusTotal, AbuseIPDB).
3. Extracted Indicators of Compromise (IoCs) including malicious URLs, sender domains, and file hashes.
</details>

<details>
<summary><strong>🛡️ Click to reveal the Remediation & Defense Strategy</strong></summary>
<br>
- Documented all IoCs and provided them to the network defense team for immediate blocking at the firewall and email gateway.
- Recommended implementing stricter DMARC, SPF, and DKIM policies to prevent future domain spoofing.
</details>

---
*📂 [Return to Main Journal](../README.md)*
