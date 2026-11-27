### Hi, I'm Eddy 👋

CCNA-certified network technician in Calgary, looking for NOC Technician and Junior Network Administrator roles (MSP, energy, telecom). I learn by building on real Cisco hardware and writing up what broke.

**Contact:** [LinkedIn](https://www.linkedin.com/in/edmund-igweonu-a626b6155)

## Where to look

- **[northline-network-build](https://github.com/edmund-igweonu/northline-network-build):** my current project. It's a 30-day build of a two-site company network on physical gear (two Cisco 881 routers, a Catalyst 2950 and a TP-Link SG105E), with the ISP simulated in GNS3. Each day is a ticket with predictions, verification and a write-up, plus blind break-fix days handled as incidents.
- **[NOC in a Box](https://github.com/edmund-igweonu/hybrid-physical-virtual-lab/tree/main/20-noc-in-a-box):** two physical 881 sites over a GNS3 MPLS carrier with DMVPN on top, run like a small NOC: syslog, TACACS+, a Grafana/Loki dashboard, Netmiko backups and eight worked incident tickets.
- **[hybrid-physical-virtual-lab](https://github.com/edmund-igweonu/hybrid-physical-virtual-lab):** about two dozen labs mixing the physical gear with GNS3 and Docker, each with configs, screenshots and notes on what went wrong.

## Highlights from the labs

- **Monitoring:** SNMP polling and traps in LibreNMS, NetFlow with nfdump, centralized syslog in Loki and Grafana, and synthetic WAN monitoring
- **Redundancy on real hardware:** HSRP on the two 881s with a cable-pull failover measured from a client, then IP SLA tracking so the router steps down when its upstream dies even though the link stays up
- **Routing:** OSPF, eBGP across three ASes, EIGRP/OSPF/BGP redistribution, and an MPLS L3VPN with overlapping customer subnets in separate VRFs
- **Security:** zone-based firewall and DMVPN on the 881s, GRE-over-IPsec, TACACS+ AAA, 802.1X with FreeRADIUS, DHCP snooping and port security
- **Automation:** Python/Netmiko config backups
- **Windows:** an [Active Directory lab](https://github.com/edmund-igweonu/active-directory-lab) with OUs, a scoped GPO and a GPO troubleshooting write-up

The Packet Tracer repos on my profile are earlier CCNA practice designs.
