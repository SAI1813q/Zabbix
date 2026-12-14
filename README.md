# Zabbix Network Monitoring and Infrastructure Observability

A hands-on network monitoring lab built with **Zabbix 8.0, GNS3, Cisco IOS virtual devices, and SNMPv2c**. The project demonstrates how to bring network devices into a monitoring platform, discover interfaces, collect interface data, and present infrastructure status through dashboards and graphs.

> This repository documents a working learning lab, not a production deployment. The screenshots in [Photos/](Photos/) are evidence from the implementation. Features marked as future work have not been represented as completed.

## What this project demonstrates

- A small routed and switched Cisco topology simulated in GNS3.
- SNMPv2c read-only polling from Zabbix to Cisco IOS devices.
- Zabbix host configuration and SNMP interface discovery.
- Interface inventory and operational-state visibility.
- Collection and visualization of interface traffic counters.
- Dashboard views for host availability, VLAN 10, router interfaces, and network status.
- CLI-based verification and troubleshooting of SNMP and switching.

## Lab stack

| Component | Implementation |
|---|---|
| Monitoring platform | Zabbix 8.0 |
| Virtualization | Oracle VirtualBox |
| Network emulator | GNS3 (local server) |
| Network devices | Cisco 7200 (R1), Cisco 2691 (ESW1) |
| Monitoring protocol | SNMPv2c, read-only |
| Monitoring server OS | Ubuntu 26.04.1 LTS virtual machine |

## Topology and addressing

The lab uses a Cisco router connected to a Cisco switch. The router provides VLAN 10 and VLAN 20 gateway interfaces using 802.1Q subinterfaces (router-on-a-stick). A test PC is connected to the switch in VLAN 10.

| Node / interface | Address / role |
|---|---|
| R1 FastEthernet0/0 | 192.168.122.250/24 (GNS3/VM-side network) |
| R1 FastEthernet0/1.10 | 192.168.10.1/24 (VLAN 10 gateway) |
| R1 FastEthernet0/1.20 | 192.168.20.1/24 (VLAN 20 gateway) |
| ESW1 management SVI | 192.168.10.2 (polled by Zabbix) |
| PC1 | 192.168.10.10/24, default gateway 192.168.10.1 |
| ESW1 Fa1/15 | 802.1Q trunk toward R1 |

The management and monitoring paths depend on the lab's GNS3/VirtualBox networking. See [the topology notes](docs/network-topology.md) before reproducing it.

## Monitoring workflow

1. Configure SNMP read-only access on the Cisco devices.
2. Add the devices to Zabbix with their reachable management addresses and SNMP credentials.
3. Apply SNMP monitoring and interface discovery.
4. Allow discovery and polling to populate interface data.
5. Review interface inventory, operational status, counters, graphs, and dashboard widgets.
6. Verify the underlying values independently with SNMP CLI commands.

The implementation notes and verification evidence are in:
- [Architecture](docs/architecture.md)
- [Network topology](docs/network-topology.md)
- [SNMP and Zabbix configuration](docs/monitoring-implementation.md)
- [Verification and troubleshooting](docs/verification-and-troubleshooting.md)

## Dashboard and evidence

The repository's original screenshots are preserved in [Photos/](Photos/). Useful starting points:

- GNS3 topology: `VirtualBox_Ubuntu_12_12_2026_18_50_43.png`
- Zabbix dashboard and graphs: `VirtualBox_Ubuntu_12_12_2026_18_36_20.png`
- Interface discovery/data: `VirtualBox_Ubuntu_12_12_2026_18_37_16.png`
- SNMP and IOS CLI evidence: screenshots from `VirtualBox_Ubuntu_12_12_2026_18_39_43.png` onward.

## Important scope and limitations

- SNMPv2c is used for this isolated lab. Use SNMPv3 with authentication and privacy for production environments.
- The community string shown in lab commands is an example lab credential. Do not reuse it outside this isolated environment.
- The screenshots establish interface discovery, SNMP polling, and dashboard/graph views. They do **not** establish that every alert/trigger has been end-to-end tested or that automated remediation is configured.
- Interface counters are cumulative counters; traffic-rate graphs depend on Zabbix preprocessing/calculation and polling intervals.
- The lab is a virtual simulation. It does not represent a physically deployed enterprise network.

## Reproduce the lab

1. Install Ubuntu in a virtual machine and install GNS3 plus Zabbix.
2. Import compatible Cisco IOS images that you are licensed to use.
3. Build the router–switch topology and configure VLANs, router subinterfaces, and the trunk.
4. Configure SNMP read-only access on each device, ensuring the Zabbix server's source address is permitted.
5. Confirm reachability and run `snmpwalk` from the Zabbix server before troubleshooting the frontend.
6. Add hosts and configure SNMP interface discovery in Zabbix.
7. Wait for discovery/polling, then inspect Latest data and graph values before building dashboard widgets.

See the detailed notes linked above. Exact interface numbering and IOS feature support can differ between images.

## Future improvements

- Replace SNMPv2c with SNMPv3.
- Create and test explicit trigger prototypes for interface-down and utilization thresholds.
- Validate alert delivery through a configured media type.
- Add CPU, memory, device uptime, and error/discard monitoring where supported by the IOS image.
- Add a documented baseline and repeatable traffic-generation test for utilization graphs.
- Export Zabbix templates and configuration artifacts so the setup is easier to reproduce.

## Repository structure

```text
.
├── Photos/                         # Original implementation screenshots
├── docs/
│   ├── architecture.md
│   ├── network-topology.md
│   ├── monitoring-implementation.md
│   └── verification-and-troubleshooting.md
└── README.md
```

## Skills demonstrated

Network monitoring fundamentals · SNMP · Cisco IOS · VLANs · 802.1Q trunking · Router-on-a-stick · Zabbix host configuration · Low-level discovery · Interface counters · Dashboarding · CLI troubleshooting · GNS3 · VirtualBox · Ubuntu

---
Built as a practical networking and infrastructure-monitoring portfolio project.
