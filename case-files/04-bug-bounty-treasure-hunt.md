### 🔍 Case File 04: The Bug Bounty "Treasure Hunt"
**Focus:** Web Application Security & Access Control  
**Risk Level:** 🔴 Critical (Unauthorized Data Access)  

**Objective:**  
Identify and safely exploit access control vulnerabilities in a controlled web environment to prove the risk of unauthorized data exposure.

**Methodology:**  
- Intercepted authenticated HTTP traffic using Burp Suite Proxy to analyze the application's request structure.  
- Identified an Insecure Direct Object Reference (IDOR) on the user account endpoint.  
- Manipulated the request parameter to access another user's sensitive data without authorization.  

<details>
<summary><strong>👉 Click to reveal the Technical Exploit Path</strong></summary>
<br>
1. Logged into the target application and captured the GET request to `/my-account?id=wiener` using Burp Proxy.
2. Sent the request to Burp Repeater to modify the parameters safely.
3. Changed the parameter from `?id=wiener` to `?id=carlos`.
4. Successfully retrieved Carlos's unauthorized API keys and personal data, proving the access control failure.
</details>

<details>
<summary><strong>🛡️ Click to reveal the Remediation Applied</strong></summary>
<br>
- Recommended implementing strict backend session validation to ensure users can only access their own resources.
- Advised replacing predictable, sequential IDs (like `wiener` or `123`) with cryptographically secure UUIDs to prevent enumeration.
</details>

---
*📂 [Return to Main Journal](../README.md)*
