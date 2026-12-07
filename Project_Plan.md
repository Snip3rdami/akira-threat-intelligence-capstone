# Project_Plan.md — Master Capstone Coordination Plan

## 1. Locked Project Parameters
- **Program / Client Scenario:** ECA Cohort 2 Capstone — IronVale Security (MSSP) briefing for **Ellington Health Systems (EHS)** executive leadership (CEO, CFO, Board, CISO).
- **Selected Adversary:** **Akira (RaaS)** (Confirmed on Jira; max 3 interns/group).
- **Intern Track:** **Security Infrastructure Engineer (SIE)**.
- **Deliverables:**
  1. **Part 1 (70 pts):** Research Package (`Akira_Capstone_Research.md`) covering Steps 1–5.
  2. **Part 2 (30 pts):** Executive PowerPoint Deck (`Akira_Ransomware_Threat_Assessment_EHS_SIE.pptx` ) — **13 main slides** (within the 10–14 limit) + optional Appendix, **with full speaker notes on every slide**, timed for a **10-minute live briefing + 5-minute Q&A**.
- **Passing Threshold:** **80 / 100 points** (gates ECA employment verification letter).

## 2. EHS Reference Infrastructure & IronVale Telemetry Baseline
MUST align technical details to this consistent SMB hospital model:
- **EHS Environment (General SMB Regional Hospital):**
  - **Perimeter & Remote Access:** Next-Gen Firewall (NGFW) + SSL VPN gateway (Cisco ASA/FTD or SonicWall class) lacking phishing-resistant MFA on legacy/migrated accounts.
  - **Identity & Core Compute:** On-premises Windows Active Directory (2 Domain Controllers), Windows Server 2019/2022 clinical/file/SQL servers, VMware ESXi 7.x/8.x virtualization cluster.
  - **Clinical Workloads:** Electronic Health Record (EHR) app/DB tier, PACS medical imaging storage, Lab Information System (LIS), Pharmacy dispensing servers.
  - **Backup Infrastructure:** Veeam Backup & Replication on Windows Server with network-accessible SMB/NAS backup repositories (initial gap: lacks hardware immutability/air-gap).
- **IronVale Security (MSSP) Visibility Stack:**
  - **Endpoint / Identity:** CrowdStrike Falcon Insight XDR / Prevent (deployed on Windows servers/workstations; note: ESXi hosts lack native Windows Falcon sensor, creating a hypervisor visibility gap).
  - **SIEM & Correlation:** CrowdStrike Next-Gen SIEM (NG-SIEM) + Splunk Enterprise Security (Splunk ES) ingesting Falcon telemetry, Windows Security/PowerShell logs, Firewall/VPN auth logs, and Veeam job/audit logs.

## 3. Non-Negotiables
- **OPSEC / Rules of Engagement:** Public reporting ONLY. **NEVER** visit `.onion` leak sites, download malware binaries, or test techniques outside the ECA cyber range.
- **Citation Floor:** Minimum **6 credible sources**, including **at least 2 U.S. Government (CISA, FBI, HHS HC3/OCR) or MITRE ATT&CK** sources. Cite inline where used.
- **Executive Tone Rule:** Part 2 slides must translate technical findings into patient safety, clinical downtime, HIPAA/PHI exposure, and financial risk for non-technical hospital executives. Keep deep CLI/STIG specs in speaker notes or the Appendix.
