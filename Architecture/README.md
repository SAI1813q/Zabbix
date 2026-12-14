# 🏗️ Architecture
<p align="center">
  <img src="https://img.shields.io/badge/Zabbix-8.0-red?logo=zabbix&logoColor=white" alt="Zabbix 8.0">
  <img src="https://img.shields.io/badge/GNS3-Lab-blue" alt="GNS3 lab">
  <img src="https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white" alt="Cisco IOS">
  <img src="https://img.shields.io/badge/SNMP-v2c-orange" alt="SNMPv2c">
  <img src="https://img.shields.io/badge/Evidence-Original%20Screenshots-success" alt="Original screenshot evidence">
</p>


## Objective

This lab demonstrates a basic network-management workflow: Cisco IOS devices expose management information through SNMP, Zabbix polls that information, and the monitoring UI presents device/interface state and traffic data.

## Logical architecture

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.10.10<br/>VLAN 10"] --- SW["ESW1<br/>Cisco 2691<br/>192.168.10.2"]
    SW == "802.1Q trunk" ==> R["R1<br/>Cisco 7200"]
    R --- VLAN10["VLAN 10 gateway<br/>192.168.10.1"]
    R --- VLAN20["VLAN 20 gateway<br/>192.168.20.1"]
    Z["Zabbix 8.0<br/>Ubuntu VM"] -. "SNMPv2c polling" .-> R
    Z -. "SNMPv2c polling" .-> SW
```

The diagram is a logical representation of the implemented lab. The Zabbix server's actual source address and routing path depend on the VirtualBox/GNS3 network configuration.

## Components and responsibilities

| Component | Responsibility |
|---|---|
| Ubuntu VM | Hosts the Zabbix server/frontend and GNS3 local-server environment used in the lab |
| GNS3 | Emulates the router, switch, and endpoint topology |
| R1 (Cisco 7200) | Routes between VLAN interfaces and exposes IOS management information |
| ESW1 (Cisco 2691) | Provides Layer 2 switching, VLAN membership, and trunk connectivity |
| Zabbix | Polls SNMP data, discovers interfaces, stores values, and renders dashboards/graphs |
| PC1 | Endpoint used to validate VLAN 10 connectivity |

## Data flow

1. Cisco IOS devices expose interface and system objects through their SNMP agents.
2. Zabbix sends SNMP requests to the configured device addresses.
3. Zabbix interface discovery identifies interfaces and creates discovered monitoring entities/items according to the configured discovery rule and prototypes.
4. Polled values appear in Latest data and can be visualized as graphs/widgets.
5. The operator compares the monitoring view with device CLI output when diagnosing a problem.

## Design notes

- SNMP is a management plane protocol; it is separate from ordinary user traffic.
- A successful ping proves IP reachability, not SNMP authorization or correct OID mapping.
- A successful SNMP walk proves that an SNMP response was received for the requested OID subtree; it does not prove every Zabbix item or trigger is configured correctly.
- Interface counters are cumulative. A rate requires comparing counter changes over time and accounting for the polling interval and counter width.


---

## 🏗️ Architecture — lab setup evidence

These original lab screenshots are stored in the Photos folder and embedded below so readers can inspect the evidence directly in this guide.

<p align="center">
  <img src="../Photos/Screenshot%202026-12-12%20202209.png" alt="Original lab screenshot 1" width="900">
  <br><em>Original lab capture 1 — Screenshot 2026-12-12 202209.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_06_12_2026_16_21_43.png" alt="Original lab screenshot 2" width="900">
  <br><em>Original lab capture 2 — VirtualBox_Ubuntu_06_12_2026_16_21_43.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_06_12_2026_16_30_24.png" alt="Original lab screenshot 3" width="900">
  <br><em>Original lab capture 3 — VirtualBox_Ubuntu_06_12_2026_16_30_24.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_09_12_2026_17_45_28.png" alt="Original lab screenshot 4" width="900">
  <br><em>Original lab capture 4 — VirtualBox_Ubuntu_09_12_2026_17_45_28.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_09_12_2026_18_05_07.png" alt="Original lab screenshot 5" width="900">
  <br><em>Original lab capture 5 — VirtualBox_Ubuntu_09_12_2026_18_05_07.png</em>
</p>

