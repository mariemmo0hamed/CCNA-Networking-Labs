# Inter-VLAN Routing (Router-on-a-Stick) with DHCP — GNS3 Lab

A small enterprise-style network built in GNS3. Two departments (HR and IT) are separated into different VLANs on a single switch, and a router provides inter-VLAN routing and DHCP using the router-on-a-stick design.

## Objectives

- Segment the network into two VLANs (HR and IT)
- Carry both VLANs to the router over a single 802.1Q trunk link
- Route traffic between VLANs using sub-interfaces
- Assign IP addresses automatically with a DHCP server running on the router
- Verify end-to-end connectivity between departments

## Topology

![Topology](screenshots/01-topology.png)

| Device | Role | Connected to |
|--------|------|--------------|
| R1 | Router (inter-VLAN routing + DHCP) | SW1 `Et0/0` via `FastEthernet0/0` |
| SW1 | Layer 2 switch | R1, PC-HR, PC-IT |
| PC-HR | HR workstation (VPCS) | SW1 `Et0/1` |
| PC-IT | IT workstation (VPCS) | SW1 `Et0/2` |

## Addressing Plan

| VLAN | Name | Subnet | Gateway (R1 sub-interface) | DHCP Excluded |
|------|------|--------|----------------------------|---------------|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 (`Fa0/0.10`) | .1 – .10 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 (`Fa0/0.20`) | .1 – .10 |

## Port Assignment (SW1)

| Port | Mode | VLAN |
|------|------|------|
| Et0/0 | Trunk (802.1Q) | 1, 10, 20 |
| Et0/1 | Access | 10 (HR) |
| Et0/2 | Access | 20 (IT) |

## Configuration

### SW1

```
vlan 10
 name HR
vlan 20
 name IT

interface Ethernet0/1
 switchport mode access
 switchport access vlan 10

interface Ethernet0/2
 switchport mode access
 switchport access vlan 20

interface Ethernet0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

### R1

```
interface FastEthernet0/0
 no shutdown

interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10

ip dhcp pool HR
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8

ip dhcp pool IT
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
```

Full running configs are in the [`configs/`](configs/) folder.

## Verification

**VLANs on SW1** — `show vlan brief`

![VLANs](screenshots/05-vlan-brief.png)

**DHCP lease on PC-HR** — `ip dhcp` / `show ip`

![PC-HR](screenshots/02-pc-hr-ip.png)

**DHCP lease on PC-IT** — `ip dhcp` / `show ip`

![PC-IT](screenshots/03-pc-it-ip.png)

**Inter-VLAN ping (PC-HR → PC-IT)**

![Ping](screenshots/04-ping.png)

## Useful Commands

| Device | Command | Purpose |
|--------|---------|---------|
| SW1 | `show vlan brief` | Check VLANs and port membership |
| SW1 | `show interfaces trunk` | Verify the trunk link |
| R1 | `show ip interface brief` | Check sub-interface status and IPs |
| R1 | `show ip dhcp pool` | Check DHCP pools |
| R1 | `show ip dhcp binding` | See leased addresses |
| PC | `ip dhcp` / `show ip` | Request and view an address |

## Result

Both PCs receive addresses from their own VLAN pool and can reach each other through R1, confirming that VLAN separation, trunking, sub-interfaces, and DHCP work correctly.

## Tools

- GNS3
- Cisco IOS / IOL (router and switch)
- VPCS (end hosts)
