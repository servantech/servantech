<h1 align="center">Hi, I'm Şervan Alkan 👋</h1>
<h3 align="center">SOC Analyst · Detection Engineering · Threat Hunting</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/servanalkan"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://servanalkan.medium.com"><img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://servantech.github.io"><img src="https://img.shields.io/badge/Portfolio-6E40C9?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
</p>

---

## 🛡️ About Me

- 🔍 **SOC Analyst (L1)** with 2.5 years of experience in the **financial sector**, working 24/7 shifts on alert triage and incident escalation.
- 🎯 Currently growing toward **L2**: detection engineering, threat hunting and incident response.
- 🧪 I run a **home SOC lab** where I simulate attacks, collect telemetry and write detections mapped to **MITRE ATT&CK**.
- ✍️ I document what I build and learn on Medium.

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| **SIEM** | Splunk (SPL), ArcSight |
| **EDR / HIDS** | Wazuh, Trellix |
| **Network Detection** | Suricata (ET Open) |
| **Endpoint Telemetry** | Sysmon, Windows Event Logs, PowerShell Script Block Logging, auditd |
| **Offensive (lab)** | Kali Linux, Metasploitable2, Atomic Red Team |
| **Scripting** | Python, PowerShell, Bash |
| **Frameworks** | MITRE ATT&CK |

<p>
  <img src="https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white" alt="Splunk">
  <img src="https://img.shields.io/badge/Wazuh-3595C5?style=flat-square&logo=wazuh&logoColor=white" alt="Wazuh">
  <img src="https://img.shields.io/badge/Suricata-EF7B00?style=flat-square" alt="Suricata">
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" alt="Kali Linux">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white" alt="VMware">
</p>

## 🏗️ Home SOC Lab

A self-built detection lab running on VMware and a dedicated Ubuntu server.

```text
 ┌──────────────┐      ┌──────────────────┐      ┌───────────────────┐
 │  Kali Linux  │─────▶│  Windows 10      │      │  Ubuntu Target    │
 │  (attacker)  │      │  Sysmon + UF     │      │  auditd + Wazuh   │
 └──────────────┘      │  + Wazuh agent   │      │  agent            │
                       └────────┬─────────┘      └─────────┬─────────┘
                                │                          │
                 ┌──────────────▼──────────────────────────▼─────────┐
                 │  Suricata sensor (network IDS, ET Open)            │
                 └──────────────────────────┬─────────────────────────┘
                                            ▼
                 ┌────────────────────────────────────────────────────┐
                 │  SIEM server: Splunk Enterprise + Wazuh Manager     │
                 │  indexes: windows · wazuh · suricata                │
                 └────────────────────────────────────────────────────┘
```

**What it does**
- Collects Windows (Security, Sysmon, PowerShell), Linux (auditd) and network (Suricata EVE JSON) telemetry into Splunk
- Wazuh provides endpoint detection, FIM and SCA
- Scheduled Splunk alerts for brute-force activity on Windows and Linux
- Attack simulations from Kali, with detections validated end to end

## 🎯 Detection Highlights

| Detection | Data Source | MITRE ATT&CK |
|---|---|---|
| Multiple failed Windows logons (4625) | Windows Security via Wazuh | [T1110 – Brute Force](https://attack.mitre.org/techniques/T1110/) |
| SSH brute force per source IP | Linux auth logs via Wazuh | [T1110.001 – Password Guessing](https://attack.mitre.org/techniques/T1110/001/) |
| Persistence via cron, sudoers and SSH keys | auditd | [T1053.003](https://attack.mitre.org/techniques/T1053/003/) · [T1098.004](https://attack.mitre.org/techniques/T1098/004/) |

## 🗺️ Currently Working On

- [ ] Atomic Red Team simulations on Windows and documenting detection gaps
- [ ] Active Directory attack and detection lab (Windows Server DC)
- [ ] Web attack detection with OWASP Juice Shop behind Nginx
- [ ] Alert notifications to Slack and Telegram, plus Wazuh active response
- [ ] AI-assisted SOC triage: Splunk MCP Server with a read-only triage agent

## 📊 GitHub Stats

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=servantech&show_icons=true&hide_border=true&theme=github_dark" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=servantech&layout=compact&hide_border=true&theme=github_dark" alt="Top languages">
</p>

---

<p align="center"><i>All lab data is synthetic and generated in my own environment. No employer or customer data is ever published here.</i></p>
