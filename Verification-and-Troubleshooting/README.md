# 🧪 Verification & Troubleshooting
<p align="center">
  <img src="https://img.shields.io/badge/Zabbix-8.0-red?logo=zabbix&logoColor=white" alt="Zabbix 8.0">
  <img src="https://img.shields.io/badge/GNS3-Lab-blue" alt="GNS3 lab">
  <img src="https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white" alt="Cisco IOS">
  <img src="https://img.shields.io/badge/SNMP-v2c-orange" alt="SNMPv2c">
  <img src="https://img.shields.io/badge/Evidence-Original%20Screenshots-success" alt="Original screenshot evidence">
</p>


This document separates checks that were demonstrated in the lab from follow-up work that still needs explicit testing.

## Verified in the lab

| Area | Evidence / result |
|---|---|
| GNS3 topology | Router, switch, and endpoint topology visible in the supplied screenshot |
| VLAN 10 endpoint connectivity | PC1 (192.168.10.10) successfully pinged its gateway (192.168.10.1) |
| SNMP reachability | SNMP walks/gets succeeded against the Cisco devices |
| Switch interface discovery | ESW1 interface discovery populated interface records |
| Interface counters | ESW1 VLAN 10 SVI counters (ifIndex 22 in this lab) returned values and increased between checks |
| Zabbix polling | Discovered interface data showed Last check / Last value after polling |
| Dashboard | Dashboard widgets and graph panels were configured and displayed |

The screenshot set includes CLI output for SNMP configuration, interface information, and SNMP counter checks, as well as Zabbix pages for discovery, latest data, and dashboards.

## Not claimed as verified

The available screenshots do not establish that all trigger conditions were deliberately induced and tested, that alert notifications were delivered to an external destination, or that automated remediation was implemented. Dashboard panels with alert/problem labels are not, by themselves, proof of a complete alert-delivery workflow.

## Troubleshooting sequence

### 1. Device is unreachable

- Check the device interface state and IP address.
- Confirm the Zabbix server has a route to the device management address.
- Test basic reachability with `ping`.
- Check VirtualBox adapter mode, GNS3 bridge/NAT connectivity, and the return route.

### 2. Ping works but SNMP times out

- Confirm SNMP is configured and the community/version match.
- Check the ACL permits the source IP seen by the Cisco device.
- Verify the destination address is the device's reachable management address.
- Run a narrow `snmpget` or `snmpwalk` from the Zabbix server before changing Zabbix frontend settings.
- Check UDP/161 filtering.

### 3. SNMP works in CLI but Zabbix has no latest values

- Confirm the host SNMP interface address and port.
- Confirm the host uses the matching SNMP version and credentials.
- Check that the template is linked and the discovery rule is enabled.
- Review item status, unsupported state, error text, and the latest check time.
- Allow at least one discovery interval plus item polling time.

### 4. Interface discovered but traffic graph is empty or misleading

- Confirm the interface item is enabled and receiving counter values.
- Generate a small amount of test traffic and compare two counter samples.
- Ensure the graph uses a rate/delta rather than presenting a monotonically increasing raw counter as bandwidth.
- Check units, multiplier, preprocessing, and update interval.

### 5. Interface operational state appears incorrect

- Compare Zabbix's ifOperStatus value with the device CLI.
- Confirm the correct interface index is being monitored.
- Remember that interface indexes can differ across IOS images, reboots, and device models.

## Suggested next validation tests

1. Shut/no-shut a lab access interface and confirm its operational state changes in Zabbix.
2. Generate traffic through VLAN 10 and compare counter deltas with the graph.
3. Configure a threshold/trigger prototype and deliberately cross the threshold.
4. Configure a media type and test notification delivery.
5. Export the Zabbix template and document the import procedure.
6. Replace SNMPv2c with SNMPv3 and verify polling again.


---

## 🧪 Verification — captured results and interface views

These original lab screenshots are stored in the Photos folder and embedded below so readers can inspect the evidence directly in this guide.

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_52_37.png" alt="Original lab screenshot 20" width="900">
  <br><em>Original lab capture 20 — VirtualBox_Ubuntu_12_12_2026_18_52_37.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_52_52.png" alt="Original lab screenshot 21" width="900">
  <br><em>Original lab capture 21 — VirtualBox_Ubuntu_12_12_2026_18_52_52.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_53_17.png" alt="Original lab screenshot 22" width="900">
  <br><em>Original lab capture 22 — VirtualBox_Ubuntu_12_12_2026_18_53_17.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_53_35.png" alt="Original lab screenshot 23" width="900">
  <br><em>Original lab capture 23 — VirtualBox_Ubuntu_12_12_2026_18_53_35.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_53_49.png" alt="Original lab screenshot 24" width="900">
  <br><em>Original lab capture 24 — VirtualBox_Ubuntu_12_12_2026_18_53_49.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_19_13_44.png" alt="Original lab screenshot 25" width="900">
  <br><em>Original lab capture 25 — VirtualBox_Ubuntu_12_12_2026_19_13_44.png</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_19_14_07.png" alt="Original lab screenshot 26" width="900">
  <br><em>Original lab capture 26 — VirtualBox_Ubuntu_12_12_2026_19_14_07.png</em>
</p>

