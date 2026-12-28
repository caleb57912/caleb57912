<div align="center">

# 🛡️ Caleb Santora

**Hands-on cybersecurity: I run a SOC on my own network, triage real alerts, and document how every verdict was reached.**

Security+ · CySA+ · SecurityX · Associate of ISC2

<a href="https://github.com/caleb57912/SOC-Homelab"><img src="https://img.shields.io/badge/SOC_Homelab-181717?style=for-the-badge&logo=github&logoColor=white" alt="SOC-Homelab"></a>
<a href="https://github.com/caleb57912/Threat-Triages"><img src="https://img.shields.io/badge/Threat_Triages-181717?style=for-the-badge&logo=github&logoColor=white" alt="Threat-Triages"></a>
<a href="https://github.com/caleb57912/AWS-Migration-Design"><img src="https://img.shields.io/badge/AWS_Migration_Design-181717?style=for-the-badge&logo=github&logoColor=white" alt="AWS-Migration-Design"></a>
<a href="https://github.com/caleb57912/AI-Tools"><img src="https://img.shields.io/badge/AI_Tools-181717?style=for-the-badge&logo=github&logoColor=white" alt="AI-Tools"></a>
<a href="https://github.com/caleb57912/Coding-Projects"><img src="https://img.shields.io/badge/Coding_Projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="Coding-Projects"></a>

</div>

---

> ### 📖 Start here
> - **How I investigate:** [Threat-Triages](https://github.com/caleb57912/Threat-Triages), 14 sanitized cases and 3 runbooks
> - **What I build:** [SOC-Homelab](https://github.com/caleb57912/SOC-Homelab), eight SOC systems and a step-by-step build log
> - **How I design:** [AWS-Migration-Design](https://github.com/caleb57912/AWS-Migration-Design), 13 decision records and a failure-tested deployment

## 🎯 What I do

| Area | What the work shows |
|---|---|
| 🔍 **Detect and respond** | Eight SOC systems on a live network, and a Splunk detection built from raw logs, tuned on history, mapped to MITRE ATT&CK and worked as a case |
| 🚨 **Triage** | True and false positive calls on SentinelOne, Microsoft 365 and Entra ID alerts, with the evidence behind each |
| ☁️ **Cloud security** | A HIPAA-aligned AWS design, with its private tiers, encryption, WAF and failover tested in a live slice |
| 🎯 **Offensive security** | A penetration-testing methodology covering external, internal/AD, web, privilege escalation and reporting |
| 🧭 **Governance** | A CIS Controls v8 assessment and risk register, planned for the home lab |

## 🔬 Projects

| Project | What it is | Status |
|---|---|---|
| [SOC-Homelab](https://github.com/caleb57912/SOC-Homelab) | **Detect and respond.** A SOC segment defending my home network: Splunk, Sysmon, Pi-hole, Wazuh, Zeek, Suricata, MISP, TheHive, Shuffle, Velociraptor | 🚧 Phase 4 · Use cases |
| [Threat-Triages](https://github.com/caleb57912/Threat-Triages) | **Investigate and decide.** Sanitized write-ups of real EDR, email and sign-in alerts, plus the runbooks built from them | ✅ 14 cases · 3 runbooks |
| [AWS-Migration-Design](https://github.com/caleb57912/AWS-Migration-Design) | **Design and prove.** A HIPAA-aligned migration for a fictional 8-clinic network, with a Terraform slice that was deployed, failure-tested and torn down | ✅ Deployed · Phase 5 |
| [AI-Tools](https://github.com/caleb57912/AI-Tools) | **Make it easy.** Free offline Windows tools built with AI: a password cleanup tool that flags reused and leaked passwords, and a DICOM scan viewer | ✅ 2 tools |
| [Coding-Projects](https://github.com/caleb57912/Coding-Projects) | **Build the tools.** Python security tooling for recon, forensics, log analysis, automation and threat intel | 📐 Planning |
| pentest-framework | **Test and document.** Phase-by-phase runbooks, an engagement toolkit and a library of findings, ports and tools. Methodology only, no client data | 🔒 Private |
| RMM-Homelab | **Manage and automate.** Self-hosted RMM for inventory, patching, scripting and remote access | 📐 Planned · not public yet |
| GRC-Homelab | **Govern.** Policies, a CIS Controls v8 assessment backed by evidence, a risk register and compliance reporting | 📐 Planned · not public yet |

## 🏗️ The lab

I run my home network like a small organization. The SOC is live; the RMM and GRC platforms are planned.

```mermaid
flowchart LR
    RMM[RMM-Homelab<br/>manage + automate<br/>planned] -.->|deploys agents| SOC[SOC-Homelab<br/>detect + respond<br/>live]
    SOC -.->|monitors| RMM
    RMM -.->|inventory, patch status| GRC[GRC-Homelab<br/>govern<br/>planned]
    SOC -.->|benchmark scores, logging coverage| GRC
```

| Layer | What runs it |
|---|---|
| 🖥️ **Compute** | Proxmox VE server running VMs and containers |
| 🌐 **Network** | Ubiquiti UDR with zone-based firewalling; Cisco Catalyst 3750-X for switching and traffic mirroring |
| 🛡️ **Security** | Eight SOC systems on their own VLAN, watching the real home network |

## 🔧 Currently working on

- The SOC use-case loop: each detection is built from raw logs, tested, and worked as a TheHive case. The first, failed Proxmox logins, is done
- Presenting the AWS migration: slide deck and recorded briefing
- Planning the management VLAN for the RMM and GRC platforms

## 🧰 Tech stack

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

---

<div align="center">

**Caleb Santora** · Security+ · CySA+ · SecurityX · Associate of ISC2

[GitHub Profile](https://github.com/caleb57912)

</div>
