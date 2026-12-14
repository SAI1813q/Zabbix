# Network topology

## Device inventory

| Device | Virtual image | Function |
|---|---|---|
| R1 | Cisco 7200, IOS 15.3(3)XB12 | Router-on-a-stick and routed uplink |
| ESW1 | Cisco 2691, IOS 12.4(13b) | VLAN-aware Layer 2 switch |
| PC1 | GNS3 VPCS endpoint | VLAN 10 test endpoint |
| Zabbix server | Ubuntu VM | Central monitoring system |

The device names and image versions are based on the lab configuration discussed and captured in the repository screenshots. Cisco IOS images are not included; users must provide images they are licensed to use.

## Addressing plan

| Node / interface | Address | Purpose |
|---|---|---|
| R1 Fa0/0 | 192.168.122.250/24 | GNS3/VM-side routed interface |
| R1 Fa0/1.10 | 192.168.10.1/24 | VLAN 10 default gateway |
| R1 Fa0/1.20 | 192.168.20.1/24 | VLAN 20 default gateway |
| ESW1 VLAN 10 SVI | 192.168.10.2 | Switch management/polling address |
| PC1 | 192.168.10.10/24 | VLAN 10 endpoint |
| PC1 default gateway | 192.168.10.1 | R1 VLAN 10 subinterface |

The Zabbix server address is intentionally not hard-coded here because its effective source address can depend on the VirtualBox adapter and GNS3 bridge configuration. The SNMP ACL on each device must permit the source address that the device actually sees.

## VLAN and link design

| VLAN | Subnet | Gateway | Purpose |
|---|---|---|---|
| 10 | 192.168.10.0/24 | 192.168.10.1 | Test/user segment |
| 20 | 192.168.20.0/24 | 192.168.20.1 | Second routed VLAN segment |

- ESW1 Fa1/15 is the trunk toward R1.
- R1 uses subinterfaces on Fa0/1 for VLAN 10 and VLAN 20.
- PC1 is connected to an access port in VLAN 10.
- The PC1-to-gateway ping was verified successfully in the lab.

## Reproduction checks

On the switch, verify the relevant port and VLAN configuration with commands supported by the IOS image, for example:

```text
show interfaces FastEthernet1/15
show interfaces trunk
show vlan brief
show interfaces status
```

On the router:

```text
show ip interface brief
show running-config
show interfaces FastEthernet0/1
```

On PC1, verify its IP address and default gateway, then ping `192.168.10.1`.

> IOS feature support varies by image. The C2691 image used in this lab does not behave like a modern Catalyst switch for every VLAN database/configuration command. Use commands available in the selected image rather than assuming all Catalyst syntax is supported.
