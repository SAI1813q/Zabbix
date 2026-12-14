# Architecture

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
