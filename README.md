# Computer Cafe Star Topology - Cisco Packet Tracer Project

## Overview

This project implements a star topology for a computer cafe in Cisco Packet Tracer. A single switch (Switch0) acts as the central device that connects all end devices, and a single router (Router0) provides inter-VLAN routing. The network is divided into three VLANs: one for administration, one for regular booths, and one for private booths.

## Network Topology

![Network topology in Cisco Packet Tracer](topology.jpeg)

The topology is a star with Switch0 at the center. Every PC connects directly to Switch0, and Switch0 connects to Router0. The PCs are grouped into three booths.

## Devices

| Device  | Model    | Role                                    |
|---------|----------|-----------------------------------------|
| Switch0 | 2960-24TT | Central switch of the star topology    |
| Router0 | 1941     | Inter-VLAN routing (router-on-a-stick)  |
| PC0     | PC-PT    | Admin booth                             |
| PC1 - PC10  | PC-PT | Regular booth                         |
| PC11 - PC15 | PC-PT | Private booth                         |

| Booth         | PCs         | Number of PCs | VLAN |
|---------------|-------------|---------------|------|
| Admin booth   | PC0         | 1             | 10   |
| Regular booth | PC1 - PC10  | 10            | 20   |
| Private booth | PC11 - PC15 | 5             | 30   |

## VLAN Plan

| VLAN ID | VLAN Name      | Switch Ports | Subnet          | Gateway (Router Subinterface) |
|---------|----------------|--------------|-----------------|-------------------------------|
| 10      | ADMIN          | Fa0/1        | 192.168.10.0/24 | 192.168.10.1 (Gi0/0.10)       |
| 20      | REGULAR_BOOTH  | Fa0/2 - Fa0/11 | 192.168.20.0/24 | 192.168.20.1 (Gi0/0.20)     |
| 30      | PRIVATE_BOOTH  | Fa0/12 - Fa0/16 | 192.168.30.0/24 | 192.168.30.1 (Gi0/0.30)    |

Ports Fa0/17 - Fa0/24 and Gig0/2 remain in the default VLAN 1. Gig0/1 on the switch is configured as the trunk port toward the router.

## Switch Configuration (Switch0)

### 1. Create the VLANs

```
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name ADMIN
Switch(config-vlan)# exit
Switch(config)# vlan 20
Switch(config-vlan)# name REGULAR_BOOTH
Switch(config-vlan)# exit
Switch(config)# vlan 30
Switch(config-vlan)# name PRIVATE_BOOTH
Switch(config-vlan)# exit
Switch(config)# end
```

### 2. Assign the access ports to the VLANs

```
Switch# configure terminal
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit
Switch(config)# interface range fa0/2-11
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 20
Switch(config-if-range)# exit
Switch(config)# interface range fa0/12-16
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 30
Switch(config-if-range)# exit
Switch(config)# end
```

### 3. Verify the VLANs

```
Switch# show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1, Gig0/2
10   ADMIN                            active    Fa0/1
20   REGULAR_BOOTH                    active    Fa0/2, Fa0/3, Fa0/4, Fa0/5
                                                Fa0/6, Fa0/7, Fa0/8, Fa0/9
                                                Fa0/10, Fa0/11
30   PRIVATE_BOOTH                    active    Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                Fa0/16
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

### 4. Configure the trunk port toward the router

```
Switch> enable
Switch# configure terminal
Switch(config)# interface gi0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30
Switch(config-if)# exit
Switch(config)# end
```

### 5. Verify the trunk

```
Switch# show interface trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      10,20,30

Port        Vlans allowed and active in management domain
Gig0/1      10,20,30

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      30
```

## Router Configuration (Router0)

### 1. Enable the physical interface and create the subinterfaces

```
Router> enable
Router# configure terminal
Router(config)# interface gi0/0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gi0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit
Router(config)# interface gi0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# exit
Router(config)# interface gi0/0.30
Router(config-subif)# encapsulation dot1Q 30
Router(config-subif)# ip address 192.168.30.1 255.255.255.0
Router(config-subif)# exit
Router(config)# end
```

### 2. Verify the interfaces

```
Router# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up
GigabitEthernet0/0.30  192.168.30.1    YES manual up                    up
GigabitEthernet0/1     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

## Summary

| Item                     | Value                                   |
|--------------------------|-----------------------------------------|
| Topology                 | Star                                    |
| Central device           | Switch0                                 |
| Routing method           | Router-on-a-stick (Router0 Gi0/0)       |
| Trunk link               | Switch0 Gig0/1 to Router0 Gi0/0 (802.1Q) |
| VLANs                    | 10 ADMIN, 20 REGULAR_BOOTH, 30 PRIVATE_BOOTH |
| Subnet mask (all VLANs)  | 255.255.255.0                           |
