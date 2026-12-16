# 🌐 Zabbix Network Monitoring & Infrastructure Observability

<p align="center">
  <img src="https://img.shields.io/badge/Zabbix-8.0-red?logo=zabbix&logoColor=white" alt="Zabbix 8.0">
  <img src="https://img.shields.io/badge/GNS3-Network%20Lab-blue?logo=gnubash&logoColor=white" alt="GNS3">
  <img src="https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white" alt="Cisco IOS">
  <img src="https://img.shields.io/badge/SNMP-v2c-orange" alt="SNMP v2c">
  <img src="https://img.shields.io/badge/Platform-Ubuntu-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/Status-Lab%20Implemented-success" alt="Lab implemented">
</p>

<p align="center">
  <strong>A practical network monitoring lab using Zabbix, GNS3, Cisco IOS and SNMP.</strong>
</p>

---

## 🎯 Project overview

This project demonstrates how to monitor a small routed and switched network using **Zabbix 8.0**. Cisco IOS devices are simulated in GNS3 and expose management data through **SNMPv2c read-only polling**. Zabbix discovers interfaces, collects monitoring values, and presents network visibility through dashboards and graphs.

> ⚠️ This is a virtual learning lab, not a production deployment. The repository documents the implemented scope and distinguishes verified functionality from future improvements.

## ✨ What was implemented

- 🧩 Cisco router and switch topology simulated in GNS3.
- 🔀 VLAN 10 and VLAN 20 with router-on-a-stick routing.
- 🔐 SNMPv2c read-only monitoring on Cisco IOS devices.
- 🔎 Zabbix host configuration and SNMP interface discovery.
- 📈 Interface counter collection and graph/dashboard views.
- 🖥️ Host availability, VLAN 10, interface status and traffic monitoring views.
- 🧪 CLI verification using ping, `snmpwalk` and `snmpget`.

## 🛠️ Technology stack

| Technology | Purpose |
|---|---|
| Zabbix 8.0 | Network monitoring and visualization |
| GNS3 | Network device and endpoint emulation |
| Cisco 7200 (R1) | Routing and VLAN gateway interfaces |
| Cisco 2691 (ESW1) | Layer 2 switching and trunk connectivity |
| SNMPv2c | Read-only device monitoring |
| Ubuntu 26.04.1 LTS | Monitoring/lab virtual machine |
| Oracle VirtualBox | Virtualization platform |

## 🗺️ Network topology

| Node / interface | Address / role |
|---|---|
| R1 FastEthernet0/0 | 192.168.122.250/24 — GNS3/VM-side network |
| R1 FastEthernet0/1.10 | 192.168.10.1/24 — VLAN 10 gateway |
| R1 FastEthernet0/1.20 | 192.168.20.1/24 — VLAN 20 gateway |
| ESW1 VLAN 10 SVI | 192.168.10.2 — switch management/polling |
| PC1 | 192.168.10.10/24 — VLAN 10 endpoint |
| ESW1 Fa1/15 | 802.1Q trunk toward R1 |

The Zabbix polling source address depends on the VirtualBox/GNS3 network path. SNMP access lists must permit the source address actually seen by each Cisco device.

## 🔄 Monitoring workflow

1. Configure SNMP read-only access on the Cisco devices.
2. Add the devices in Zabbix using their reachable management IP addresses.
3. Configure SNMP interfaces and matching credentials.
4. Enable interface discovery and allow polling to populate interface data.
5. Review Latest data, interface state, counters, graphs and dashboard widgets.
6. Compare Zabbix values with direct SNMP CLI checks when troubleshooting.

## 📚 Project sections

The guides are kept as **separate folders in the repository root**—there is no `docs/` directory.

| Folder | Contents |
|---|---|
| [Architecture](Architecture/) | Logical architecture, components and SNMP data flow |
| [Network-Topology](Network-Topology/) | Device inventory, IP addressing, VLANs and verification commands |
| [Monitoring-Implementation](Monitoring-Implementation/) | SNMP configuration approach, Zabbix workflow and IF-MIB counters |
| [Verification-and-Troubleshooting](Verification-and-Troubleshooting/) | Verified results, troubleshooting steps and next validation tests |
| [Photos](Photos/) | Original lab screenshots |


## 🖼️ Lab screenshots

The original captures are grouped by what they demonstrate. Each image is embedded directly from `Photos/` with a descriptive caption so readers can connect the screenshot to the relevant implementation step.

### 🏗️ Lab architecture and environment

<details>
<summary>📷 GNS3 lab topology: R1, ESW1, NAT and VPCS endpoints.</summary>

![ GNS3 lab topology: R1, ESW1, NAT and VPCS endpoints. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_50_43.png)

</details>

<details>
<summary>📷 Ubuntu route table showing the route to the GNS3 VLAN 10 subnet.</summary>

![ Ubuntu route table showing the route to the GNS3 VLAN 10 subnet. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_53_17.png)

</details>

### 🗺️ Router, switch and endpoint topology

<details>
<summary>📷 R1 interface summary with routed uplink and VLAN subinterfaces.</summary>

![ R1 interface summary with routed uplink and VLAN subinterfaces. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_51_19.png)

</details>

<details>
<summary>📷 ESW1 interface summary including VLAN 10 management SVI.</summary>

![ ESW1 interface summary including VLAN 10 management SVI. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_51_46.png)

</details>

<details>
<summary>📷 PC1 address and VLAN 10 default gateway configuration.</summary>

![ PC1 address and VLAN 10 default gateway configuration. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_53_35.png)

</details>

<details>
<summary>📷 PC2 VLAN 20 addressing and successful ping to PC1 across VLANs.</summary>

![ PC2 VLAN 20 addressing and successful ping to PC1 across VLANs. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_53_49.png)

</details>

<details>
<summary>📷 ESW1 access-port status for VLAN 10/VLAN 20 and trunk port.</summary>

![ ESW1 access-port status for VLAN 10/VLAN 20 and trunk port. ](Photos/VirtualBox_Ubuntu_12_12_2026_19_13_44.png)

</details>

<details>
<summary>📷 ESW1 802.1Q trunk details and active VLAN list.</summary>

![ ESW1 802.1Q trunk details and active VLAN list. ](Photos/VirtualBox_Ubuntu_12_12_2026_19_14_07.png)

</details>

### 📡 SNMP and Zabbix monitoring configuration

<details>
<summary>📷 ESW1 SNMP configuration excerpt with read-only community and ACL.</summary>

![ ESW1 SNMP configuration excerpt with read-only community and ACL. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_40_38.png)

</details>

<details>
<summary>📷 Cisco SNMP configuration excerpt with location, contact and ACL.</summary>

![ Cisco SNMP configuration excerpt with location, contact and ACL. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_48_17.png)

</details>

<details>
<summary>📷 Zabbix Cisco-R1 host configuration and SNMP interface.</summary>

![ Zabbix Cisco-R1 host configuration and SNMP interface. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_52_37.png)

</details>

<details>
<summary>📷 Zabbix switch host configuration and SNMP interface.</summary>

![ Zabbix switch host configuration and SNMP interface. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_52_52.png)

</details>

<details>
<summary>📷 Zabbix Hosts list showing the monitored Cisco devices and server.</summary>

![ Zabbix Hosts list showing the monitored Cisco devices and server. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_37_16.png)

</details>

<details>
<summary>📷 Enabled Zabbix network-interface discovery rule.</summary>

![ Enabled Zabbix network-interface discovery rule. ](Photos/VirtualBox_Ubuntu_09_12_2026_17_45_28.png)

</details>

<details>
<summary>📷 Discovered interface item prototypes for counters and status.</summary>

![ Discovered interface item prototypes for counters and status. ](Photos/VirtualBox_Ubuntu_06_12_2026_16_30_24.png)

</details>

<details>
<summary>📷 Latest data view during initial interface item setup.</summary>

![ Latest data view during initial interface item setup. ](Photos/VirtualBox_Ubuntu_06_12_2026_16_21_43.png)

</details>

<details>
<summary>📷 Latest data view with populated interface values.</summary>

![ Latest data view with populated interface values. ](Photos/VirtualBox_Ubuntu_09_12_2026_18_05_07.png)

</details>

<details>
<summary>📷 Cisco-R1 trigger configuration list.</summary>

![ Cisco-R1 trigger configuration list. ](Photos/VirtualBox_Ubuntu_12_12_2026_16_41_29.png)

</details>

<details>
<summary>📷 Switch trigger configuration list.</summary>

![ Switch trigger configuration list. ](Photos/VirtualBox_Ubuntu_12_12_2026_16_39_55.png)

</details>

<details>
<summary>📷 Dashboard editor while adding the VLAN 10 traffic graph widget.</summary>

![ Dashboard editor while adding the VLAN 10 traffic graph widget. ](Photos/VirtualBox_Ubuntu_12_12_2026_16_10_31.png)

</details>

### 🧪 Dashboard and troubleshooting observations

<details>
<summary>📷 Network Operations Center dashboard overview.</summary>

![ Network Operations Center dashboard overview. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_36_04.png)

</details>

<details>
<summary>📷 Dashboard traffic graphs for VLAN 10 and R1 interfaces.</summary>

![ Dashboard traffic graphs for VLAN 10 and R1 interfaces. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_36_20.png)

</details>

<details>
<summary>📷 Zabbix Problems page showing R1 VLAN subinterface link-down events.</summary>

![ Zabbix Problems page showing R1 VLAN subinterface link-down events. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_39_19.png)

</details>

<details>
<summary>📷 R1 CLI shutdown/no-shutdown session and interface recovery messages.</summary>

![ R1 CLI shutdown/no-shutdown session and interface recovery messages. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_39_43.png)

</details>

<details>
<summary>📷 Zabbix problem history showing the interface events resolved.</summary>

![ Zabbix problem history showing the interface events resolved. ](Photos/VirtualBox_Ubuntu_12_12_2026_18_41_20.png)

</details>

<details>
<summary>📷 Mailbox view showing Zabbix problem/resolution message subjects.</summary>

![ Mailbox view showing Zabbix problem/resolution message subjects. ](Photos/Screenshot%202026-12-12%20202209.png)

</details>

## ✅ Verification summary

| Test / feature | Result documented |
|---|---|
| VLAN 10 PC-to-gateway connectivity | ✅ Verified |
| SNMP walk/get to Cisco devices | ✅ Verified |
| ESW1 interface discovery | ✅ Populated |
| VLAN 10 interface counters | ✅ Values returned and increased between checks |
| Zabbix latest data | ✅ Populated after polling |
| Dashboard and graph views | ✅ Configured and displayed |
| Controlled interface-down alert test | ✅ Three R1 VLAN-subinterface link-down problems were raised and later resolved after interface recovery; the Problems/history screenshots show both states |
| Notification evidence | ✅ Mailbox screenshot shows problem/resolution message subjects; full media-type and recipient configuration is not documented |

## 🔒 Security and limitations

- SNMPv2c is used for this isolated lab; prefer SNMPv3 with authentication and privacy in production.
- Restrict SNMP polling to the monitoring server using ACLs/firewall rules.
- Never publish real community strings or credentials. The lab community value should not be reused.
- Interface counters are cumulative. A traffic-rate graph requires a correct delta/rate calculation and suitable units.
- The controlled test documented here covers one interface-down scenario. A dashboard panel alone is not proof of broader trigger coverage; the mailbox capture shows messages for the recorded problem/resolution events, but the full media-type setup is not documented.
- Cisco IOS images are not included; use images you are licensed to run.

## 🚀 Future improvements

- Migrate monitoring to SNMPv3.
- Expand trigger testing to additional interfaces and failure conditions.
- Document the media type, recipient configuration and notification test procedure.
- Add CPU, memory, uptime, errors and discards where supported.
- Export Zabbix templates and sanitized device configurations.
- Add repeatable traffic-generation tests and document measured rate calculations.

## 🧠 Skills demonstrated

**Network monitoring · SNMP · Zabbix · Cisco IOS · VLANs · 802.1Q trunking · Router-on-a-stick · IF-MIB · Interface discovery · Network troubleshooting · GNS3 · VirtualBox · Ubuntu**

---

<p align="center">
  <strong>Built as a hands-on networking and infrastructure monitoring portfolio project.</strong>
</p>
