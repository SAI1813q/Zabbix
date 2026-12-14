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

The screenshots below are embedded directly from the repository's `Photos/` folder.

<details>
<summary>📷 Screenshot 01</summary>

![Screenshot 2026-12-12 202209.png](Photos/Screenshot%202026-12-12%20202209.png)

</details>

<details>
<summary>📷 Screenshot 02</summary>

![VirtualBox_Ubuntu_06_12_2026_16_21_43.png](Photos/VirtualBox_Ubuntu_06_12_2026_16_21_43.png)

</details>

<details>
<summary>📷 Screenshot 03</summary>

![VirtualBox_Ubuntu_06_12_2026_16_30_24.png](Photos/VirtualBox_Ubuntu_06_12_2026_16_30_24.png)

</details>

<details>
<summary>📷 Screenshot 04</summary>

![VirtualBox_Ubuntu_09_12_2026_17_45_28.png](Photos/VirtualBox_Ubuntu_09_12_2026_17_45_28.png)

</details>

<details>
<summary>📷 Screenshot 05</summary>

![VirtualBox_Ubuntu_09_12_2026_18_05_07.png](Photos/VirtualBox_Ubuntu_09_12_2026_18_05_07.png)

</details>

<details>
<summary>📷 Screenshot 06</summary>

![VirtualBox_Ubuntu_12_12_2026_16_10_31.png](Photos/VirtualBox_Ubuntu_12_12_2026_16_10_31.png)

</details>

<details>
<summary>📷 Screenshot 07</summary>

![VirtualBox_Ubuntu_12_12_2026_16_39_55.png](Photos/VirtualBox_Ubuntu_12_12_2026_16_39_55.png)

</details>

<details>
<summary>📷 Screenshot 08</summary>

![VirtualBox_Ubuntu_12_12_2026_16_41_29.png](Photos/VirtualBox_Ubuntu_12_12_2026_16_41_29.png)

</details>

<details>
<summary>📷 Screenshot 09</summary>

![VirtualBox_Ubuntu_12_12_2026_18_36_04.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_36_04.png)

</details>

<details>
<summary>📷 Screenshot 10</summary>

![VirtualBox_Ubuntu_12_12_2026_18_36_20.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_36_20.png)

</details>

<details>
<summary>📷 Screenshot 11</summary>

![VirtualBox_Ubuntu_12_12_2026_18_37_16.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_37_16.png)

</details>

<details>
<summary>📷 Screenshot 12</summary>

![VirtualBox_Ubuntu_12_12_2026_18_39_19.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_39_19.png)

</details>

<details>
<summary>📷 Screenshot 13</summary>

![VirtualBox_Ubuntu_12_12_2026_18_39_43.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_39_43.png)

</details>

<details>
<summary>📷 Screenshot 14</summary>

![VirtualBox_Ubuntu_12_12_2026_18_40_38.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_40_38.png)

</details>

<details>
<summary>📷 Screenshot 15</summary>

![VirtualBox_Ubuntu_12_12_2026_18_41_20.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_41_20.png)

</details>

<details>
<summary>📷 Screenshot 16</summary>

![VirtualBox_Ubuntu_12_12_2026_18_48_17.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_48_17.png)

</details>

<details>
<summary>📷 Screenshot 17</summary>

![VirtualBox_Ubuntu_12_12_2026_18_50_43.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_50_43.png)

</details>

<details>
<summary>📷 Screenshot 18</summary>

![VirtualBox_Ubuntu_12_12_2026_18_51_19.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_51_19.png)

</details>

<details>
<summary>📷 Screenshot 19</summary>

![VirtualBox_Ubuntu_12_12_2026_18_51_46.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_51_46.png)

</details>

<details>
<summary>📷 Screenshot 20</summary>

![VirtualBox_Ubuntu_12_12_2026_18_52_37.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_52_37.png)

</details>

<details>
<summary>📷 Screenshot 21</summary>

![VirtualBox_Ubuntu_12_12_2026_18_52_52.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_52_52.png)

</details>

<details>
<summary>📷 Screenshot 22</summary>

![VirtualBox_Ubuntu_12_12_2026_18_53_17.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_53_17.png)

</details>

<details>
<summary>📷 Screenshot 23</summary>

![VirtualBox_Ubuntu_12_12_2026_18_53_35.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_53_35.png)

</details>

<details>
<summary>📷 Screenshot 24</summary>

![VirtualBox_Ubuntu_12_12_2026_18_53_49.png](Photos/VirtualBox_Ubuntu_12_12_2026_18_53_49.png)

</details>

<details>
<summary>📷 Screenshot 25</summary>

![VirtualBox_Ubuntu_12_12_2026_19_13_44.png](Photos/VirtualBox_Ubuntu_12_12_2026_19_13_44.png)

</details>

<details>
<summary>📷 Screenshot 26</summary>

![VirtualBox_Ubuntu_12_12_2026_19_14_07.png](Photos/VirtualBox_Ubuntu_12_12_2026_19_14_07.png)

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
| End-to-end alert notification delivery | ⏳ Not claimed as tested |
| Automated remediation | ⏳ Not implemented/documented |

## 🔒 Security and limitations

- SNMPv2c is used for this isolated lab; prefer SNMPv3 with authentication and privacy in production.
- Restrict SNMP polling to the monitoring server using ACLs/firewall rules.
- Never publish real community strings or credentials. The lab community value should not be reused.
- Interface counters are cumulative. A traffic-rate graph requires a correct delta/rate calculation and suitable units.
- A dashboard panel labelled alerts does not, by itself, prove trigger testing or notification delivery.
- Cisco IOS images are not included; use images you are licensed to run.

## 🚀 Future improvements

- Migrate monitoring to SNMPv3.
- Configure and test interface-down and utilization triggers.
- Configure and validate notification delivery.
- Add CPU, memory, uptime, errors and discards where supported.
- Export Zabbix templates and sanitized device configurations.
- Add repeatable traffic-generation tests and document measured rate calculations.

## 🧠 Skills demonstrated

**Network monitoring · SNMP · Zabbix · Cisco IOS · VLANs · 802.1Q trunking · Router-on-a-stick · IF-MIB · Interface discovery · Network troubleshooting · GNS3 · VirtualBox · Ubuntu**

---

<p align="center">
  <strong>Built as a hands-on networking and infrastructure monitoring portfolio project.</strong>
</p>
