# Wireshark HTTP Plaintext Credential Sniffing & Network Triage Lab

## Project Overview
This SOC Tier 1 & Network Security home lab demonstrates the security risks of transmitting sensitive authentication data over unencrypted **HTTP (Port 80/8080)** compared to **HTTPS (TLS)**. By hosting a simulated web login portal in **Kali Linux (WSL)** and capturing live network traffic on Windows 11 using **Wireshark**, this lab replicates how an attacker performing packet sniffing (MITM) can intercept plaintext credentials, and how a SOC analyst identifies cleartext credential exposure in PCAP traffic.

---

## Lab Architecture & Environment
* **Host OS:** Windows 11 (`DESKTOP-EFI25E3`)
* **Attacker / Web Server Environment:** Kali Linux (WSL2) running Python 3 HTTP Server (`0.0.0.0:8080`)
* **Network Interface Monitored:** `vEthernet (WSL (Hyper-V firewall))`
* **Packet Analyzer:** Wireshark
* **MITRE ATT&CK Mapping:** `T1040` – Network Sniffing / `T1552.001` – Unsecured Credentials: Credentials in Files/Traffic

---

## Step-by-Step Execution

### 1. Hosting the Simulated Insecure HTTP Login Portal
Started a local HTTP server inside the lab directory on Kali Linux (WSL) to serve `login.html`:
```bash
python3 -m http.server 8080
```
* **Server Endpoint:** `http://192.168.171.233:8080/login.html`

### 2. Live Packet Capture Configuration in Wireshark
1. Selected the **`vEthernet (WSL (Hyper-V firewall))`** virtual network interface in Wireshark to capture traffic between the Windows host browser and Kali Linux server.
2. Applied the Wireshark display filter to isolate HTTP traffic on port `8080`:
   ```text
   tcp.port == 8080 && http
   ```

### 3. Simulating Victim Login & Credential Interception
1. Accessed `http://192.168.171.233:8080/login.html` from the browser and submitted test credentials via an HTTP `POST` request.
2. Isolated the `POST /login.html HTTP/1.1` packet in Wireshark.
3. Used **Right-Click → Follow → HTTP Stream** to reconstruct the TCP/HTTP session and inspect the raw payload, revealing the `username` and `password` parameters in cleartext.

---

## Proof of Execution

### 1. Python HTTP Server Running in Kali Linux (WSL)
![HTTP Server Running](Wireshark-HTTP-Credential-Sniffing-Lab/screenshots/01-http-server-running.png)

### 2. Simulated HTTP Login Form Submission
![Login Page Submission](Wireshark-HTTP-Credential-Sniffing-Lab/screenshots/02-login-page-submission.png)

### 3. Wireshark Capture Filtering `POST` Traffic (`tcp.port == 8080 && http`)
![Wireshark POST Packet](Wireshark-HTTP-Credential-Sniffing-Lab/screenshots/03-wireshark-post-packet.png)

### 4. Plaintext Credentials Extracted via Follow HTTP Stream
![HTTP Stream Plaintext Credentials](Wireshark-HTTP-Credential-Sniffing-Lab/screenshots/04-http-stream-plaintext-credentials.png)

---

## SOC Remediation & Defensive Takeaways
* **Enforce HTTPS / TLS Encryption:** Migrate all authentication endpoints from HTTP to HTTPS (TLS 1.2/1.3) so payloads are encrypted in transit.
* **Implement HSTS:** Enable HTTP Strict Transport Security (`Strict-Transport-Security` header) to prevent protocol downgrade attacks.
* **Network Detection:** Monitor internal network traffic via IDS/IPS (Suricata/Snort) or SIEM rules for cleartext HTTP `POST` requests containing sensitive keywords (`password`, `passwd`, `pwd`, `login`).
