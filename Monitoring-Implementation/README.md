# 📡 Monitoring Implementation
<p align="center">
  <img src="https://img.shields.io/badge/Zabbix-8.0-red?logo=zabbix&logoColor=white" alt="Zabbix 8.0">
  <img src="https://img.shields.io/badge/GNS3-Lab-blue" alt="GNS3 lab">
  <img src="https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white" alt="Cisco IOS">
  <img src="https://img.shields.io/badge/SNMP-v2c-orange" alt="SNMPv2c">
  <img src="https://img.shields.io/badge/Evidence-Original%20Screenshots-success" alt="Original screenshot evidence">
</p>


## Monitoring protocol

The lab uses **SNMPv2c with read-only community access** for the Cisco router and switch. The screenshots show SNMP configuration and successful CLI-based SNMP checks.

The community string used during the lab is `test`. It is included only as a historical lab example; replace it with a unique value in any recreated environment. Do not expose SNMPv2c community strings to untrusted networks.

## SNMP configuration approach

The configuration pattern used on the devices is:

```cisco
snmp-server community <LAB_COMMUNITY> RO
snmp-server location <DEVICE_LOCATION>
snmp-server contact <DEVICE_CONTACT>
```

Where an access list is used, it must permit the actual Zabbix polling source address. The R1 lab configuration used a read-only community restricted by ACL 10; the switch configuration used a read-only community with ACL 1. The permitted source must be checked against the current VirtualBox/GNS3 path.

Example verification from the monitoring server:

```bash
snmpwalk -v2c -c <LAB_COMMUNITY> <DEVICE_IP> 1.3.6.1.2.1.1
snmpwalk -v2c -c <LAB_COMMUNITY> <DEVICE_IP> 1.3.6.1.2.1.2.2.1
```

Do not paste a real community string into a public repository.

## Zabbix configuration workflow

1. Add each network device as a host in Zabbix.
2. Configure the SNMP interface with the device's reachable management IP.
3. Set the SNMP version and community to match the device.
4. Link the appropriate SNMP monitoring template / interface discovery rule.
5. Confirm the discovery rule is enabled and its polling interval is appropriate.
6. Wait for discovery to run, then inspect discovered interfaces and Latest data.
7. Build graphs and dashboard widgets only after confirming that the underlying items are receiving values.

The screenshots show the Zabbix discovery rule enabled with a one-minute update interval and interface data appearing after polling. The lab also includes dashboard views for network alerts, VLAN 10 traffic, host availability, system information, VLAN 10 operational status, R1 FastEthernet0/0–0/1 status, and R1 Fa0/0–0/1 traffic.

## Interface counters

Common IF-MIB objects used for interface monitoring include:

| Object | OID | Meaning |
|---|---|---|
| ifInOctets | 1.3.6.1.2.1.2.2.1.10.<ifIndex> | Octets received |
| ifOutOctets | 1.3.6.1.2.1.2.2.1.16.<ifIndex> | Octets transmitted |
| ifOperStatus | 1.3.6.1.2.1.2.2.1.8.<ifIndex> | Operational state |
| ifDescr | 1.3.6.1.2.1.2.2.1.2.<ifIndex> | Interface description |

The screenshots and CLI history show the VLAN 10 SVI at ifIndex 22 on ESW1, with ifInOctets and ifOutOctets increasing between checks. The exact ifIndex is device/image-specific and should be discovered rather than assumed on another device.

To check counters manually:

```bash
snmpget -v2c -c <LAB_COMMUNITY> <SWITCH_IP> \
  1.3.6.1.2.1.2.2.1.10.22 \
  1.3.6.1.2.1.2.2.1.16.22
```

For a valid traffic-rate graph, use Zabbix preprocessing or a suitable calculated/rate item that derives the delta between successive counter samples. A raw counter graph is cumulative and should not be labelled as instantaneous bandwidth.

## Security notes

- Prefer SNMPv3 authPriv for real deployments.
- Restrict SNMP access with ACLs/firewall rules to the monitoring server.
- Use least-privilege read-only access.
- Keep secrets out of screenshots, exported configurations, and Git history.
- Use a dedicated management network where possible.

## 📷 Zabbix and SNMP configuration evidence

Screenshots are grouped by the configuration step they demonstrate. The captured community value is a lab-only example; do not reuse it.

## 🔐 Cisco SNMP configuration

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_40_38.png" alt="ESW1 SNMP configuration excerpt showing the read-only community and access-list restriction." width="900">
  <br><em>ESW1 SNMP configuration excerpt showing the read-only community and access-list restriction.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_48_17.png" alt="Cisco SNMP configuration excerpt showing the read-only community, device location/contact and permitted source ACL." width="900">
  <br><em>Cisco SNMP configuration excerpt showing the read-only community, device location/contact and permitted source ACL.</em>
</p>


## 🖧 Zabbix host registration

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_52_37.png" alt="Zabbix host configuration for Cisco-R1 with its SNMP interface at 192.168.122.250." width="900">
  <br><em>Zabbix host configuration for Cisco-R1 with its SNMP interface at 192.168.122.250.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_52_52.png" alt="Zabbix host configuration for the switch with its SNMP interface at 192.168.10.2." width="900">
  <br><em>Zabbix host configuration for the switch with its SNMP interface at 192.168.10.2.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_37_16.png" alt="Zabbix Hosts page listing Cisco-R1, switch and the Zabbix server, including their monitoring availability." width="900">
  <br><em>Zabbix Hosts page listing Cisco-R1, switch and the Zabbix server, including their monitoring availability.</em>
</p>


## 🔎 Interface discovery and item creation

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_09_12_2026_17_45_28.png" alt="Zabbix Discovery rules page showing the network-interface discovery rule enabled for the switch." width="900">
  <br><em>Zabbix Discovery rules page showing the network-interface discovery rule enabled for the switch.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_06_12_2026_16_30_24.png" alt="Discovered interface item prototypes for traffic, operational status, speed and packet counters." width="900">
  <br><em>Discovered interface item prototypes for traffic, operational status, speed and packet counters.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_06_12_2026_16_21_43.png" alt="Latest data view during the discovery/item setup stage, before the interface values had populated." width="900">
  <br><em>Latest data view during the discovery/item setup stage, before the interface values had populated.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_09_12_2026_18_05_07.png" alt="Latest data view showing returned values for the discovered interface items." width="900">
  <br><em>Latest data view showing returned values for the discovered interface items.</em>
</p>


## ⚙️ Trigger definitions and dashboard setup

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_16_41_29.png" alt="Zabbix trigger configuration list for the Cisco-R1 host." width="900">
  <br><em>Zabbix trigger configuration list for the Cisco-R1 host.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_16_39_55.png" alt="Zabbix trigger configuration list for the switch host." width="900">
  <br><em>Zabbix trigger configuration list for the switch host.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_16_10_31.png" alt="Dashboard editor while adding the VLAN 10 Traffic graph widget." width="900">
  <br><em>Dashboard editor while adding the VLAN 10 Traffic graph widget.</em>
</p>

