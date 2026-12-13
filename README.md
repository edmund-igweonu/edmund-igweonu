## Edmund (Eddy) Igweonu

CCNA-certified network technician in Calgary. I run my home lab like a small NOC: physical Cisco routers and switches, central logging and monitoring, and an incident report for every outage I work.

Looking for **NOC Technician** and **Junior Network Administrator** roles (MSP, energy, telecom).

[LinkedIn](https://www.linkedin.com/in/edmund-igweonu-a626b6155) · [Resume](resume.pdf) · [CCNA badge](https://www.credly.com/badges/ad05c77c-b9a4-4be5-824f-0a606ec068d3/public_url) · [stigedmunds@gmail.com](mailto:stigedmunds@gmail.com)

![My NOC dashboard in Grafana: syslog, heartbeats and critical events from the lab routers](https://github.com/edmund-igweonu/hybrid-physical-virtual-lab/raw/main/20-noc-in-a-box/screenshots/dashboard-overview.png)

## By the numbers

- **24** labs on physical Cisco 881s, a Catalyst 2950 and GNS3
- **13** worked incidents written up with impact, root cause and fix (10 in NOC in a Box, 3 blind break-fix days in Northline)
- **47 seconds** to detect a branch LAN outage after I added an IP SLA probe and Grafana alert, for a fault that earlier went unnoticed for over an hour with every dashboard tile green
- **~2 seconds** of client-side loss in a cable-pull HSRP failover on the physical routers, measured with a continuous ping
- **22 of 30** days done on my current build

## Where to look

**[northline-network-build](https://github.com/edmund-igweonu/northline-network-build)** (current)
A 30-day ticketed build of a two-site company network on real hardware, with the ISP simulated in GNS3. Each day is one change ticket with predictions before verification. Every 7th day is a blind break-fix worked as an incident.

**[NOC in a Box](https://github.com/edmund-igweonu/hybrid-physical-virtual-lab/tree/main/20-noc-in-a-box)**
Two physical 881 sites over a GNS3 MPLS carrier with DMVPN on top, monitored with syslog, Loki and Grafana, TACACS+ accounting and Netmiko config backups. Includes [ten incident tickets](https://github.com/edmund-igweonu/hybrid-physical-virtual-lab/blob/main/20-noc-in-a-box/INCIDENTS.md) worked from the dashboard.

**[hybrid-physical-virtual-lab](https://github.com/edmund-igweonu/hybrid-physical-virtual-lab)**
About two dozen topic labs mixing physical gear with GNS3 and Docker, each with configs, screenshots and notes on what broke.

**[active-directory-lab](https://github.com/edmund-igweonu/active-directory-lab)**
Windows Server 2022 AD DS and DNS, OU design, Group Policy and a domain-joined Windows 11 client, with a GPO scoping problem diagnosed and fixed.

## What I've worked with

| Area | Hands-on |
|---|---|
| Monitoring | SNMP and traps in LibreNMS, NetFlow with nfdump, syslog into Loki and Grafana, Grafana alerting, IP SLA probes |
| Routing | OSPF (multi-area, over GRE/IPsec), EIGRP, eBGP across three ASes, redistribution, MPLS L3VPN with VRFs |
| Redundancy | HSRP with interface tracking, IP SLA tracked default routes, backup tunnels |
| Security | Zone-based firewall, DMVPN with IKEv2, GRE over IPsec, TACACS+, 802.1X with FreeRADIUS, DHCP snooping, port security |
| Switching | VLANs, trunking, inter-VLAN routing, EtherChannel, PVST |
| Systems | Linux (Ubuntu), Docker, KVM, Windows Server and Active Directory, Python with Netmiko |

The Packet Tracer repos on my profile are earlier CCNA practice designs.
