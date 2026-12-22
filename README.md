<div align="center">

# 🧪 Caleb's Lab

**Homelab, security projects, and whatever I'm currently breaking and fixing.**

Security+ · CySA+ · SecurityX · Associate of ISC2

<a href="https://github.com/caleb57912/SOC-Homelab"><img src="https://img.shields.io/badge/SOC_Homelab-181717?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="https://github.com/caleb57912/Threat-Triages"><img src="https://img.shields.io/badge/Threat_Triages-181717?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="https://github.com/caleb57912/AWS-Migration-Design"><img src="https://img.shields.io/badge/AWS_Migration_Design-181717?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="https://github.com/caleb57912/Coding-Projects"><img src="https://img.shields.io/badge/Coding_Projects-181717?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="https://github.com/caleb57912/AI-Tools"><img src="https://img.shields.io/badge/AI_Tools-181717?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="https://github.com/caleb57912/pentest-framework"><img src="https://img.shields.io/badge/Pentest_Framework-181717?style=for-the-badge&logo=github&logoColor=white"></a>

</div>

---

## 🏠 The lab

| | |
|---|---|
| 🖥️ **Compute** | Proxmox VE server running VMs, game servers, and dedicated security and management segments |
| 🌐 **Network** | Ubiquiti UDR at the edge with zone-based firewalling, Cisco Catalyst 3750-X for switching and traffic mirroring |
| 🛡️ **Security** | A SOC on its own VLAN watching the real home network |
| 🧭 **Management** | An RMM and a GRC platform on a separate management VLAN, monitored by the SOC |

---

## 🔬 Projects

I run my home network like a small organization: one program, split into three repos.

| Project | What it is | Status |
|---|---|---|
| [SOC-Homelab](https://github.com/caleb57912/SOC-Homelab) | **Detect and respond.** A Security Operations Center segment defending my home network: Splunk, Sysmon, Pi-hole, Wazuh, Zeek, Suricata, MISP, TheHive, Shuffle, Velociraptor | 🚧 Phase 4 · Use cases |
| RMM-Homelab | **Manage and automate.** Self-hosted RMM for inventory, patching, scripting and remote access, run the way an MSP runs a client | 📐 Planned · not public yet |
| GRC-Homelab | **Govern.** Policies, a CIS Controls v8 assessment backed by real evidence, a risk register and compliance reporting | 📐 Planned · not public yet |

```mermaid
flowchart LR
    RMM[RMM-Homelab<br/>manage + automate] -->|deploys agents| SOC[SOC-Homelab<br/>detect + respond]
    SOC -->|monitors| RMM
    RMM -->|inventory, patch status| GRC[GRC-Homelab<br/>govern]
    SOC -->|benchmark scores, logging coverage| GRC
```

### 🚨 Real-world triage

| Project | What it is | Status |
|---|---|---|
| [Threat-Triages](https://github.com/caleb57912/Threat-Triages) | **Investigate and decide.** Sanitized write-ups of real EDR and email alerts: SentinelOne, Microsoft 365 header analysis, true and false positives, remediation through RMM, and accepted risk | ✅ 9 cases |

### 🎯 Offensive security

| Project | What it is | Status |
|---|---|---|
| [pentest-framework](https://github.com/caleb57912/pentest-framework) | **Test and document.** A personal penetration-testing documentation framework (Obsidian vault): phase-by-phase runbooks (external, internal/AD, web, privesc, reporting), an engagement toolkit, and a library of ports, findings and tools. Built from PJPT/PNPT/CPTS/OSCP methodology — methodology only, no client data | 🔒 Private · methodology vault |

### ☁️ Cloud

| Project | What it is | Status |
|---|---|---|
| [AWS-Migration-Design](https://github.com/caleb57912/AWS-Migration-Design) | **Design and migrate.** A HIPAA-aligned AWS migration for a fictional 8-clinic healthcare network: multi-AZ architecture, AWS HealthImaging for DICOM, Terraform for the full design, and a live deploy slice that was failure-tested and then torn down | ✅ Deployed · Phase 5 |

### 💻 Code

| Project | What it is | Status |
|---|---|---|
| [Coding-Projects](https://github.com/caleb57912/Coding-Projects) | **Build the tools.** Python projects grouped by theme, starting with security tooling for recon, log analysis, automation, threat intel and forensics. Each tool starts from a real task in the labs or on the job | 🚧 Building · Getting started |

### 🤖 AI tools

| Project | What it is | Status |
|---|---|---|
| [AI-Tools](https://github.com/caleb57912/AI-Tools) | **Make it easy.** Free tools I built with AI that anyone can use, starting with the Password Cleanup Tool: combines browser password exports, removes duplicates, and flags reused or compromised passwords, all offline | ✅ 1 tool |

---

## 🔧 Currently working on

- SOC use-case loop: each detection built from raw logs, thresholds set from history, tested, and worked as a TheHive case (first one done: failed Proxmox logins)
- Presenting the AWS migration: slide deck and recorded briefing, after a Terraform slice was deployed, failure-tested and destroyed
- Planning the management VLAN that the RMM and GRC platforms will run on

---

## 🧰 In the lab

![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D4?style=flat-square)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=flat-square&logo=pihole&logoColor=white)
![Ubiquiti](https://img.shields.io/badge/Ubiquiti-0559C9?style=flat-square&logo=ubiquiti&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat-square)
![Suricata](https://img.shields.io/badge/Suricata-EF3B2D?style=flat-square)
![Zeek](https://img.shields.io/badge/Zeek-2B5797?style=flat-square)
![MISP](https://img.shields.io/badge/MISP-1F4E79?style=flat-square)
![TheHive](https://img.shields.io/badge/TheHive-F2A900?style=flat-square)
![Shuffle](https://img.shields.io/badge/Shuffle_SOAR-FF8544?style=flat-square)
![Velociraptor](https://img.shields.io/badge/Velociraptor-3A3A3A?style=flat-square)
![SentinelOne](https://img.shields.io/badge/SentinelOne-6B2FBA?style=flat-square)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

**Up next:**
![Tactical RMM](https://img.shields.io/badge/Tactical_RMM-1F6FEB?style=flat-square)
![CISO Assistant](https://img.shields.io/badge/CISO_Assistant-6E40C9?style=flat-square)
![CIS Controls v8](https://img.shields.io/badge/CIS_Controls_v8-2EA043?style=flat-square)
![CloudFormation](https://img.shields.io/badge/CloudFormation-FF4F8B?style=flat-square)
![AWS CDK](https://img.shields.io/badge/AWS_CDK-FF9900?style=flat-square)
