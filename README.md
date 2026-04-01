# Enterprise IDS/IPS Deployment & Threat Hunting with Suricata

## 📋 Project Overview
This project involves the deployment, configuration, and optimization of **Suricata** as an active network sensor within a simulated enterprise environment. The primary objective was to address the visibility gaps left by traditional firewalls, specifically targeting encrypted traffic and internal lateral movement. 

The project evaluates Suricata's multi-threaded architecture and deep packet inspection capabilities across the Cyber Kill Chain, focusing on mitigating reconnaissance, exploitation, and data exfiltration attempts.

## 🏗️ Network Architecture

<img width="890" height="430" alt="image" src="https://github.com/user-attachments/assets/ffff67ab-4cd2-4a83-9e94-9d09b9d2ccc9" />


**Defense-in-Depth Strategy**: Centralized inspection across three network zones ensures full visibility into external threats, inbound attacks, and internal lateral movement.

## 🔍 Attack Scenarios Tested

### Scenario 1: ICMP Reconnaissance (Edge Sensor)
- **Threat**: Ping sweeps mapping live hosts
- **Detection Rule**: Volume-based threshold (10+ ICMP Echo Requests in 30 seconds)
- **Impact**: Prevents host discovery and attack surface mapping

### Scenario 2: Sensitive Data Exfiltration (DMZ Sensor)
- **Threat**: Unauthorized `/etc/passwd` file transfer over HTTP
- **Detection Rule**: Specific string matching (`root:x:0:0:`) combined with HTTP payload inspection
- **Impact**: Blocks confidentiality breaches and credential leaks

### Scenario 3: SSH Brute Force (Internal Sensor)
- **Threat**: Automated password cracking using Hydra
- **Detection Rule**: Rate-limited connection tracking (5+ SYN attempts in 60 seconds)
- **Impact**: Prevents unauthorized administrative access

### Scenario 4: External Port Scanning (Edge Sensor)
- **Threat**: Nmap SYN-scan discovering open ports
- **Detection Rule**: High-frequency SYN detection (20+ packets in 10 seconds)
- **Impact**: Identifies reconnaissance and reduces attack surface visibility

## 🛠️ Suricata Implementation

### Rule Engineering

#### ICMP Reconnaissance Detection & Port Scanning Detection

<img width="890" height="429" alt="image" src="https://github.com/user-attachments/assets/e4b079fc-233c-401c-875a-b783fe8d3881" />

---

#### Data Exfiltration Detection

<img width="890" height="386" alt="image" src="https://github.com/user-attachments/assets/29aaa7ac-6739-4a39-8df1-d381630a1419" />

---

#### SSH Brute Force Detection

<img width="890" height="386" alt="image" src="https://github.com/user-attachments/assets/b1bdb694-d79a-46ed-a728-e936beb6ee87" />

---


### Rule Tuning Process

**Challenge**: Initial rules generated thousands of false positives on normal traffic, obscuring actual attacks.

**Solution**: Implemented **threshold-based detection** to distinguish legitimate traffic from malicious behavior:
- Shifted from single-packet to **volume-based detection**
- Used `threshold` keyword with source IP tracking
- Reduced false positives by 95%+ while maintaining detection accuracy

**Suricata Advantages Leveraged**:
- **Multi-threaded architecture**: Handles high-speed inspection without packet loss
- **Application-layer protocol decoding**: `http.response_body` modifier for precise payload inspection
- **Structured JSON logging (EVE)**: Enables seamless SIEM correlation and forensic analysis

## 📊 Results & Key Findings

### Detection Effectiveness
- ✅ **ICMP Reconnaissance**: Eliminated false positives; alerts only on high-frequency sweeps
- ✅ **Data Exfiltration**: Specific pattern matching reduces noise while detecting actual breaches
- ✅ **SSH Brute Force**: Rate-based thresholds distinguish login attempts from successful sessions
- ✅ **Port Scanning**: High-volume SYN detection avoids flagging single legitimate connections

## 📈 Lessons Learned

1. **False positive reduction is critical**: Tuning rules to account for legitimate traffic significantly improves alert quality
2. **Encrypted traffic requires deep inspection**: Application-layer protocol decoding is essential for modern threat detection
3. **Architectural design matters**: Multi-threading provides tangible benefits for high-speed networks
4. **Threshold-based detection > single-packet matching**: Volume and behavioral analysis outperform simple string matching
5. **Sensor placement multiplies effectiveness**: Detecting threats at multiple layers prevents them from being missed

## 📚 Technologies Used

- **IDS Engines**: Suricata
- **Network Infrastructure**: pfSense firewall
- **Attack Simulation**: Nmap, Hydra, Netcat, Kali Linux
- **Log Analysis**: Splunk
- **Protocols**: TCP/IP, ICMP, TLS, HTTP, SSH
- **Attack Phases**: Reconnaissance, Exploitation, Lateral Movement

## 📖 Cyber Kill Chain Coverage

This project demonstrates detection across three critical attack phases:

1. **Reconnaissance**: Port scanning, ping sweeps, host discovery
2. **Exploitation**: Unauthorized access attempts, file transfer exploitation
3. **Lateral Movement**: Internal brute force, credential compromise, persistence

## ⚠️ Known Limitations 

- **Slow scans**: Stealthy low-frequency port scans (Nmap -T0) may evade thresholds
- **Encrypted payloads**: Cannot inspect encrypted file contents; metadata-based detection required
- **Protocol evasion**: Attackers using non-standard ports or obfuscation may bypass rules
- **False negatives**: Tuning trades coverage for precision; comprehensive security requires additional rules

## 📄 License

This project is provided for educational purposes. Rules and configurations are shared under an open-source model for community benefit.
