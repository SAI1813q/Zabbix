# 🧪 Verification & Troubleshooting
<p align="center">
  <img src="https://img.shields.io/badge/Zabbix-8.0-red?logo=zabbix&logoColor=white" alt="Zabbix 8.0">
  <img src="https://img.shields.io/badge/GNS3-Lab-blue" alt="GNS3 lab">
  <img src="https://img.shields.io/badge/Cisco-IOS-1BA0D7?logo=cisco&logoColor=white" alt="Cisco IOS">
  <img src="https://img.shields.io/badge/SNMP-v2c-orange" alt="SNMPv2c">
  <img src="https://img.shields.io/badge/Evidence-Original%20Screenshots-success" alt="Original screenshot evidence">
</p>


This document records the checks demonstrated in the lab, including a controlled interface-down alert test, and separates them from follow-up work.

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

## Alert test demonstrated

A controlled link-state test was performed on R1. Shutting the parent interface caused Zabbix to raise **three link-down problems** for the affected VLAN subinterfaces. The interface was then brought back up, and the Problems/history screenshots show the events resolving.

The mailbox screenshot also shows message subjects corresponding to the problem and resolution events. This is evidence that messages for this specific test reached the displayed mailbox. The repository does not yet document the complete media-type/recipient configuration, nor does this single test establish coverage for every trigger or notification scenario.

**Not implemented:** automated remediation. No automatic interface recovery or configuration change is claimed.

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

## 📷 Verification evidence

These captures show the dashboard, three link-down problems, interface recovery, resolved problem history and corresponding mailbox message subjects. They support the specific test described above; they do not prove every possible trigger or notification workflow.

## 📊 Completed monitoring dashboard

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_36_04.png" alt="Network Operations Center dashboard showing host availability, system information and interface operational-status widgets." width="900">
  <br><em>Network Operations Center dashboard showing host availability, system information and interface operational-status widgets.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_36_20.png" alt="Dashboard traffic panels for VLAN 10 and R1 FastEthernet interfaces, with received/sent traffic plotted over time." width="900">
  <br><em>Dashboard traffic panels for VLAN 10 and R1 FastEthernet interfaces, with received/sent traffic plotted over time.</em>
</p>


## 🚨 Problem and recovery observations

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_39_19.png" alt="Zabbix Problems page showing interface link-down events for R1 VLAN subinterfaces." width="900">
  <br><em>Zabbix Problems page showing interface link-down events for R1 VLAN subinterfaces.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_39_43.png" alt="R1 CLI session showing a FastEthernet0/1 shutdown followed by no shutdown and link-state recovery messages." width="900">
  <br><em>R1 CLI session showing a FastEthernet0/1 shutdown followed by no shutdown and link-state recovery messages.</em>
</p>

<p align="center">
  <img src="../Photos/VirtualBox_Ubuntu_12_12_2026_18_41_20.png" alt="Zabbix Problems history showing the interface link-down events marked RESOLVED." width="900">
  <br><em>Zabbix Problems history showing the interface link-down events marked RESOLVED.</em>
</p>

<p align="center">
  <img src="../Photos/Screenshot%202026-12-12%20202209.png" alt="Mailbox capture showing Zabbix problem/resolution message subjects. This records the messages visible in the screenshot; it does not document the full media-type configuration." width="900">
  <br><em>Mailbox capture showing Zabbix problem/resolution message subjects. This records the messages visible in the screenshot; it does not document the full media-type configuration.</em>
</p>

