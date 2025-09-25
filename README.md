
# 🔐 Cybersecurity Learning Repository – Censys ASM

This repository is dedicated to exploring cybersecurity concepts using the **Censys Attack Surface Management (ASM) Platform**.  
Censys ASM provides organizations with continuous visibility into their internet-facing assets, helping them discover, monitor, and secure their attack surface in today’s threat landscape.

# Censys - ASM Integrations

<img width="1024" height="1024" alt="Copilot_20250925_113913" src="https://github.com/user-attachments/assets/cc38182c-cca3-42f9-b874-9a2b17d069f1" />

---

## 📚 Learning Modules

### 1. Cloud Connectors (AWS, GCP, Azure)
**Description:**  
Censys ASM integrates with major cloud providers through **Cloud Connectors**. These connectors authenticate via IAM roles or API keys to continuously ingest cloud asset data.  
- **Purpose:** Ensure that cloud resources (servers, storage, services) are automatically discovered and monitored.  
- **Common Issues:** Misconfigured IAM roles, expired tokens, or missing permissions.  
- **Value:** Provides real-time visibility into cloud assets without manual inventory updates.  

---

### 2. Jira & ServiceNow Integrations
**Description:**  
Censys ASM findings can be pushed directly into **Jira** or **ServiceNow** to align with existing ITSM and DevOps workflows.  
- **Jira:**  
  - Findings become **issues** for developers to track and remediate.  
  - Ideal for agile teams already using Jira for bug/feature tracking.  
- **ServiceNow:**  
  - Findings become **incidents** or **change requests** for IT/security teams.  
  - Fits into ITIL workflows (incident → problem → change).  
- **Common Issues:** API token errors, incorrect field mapping, or duplicate tickets.  
- **Value:** Ensures security alerts are acted on in the tools teams already use daily.  

---

### 3. Splunk Integration (Dashboards & Alerts)
**Description:**  
Censys ASM integrates with **Splunk** to centralize security data and enable real-time monitoring.  
- **How It Works:**  
  - Censys data is ingested into Splunk via API or add-ons.  
  - Security teams can build dashboards, run queries, and set up alerts.  
- **Use Cases:**  
  - Visualize exposed services across the enterprise.  
  - Trigger alerts when new vulnerabilities or misconfigurations appear.  
- **Common Issues:** API key misconfiguration, rate limits, or incorrect index mapping.  
- **Value:** Provides a single pane of glass for monitoring Censys data alongside other security logs.

---

## Common Network Protocols

**Diagram**

<img width="1024" height="1024" alt="Copilot_20250925_114952" src="https://github.com/user-attachments/assets/8afebcd9-9ea2-408f-b9c8-1e6c9fc4d32f" />

**HTTPS (Port 443):**

Secure version of HTTP.

Encrypts web traffic using SSL/TLS.

Protects against eavesdropping and tampering.

**SSH (Port 22):**

Secure remote login and command execution.

Encrypts traffic between client and server.

Used for server administration, tunneling, and secure file transfers (SCP/SFTP).

**SMTP (Port 25, 587, 465):**

Simple Mail Transfer Protocol.

Used for sending emails.

Often combined with TLS for secure transmission.

**FTP (Port 21):**

File Transfer Protocol.

Transfers files between client and server.

Insecure by default; secure alternatives are FTPS (FTP over TLS) or SFTP (over SSH).

**SMB (Port 445):**

Server Message Block.

Used for file and printer sharing in Windows networks.

Common attack vector if exposed to the internet.

**RDP (Port 3389):**

Remote Desktop Protocol.

Allows remote control of Windows machines.

Must be secured with strong authentication and ideally VPN access.

## 🔑 SSL/TLS Certificates

**Purpose:**

Authenticate the server (and sometimes client).

Enable encryption of data in transit.

**Contents:**

Public key, domain name, issuer (CA), validity period, signature.

**Types:**

DV (Domain Validated): Basic, only proves domain ownership.

OV (Organization Validated): Includes organization details.

EV (Extended Validation): Highest trust, shows company name in browser.

**Lifecycle:**

Certificates must be renewed before expiration.

Revoked if compromised.

**Common Issues:**

Expired certs → cause browser warnings.

Self‑signed certs → not trusted by default.

Mismatched domain names → “certificate does not match host” errors.

## 🤝 TLS Handshake (Simplified Flow)

How to Read the Diagram

**Client Hello → Server Hello**

Client proposes supported TLS versions and cipher suites.

Server responds with chosen version and cipher suite.

**Server Certificate**

Server sends its SSL/TLS certificate (with public key).

Client validates the certificate against trusted Certificate Authorities.

**Key Exchange**

Client and server exchange key material (e.g., Diffie‑Hellman parameters).

Both derive the same session key.

**Finished Messages**

Both sides confirm handshake success.

Encrypted communication begins using the negotiated session key.

✅ Takeaway: The TLS handshake ensures authentication, encryption, and integrity before any sensitive data is exchanged

**diagram** 

<img width="1024" height="1536" alt="Copilot_20250925_115548" src="https://github.com/user-attachments/assets/bea1cbdb-18e2-4f3c-9777-2c688160671f" />


<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/b749a099-e3f1-4487-ad90-8f71deed60ad" />


## 🔑 Where RSA Encryption Happens in TLS/SSL (RSA = Asymmetric encryption algorithm) 


1. Authentication (Certificates)
The server presents an X.509 certificate containing its RSA public key.

The client verifies the certificate against trusted Certificate Authorities (CAs).

This step proves the server’s identity.

Here, RSA is used for digital signatures:

The server signs data with its private key.

The client verifies the signature with the public key from the certificate.

2. Key Exchange (TLS ≤ 1.2, RSA Key Exchange)
In older TLS versions (before TLS 1.3), RSA could be used directly for key exchange.

The client generates a Pre‑Master Secret (PMS), encrypts it with the server’s RSA public key, and sends it to the server.

The server decrypts it with its RSA private key.

Both sides then derive the same session key (used for fast symmetric encryption like AES).

⚠️ Weakness: If the server’s private key is ever compromised, past sessions can be decrypted (no forward secrecy).

3. Modern TLS (TLS 1.3 and most TLS 1.2 setups)
RSA is no longer used for key exchange (replaced by Diffie‑Hellman / Elliptic Curve Diffie‑Hellman).

RSA is still used for authentication (signing the handshake), but not for encrypting the pre‑master secret.

This provides forward secrecy — even if the RSA private key leaks later, past sessions remain secure.

⚡ Quick Analogy
RSA in TLS ≤ 1.2 (Key Exchange): Like locking a secret in a box with the server’s public key, only the server can open it with its private key.

RSA in TLS 1.3 (Authentication only): The server just signs a message to prove “Yes, it’s really me,” but the actual secret exchange happens via Diffie‑Hellman.

**diagram** 

<img width="3900" height="3900" alt="image" src="https://github.com/user-attachments/assets/698f10ed-5735-4cb7-abd5-d4597c070f01" />


## Key Takeaway:

Symmetric = fast, but needs secure key sharing.

Asymmetric = solves key sharing, but slow.

RSA = the classic asymmetric algorithm that bridges the two, authenticating servers and securely exchanging symmetric keys.

**Modern TLS = RSA for authentication + Diffie‑Hellman for key exchange + AES for data encryption.**

Protocols = know ports + purpose.

SSL/TLS certificates = authentication + encryption.

TLS handshake = negotiation → authentication → key exchange → secure session.

---

## 🛠️ Troubleshooting

This section captures common troubleshooting notes for working with the Censys ASM platform and its integrations.

---

### 🔑 REST API Notes
- **Authentication:**  
  - Censys REST APIs typically require an **API token** (generated in the Censys dashboard).  
  - Tokens are passed in the `Authorization` header as a Bearer token.  
  - Example:  
    ```http
    GET https://search.censys.io/api/v2/hosts/8.8.8.8
    Authorization: Bearer <API_TOKEN>
    ```
- **Common Issues:**  
  - **401 Unauthorized:** Token missing, expired, or incorrect.  
  - **403 Forbidden:** Token valid but lacks required permissions.  
  - **429 Too Many Requests:** Rate limit exceeded — wait or optimize queries.  
  - **500 Errors:** Usually transient; retry with exponential backoff.  
- **Best Practices:**  
  - Always test API calls with `curl` or Postman before automating.  
  - Store tokens securely (never hard‑code in scripts).  
  - Use pagination when retrieving large datasets.  

---

### 📝 Creating and Tracking Issues (Jira / ServiceNow)
When Censys findings need to be remediated, they should flow into **issue tracking systems** like Jira or ServiceNow.  

**Steps to Create an Issue:**
1. **Identify the Finding:**  
   - Example: “Exposed RDP service on host 203.0.113.25.”  
2. **Choose the System:**  
   - **Jira:** Create an *Issue* (Bug/Task) for developers.  
   - **ServiceNow:** Create an *Incident* or *Change Request* for IT/security.  
3. **Populate Required Fields:**  
   - Title: Short description of the issue (e.g., “Exposed RDP Service”).  
   - Description: Include IP, port, vulnerability details, and Censys link.  
   - Priority/Severity: Based on business impact.  
   - Assignee: Team or individual responsible.  
4. **Attach Evidence:**  
   - Screenshots, Censys query results, or API response snippets.  
5. **Track & Update:**  
   - Ensure status updates flow back to Censys (if integration is enabled).  
   - Close the issue once remediation is verified.  

**Common Troubleshooting Tips:**
- If issues aren’t being created:  
  - Check API token validity.  
  - Verify field mappings (e.g., “description” vs “details”).  
  - Confirm webhook endpoints are reachable.  
  - If duplicate issues appear:  
  - Review deduplication settings in the integration.  
  - Ensure alerts aren’t firing multiple times for the same asset.  

---

### ✅ Takeaway
- Use the **REST API** for testing and validating data flow.  
- Ensure **issues in Jira/ServiceNow** are created with the right metadata so teams can act quickly.  
- Most problems come down to **authentication, field mapping, or rate limits** — check those first. 

---

## ✅ Key Takeaways
- **Cloud Connectors:** Automate cloud asset discovery.  
- **Jira/ServiceNow:** Push findings into ITSM/dev workflows for remediation.  
- **Splunk:** Centralize and visualize alerts for proactive monitoring.  

This repository documents my learning journey with Censys ASM and its integrations, focusing on how organizations can strengthen their cybersecurity posture by embedding Censys into their existing ecosystems.



