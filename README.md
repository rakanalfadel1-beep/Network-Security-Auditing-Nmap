# 🔍 Nmap: Network Discovery & Security Auditing

## 📌 Project Overview
This project is an in-depth information security study exploring **Nmap (Network Mapper)** as a dual-use reconnaissance and network auditing tool. Conducted in an authorized, controlled environment against the official public test server (`scanme.nmap.org`) using Nmap 7.993 and Zenmap on Windows 11, the study demonstrates how network administrators and security professionals map network assets, identify exposed services, and harden infrastructure against unauthorized access.

## 🛠️ Technical Scope & Commands Tested
* **Host Discovery (`-sn`):** Verified target availability and resolved IPv4 routing (`45.33.32.156`) without performing intrusive port scans.
* **Port Scanning (`-sS` & `-sT`):** Compared stealth SYN half-open scans against full TCP connect scans across the 1,000 most common ports, identifying open ports (`22/ssh`, `80/http`, `9929/nping-echo`) and filtered ports (`25/smtp`).
* **Service, Version & OS Detection (`-sV` & `-O`):** Fingerprinted exact software versions (OpenSSH 6.6.1p1, Apache httpd 2.4.7) and estimated the underlying Linux OS kernel via TCP/IP stack behavior.
* **Nmap Scripting Engine (`-sC`):** Executed default NSE scripts to extract SSH host keys (DSA, RSA, ECDSA, ED25519) and HTTP metadata.
* **Evidence Logging (`-oN`):** Exported structured scan reports to text files for audit trails and baseline comparisons.

## 🛡️ Offensive vs. Defensive Security Analysis
* **Threat Modeling:** Analyzed how attackers chain Nmap reconnaissance stages to discover unpatched services, referencing the **2017 WannaCry (EternalBlue)** ransomware campaign that exploited exposed SMB port `445`.
* **Defensive Hardening:** Formulated actionable mitigation strategies including firewall port filtering, regular patch management, network segmentation, internal self-auditing, and intrusion detection monitoring (Snort/Suricata).

## 👨‍💻 My Contributions
As a core researcher and security analyst on this team, my specific responsibilities included:
* **NSE Scripting (`-sC`):** Executing and analyzing default Nmap Scripting Engine outputs to gather deep service-level intelligence safely within ethical boundaries.
* **Adversarial & Threat Analysis:** Authoring the offensive misuse breakdown and real-world case study analysis (WannaCry), mapping each reconnaissance command to potential attack vectors and defensive countermeasures.
* **Technical Synthesis:** Compiling the final security recommendations, conclusions, and live demonstration wrap-up.

---
*Note: All scans were conducted strictly within ethical guidelines on the authorized `scanme.nmap.org` test server. The complete technical report, command outputs, and Zenmap screenshots are available in the attached PDF file in this repository.*
