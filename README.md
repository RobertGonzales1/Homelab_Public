# 🏠 My Homelab 3.0

Welcome to my Homelab 3.0! This is the third version of this repository; earlier versions were retired.</br>
**Note:** None of the Projects Referenced in this repository is AI-Vibe Coded (as far as I know). If I discover otherwise, it will be labeled as "AI Generated".</br>
**Security note:** This page describes what I've built and hardened, not how my network is laid out. Addresses, ports, versions, models and other specifics are left out on purpose.

---

## 🖥️ Hardware

| Component | Details |
|---|---|
| Virtualization Hosts | Mini PCs |
| Network | Ubiquiti UniFi |
| Storage | NAS |

---

## 🛠️ Software & Infrastructure

| Category | Solution |
|---|---|
| Virtualization | Proxmox |
| Security | Cloudflare + UniFi Zone-Based Firewall and IPS |
| VM Backups | Proxmox Backup Server |
| Device Backups | NAS-Based Device Backups |
| Automation | Ansible + Semaphore |

---

## 💻 Virtual Machines & Containers

- **Ubuntu Server VMs** — Cloud-Init templated, running Docker + Portainer, one app per VM
- **Windows Server VMs**
- **LXC Containers** — Fully migrated to Ubuntu Server + Docker VMs ✅ *(Completed 02/2026)*

---

## 🏆 Milestones & Accomplishments

| # | Milestone | Date |
|---|---|---|
| 1 | Started Documenting the Homelab With Draw.io | 08/2022 |
| 2 | Split the Network Into VLANs | 12/2022 |
| 3 | Moved to a New Internal Addressing Scheme | 12/2022 |
| 4 | Started Using Cloudflare | 03/2023 |
| 5 | Turned On Intrusion Prevention at the Network Edge | 04/2023 |
| 6 | Started Offsite Cloud Backups of the NAS | 04/2023 |
| 7 | Rebuilt Desktop VMs as Windows Server | 05/2023 |
| 8 | Moved My Domain to a New Registrar | 11/2023 |
| 9 | Migrated to New Mini PC Hardware | 08/2024 |
| 10 | Moved Every Host to Proxmox and Rebuilt All VMs | 08/2024 |
| 11 | Started Using LXC Containers | 04/2025 |
| 12 | Started Documenting the Homelab on GitHub | 08/2025 |
| 13 | Upgraded the Windows Server VMs to a Newer Release | 08/2025 |
| 14 | Reorganized the Core Switch and VLANs | 09/2025 |
| 15 | Moved VM Logins to SSH Keys | 01/2026 |
| 16 | Started Building VMs From Custom Cloud-Init Images | 01/2026 |
| 17 | Deployed Family and Friends' Websites on Azure Static Web Apps With CI/CD From GitHub | 02/2026 |
| 18 | Added a Wildcard TLS Certificate to the Reverse Proxy Using a DNS Challenge | 02/2026 |
| 19 | Finished Moving All LXC Containers to Ubuntu Server + Docker VMs | 02/2026 |
| 20 | Turned On DNSSEC for My Domain | 03/2026 |
| 21 | Added Single Sign-On (SSO) | 03/2026 |
| 22 | Put the Media Server and Web Apps Behind SSO | 03/2026 |
| 23 | Added SSO to the Photo Server | 04/2026 |
| 24 | Added Brute-Force Protection to Internet-Facing Servers | 05/2026 |
| 25 | Set Every Host to Power Back On After an Outage | 05/2026 |
| 26 | Added Brute-Force Protection to Every Linux VM | 05/2026 |
| 27 | Hardened the SSH Configuration on Every Linux VM | 05/2026 |
| 28 | Hardened Kernel Network Settings on Every Linux VM | 05/2026 |
| 29 | Scripted New-VM Setup Instead of Copying and Pasting Commands | 05/2026 |
| 30 | Set Up Ansible + Semaphore for Linux Automation and Monitoring | 05/2026 |
| 31 | Brought the Windows Servers Into Ansible + Semaphore | 06/2026 |
| 32 | Moved to a Zone-Based Firewall With Isolation Between Zones (AI-Assisted) | 08/2026 |
| 33 | Made Windows Remote Management Encrypted-Only and Turned Off Basic Authentication (AI-Assisted) | 11/2026 |
| 34 | Limited SSH to the Admin Network, Rolled Out With an Automatic Undo if Access Breaks (AI-Assisted) | 11/2026 |
| 35 | Removed Unneeded Exemptions From Brute-Force Protection (AI-Assisted) | 11/2026 |
| 36 | Made New VMs Get the Same Hardening Automatically (AI-Assisted) | 11/2026 |
| 37 | Added Failure Alerts and Time Limits to Every Automation Job (AI-Assisted) | 11/2026 |
| 38 | Added a Weekly Pending-Updates Report for the Hypervisors and Backup Server (AI-Assisted) | 11/2026 |
| 39 | Put Every Container on Automatic Updates in a Quiet-Hours Window, With Notifications (AI-Assisted) | 11/2026 |
| 40 | Staggered DNS and Remote-Access Reboots So They Never All Go Down at Once (AI-Assisted) | 11/2026 |
| 41 | Built a Custom Lookalike/Typosquat Domain Blocklist, Refreshed Monthly (AI-Assisted) | 11/2026 |
| 42 | Automated DNS Blocklist Syncing and Rolling Updates, With Validation and Health Checks (AI-Assisted) | 11/2026 |
| 43 | Made Every Linux Host, Hypervisor and Backup Server SSH Key-Only (AI-Assisted) | 11/2026 |
| 44 | Pinned SSH Host Keys for the Automation Server (AI-Assisted) | 11/2026 |
| 45 | Added a Monthly SSH Audit That Fails Loudly Instead of Passing Silently (AI-Assisted) | 11/2026 |
| 46 | Replaced a Shared Backup Password With Per-Host, Backup-Only API Tokens (AI-Assisted) | 11/2026 |
| 47 | Added Backup Verification, Coverage Checks and Failed-Backup Alerts (AI-Assisted) | 11/2026 |
| 48 | Started Nightly Backups of Every Hypervisor's Own Configuration (AI-Assisted) | 11/2026 |
| 49 | Added a Monthly Automated Restore Test in an Isolated Network (AI-Assisted) | 11/2026 |
| 50 | Added a Weekly Failed-Services Report (AI-Assisted) | 11/2026 |
| 51 | Added New-Image Alerts Ahead of Automatic Container Updates (AI-Assisted) | 11/2026 |
| 52 | Added a Weekly Container Vulnerability Scan, With the Scanner Pinned After a Supply-Chain Attack (AI-Assisted) | 11/2026 |
| 53 | Added a Daily Antivirus Check on the Windows Servers (AI-Assisted) | 11/2026 |
| 54 | Added a Daily TLS Certificate Expiry Check (AI-Assisted) | 11/2026 |
| 55 | Expanded Uptime Monitoring With Real Health Checks (AI-Assisted) | 11/2026 |
| 56 | Added Dead-Man's-Switch Heartbeats So Silent Automation Failures Alert (AI-Assisted) | 11/2026 |
| 57 | Removed an Old, Unused TLS Certificate and Its Private Key (AI-Assisted) | 11/2026 |
| 58 | Enforced the Windows Host Firewall With Automatic Rollback (AI-Assisted) | 11/2026 |
| 59 | Retired Finished One-Time Automation Jobs So Fewer Jobs Can Make Root-Level Changes (AI-Assisted) | 11/2026 |
| 60 | Added Security Headers to Every Site on the Reverse Proxy (AI-Assisted) | 11/2026 |
| 61 | Hardened the Cloudflare Edge: Strict Origin TLS, HSTS, Rate Limiting and Geo-Blocking (AI-Assisted) | 11/2026 |
| 62 | Hardened SSO: Unused Default Admin Off, Brute-Force Lockout, Unneeded Features Removed (AI-Assisted) | 11/2026 |
| 63 | Upgraded SSO With Backups and Health Checks at Every Step (AI-Assisted) | 11/2026 |
| 64 | Encrypted All Directory (LDAP) Logins With an Auto-Renewing Certificate (AI-Assisted) | 12/2026 |
| 65 | Built a Hardened Outside Monitoring Server: Private-Network-Only Access, Least-Privilege Policy, Key-Only SSH (AI-Assisted) | 12/2026 |
| 66 | Added Outside-In Security Checks: Ports That Must Stay Closed, HTTPS Redirects and Email-Security DNS Records (AI-Assisted) | 12/2026 |
| 67 | Replaced an Archived DDNS Updater With a Maintained One Running Non-Root and Read-Only (AI-Assisted) | 12/2026 |
| 68 | Tightened the Firewall Between Zones, Including the Gateway (AI-Assisted) | 12/2026 |
| 69 | Narrowed Smart-Home Firewall Exceptions to Single Devices (AI-Assisted) | 12/2026 |
| 70 | Checked for a Newly Exploited Critical Web Server Vulnerability and Confirmed It Was Patched (AI-Assisted) | 12/2026 |
| 71 | Hardened the Windows Servers: Unneeded Services Off, Legacy Logins Refused, Name-Spoofing Protocols Off, SMB Signing Required (AI-Assisted) | 12/2026 |
| 72 | Made the Windows Security Log Big Enough to Keep Months of History (AI-Assisted) | 12/2026 |
| 73 | Reviewed This Repo Like an Attacker and Removed Anything That Helps Map the Network (AI-Assisted) | 12/2026 |
| 74 | Added a Smart-Home Hub Built From a Checksum-Verified Image, With One-Way Access to the IoT Network (AI-Assisted) | 12/2026 |

---

## 📋 To-Do List

- [X] Set up automation with Ansible + Semaphore
- [X] Sync the DNS filter servers' blocklists
- [X] Add brute-force protection to the reverse proxy and SSO
- [X] Set hosts to power back on after an outage
- [X] Get an SSO solution
- [X] Give Windows VMs static IPs
- [X] Schedule Windows reboots
- [X] Set up a smart-home hub
- [ ] Improve the storage architecture
- [ ] Expand offsite backups
- [ ] Add hypervisor redundancy and failover when hardware allows
- [ ] Research Ceph for Proxmox

---

## ❔ FAQ

Question: Why don't you use Clustering in Proxmox?<br>
Answer: I've had clustering break in the past whenever I updated one of the nodes, so for now no clustering. Maybe in the future if I get enough mini PCs going.

Question: Why do you use mini PCs and not a racked server?<br>
Answer: I don't have the physical space in my house or a dedicated room for one, plus the noise would keep me up at night.

Question: Why is every Docker project in its own Linux VM?<br>
Answer: It's easier to back up and restore with Proxmox Backup Server. Also I don't trust Portainer to never paywall how many containers you can run in each instance.

Question: Why not use Ansible to update the Docker containers? Why Watchtower?<br>
Answer: The Ansible playbook I was using kept renaming container images to a random string, which made the next update fail. Watchtower keeps the image name intact. (Ansible now controls when Watchtower checks for new images, so I have time to stop it if an image repository gets compromised.)

---

## 💻 Tech Stack
AI <br> 
Used to Help With Website CSS <br>
Also Used to Help Format this Readme <br>
Also Used to Help Write the Ansible Playbooks and Scripts <br>
[![ChatGPT](https://custom-icon-badges.demolab.com/badge/ChatGPT-74aa9c?logo=openai&logoColor=white)](#)
[![Claude](https://img.shields.io/badge/Claude-D97757?logo=claude&logoColor=fff)](#) <br>

CI/CD <br>
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white)](#) <br>

Cloud <br>
[![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=Cloudflare&logoColor=white)](#)
[![Microsoft Azure](https://custom-icon-badges.demolab.com/badge/Microsoft%20Azure-0089D6?logo=msazure&logoColor=white)](#) <br>

Code Repository <br>
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) <br>

Education/Reference <br>
[![Google](https://img.shields.io/badge/Google-4285F4?logo=google&logoColor=white)](#)
![Reddit](https://img.shields.io/badge/Reddit-%23FF4500.svg?style=for-the-badge&logo=Reddit&logoColor=white)
[![W3Schools](https://img.shields.io/badge/W3Schools-04AA6D?logo=w3schools&logoColor=fff)](#)
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?logo=YouTube&logoColor=white)](#) <br>

Hardware <br>
![Ubiquiti](https://img.shields.io/badge/ubiquiti-%230559C9.svg?style=for-the-badge&logo=ubiquiti&logoColor=white) <br>

Framework/OS <br>
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=fff)](#)
![Portainer](https://img.shields.io/badge/portainer-%2313BEF9.svg?style=for-the-badge&logo=portainer&logoColor=white)
![Proxmox](https://img.shields.io/badge/proxmox-proxmox?style=for-the-badge&logo=proxmox&logoColor=%23E57000&labelColor=%232b2a33&color=%232b2a33)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)](#)
[![Windows](https://custom-icon-badges.demolab.com/badge/Windows-0078D6?logo=windows11&logoColor=white)](#) <br>

Programming Languages <br>
[![HTML](https://img.shields.io/badge/HTML-%23E34F26.svg?logo=html5&logoColor=white)](#)
![PowerShell](https://img.shields.io/badge/PowerShell-%235391FE.svg?style=for-the-badge&logo=powershell&logoColor=white)
[![XML](https://img.shields.io/badge/XML-767C52?logo=xml&logoColor=fff)](#)
[![YAML](https://img.shields.io/badge/YAML-CB171E?logo=yaml&logoColor=fff)](#) 
[![JSON](https://img.shields.io/badge/JSON-000?logo=json&logoColor=fff)](#) <br>

---

## 🤖 Ansible Automation

Scheduled (or on-demand) jobs in Ansible Semaphore that report to Discord when something needs attention. Playbook creation is AI-Assisted.

| Area | What it does |
|---|---|
| Linux / Docker | Weekly OS updates, and keeps automatic security updates switched on |
| Linux / Docker | Hourly memory, disk and container health checks |
| Linux / Docker | Container updates in a quiet-hours window, with a heads-up when a new image appears |
| Linux / Docker | Weekly failed-services report, housekeeping and reboot-needed report |
| Security | Monthly SSH audit, pinned host keys and brute-force protection health checks |
| Security | Weekly container vulnerability scan and daily TLS certificate expiry check |
| Proxmox / PBS | Host health, VM sizing and pending-updates reports |
| Proxmox / PBS | Daily backup check, monthly coverage check, nightly host config backups and a monthly isolated restore test |
| DNS Filtering | Daily blocklist sync with validation, rolling updates and a monthly lookalike-domain refresh |
| Windows | Patching, scheduled reboots, resource checks and cleanup |
| Windows | Firewall, local admin, antivirus and hardening audits; one-time changes roll out with an automatic undo if access breaks |

---

## 🗺️ Network Diagram

A deliberately high-level view. *(AI Generated)*

```mermaid
flowchart TB
    internet((Internet))
    cf["Cloudflare<br/>DNS · DNSSEC · Edge Protection"]
    azure["Azure Static Web Apps<br/>Family & Friends Websites"]
    github["GitHub<br/>Code · CI/CD"]
    discord["Discord<br/>Alerts"]
    offsite["Offsite Cloud Backups"]

    internet --> cf
    internet --> gw["UniFi Gateway<br/>Zone-Based Firewall · IPS"]
    github --> azure

    subgraph net["Segmented VLANs · Default Block Between Zones"]
        direction LR
        lab["Homelab<br/>Proxmox Hosts · Linux + Windows VMs"]
        iso["Isolated Zones<br/>IoT · Guest"]
        store["Storage<br/>NAS"]
    end
    gw --> net

    lab -- "Backups" --> store
    store --> offsite
    lab -- "Automation Alerts" --> discord
```
