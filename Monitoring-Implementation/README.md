# Monitoring implementation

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
